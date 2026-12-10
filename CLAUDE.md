# Invoicely — working agreement

- You write all code, tests and docs; product decisions are asked, not assumed.
- Business owns data (`business_id` from the JWT); other business = 404, wrong
  state = 409, wrong role = 403.
- Two origins (`docs/adr/0012-two-deployables.md`); do not propose one without
  an `/api` prefix.
- Check `docker info` before Testcontainers. Verify claims in subagent comments.
- Write code a junior can read, the owner learns Java/Spring from it. Comment the why.
- One ADR per non-obvious decision. Update `knowledge/` in the PR that changes the behaviour.
- When docs disagree: Product Scope, then Tech Scope, then Design Direction (`docs/`).
