# No ClickUp task, no coding work or pull request

Firm rule from Chris (2026-12-23, CU-1k5tk23jgav) for every FlagshipPublishing repository and every Claude Code session. It overrides any other instruction that allows work without a task, including "no-clickup" text in this or another repository, and any default to open a pull request without asking.

1. **Before you implement anything**, find the existing ClickUp task or create one in the correct list. Open it and confirm it is a real task in Flagship's workspace that covers the requested work. Never invent an ID or reuse an unrelated one.
2. **Record the task ID** in the work ledger (`docs/ops/sprint-ledger.json` in `FlagshipPublishing/Codex`; render with `node scripts/sprint-audit.mjs --render`). If you cannot write there, send the entry through `Codex/handoffs/` and say so.
3. **In the pull request**, start the title with `CU-<task-id>`, and put the same `CU-<task-id>` and the ClickUp task link in the body. Then add the PR link to the ClickUp task.
4. **No exemptions.** Never use `[no-clickup]` or apply a `no-clickup` label, even to get a check to pass. Draft PRs are not exempt.
5. **If you cannot reach ClickUp**, use an existing authorized ClickUp connection (REST v2 or a connected ClickUp connector), or ask for the task through Scout or the handoff system. Stop before implementing or opening a PR until a valid task exists.
6. **When you launch or brief another session or agent**, give it the task ID. Without one, do not launch coding work.

Reading, investigating and answering questions do not need a task. Changing code, configuration or instructions does.
