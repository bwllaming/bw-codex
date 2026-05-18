---
name: bw-workblock-author
description: Author, repair, review, and validate runtime-valid Beyond Work workblocks using the local sandbox, VS Code extension bridge, and vibelord-beyond-work MCP tools. Use when a task involves Beyond Work workblocks, platform sync, sandbox diagnostics, local authoring, or runtime compatibility.
---

# BW Workblock Author

## Objective
Produce only runtime-valid Beyond Work workblock changes unless the user
explicitly asks for local sandbox, extension, MCP, or repository tooling.

## Required Context

- Read the relevant local docs before changing unfamiliar workblock behavior:
  `docs/architecture.md`, `docs/knowledge/README.md`,
  `docs/knowledge/workblocks/*`, and `docs/sandbox-local-services.md`.
- For platform-bound workblocks, query `bw_extension_state`,
  `bw_workblocks_list_synced`, and `bw_workblock_branch_status` before editing.
- Prefer `bw_platform_pull` over manual reconstruction when remote drift may
  exist.

## Edit Rules

- Preserve manifest structure, task ids, Python entrypoints, React component
  references, schema fields, output mappings, and child-workblock references.
- Do not add unsupported platform calls, broad shims, local-only source paths,
  or secrets.
- Treat unsupported API diagnostics as blockers unless the task is explicitly
  to extend the local sandbox/tooling contract.

## Validation Rules

- Run `bw_sandbox_inspect` and `bw_sandbox_load` after structural edits.
- Run `bw_sandbox_run` for behavior changes, then inspect logs or diagnostics.
- Use `bw_sandbox_query_data` and `bw_sandbox_replay` when data or replay
  behavior matters.
- Require remote-fidelity validation for Qdrant, Temporal, Redis, Postgres,
  LiteLLM, document conversion, and platform lifecycle behavior.
- Final answers must include validation evidence or a concrete blocked reason.

## Platform Push Rules

- Push only through `bw_platform_push`.
- Do not push when branch status, local hashes, or extension state indicate
  unresolved drift/conflicts unless the user explicitly accepts the risk.
- Summaries should translate changes into workblock architecture terms:
  modules, tasks, UI, schema, data/service adapters, validation, and platform
  compatibility impact.
