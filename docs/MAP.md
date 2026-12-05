Updated: 2026-12-05
Read when: orienting in coopatlas-ops; finding entry point; tests

# coopatlas-ops map

CoopAtlas AI Ops orchestrator; mounted by `coopatlas-backend` `/ops`. Sentry webhooks, WhatsApp control plane, patch policy, GitHub dispatch, escalation scheduling. `src/` `index.ts`,`router.ts`,`orchestrator.ts`,`classifier.ts`,`policy.ts`,`github.ts`,`whatsapp/`,`sentry`,`llm-runner.ts`,`cron.ts`,`state.ts`,`config.ts`,`types.ts`. No root `README.md`; `package.json` authority. Externally consequential actions (webhooks/WhatsApp/dispatch) need authz + retry/idempotency + audit; no production dispatch / external mutation without explicit auth. Never print secrets. `coopatlas_ops` wing (optional). See `docs/GOTCHAS.md`; if `../AGENTS.md` exists also read it.

## Verify

`npm run type-check`, `npm run build`. No live integration run without inspecting config + explicit auth. No tests in docs pass. `/ops` mount + backend contract summarized locally; backend checkout optional.
