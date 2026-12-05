---
name: using-mausbot-mcp
description: Route bounded development and review tasks through native OpenMausBot MCP, preserving task identity, explicit model choice, approval boundaries and independent verification. Use for new work instead of a legacy NikBot queue.
---
# Native MausBot execution and Oh My Hermes workflow adapter

Use only discovered native tool schemas and an authorized client. If login is
required, report the real approval card requirement; never bypass it.

1. **Discover.** Call get_system_health, list_bots, list_channels and, if
   authorized, list_available_models. Resolve exact bot/channel and task IDs.
   Check busy/awaiting-input state. Do not create duplicate bots or change a
   selected task merely to dispatch a message.
2. **Plan.** Small bounded task: one owner. Ambiguous task: context/interview.
   Risky task: reviewed acceptance criteria, write scope, exact tests and
   rollback. For multiple independent lanes use a dependency graph with stable
   ticket IDs and non-overlapping write scopes. The planner is not a second
   writer. This implements the intent of OMH ulw-plan/ulw-work/dag-ulw without
   pretending OMH-specific tools exist in native MCP.
3. **Route.** Choose a configured Claude Code, Codex or Antigravity instance
   suitable for the task. Discover exact models; record requested and effective
   model, reason, budget/permission boundary and fallback. Do not change an
   active bot's model or global defaults. Do not assume provider or subscription
   from a display label.
4. **Dispatch once.** send_bot_message(bot_id, task_id, text, send_id) or
   send_channel_message(channel_id, task_id, text, send_id, mentions). Stable
   send_id across retries; if outcome unknown inspect history before sending
   again. Supply ticket, project, existing branch/worktree, objective, non-goals,
   allowed changes, acceptance tests and output contract. create_task is for a
   genuinely new task only; explicit active-task selection may change.
5. **Observe.** wait_for_conversation(target_type, target_id, task_id,
   timeout_seconds, scope) and get_bot_messages/get_channel_messages. Capture
   the job tree and distinguish waiting, stalled, failed, unknown, completed.
   A timeout is not permission to resubmit. For ordinary questions send one
   answer to the same task; for permissions use the platform's approval flow.
6. **Verify.** Collect exact SHA/PR, changed files, actual test output and artifact
   checksums. Independently review high-risk changes. Separate implementation,
   CI, merge, deploy and user acceptance. A task reporting success is not proof.
7. **Cancel/recover.** interrupt_conversation for the exact task only, then
   verify child completion and repository/process state separately. Never clear
   an uncertain legacy queue or replay ambiguous operations.
8. **Handoff.** Record goal, ticket, project, owner, branch/SHA, task reference,
   evidence, blockers, exact next action and trigger. Retain approved context
   only. Do not copy credentials, approvals, sensitive transcripts or duplicate
   the canonical knowledge store. Keep private receipts out of public Git.
9. **Routines.** Use supported routine controls and validated import; check
   schedule, timezone, trigger, identity, target, duplicates and recovery before
   activation. Read-only health and safe cleanup remain separate infrastructure
   operations. Never enable a second recurring execution owner.

For example, a bounded implementation request should include: ticket
MIGRATION-EXAMPLE, existing repository and branch, one allowed write scope,
test commands, no production changes, receipt format and owner. No paid model
or production action is authorized by this skill alone.

Based on the planning/parallel-delivery principles of Oh My Hermes (MIT),
https://github.com/rlaope/oh-my-hermes; this is an independent portable adaptation,
not a copy of its runtime or an installed OMH plugin.
