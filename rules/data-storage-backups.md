# Database, Storage and Backups

- Inspect the current database, schema, migrations, storage provider, and data ownership model first.
- Do not switch providers or add a new database without approval.
- Use reviewable, repeatable, safe migrations for schema changes.
- Use transactions for related writes that must succeed or fail together.
- Add indexes and constraints based on real query patterns and integrity requirements.
- Validate data at trusted server boundaries.
- Define ownership, retention, deletion, and access rules for user data.
- Default to private object storage for non-public files; validate file type, size, and authorization.
- Plan backups, retention, and restoration according to data importance.
- Never run destructive production migrations or delete production data without explicit approval and a recovery plan.
- Document provider quotas, limits, and free-tier constraints.
