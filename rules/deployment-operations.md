# Deployment and Operations

- Inspect hosting, CI/CD, DNS, domains, and environment configuration before changes.
- Preserve the current provider and architecture unless a migration is approved.
- Never commit production secrets or print them in build logs.
- Separate preview/staging and production configuration.
- Run checks and a production build before release.
- Confirm required secrets/bindings exist without exposing their values.
- Apply migrations in a controlled order with a recovery/rollback plan.
- Verify provider status and the exact deployed commit.
- Test the deployed application, not only the local server.
- Monitor errors, availability, quotas, and provider limits.
- Document deployment, domains, DNS, environment variable names, and rollback steps.
- Do not claim deployment succeeded until confirmed by the provider.
