# Coding Standards — C# (.NET)

> **[POLICY]** All C# projects must comply with this document.

---

## Platform Requirements

- **.NET version:** .NET 8 minimum (LTS). New projects must use the latest LTS version.
- **C# version:** C# 12. New language features are approved for use unless explicitly noted.
- **Target framework:** `net8.0` or `net8.0-windows` where required.

---

## Solution and Project Structure

Follow Clean Architecture with clear layer separation:

```
MyService/
├── MyService.API/              # ASP.NET Core — controllers, middleware, DI registration
├── MyService.Application/      # Use cases, CQRS commands/queries, DTOs, interfaces
├── MyService.Domain/           # Entities, value objects, domain events, domain services
├── MyService.Infrastructure/   # EF Core, external API clients, file system, messaging
├── MyService.Tests.Unit/       # Unit tests
├── MyService.Tests.Integration/# Integration tests
└── MyService.sln
```

**Rules:**
- No circular project references. `Domain` has no dependencies on other layers. **[POLICY]**
- `API` depends on `Application`; `Application` depends on `Domain`; `Infrastructure` depends on `Application` and `Domain`.
- Each project targets a single layer of responsibility.

---

## Naming Conventions

Follow [Microsoft C# Naming Guidelines](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions):

| Element | Convention | Example |
|---|---|---|
| Namespaces, Classes, Methods | `PascalCase` | `UserService`, `GetUserById()` |
| Interfaces | `IPascalCase` | `IUserRepository` |
| Private fields | `_camelCase` | `_userRepository` |
| Parameters, local variables | `camelCase` | `userId`, `currentUser` |
| Constants | `PascalCase` | `MaxRetryCount` |
| Enum members | `PascalCase` | `UserRole.Administrator` |
| Generic type parameters | `T`, `TResult`, `TKey` | `Task<TResult>` |

---

## Nullable Reference Types

**[POLICY]** All projects must enable nullable reference types:

```xml
<!-- In .csproj -->
<PropertyGroup>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

- Annotate all reference types as nullable (`?`) or non-nullable explicitly.
- The null-forgiving operator (`!`) requires a comment explaining why it is safe. **[POLICY]**
- Never suppress `CS8600`–`CS8629` warnings with `#pragma` without a documented reason.

---

## Async/Await

**[POLICY]** All I/O operations (database, HTTP, file system, message bus) must be async:

```csharp
// Correct
public async Task<User> GetUserAsync(Guid id, CancellationToken cancellationToken)
{
    return await _repository.FindByIdAsync(id, cancellationToken);
}

// Wrong — blocks thread pool, risk of deadlock
public User GetUser(Guid id)
{
    return _repository.FindByIdAsync(id).Result; // FORBIDDEN
}
```

- **[POLICY]** Never call `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` on async methods.
- **[POLICY]** All async methods must accept a `CancellationToken` parameter and propagate it.
- Use `ConfigureAwait(false)` in library/infrastructure code (not required in ASP.NET Core application code).
- Suffix async method names with `Async`: `GetUserAsync()`.

---

## Dependency Injection

- **[POLICY]** Use constructor injection exclusively. No service locator pattern (`IServiceProvider` resolved at call site).
- Register services in the project's DI extension methods (e.g., `services.AddApplicationServices()`), not in `Program.cs` directly.
- Prefer interfaces for injectable dependencies to enable testability.

```csharp
// Correct
public class OrderService
{
    private readonly IOrderRepository _repository;
    private readonly IEventPublisher _eventPublisher;

    public OrderService(IOrderRepository repository, IEventPublisher eventPublisher)
    {
        _repository = repository;
        _eventPublisher = eventPublisher;
    }
}
```

---

## Records and Immutability

Use `record` types for DTOs and value objects:

```csharp
// DTO — immutable, value equality
public record CreateUserRequest(string Email, string FirstName, string LastName);

// Value Object in Domain
public record Money(decimal Amount, string Currency);
```

Use `readonly` on fields that are set only in constructors.

---

## Error Handling

- Use exceptions for exceptional conditions, not control flow.
- Define domain-specific exception types inheriting from `Exception` (e.g., `UserNotFoundException`).
- In API controllers/middleware, convert domain exceptions to appropriate HTTP responses.
- Use `IResult` / `Result<T>` pattern (e.g., `ErrorOr`, `FluentResults`) for expected failures in Application layer.
- **[POLICY]** Never swallow exceptions silently:

```csharp
// Wrong
try { ... }
catch (Exception) { } // FORBIDDEN

// Correct — at minimum log before re-throwing
try { ... }
catch (Exception ex)
{
    _logger.LogError(ex, "Failed to process order {OrderId}", orderId);
    throw;
}
```

---

## Logging

Use `ILogger<T>` from `Microsoft.Extensions.Logging` (Serilog as the provider):

```csharp
// Correct — structured logging with named parameters
_logger.LogInformation("Processing order {OrderId} for customer {CustomerId}", orderId, customerId);

// Wrong — string interpolation loses structured data
_logger.LogInformation($"Processing order {orderId}"); // AVOID
```

See [Logging Standards](../04-observability/logging-standards.md) for full logging policy.

---

## Static Analysis

**[POLICY]** All projects must include these analyzers in `.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="SonarAnalyzer.CSharp" Version="*">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
  <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="*">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

- Build must succeed with `TreatWarningsAsErrors` enabled for analysis warnings. **[POLICY]**
- All public members require XML documentation comments.

---

## Documentation Comments

```csharp
/// <summary>
/// Retrieves a user by their unique identifier.
/// </summary>
/// <param name="id">The user's unique identifier.</param>
/// <param name="cancellationToken">Cancellation token.</param>
/// <returns>The user if found; otherwise throws <see cref="UserNotFoundException"/>.</returns>
public async Task<User> GetUserAsync(Guid id, CancellationToken cancellationToken) { ... }
```
