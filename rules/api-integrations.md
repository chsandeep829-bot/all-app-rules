# APIs and Integrations

- Document endpoint purpose, method, auth, authorization, request/response schemas, and errors.
- Validate inputs and return consistent, non-sensitive errors; never leak stack traces or secrets.
- Protect endpoints with authorization, rate limits, and abuse controls as appropriate.
- Set timeouts and retry only safe/idempotent operations.
- Verify webhook authenticity where supported and handle duplicate deliveries safely.
- Keep provider credentials server-side.
- Use sandbox/test modes before production where available.
- Handle outages, malformed responses, timeouts, and quota exhaustion gracefully.
- A mocked response or saved configuration does not prove an integration works.
- Document secrets required, callback URLs, permissions, quotas, and manual provider setup.
