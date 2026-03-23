# Secure Coding Practices

> **[POLICY]** All code must be written with security in mind. This document is based on the OWASP Top 10.

---

## OWASP Top 10 Controls

### A01 — Broken Access Control

**Risk:** Users access resources they are not authorised for.

**Controls:**
- Enforce authorisation on every server-side endpoint — never rely on UI hiding alone. **[POLICY]**
- Use resource-based authorisation (does this user own this record?), not just role-based.
- Deny by default: if there is no explicit grant, access is denied.

```csharp
// C# — resource-based authorisation
[HttpGet("{orderId}")]
[Authorize]
public async Task<IActionResult> GetOrder(Guid orderId)
{
    var order = await _orderService.GetOrderAsync(orderId);
    if (order.CustomerId != _currentUser.Id)
        return Forbid();  // don't return 404 — that leaks existence
    return Ok(order);
}
```

---

### A02 — Cryptographic Failures

**Risk:** Sensitive data exposed due to weak or missing encryption.

**Controls:**
- All data in transit uses TLS 1.2+. **[POLICY]**
- Passwords hashed with bcrypt (cost factor ≥ 12), Argon2id, or scrypt. **[POLICY]** Never MD5, SHA-1, or unsalted SHA-256 for passwords.
- Sensitive fields (SSN, card numbers) encrypted at rest using AES-256.
- Use Azure Key Vault for key management — never hardcode encryption keys.

```csharp
// C# — password hashing with BCrypt.Net-Next
string hash = BCrypt.Net.BCrypt.HashPassword(plainTextPassword, workFactor: 12);
bool valid = BCrypt.Net.BCrypt.Verify(plainTextPassword, hash);
```

---

### A03 — Injection

**Risk:** Untrusted data sent to an interpreter (SQL, OS, LDAP).

**Controls — SQL Injection:**

```csharp
// C# — EF Core (parameterised by default)
var user = await context.Users
    .Where(u => u.Email == email)  // Safe — EF parameterises
    .FirstOrDefaultAsync();

// If using raw SQL, always use parameters
var users = await context.Users
    .FromSqlRaw("SELECT * FROM Users WHERE Email = {0}", email)  // Safe
    .ToListAsync();

// NEVER do this
var query = $"SELECT * FROM Users WHERE Email = '{email}'";  // SQL INJECTION RISK
```

```python
# Python — SQLAlchemy ORM (safe)
user = await session.execute(select(User).where(User.email == email))

# Raw SQL with parameters (safe)
result = await session.execute(
    text("SELECT * FROM users WHERE email = :email"),
    {"email": email}
)

# NEVER do this
query = f"SELECT * FROM users WHERE email = '{email}'"  # SQL INJECTION RISK
```

**Controls — Command Injection:**

```csharp
// NEVER pass user input to Process.Start without sanitisation
// Use parameterised Process arguments
var process = new Process
{
    StartInfo = new ProcessStartInfo("tool")
    {
        ArgumentList = { sanitisedArg }  // Use ArgumentList, not Arguments string
    }
};
```

---

### A04 — Insecure Design

**Controls:**
- Threat model new features during design phase
- Apply the principle of least privilege in service architecture
- Do not design systems that require users to have global admin rights for daily tasks

---

### A05 — Security Misconfiguration

**Controls:**
- Disable debug mode in production (`ASPNETCORE_ENVIRONMENT=Production`, `DEBUG=false`). **[POLICY]**
- Remove default accounts and sample pages.
- Detailed error messages returned only in development — production returns generic errors. **[POLICY]**
- HTTP security headers on all responses:

```csharp
// C# ASP.NET Core — security headers middleware
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["X-Frame-Options"] = "DENY";
    context.Response.Headers["X-XSS-Protection"] = "1; mode=block";
    context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";
    context.Response.Headers["Content-Security-Policy"] =
        "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'";
    await next();
});
```

---

### A06 — Vulnerable and Outdated Components

**Controls:**
- **[POLICY]** Dependency vulnerability scan in every CI pipeline (OWASP Dependency Check or Snyk).
- Keep dependencies updated — review and apply patch releases monthly; minor/major as needed.
- Subscribe to security advisories for all major dependencies (GitHub Dependabot, NuGet advisory feed).
- Failed high/critical CVE scans block the pipeline. **[POLICY]**

---

### A07 — Identification and Authentication Failures

**Controls:**
- Multi-factor authentication required for all admin access. **[POLICY]**
- JWT tokens: short expiry (15 min access token), refresh token rotation.
- Account lockout after N failed attempts (configurable, default 5).
- Secure password reset: time-limited, single-use tokens sent to verified email.

```csharp
// C# — JWT validation
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opts =>
    {
        opts.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ClockSkew = TimeSpan.FromSeconds(30),  // minimal clock skew
        };
    });
```

---

### A08 — Software and Data Integrity Failures

**Controls:**
- CI/CD pipeline integrity: use pinned task versions, not `@latest`. **[POLICY]**
- Verify Docker image digests in production deployments.
- Code signing for release builds where applicable.
- Dependabot or Renovate for automated dependency update PRs.

---

### A09 — Security Logging and Monitoring Failures

**Controls:**
- Log all authentication events (success and failure) with user ID and IP. **[POLICY]**
- Log all authorisation failures. **[POLICY]**
- Log all admin actions (configuration changes, user management).
- Alerts on: multiple failed logins, unusual access patterns, privilege escalation.

---

### A10 — Server-Side Request Forgery (SSRF)

**Controls:**
- Validate and whitelist all URLs before making server-side HTTP requests.
- Block requests to internal network ranges (169.254.x.x, 10.x.x.x, 172.16.x.x).
- Do not forward user-supplied URLs directly to HTTP clients.

---

## Input Validation

**[POLICY]** All external input must be validated before processing:

- **Angular:** Reactive Forms with validators; never trust client-side validation alone.
- **C#:** Use FluentValidation or Data Annotations; validate in Application layer.
- **Python:** Use Pydantic models for all request bodies.

Validation rules:
- Whitelist valid characters/patterns rather than blacklisting dangerous ones
- Enforce maximum lengths on all string inputs
- Reject null bytes and control characters
- Validate file uploads: type, size, content (magic bytes, not just extension)

---

## Cross-Site Scripting (XSS) Prevention

- **Angular:** Template binding (`{{ }}`) is HTML-escaped by default. Never use `[innerHTML]` with user-supplied content without sanitisation.
- **C# Razor:** Use `@variable` syntax which HTML-encodes by default. Never use `Html.Raw()` with user input.
- Set `Content-Security-Policy` header on all responses.
- Use `HttpOnly` and `Secure` flags on all cookies. **[POLICY]**

---

## Dependency Review (Pull Requests)

When a PR adds or upgrades a dependency, the reviewer must:
1. Check the package name for typosquatting (common attack vector)
2. Verify the package has recent maintenance activity
3. Check for known CVEs in the current version
4. Question whether the dependency is genuinely needed
