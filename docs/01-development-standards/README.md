# Section 01: Development Standards

This section defines how code is written, how branches are managed, and how code is reviewed before it enters the main branch.

## Documents

| Document | Purpose |
|---|---|
| [Coding Standards — Angular](./coding-standards-angular.md) | TypeScript/Angular conventions, structure, tooling |
| [Coding Standards — C#](./coding-standards-csharp.md) | .NET conventions, architecture, analyzers |
| [Coding Standards — Python](./coding-standards-python.md) | Python conventions, typing, tooling |
| [Branching Strategy](./branching-strategy.md) | GitHub Flow, branch naming, PR rules |
| [Code Review Process](./code-review-process.md) | Review checklist, SLAs, merge rules |

## Shared Principles (All Stacks)

These principles apply regardless of language:

1. **Code is written for the next reader, not the compiler.** Clarity beats cleverness.
2. **Functions do one thing.** If you need "and" to describe what a function does, split it.
3. **No magic numbers or strings.** Use named constants, enums, or configuration.
4. **All public API surfaces have documentation comments.** Internal comments explain *why*, not *what*.
5. **Maximum function length: ~40 lines.** Longer functions require a refactoring discussion.
6. **No dead code.** Delete unused code; version control preserves history.
7. **No commented-out code in commits.** Use `// TODO:` with a ticket reference for known gaps.

## Tooling Summary

| Stack | Linter | Formatter | IDE Plugin |
|---|---|---|---|
| Angular | ESLint + `@angular-eslint` | Prettier | Angular Language Service |
| C# | Roslyn Analyzers + SonarAnalyzer | `dotnet format` | Roslyn (built-in VS/Rider) |
| Python | `ruff` | `ruff format` | Pylance / Ruff (VS Code) |
