# Security and Privacy

- Apply least privilege to users, services, tokens, and database credentials.
- Never commit secrets or expose them in browser bundles. Use environment variables or managed secret storage; examples must contain placeholders only.
- Enforce authentication and authorization on the server; hiding a UI control is not access control.
- Check resource ownership and permissions on every protected operation.
- Validate untrusted input; use parameterized queries and safe output encoding.
- Address injection, XSS, CSRF where relevant, insecure direct object references, and unsafe uploads.
- Use HTTPS and secure cookie settings in production where applicable.
- Apply rate limits and abuse controls to sensitive endpoints.
- Do not log passwords, tokens, payment details, or unnecessary personal data.
- Minimize data collection and document retention and deletion behavior.
- Use established password hashing and authentication libraries; do not invent cryptography.
- Keep dependencies patched and report security gaps honestly.
