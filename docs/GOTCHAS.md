Updated: 2026-12-05
Read when: hitting a coopatlas-ops trap; checking known gotchas

# coopatlas-ops gotchas

One line per trap, with a date. Cross-repo in workspace `docs/GOTCHAS.md`.

- 2026-12-05 Mounted by backend `/ops`; standalone clone usable; don't require backend checkout; `/ops` mount + backend contract summarized locally.
- 2026-12-05 Externally consequential (Sentry webhooks, WhatsApp, patch policy, GitHub dispatch); verify authz + retries + idempotency + audit; no production dispatch / external mutation without explicit auth.
- 2026-12-05 Never print secrets/real env; key names + safe examples; `npm run type-check` + `npm run build`; no root README; `package.json` authority.
- 2026-12-05 No checked-in root README at present; discover setup from `package.json` + source + `.env` names (don't print values).
- 2026-12-05 `coopatlas_ops` wing only if MCP confirmed working; consult backend for mount/contract; don't claim unperformed memory read/write.
