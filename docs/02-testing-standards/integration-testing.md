# Integration Testing Standards

> **[POLICY]** Integration tests are required for all API endpoints and database interactions.

Integration tests verify that multiple components work correctly together with real or near-real infrastructure. They run slower than unit tests but provide higher confidence that the system behaves correctly end-to-end.

---

## Scope

Integration tests cover:

- **API layer:** HTTP request → controller → service → response (including middleware)
- **Database layer:** Repository implementation with a real database
- **External service clients:** HTTP clients against a test double server (WireMock/responses)
- **Message consumers/producers:** Against a local message broker (Testcontainers)

Integration tests do **not** use mocked infrastructure for the layer under test.

---

## C# (.NET) — WebApplicationFactory + Testcontainers

### Framework Stack

| Library | Purpose |
|---|---|
| `Microsoft.AspNetCore.Mvc.Testing` | `WebApplicationFactory<T>` for in-process API testing |
| `Testcontainers` | Spin up real Docker containers (DB, Redis, etc.) |
| `Respawn` | Fast database reset between tests |
| `xUnit` + `FluentAssertions` | Test runner + assertions |

### Database Setup with Testcontainers

```csharp
// IntegrationTestBase.cs
public class IntegrationTestBase : IAsyncLifetime
{
    private readonly PostgreSqlContainer _dbContainer;
    protected HttpClient Client { get; private set; } = default!;
    protected WebApplicationFactory<Program> Factory { get; private set; } = default!;

    public IntegrationTestBase()
    {
        _dbContainer = new PostgreSqlBuilder()
            .WithImage("postgres:16-alpine")
            .WithDatabase("testdb")
            .Build();
    }

    public async Task InitializeAsync()
    {
        await _dbContainer.StartAsync();

        Factory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real DB connection with test container
                services.RemoveAll<DbContextOptions<AppDbContext>>();
                services.AddDbContext<AppDbContext>(opts =>
                    opts.UseNpgsql(_dbContainer.GetConnectionString()));
            });
        });

        // Run migrations
        using var scope = Factory.Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await db.Database.MigrateAsync();

        Client = Factory.CreateClient();
    }

    public async Task DisposeAsync()
    {
        await Factory.DisposeAsync();
        await _dbContainer.DisposeAsync();
    }
}
```

### API Integration Test Example

```csharp
public class UsersApiTests : IntegrationTestBase
{
    [Fact]
    public async Task PostUser_WithValidData_ReturnsCreatedUser()
    {
        // Arrange
        var request = new { email = "newuser@example.com", firstName = "Jane", lastName = "Doe" };

        // Act
        var response = await Client.PostAsJsonAsync("/api/users", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var created = await response.Content.ReadFromJsonAsync<UserResponse>();
        created!.Email.Should().Be("newuser@example.com");
        response.Headers.Location.Should().NotBeNull();
    }

    [Fact]
    public async Task GetUser_WhenNotFound_Returns404()
    {
        var response = await Client.GetAsync($"/api/users/{Guid.NewGuid()}");
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }
}
```

---

## Python — pytest + httpx + Testcontainers

### Framework Stack

| Library | Purpose |
|---|---|
| `pytest` + `pytest-asyncio` | Test runner |
| `httpx` | Async HTTP test client |
| `testcontainers` | Docker containers for DB etc. |
| `sqlalchemy` | Database seeding in tests |

### Setup

```python
# tests/integration/conftest.py
import pytest
import asyncio
from testcontainers.postgres import PostgresContainer
from httpx import AsyncClient, ASGITransport
from my_service.main import create_app
from my_service.database import get_engine

@pytest.fixture(scope="session")
def postgres_container():
    with PostgresContainer("postgres:16-alpine") as container:
        yield container

@pytest.fixture(scope="session")
async def app(postgres_container):
    app = create_app(database_url=postgres_container.get_connection_url())
    # Run migrations
    async with get_engine(postgres_container.get_connection_url()).begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    return app

@pytest.fixture
async def client(app) -> AsyncClient:
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        yield ac
```

### API Integration Test

```python
# tests/integration/test_users_api.py
import pytest

class TestCreateUser:
    async def test_returns_201_with_valid_data(self, client: AsyncClient) -> None:
        response = await client.post("/api/users", json={
            "email": "test@example.com",
            "first_name": "Jane",
            "last_name": "Doe",
        })
        assert response.status_code == 201
        data = response.json()
        assert data["email"] == "test@example.com"
        assert "id" in data

    async def test_returns_422_with_invalid_email(self, client: AsyncClient) -> None:
        response = await client.post("/api/users", json={
            "email": "not-an-email",
            "first_name": "Jane",
            "last_name": "Doe",
        })
        assert response.status_code == 422

    async def test_returns_409_when_email_already_exists(self, client: AsyncClient) -> None:
        payload = {"email": "duplicate@example.com", "first_name": "A", "last_name": "B"}
        await client.post("/api/users", json=payload)
        response = await client.post("/api/users", json=payload)
        assert response.status_code == 409
```

---

## Contract Testing (Microservices) [GUIDELINE]

For services that communicate with each other, consider consumer-driven contract testing with **Pact**:

- The consumer (caller) defines the expected contract (request/response shape)
- The provider (callee) verifies it can satisfy the contract
- Prevents breaking changes in APIs from going undetected

Implement Pact when:
- Two or more teams own different services that communicate via HTTP
- Services are deployed independently

---

## Test Isolation

**[POLICY]** Each integration test must be fully isolated:

- Each test (or test class) cleans up its own data after running
- Tests must not depend on the execution order
- Use database transactions rolled back after each test, or Respawn to reset the DB state

```csharp
// C# — Respawn for fast DB reset
public class IntegrationTestBase : IAsyncLifetime
{
    private Respawner _respawner = default!;

    public async Task InitializeAsync()
    {
        // ... setup ...
        _respawner = await Respawner.CreateAsync(connectionString,
            new RespawnerOptions { DbAdapter = DbAdapter.Postgres });
    }

    protected async Task ResetDatabaseAsync()
    {
        await _respawner.ResetAsync(connectionString);
    }
}
```
