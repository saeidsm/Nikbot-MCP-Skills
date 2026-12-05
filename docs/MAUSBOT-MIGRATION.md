# ADR: replace NikBot orchestration with native OpenMausBot MCP

Date: 2026-12-06. Decision: accepted for new work; full retirement is conditional.
This supersedes the execution-control-plane implementation direction in the
November 11 directive, not its safety, quality and evidence requirements.

## Why

Maintain one execution owner. Native OpenMausBot provides task-addressed bot and
channel messages, model selection, conversation history, search, job-tree waits,
and interruption. Avoid building a parallel persistent queue solely to duplicate
those functions. Retain historical NikBot state; do not replay or erase unknown
outcomes. A configured provider is not a proven successful live run.

## Compatibility matrix (native protocol vs orchestration policy)

| Prior requirement | Preferred route | Status / acceptance boundary |
|---|---|---|
| Submit, poll, fetch result | list_bots, send_bot_message, wait_for_conversation, get_bot_messages | Native schema verified; end-to-end authenticated execution required |
| Channel/swarm | list_channels, send_channel_message, wait_for_conversation | Native job tree; not proof of Antigravity native Swarm |
| Conversation resume | task_id, switch_task, get_bot_messages, send_bot_message | Same native task; legacy engine sessions are not automatically imported |
| Cancellation | interrupt_conversation | Check terminal state; no automatic inference that external child processes stopped |
| Claude Code, Codex, AGY | discover configured instances; exact model via list_available_models/set_bot_model | Engine/model/account eligibility and billing verified separately |
| Claude via OpenRouter, GPT proxy, original Anthropic | select a verified configured instance, not a model-name guess | Three independent provider routes not established by a Claude instance alone |
| Idempotency | stable send_id with task identity; reconcile history before retry | Verify duplicate handling; do not blindly retry unknown writes |
| Approvals, root/turbo | native operator authorization, actual engine scope and host tool policy | No privilege escalation or approval bypass; preserve existing controls |
| Evidence and artifact delivery | bounded messages, job tree, CLI export when authorized, Git/test receipts | Validate artifacts; terminal success does not prove deployment or acceptance |
| Usage, actual costs, model routing | configured model catalog, provider receipts, operator budget policy | Exact charges, estimates and unknown separated; cross-provider ledger parity unverified |
| Durable handoff and memory | selected project references and versioned handoff protocol | No automatic cross-project access; no raw private data in public repo |
| Host metrics and cleanup | separate authorized infrastructure tools and health routines | Not part of native chat MCP; dry run, lock/ref check, approved apply |
| Graphify and worktrees | reuse canonical stores, one owner per write scope | Preserve dirty/unmerged/active work; no blind cleanup |
| Persian RTL/TUI/web control | native workspace UI and CLI, independent QA | UX parity not asserted |
| Routines and workflows | native workspace routine/skill features where authorized | MCP tool list alone does not establish routine import or schedule parity |

## Oh My Hermes compatibility

Planning/review pattern from Oh My Hermes (MIT; https://github.com/rlaope/oh-my-hermes):
use interview/context for ambiguity, reviewed plan for risky work, ultrawork for
accepted disjoint lanes, and a DAG for dependencies. Preserve one execution
owner per ticket/branch. Native MCP does not expose OMH-specific dag/todo/role/
delegate-route/settle functions; use an explicit coordinator and a durable
checkpoint, not imaginary tool calls. For a small task, use one bot directly.
For multi-part work, verify each lane and use independent final QA. Never run
Hermes delegation and MausBot on the same write scope concurrently.

Skills with no runtime dependencies can be staged and validated under the
supported native skill format. Tool-bound skills need semantic adapters;
approval, secrets, authentication, session state and cron definitions require
independent review. Do not copy live credentials, private history or active
schedules. Preserve upstream license/attribution. Do not recreate parallel
scheduler services just for this migration.

## Retirement gates

1. Authenticated native read and non-production round-trip for each target engine.
2. Same-task resume, stable send ID deduplication, job-tree wait, user-input state,
   interruption and independent artifact verification.
3. Reconcile every queued/uncertain legacy record without replay; preserve backups.
4. Compare tools/skills/routines/workflows, prove access and validate execution
   against declared acceptance criteria.
5. Only separately approved retirement procedure may disable legacy services.
   Rollback preserves old data and routes; do not enable duplicate execution.

Status labels: discovered, configured, read-tested, execution-tested, blocked,
retired. This document is not evidence of production migration completion.
