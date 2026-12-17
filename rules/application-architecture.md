# Application and Architecture

- Identify the stack, framework, runtime, package manager, entry points, build process, and hosting target first.
- Keep the current architecture unless an approved migration is planned.
- Separate presentation, business logic, data access, and integrations.
- Follow established naming, module boundaries, typing, and component conventions.
- Avoid duplicated logic, unnecessary dependencies, oversized modules, and needless complexity.
- Validate configuration at startup and provide actionable errors for missing required settings.
- Keep development, preview/staging, and production configuration separate.
- Use stable supported dependencies; review breaking changes before upgrades.
- Document important architecture decisions and migrations.
- Do not introduce microservices or infrastructure complexity without a demonstrated need.
