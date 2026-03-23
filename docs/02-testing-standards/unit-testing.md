# Unit Testing Standards

> **[POLICY]** Unit tests are required for all new business logic.

Unit tests test a single unit of code (function, method, class) in isolation from external dependencies. External dependencies (databases, HTTP, file system, message queues) are replaced with test doubles.

---

## C# (.NET) — xUnit

### Framework Stack

| Library | Purpose |
|---|---|
| `xUnit` | Test runner and assertions |
| `FluentAssertions` | Readable, expressive assertions |
| `NSubstitute` | Mocking/stubbing |
| `AutoFixture` *(optional)* | Test data generation |

### Project Setup

```xml
<!-- MyService.Tests.Unit.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit" Version="2.*" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.*" />
    <PackageReference Include="FluentAssertions" Version="6.*" />
    <PackageReference Include="NSubstitute" Version="5.*" />
    <PackageReference Include="coverlet.collector" Version="*" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../MyService.Application/MyService.Application.csproj" />
  </ItemGroup>
</Project>
```

### Test Structure (AAA Pattern)

```csharp
public class UserServiceTests
{
    private readonly IUserRepository _repository;
    private readonly UserService _sut;  // System Under Test

    public UserServiceTests()
    {
        _repository = Substitute.For<IUserRepository>();
        _sut = new UserService(_repository);
    }

    [Fact]
    public async Task GetUserAsync_WhenUserExists_ReturnsUser()
    {
        // Arrange
        var userId = Guid.NewGuid();
        var expectedUser = new User { Id = userId, Email = "test@example.com" };
        _repository.FindByIdAsync(userId, Arg.Any<CancellationToken>())
                   .Returns(expectedUser);

        // Act
        var result = await _sut.GetUserAsync(userId, CancellationToken.None);

        // Assert
        result.Should().NotBeNull();
        result.Id.Should().Be(userId);
        result.Email.Should().Be("test@example.com");
    }

    [Fact]
    public async Task GetUserAsync_WhenUserNotFound_ThrowsUserNotFoundException()
    {
        // Arrange
        var userId = Guid.NewGuid();
        _repository.FindByIdAsync(userId, Arg.Any<CancellationToken>())
                   .Returns((User?)null);

        // Act
        Func<Task> act = () => _sut.GetUserAsync(userId, CancellationToken.None);

        // Assert
        await act.Should().ThrowAsync<UserNotFoundException>()
            .WithMessage($"User {userId} not found");
    }

    [Theory]
    [InlineData("")]
    [InlineData(" ")]
    [InlineData(null)]
    public async Task CreateUser_WithInvalidEmail_ThrowsValidationException(string? email)
    {
        // Act
        Func<Task> act = () => _sut.CreateUserAsync(new CreateUserRequest(email!, "John", "Doe"), CancellationToken.None);

        // Assert
        await act.Should().ThrowAsync<ValidationException>();
    }
}
```

### Running Tests with Coverage

```bash
dotnet test --collect:"XPlat Code Coverage" \
  -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=cobertura
```

---

## Python — pytest

### Framework Stack

| Library | Purpose |
|---|---|
| `pytest` | Test runner |
| `pytest-asyncio` | Async test support |
| `pytest-cov` | Coverage measurement |
| `pytest-mock` | Mocking (`mocker` fixture) |
| `factory-boy` *(optional)* | Test data factories |

### Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
addopts = "--cov=src --cov-report=term-missing --cov-fail-under=80"

[tool.coverage.run]
source = ["src"]
omit = ["*/migrations/*", "*/__init__.py"]
```

### Test Structure

```python
# tests/unit/test_user_service.py
import pytest
from unittest.mock import AsyncMock, MagicMock
from my_service.services.user_service import UserService
from my_service.models.user import User, CreateUserRequest
from my_service.exceptions import UserNotFoundError

@pytest.fixture
def mock_repository() -> AsyncMock:
    return AsyncMock()

@pytest.fixture
def user_service(mock_repository: AsyncMock) -> UserService:
    return UserService(repository=mock_repository)

class TestGetUser:
    async def test_returns_user_when_found(
        self, user_service: UserService, mock_repository: AsyncMock
    ) -> None:
        # Arrange
        user_id = uuid.uuid4()
        expected_user = User(id=user_id, email="test@example.com")
        mock_repository.get_by_id.return_value = expected_user

        # Act
        result = await user_service.get_user(user_id)

        # Assert
        assert result == expected_user
        mock_repository.get_by_id.assert_awaited_once_with(user_id)

    async def test_raises_when_user_not_found(
        self, user_service: UserService, mock_repository: AsyncMock
    ) -> None:
        # Arrange
        mock_repository.get_by_id.return_value = None

        # Act / Assert
        with pytest.raises(UserNotFoundError):
            await user_service.get_user(uuid.uuid4())

@pytest.mark.parametrize("email", ["", " ", "not-an-email"])
async def test_create_user_rejects_invalid_email(
    user_service: UserService, email: str
) -> None:
    with pytest.raises(ValueError):
        await user_service.create_user(CreateUserRequest(email=email, first_name="John", last_name="Doe"))
```

### Running Tests

```bash
# Run with coverage
pytest --cov=src --cov-report=html --cov-fail-under=80

# Run specific file
pytest tests/unit/test_user_service.py -v
```

---

## Angular — Jest

### Framework Stack

| Library | Purpose |
|---|---|
| `Jest` | Test runner (preferred over Karma) |
| `@angular/core/testing` | Angular testing utilities |
| `@testing-library/angular` | Component testing utilities |
| `jest-environment-jsdom` | DOM environment for Jest |

### Setup

```json
// jest.config.js
module.exports = {
  preset: 'jest-preset-angular',
  setupFilesAfterFramework: ['<rootDir>/setup-jest.ts'],
  coverageThreshold: {
    global: { lines: 80, branches: 75 }
  }
};
```

### Component Tests

```typescript
// user-profile.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { UserProfileComponent } from './user-profile.component';
import { UserService } from '../../services/user.service';
import { of, throwError } from 'rxjs';

describe('UserProfileComponent', () => {
  let component: UserProfileComponent;
  let fixture: ComponentFixture<UserProfileComponent>;
  let mockUserService: jest.Mocked<UserService>;

  beforeEach(async () => {
    mockUserService = {
      getUser: jest.fn(),
    } as any;

    await TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      providers: [{ provide: UserService, useValue: mockUserService }],
    }).compileComponents();

    fixture = TestBed.createComponent(UserProfileComponent);
    component = fixture.componentInstance;
  });

  it('should display user name when user is loaded', () => {
    // Arrange
    const user = { id: '1', name: 'Jane Doe', email: 'jane@example.com' };
    mockUserService.getUser.mockReturnValue(of(user));
    component.userId = '1';

    // Act
    fixture.detectChanges();

    // Assert
    const nameEl = fixture.nativeElement.querySelector('[data-testid="user-name"]');
    expect(nameEl?.textContent).toContain('Jane Doe');
  });

  it('should show error message when loading fails', () => {
    // Arrange
    mockUserService.getUser.mockReturnValue(throwError(() => new Error('Not found')));
    component.userId = '999';

    // Act
    fixture.detectChanges();

    // Assert
    const errorEl = fixture.nativeElement.querySelector('[data-testid="error-message"]');
    expect(errorEl).toBeTruthy();
  });
});
```

### Service Tests

```typescript
// user.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService],
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('should fetch user by id', () => {
    const mockUser = { id: '1', name: 'Jane Doe' };

    service.getUser('1').subscribe((user) => {
      expect(user).toEqual(mockUser);
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush(mockUser);
  });
});
```
