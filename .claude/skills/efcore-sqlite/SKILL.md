---
name: efcore-sqlite
description: EF Core + SQLite conventions for KinAikya — money as paise, value converters, entity configuration, indexes for timeline reads, WAL mode, migration workflow. Use when touching persistence or the schema.
---
# EF Core + SQLite

## Setup
```csharp
services.AddDbContext<KinAikyaDbContext>(o =>
    o.UseSqlite(cfg.GetConnectionString("Default") ?? "Data Source=kinaikya.db;Cache=Shared"));
// on startup, once:
await db.Database.ExecuteSqlRawAsync("PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL; PRAGMA foreign_keys=ON;");
```

## SQLite gotchas to design around
- No real `decimal`, and `DateTimeOffset` ordering is unreliable. **Money = `long` paise (INTEGER).** Timestamps stored as UTC; use a converter to `long` ticks or ISO-8601 text consistently (pick one in an ADR, then never mix).
- `Guid` keys are stored as TEXT; fine here. Enums stored as strings for readability.
- Limited `ALTER TABLE`: some migrations rebuild tables. Review generated SQL.
- Single writer: keep transactions short; batch writes.

## Entity configuration (one `IEntityTypeConfiguration<T>` per entity)
```csharp
public sealed class TransactionConfig : IEntityTypeConfiguration<Transaction>
{
    public void Configure(EntityTypeBuilder<Transaction> b)
    {
        b.ToTable("Transactions");
        b.HasKey(x => x.Id);
        b.Property(x => x.Type).HasConversion<string>().HasMaxLength(40);
        b.Property(x => x.Category).HasMaxLength(40);
        b.Property(x => x.AmountPaise);                // signed: credit +, debit -
        b.Property(x => x.Confidence);                 // 0..1, low goes to review queue
        // Duplicate guard: same account + date + amount + normalised narration + balance
        b.HasIndex(x => new { x.AccountId, x.OccurredAtUtc, x.AmountPaise, x.NarrationHash }).IsUnique();
        // The timeline's hot path: a family's transactions newest-first, keyset paginated.
        b.HasIndex(x => new { x.FamilyId, x.OccurredAtUtc, x.Id }).IsDescending(false, true, true);
        b.HasIndex(x => new { x.FamilyId, x.Category, x.OccurredAtUtc });
    }
}
```
Pre-compute monthly totals (per member, per category, IST month) into a summary table updated in the same transaction as an upload; dashboards read that table.

## Read rules
- Reads: `AsNoTracking()`, project to DTO with `Select`, no `Include` chains for lists.
- Pagination: keyset (cursor) on `(OccurredAtUtc, Id)`, never `Skip/Take` offsets on large tables.
- Encrypt sensitive fields (account numbers, policy numbers) with a value converter using ASP.NET Data Protection.

## Migrations (human-approved)
1. Change entities/configuration. 2. `dotnet ef migrations add <Name> -p src/KinAikya.Infrastructure -s src/KinAikya.Api`.
3. **Human reads the generated migration.** 4. Apply to the dev DB only. The agent never applies migrations
or edits `Migrations/` directly; a hook enforces this unless `ALLOW_MIGRATIONS=1`.
