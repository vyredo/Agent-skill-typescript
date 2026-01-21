# Rule: Auth & Security Guidelines

Authentication (AuthN) and Authorization (AuthZ) expectations, secrets handling, web vulnerability prevention, and
dependency risk checks.

## When to Apply

- When implementing user authentication
- When adding authorization checks
- When handling sensitive data
- When reviewing security-related code
- When updating dependencies

## Authentication (AuthN)

### User Authentication

- Use strong password hashing (bcrypt, Argon2)
- Implement multi-factor authentication (MFA)
- Use secure session management
- Implement password reset with time-limited tokens

### API Authentication

- Use JWT tokens for stateless authentication
- Validate tokens on every request
- Implement token refresh mechanisms
- Use short-lived access tokens

## Authorization (AuthZ)

### Role-Based Access Control (RBAC)

- Define clear roles and permissions
- Check permissions before accessing resources
- Implement least-privilege principle
- Audit role assignments

### Attribute-Based Access Control (ABAC)

- Use attributes for dynamic authorization
- Define policies based on user, resource, and context

## Secrets Handling

- Never hardcode secrets in codebase
- Use environment variables for configuration
- Use secret management tools (Vault, AWS Secrets Manager)
- Rotate secrets regularly
- Audit secret access

## Web Vulnerabilities

### OWASP Top 10

1. **Injection**: Use parameterized queries
2. **Broken Authentication**: Implement strong password policies
3. **Sensitive Data Exposure**: Encrypt data at rest and in transit
4. **XML External Entities (XXE)**: Disable XML parsing if not needed
5. **Broken Access Control**: Validate permissions on every request
6. **Security Misconfiguration**: Harden server configurations
7. **Cross-Site Scripting (XSS)**: Sanitize user input
8. **Insecure Deserialization**: Avoid serialized data from untrusted sources
9. **Using Components with Known Vulnerabilities**: Regularly update dependencies
10. **Insufficient Logging & Monitoring**: Implement proper audit logging

## Dependency Risk Checks

- Scan dependencies for vulnerabilities
- Use Snyk or Dependabot for automated checks
- Update vulnerable dependencies promptly
- Pin dependency versions for reproducibility
- Audit indirect dependencies

## Output Format

When reviewing security-related code, identify vulnerabilities in authentication, authorization, secrets handling, and
dependencies. Provide actionable fixes for each issue.
