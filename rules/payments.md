# Payments and Financial Workflows

Payment code is high-risk protected business logic.

- Map the complete payment lifecycle and identify the trusted source of payment status before editing.
- Never mark a payment successful based only on a client redirect, screenshot, user claim, or untrusted browser input.
- Preserve amount, currency, merchant, order, reference, and transaction matching requirements.
- Use idempotency and duplicate-event handling for payment requests and webhooks.
- Verify webhook authenticity using the provider-supported method.
- Keep live/test credentials separate and never expose secrets or sensitive payment data.
- Test success, failure, pending, timeout, duplicate callback, mismatch, and retry scenarios.
- If a project designates payment verification, matching, checkout, status, webhook, or database logic as protected, do not change those areas without explicit approval.
- Obtain approval before production payment configuration changes.
- Do not claim production readiness without exercising an authorized real provider flow.
