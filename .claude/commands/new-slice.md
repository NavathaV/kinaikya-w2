---
description: Build one vertical slice (a use-case service method) following the project's specification-prompt pattern
argument-hint: <Area/UseCase e.g. Statements/UploadStatement>
---
Implement the backend vertical slice: $ARGUMENTS

Context: .NET 10, Clean Architecture, use-case services (no mediator), FluentValidation, EF Core + SQLite. Follow the `dotnet-clean-arch-slices` and `efcore-sqlite`
skills and the existing patterns under src/. If `docs/specs/` has a matching spec, follow it exactly.
Requirements: take them from the spec or from the brief section I name. If anything is ambiguous, ask me before coding.
Out of scope: new packages, migrations (describe the schema change and stop), UI, anything not named.
Return: the files you created, the build result (run `dotnet build KinAikya.sln`), and what you did NOT verify.
Then stop. I will review before tests are written.
