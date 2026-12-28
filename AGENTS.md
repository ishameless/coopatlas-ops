# CoopAtlas Ops agent guide

This repository is the CoopAtlas AI Ops orchestrator: Sentry webhooks, WhatsApp
control plane, patch policy, GitHub dispatch, and escalation scheduling. It is
mounted by `coopatlas-backend` under `/ops`. The guide and source here are the
starting point when this repo is cloned alone.

## Start here

- Inspect `package.json`, source entry points, configuration, and existing tests
  before changing behavior. There is no checked-in root README at present.
- Keep Ops behavior, configuration, and operational instructions in this repo.
  Summarize the `/ops` mount and required backend integration locally; do not
  require the backend checkout to explain this service.
- Treat webhooks, WhatsApp actions, patch policies, and GitHub dispatch as
  externally consequential. Verify authorization, retries, idempotency, and
  audit logging before changing them.

## Safe work

- Survey Git status and unpushed commits first; preserve other work.
- Never print secrets or real environment values. Use key names and safe example
  values only.
- Do not dispatch production work or mutate external services without explicit
  authorization.
- Commit your own coherent slice as soon as it is verified - do not wait for the human to say commit. Stage explicit paths only, never `git add -A`. Never push, tag, deploy, or amend unless the human asks.
- Document Ops setup, configuration, contracts, and gotchas in this repository.

## Verification

Use `package.json` as authority. Common checks are `npm run type-check` and
`npm run build`; inspect configuration before any live integration run. State
which checks ran and their result.

## Continuity checkpoints

At repo session start, inspect root `AGENT_HANDOFF.md` if present. If status is
active, tell the human the task and next step; resume when asked or when the
request clearly continues it. For multi-turn work, update it after each verified
milestone without including secrets or personal/customer data; record goal,
branch/base, changed paths/ownership, verified/pending
checks, exact next action, related repo availability, and blockers. Use a YAML
header with `status` (`in_progress`/`blocked`/`waiting_for_human`/`complete`),
`task`, `updated` (YYYY-MM-DD), `repo`, `branch`, `base_commit`, `next_step`,
and `related_repos`. Close with `status: complete`. MemPalace
task/logstream notes may mirror milestones if exposed, but the repo handoff and
Git tree remain authoritative.

## Shared memory

From the workspace, root `AGENTS.md` defines shared policy. Search the
`coopatlas_ops` wing only when this CLI's MemPalace MCP is confirmed working;
consult backend context only for the mount/integration contract. If MCP fails,
continue from this repo and disclose it. Memory is not training or authority.
