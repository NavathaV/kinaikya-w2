---
name: dotnet-clean-arch-slices
description: KinAikya backend conventions - Clean Architecture, DDD and vertical slices built from one use-case service per feature, with FluentValidation endpoint filters on .NET 10. No CQRS, no mediator. Use when creating or changing any backend use case, entity, endpoint or cross-cutting concern.
---
# Backend: Clean Architecture + vertical slices with use-case services

## Layering
`Api -> Application -> Domain`. `Infrastructure` implements interfaces declared in `Application`.
Domain has zero package dependencies. Application services use `IKinAikyaDbContext` (a thin interface exposing `DbSet<T>` and
`SaveChangesAsync`) directly. A repository is added only where a read is reused and complex (see ADR 0007).
There is no mediator and no separate read and write models: both go through the same service and the same EF Core model.

## One folder per feature slice, one service per feature
```
src/KinAikya.Application/Features/Statements/
  IStatementService.cs            // one method per use case
  StatementService.cs             // implementation, scoped
  UploadStatementRequest.cs       // request record + result DTO
  UploadStatementValidator.cs     // FluentValidation
src/KinAikya.Api/Endpoints/StatementsEndpoints.cs   // maps route -> service method (thin)
```
Name it `<Feature>Service`. Do not create a catch-all `CommonService` or `HelperService`. If a service grows past about 8 methods,
split the feature, do not add a base class.

## Templates
```csharp
// Request + result: a plain record. Expected failures come back as a Result, never as exceptions
public sealed record UploadStatementRequest(
    Guid FamilyId, Guid MemberId, Guid AccountId, string FileName, Stream Content, string? PdfPassword);

public sealed class UploadStatementValidator : AbstractValidator<UploadStatementRequest>
{
    public UploadStatementValidator()
    {
        RuleFor(x => x.FamilyId).NotEmpty();
        RuleFor(x => x.AccountId).NotEmpty();
        RuleFor(x => x.FileName).Must(n => n.EndsWith(".csv", StringComparison.OrdinalIgnoreCase)
            || n.EndsWith(".xlsx", StringComparison.OrdinalIgnoreCase) || n.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase));
    }
}

public interface IStatementService
{
    Task<Result<UploadStatementResult>> UploadAsync(UploadStatementRequest request, CancellationToken ct);
}

public sealed class StatementService(IKinAikyaDbContext db, IStatementParserFactory parsers, ITransactionClassifier classifier)
    : IStatementService
{
    public async Task<Result<UploadStatementResult>> UploadAsync(UploadStatementRequest r, CancellationToken ct)
    {
        var account = await db.Accounts.FirstOrDefaultAsync(a => a.Id == r.AccountId && a.FamilyId == r.FamilyId && a.OwnerId == r.MemberId, ct);
        if (account is null) return Result.NotFound<UploadStatementResult>("Account not found for this member.");

        var parsed = await parsers.ParseAsync(r.FileName, r.Content, r.PdfPassword, ct);   // password used once, never stored
        if (!parsed.IsSuccess) return Result.Invalid<UploadStatementResult>(parsed.Error); // image-only PDF, unknown layout: reject whole file

        var rows = await classifier.ClassifyAsync(parsed.Rows, ct);   // rules first, masked AI fallback
        var added = account.AddStatement(r.FileName, rows);            // skips duplicates; marks internal transfers
        await db.SaveChangesAsync(ct);                                 // one transaction: all rows or none
        return Result.Ok(new UploadStatementResult(added.Count, added.Skipped, added.NeedsReview));
    }
}
```
```csharp
// Endpoint: thin. Validation runs in an endpoint filter, then the service is called directly.
group.MapPost("/statements", async (UploadStatementRequest req, IStatementService svc, CancellationToken ct) =>
        (await svc.UploadAsync(req, ct)).ToHttp())
     .AddEndpointFilter<ValidationFilter<UploadStatementRequest>>()
     .RequireAuthorization("AdultOrAdmin");
```
```csharp
// Reads use the same service style. Project straight to DTOs with AsNoTracking; never return entities.
Task<MonthlySummaryDto> GetMonthlySummaryAsync(Guid familyId, int year, int month, CancellationToken ct);
```

## Cross-cutting concerns (no pipeline, use the ASP.NET Core ones)
1. Request logging: Serilog request-logging middleware (no PII, no other families' amounts in logs).
2. Validation: `ValidationFilter<T>` endpoint filter runs the FluentValidation validator and returns 400 ProblemDetails.
3. Authorization: JWT bearer plus role policies; family membership is checked inside the service using the principal's `FamilyId`.
4. Transactions: a service method that writes calls `SaveChangesAsync` once so it commits atomically.
5. Errors: global exception handler returns ProblemDetails without stack traces.

## Rules
- Every service method is scoped by `FamilyId` taken from the authenticated principal, never from the client body alone.
- Expected failures return `Result`; exceptions are for bugs. Map `Result` to HTTP in one place (`ToHttp`).
- AutoMapper only for simple DTO mapping; hand-map anything with logic.
- Aggregates: `Family`, `Account` (owns statements and transactions), `Transaction`, `Holding` (wizard answers), `Goal`, `Budget`. Keep invariants inside the aggregate.
- Minimal API endpoints grouped per feature, versioned under `/api/v1`.
- Auth: JWT access token (15 min) + refresh token (rotating, stored hashed). Policies per role.
- Ports in `Application`: `IStatementParser`, `IAiClient`, `IClock`. Tests use fakes for the AI client and a fixed clock.
