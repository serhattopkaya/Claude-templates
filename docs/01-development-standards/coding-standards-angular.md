# Coding Standards — Angular (TypeScript)

> **[POLICY]** All Angular projects must comply with this document.

---

## Project Structure

All Angular applications follow a feature-based folder structure:

```
src/
├── app/
│   ├── core/              # Singleton services, guards, interceptors, app-wide config
│   │   ├── auth/
│   │   ├── http/
│   │   └── core.module.ts
│   ├── shared/            # Reusable components, directives, pipes, shared modules
│   │   ├── components/
│   │   ├── directives/
│   │   ├── pipes/
│   │   └── shared.module.ts
│   ├── features/          # Feature modules — one folder per business domain
│   │   ├── user-management/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   └── user-management.module.ts
│   │   └── dashboard/
│   ├── app-routing.module.ts
│   └── app.module.ts
├── assets/
├── environments/
└── styles/
```

**Rules:**
- One component per file. No exceptions. **[POLICY]**
- `core/` is imported only by `AppModule`. Never import `CoreModule` in feature modules.
- `shared/` contains no business logic — only reusable presentational code.
- Lazy-load all feature modules via the router.

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| File names | `kebab-case` | `user-profile.component.ts` |
| Classes / Components | `PascalCase` | `UserProfileComponent` |
| Methods / Variables | `camelCase` | `getUserById()` |
| CSS Selectors | `kebab-case` with app prefix | `app-user-profile` |
| Interfaces | `PascalCase`, no `I` prefix | `UserProfile` |
| Enums | `PascalCase`, values `UPPER_SNAKE` | `UserRole.ADMIN` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |

---

## TypeScript Strictness

**[POLICY]** All projects must have `strict: true` in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

- No `any` type without a comment explaining why it is unavoidable. **[POLICY]**
- All public methods must have explicit return types.
- Use `unknown` instead of `any` when the type is genuinely unknown; narrow it before use.

---

## Component Design

### Smart vs. Presentational Components

| Type | Responsibility | Example |
|---|---|---|
| **Smart (Container)** | Connects to services, manages state, handles business logic | `UserListPageComponent` |
| **Presentational (Dumb)** | Receives data via `@Input()`, emits events via `@Output()`, no service injection | `UserCardComponent` |

### Change Detection

**[POLICY]** Use `ChangeDetectionStrategy.OnPush` on all new components:

```typescript
@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserProfileComponent { }
```

### Component Lifecycle

```typescript
// Correct: inject DestroyRef, use takeUntilDestroyed
@Component({ ... })
export class UserListComponent implements OnInit {
  private readonly destroyRef = inject(DestroyRef);
  private readonly userService = inject(UserService);

  users: User[] = [];

  ngOnInit(): void {
    this.userService.getUsers()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((users) => { this.users = users; });
  }
}
```

---

## RxJS Discipline

- **[POLICY]** Always unsubscribe from Observables. Use one of:
  - `async` pipe (preferred for templates)
  - `takeUntilDestroyed(this.destroyRef)` (preferred for component logic)
  - `takeUntil(this.destroy$)` with a Subject (legacy; acceptable)
- Never use bare `.subscribe()` without cleanup in a component.
- No nested `.subscribe()` calls. Use `switchMap`, `mergeMap`, or `concatMap`.
- Use `catchError` in the stream, not in the `.subscribe()` error callback.

---

## State Management

| Complexity | Approach |
|---|---|
| Component-local state | Component properties / signals |
| Service-level shared state (1–2 consumers) | `BehaviorSubject` in a service |
| Cross-feature shared state (3+ consumers) | NgRx (store + effects) |

**[POLICY]** Do not mix NgRx and service-level state patterns in the same application. Document the chosen approach in the project README.

---

## Linting and Formatting

**[POLICY]** `ng lint` must pass with zero errors before a PR can be merged.

Configuration:
- ESLint with `@angular-eslint` ruleset
- Prettier for code formatting
- `.eslintrc.json` and `.prettierrc` committed to the repository
- Pre-commit hook (Husky + lint-staged) runs lint and format on staged files

---

## HTTP and API Communication

- Use Angular's `HttpClient` exclusively. No raw `fetch()` or `XMLHttpRequest`.
- All HTTP calls go through a service. Components never call `HttpClient` directly. **[POLICY]**
- Use HTTP interceptors for:
  - Authentication token injection
  - Global error handling
  - Request/response logging
- Model API responses with typed interfaces. Never leave response types as `any`.

---

## Accessibility [GUIDELINE]

- All interactive elements must have meaningful ARIA labels.
- Images require descriptive `alt` text.
- Keyboard navigation must work for all user workflows.
- Run `axe` accessibility scan as part of E2E tests.

---

## Environment Configuration

- Use Angular's `environment.ts` / `environment.prod.ts` for build-time configuration.
- Runtime configuration (feature flags, API URLs) loaded from `/assets/config.json` at startup — never hardcoded.
- Never store secrets in Angular code or `environment.ts`. **[POLICY]**
