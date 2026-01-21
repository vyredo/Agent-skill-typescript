# Rule: Project Conventions

Centralized repository for all project-specific conventions, including boundary definitions, command aliases, CI
validation gates, and test execution guidelines.

## When to Apply

- Before running any commands in the repository
- When onboarding new team members
- When documenting or updating project processes
- When troubleshooting CI or test failures

## Repository Boundaries

- **Backend Services**: `/services/` - API endpoints and business logic
- **Frontend Applications**: `/apps/` - Client-side applications
- **Shared Libraries**: `/packages/` - Reusable code across services
- **Infrastructure**: `/infra/` - Terraform, Kubernetes, and deployment configs
- **Tests**: `/tests/` - E2E, integration, and load testing scripts

## Command Reference

### Development

```bash
npm run dev        # Start all services in development mode
npm run build      # Build all services and packages
npm run lint       # Run eslint on all files
npm run format     # Auto-format files with Prettier
```

### Testing

```bash
npm run test       # Run all unit tests
npm run test:watch # Run tests in watch mode
npm run test:e2e   # Run E2E tests (requires Docker)
npm run test:cov   # Generate test coverage report
```

### CI Gates

1. **Build Check**: Verifies all code compiles and dependencies are installed
2. **Lint Check**: Ensures code follows style guidelines
3. **Test Check**: Runs all unit tests with minimum coverage threshold (80%)
4. **Security Check**: Scans dependencies for vulnerabilities
5. **Performance Check**: Runs load tests on critical endpoints

## How to Run Tests

1. Ensure all dependencies are installed: `npm install`
2. Start required services (e.g., databases, cache): `npm run dev:services`
3. Run tests: `npm run test`
4. For E2E tests: `npm run test:e2e` (requires Docker)

## Output Format

When referencing this skill, provide direct links to relevant sections and command examples.
