# Coding Standards — Python

> **[POLICY]** All Python projects must comply with this document.

---

## Platform Requirements

- **Python version:** 3.11 minimum. New projects use the latest stable release.
- **Dependency management:** `uv` (preferred) or `pip` with `requirements.txt` / `pyproject.toml`.
- **Virtual environments:** Every project uses an isolated virtual environment. **[POLICY]**

---

## Project Structure

```
my-service/
├── src/
│   └── my_service/
│       ├── __init__.py
│       ├── main.py             # Entry point (FastAPI app, CLI, etc.)
│       ├── api/                # HTTP route handlers / controllers
│       ├── services/           # Business logic
│       ├── models/             # Pydantic models, domain types
│       ├── repositories/       # Data access layer
│       └── config.py           # Settings via pydantic-settings
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── pyproject.toml
├── Dockerfile
└── README.md
```

Use `src/` layout to prevent import confusion between source and installed packages.

---

## Code Style

**[POLICY]** All Python code must pass `ruff` linting and formatting:

```toml
# pyproject.toml
[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = [
  "E",   # pycodestyle errors
  "W",   # pycodestyle warnings
  "F",   # pyflakes
  "I",   # isort
  "B",   # flake8-bugbear
  "C4",  # flake8-comprehensions
  "UP",  # pyupgrade
  "S",   # flake8-bandit (security)
  "ANN", # flake8-annotations (type hints)
]
ignore = ["ANN101", "ANN102"]  # self/cls type hints not required

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

Run before every commit: `ruff check . && ruff format .`

---

## Type Hints

**[POLICY]** Type hints are required on all function signatures:

```python
# Correct
def get_user(user_id: uuid.UUID) -> User:
    ...

async def create_order(request: CreateOrderRequest, db: AsyncSession) -> Order:
    ...

# Wrong — missing type hints
def process(data):  # FORBIDDEN for new code
    ...
```

**[POLICY]** All projects must run `mypy` in strict mode:

```toml
# pyproject.toml
[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true
```

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Modules, packages | `snake_case` | `user_service.py` |
| Functions, methods | `snake_case` | `get_user_by_id()` |
| Variables | `snake_case` | `current_user` |
| Classes | `PascalCase` | `UserService` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Private members | `_snake_case` | `_repository` |
| Type variables | `T`, `TResult` | `T = TypeVar("T")` |

---

## Data Validation

**[POLICY]** Use Pydantic v2 for all data validation and settings management:

```python
from pydantic import BaseModel, EmailStr, field_validator
from pydantic_settings import BaseSettings

class CreateUserRequest(BaseModel):
    email: EmailStr
    first_name: str
    last_name: str

    @field_validator("first_name", "last_name")
    @classmethod
    def must_not_be_empty(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("must not be empty")
        return v.strip()

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    debug: bool = False

    model_config = {"env_file": ".env"}
```

---

## Async Code

- Use `asyncio` / `async def` for all I/O-bound operations (HTTP, database, file).
- FastAPI services use async route handlers.
- Use `httpx.AsyncClient` for outbound HTTP; not `requests` in async contexts.
- Never call synchronous blocking I/O inside an async function without `asyncio.run_in_executor`.

---

## Error Handling

```python
# Correct — specific exceptions, meaningful messages
try:
    user = await user_repository.get_by_id(user_id)
except UserNotFoundError:
    raise HTTPException(status_code=404, detail=f"User {user_id} not found")
except DatabaseError as exc:
    logger.error("Database error fetching user", user_id=str(user_id), exc_info=True)
    raise HTTPException(status_code=503, detail="Service temporarily unavailable") from exc

# Wrong — bare except
try:
    ...
except:  # FORBIDDEN
    pass
```

- Never use bare `except:` or `except Exception: pass`. **[POLICY]**
- Log exceptions with context before re-raising or translating.

---

## Logging

Use `structlog` for structured logging:

```python
import structlog

logger = structlog.get_logger(__name__)

# Correct — structured key-value pairs
logger.info("user_created", user_id=str(user.id), email=user.email)
logger.error("order_failed", order_id=str(order_id), reason=str(exc))

# Wrong — f-string message
logger.info(f"User {user_id} created")  # loses structure
```

See [Logging Standards](../04-observability/logging-standards.md) for configuration details.

---

## Dependency Injection

Use FastAPI's `Depends()` system for service injection:

```python
from fastapi import Depends

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_factory() as session:
        yield session

@router.get("/users/{user_id}")
async def get_user(
    user_id: uuid.UUID,
    db: AsyncSession = Depends(get_db),
    user_service: UserService = Depends(get_user_service),
) -> UserResponse:
    return await user_service.get_user(user_id, db)
```

---

## Testing

- **[POLICY]** All new code must have unit tests.
- Use `pytest` with `pytest-asyncio` for async test support.
- Use `pytest-cov` for coverage measurement. Minimum 80% line coverage. **[POLICY]**
- Use `unittest.mock` or `pytest-mock` for mocking dependencies.

See [Unit Testing](../02-testing-standards/unit-testing.md) for detailed testing standards.

---

## Security

- **[POLICY]** Never hardcode credentials, API keys, or secrets. Use environment variables loaded via `pydantic-settings`.
- Validate all external input with Pydantic before processing.
- Use `bandit` (via `ruff` S rules) for security linting.
- SQL queries use parameterised statements (SQLAlchemy ORM or `text()` with bound parameters). **[POLICY]**
