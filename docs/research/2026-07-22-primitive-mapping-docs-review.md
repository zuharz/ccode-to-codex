# Primitive Mapping Documentation Review

Date: 2026-07-22

## Question

Which current Claude Code built-in primitives are missing or stale in
`.codex/skills/migrate-to-codex/references/primitive-mapping.md`, and which can
be mapped to Codex without changing their meaning?

## Decision rule

Use the migration engine's existing runtime outcomes rather than introducing a
second classification vocabulary:

- `MECHANICAL_SAFE`: source and target perform the same operation and do not
  require a product-surface, lifecycle, or content-type decision.
- `MANUAL_REVIEW_REQUIRED`: a useful Codex capability exists, but availability,
  fields, lifecycle, content type, or external side effects must be checked.
- `REFACTOR_REQUIRED`: orchestration or isolation semantics exceed this
  surgical mapping update.

The classification is deliberately fail-closed. A conditional mapping is not
mechanically safe.

## Current official Claude Code catalog

Anthropic's current tools reference lists the following built-ins. The table is
also the complete delta check against the current primitive mapping.

| Claude primitive | Current mapping status | Classification | Recommended Codex treatment |
| --- | --- | --- | --- |
| `Agent` | Present | `REFACTOR_REQUIRED` | Preserve as delegated-workflow analysis; only then consider `spawn_agent`. |
| `Artifact` | Missing | `MANUAL_REVIEW_REQUIRED` | Claude publishes a private/shareable HTML or Markdown artifact. Codex has surface-specific Sites, visualizations, and artifact support, but publishing and sharing are not a portable primitive. |
| `AskUserQuestion` | Present, wording stale | `MANUAL_REVIEW_REQUIRED` | Use `request_user_input` only when exposed by the active Codex mode; otherwise ask conversationally. Preserve timeout/auto-resolution intent separately. |
| `Bash` | Present | `MECHANICAL_SAFE` | Codex terminal execution (`exec_command` or the active terminal tool). |
| `CronCreate` | Present, stale `none` mapping | `MANUAL_REVIEW_REQUIRED` | Codex desktop/web Scheduled tasks may apply, but Claude cron jobs are session-scoped and use different recurrence/lifetime semantics. |
| `CronDelete` | Present, stale `none` mapping | `MANUAL_REVIEW_REQUIRED` | Same surface and lifecycle check as `CronCreate`. |
| `CronList` | Present, stale `none` mapping | `MANUAL_REVIEW_REQUIRED` | Same surface and lifecycle check as `CronCreate`. |
| `Edit` | Present | `MECHANICAL_SAFE` | `apply_patch`. |
| `EndConversation` | Missing | `MANUAL_REVIEW_REQUIRED` | No portable Codex tool mapping. Preserve the intent as host/session policy; do not translate it into process or agent termination. |
| `EnterPlanMode` | Present | `MANUAL_REVIEW_REQUIRED` | Codex mode availability is host-controlled; `update_plan` tracks progress but does not switch modes. |
| `EnterWorktree` | Present | `REFACTOR_REQUIRED` | Isolation and repository policy require explicit design; this repository also forbids worktree creation without current explicit approval. |
| `ExitPlanMode` | Present | `MANUAL_REVIEW_REQUIRED` | Approval and mode-transition semantics are host-dependent. |
| `ExitWorktree` | Present | `REFACTOR_REQUIRED` | Paired worktree lifecycle; do not rewrite independently. |
| `Glob` | Present | `MECHANICAL_SAFE` | Terminal file discovery, preferring `rg --files` and then `find`/`fd` as appropriate. |
| `Grep` | Present | `MECHANICAL_SAFE` | Terminal search with `rg`. |
| `ListMcpResourcesTool` | Missing | `MECHANICAL_SAFE` | `list_mcp_resources`. Both enumerate resources exposed by configured MCP servers. |
| `LSP` | Missing | `MANUAL_REVIEW_REQUIRED` | No universal Codex LSP primitive. Select project language-server tooling, a type checker, or terminal search based on the operation. |
| `Monitor` | Missing | `REFACTOR_REQUIRED` | Claude streams background command/WebSocket events into the conversation; Codex terminal polling is not equivalent. |
| `NotebookEdit` | Present as unsupported | `MANUAL_REVIEW_REQUIRED` | Use a notebook/document skill or runtime-specific tooling; `apply_patch` is not safely equivalent to cell-aware edits. |
| `PowerShell` | Missing | `MANUAL_REVIEW_REQUIRED` | Use Codex terminal execution only after confirming the target host is Windows/PowerShell and preserving shell semantics. |
| `PushNotification` | Missing | `MANUAL_REVIEW_REQUIRED` | Codex notifications are product-surface behavior, not a portable callable replacement. Preserve notification intent and verify the target host. |
| `Read` | Present, text-only wording is incomplete | `MANUAL_REVIEW_REQUIRED` | Text can use terminal reads; images can use `view_image`; PDFs and notebooks need content-aware tooling. Only a statically known text read is safe to rewrite mechanically. |
| `ReadMcpResourceTool` | Missing | `MECHANICAL_SAFE` | `read_mcp_resource`. Both read an MCP resource by server and URI identity. |
| `RemoteTrigger` | Missing | `MANUAL_REVIEW_REQUIRED` | Claude manages durable cloud Routines. Codex Scheduled tasks may cover some intent, but surface, persistence, trigger, and authorization semantics differ. |
| `ReportFindings` | Missing | `MANUAL_REVIEW_REQUIRED` | Preserve structured finding fields and select the active Codex review/reporting surface; plain text or inline code comments are not universally equivalent. |
| `ScheduleWakeup` | Missing | `MANUAL_REVIEW_REQUIRED` | Internal self-paced `/loop` lifecycle. Codex scheduled follow-up is surface-dependent and has different persistence. |
| `SendMessage` | Present with stale `send_input` target | `REFACTOR_REQUIRED` | Claude now combines teammate messaging and subagent resume. Classify the lifecycle before considering Codex `send_message` or `followup_task`. |
| `SendUserFile` | Missing | `MANUAL_REVIEW_REQUIRED` | File delivery/rendering depends on the Codex client. Preserve file and caption/display intent; do not reduce it to a filesystem write. |
| `ShareOnboardingGuide` | Missing | `MANUAL_REVIEW_REQUIRED` | Product-specific upload/share operation with external effects and no portable one-to-one tool. |
| `Skill` | Present with stale `none` target | `MANUAL_REVIEW_REQUIRED` | Preserve the named dependency, verify that a Codex skill exists, then use native explicit (`$skill-name`) or implicit activation. |
| `TaskCreate` | Present with unsafe `spawn_agent` target | `MANUAL_REVIEW_REQUIRED` | A Claude task-list entry is not a subagent. `update_plan` applies only when flat checklist semantics preserve all required information. |
| `TaskGet` | Present with unsafe `wait_agent` target | `MANUAL_REVIEW_REQUIRED` | Retrieve plan/task state only after choosing a representation; never infer an agent wait. |
| `TaskList` | Present | `MANUAL_REVIEW_REQUIRED` | Read the chosen plan/task representation; Codex has no portable task-record list with Claude's fields. |
| `TaskOutput` | Present with unsafe `wait_agent` target | `MANUAL_REVIEW_REQUIRED` | Deprecated by Anthropic in favor of reading the background task's output file. A live Codex terminal may instead be polled, depending on provenance. |
| `TaskStop` | Present with unsafe `close_agent` target | `MANUAL_REVIEW_REQUIRED` | Determine whether the ID names a process, background agent, or teammate, then use the matching termination lifecycle. |
| `TaskUpdate` | Present, over-broad target | `MANUAL_REVIEW_REQUIRED` | `update_plan` is safe only for flat status updates; dependencies, rich details, and deletion require review. |
| `TodoWrite` | Present | `MECHANICAL_SAFE` | `update_plan` for its flat session checklist semantics. Anthropic now disables it by default in favor of the richer task family, so retain it as a legacy-safe rule. |
| `ToolSearch` | Missing | `MANUAL_REVIEW_REQUIRED` | Codex `tool_search` has the same deferred-discovery purpose, but it is exposed only when deferred/searchable tools are configured in the target runtime. |
| `WaitForMcpServers` | Missing | `MANUAL_REVIEW_REQUIRED` | Host-managed MCP readiness. Do not map to `wait_agent` or `wait_for_environment`; neither waits for an MCP server. |
| `WebFetch` | Present | `MANUAL_REVIEW_REQUIRED` | Codex web page opening/fetching depends on the active web surface and network policy; shell fetches also have different permission and extraction behavior. |
| `WebSearch` | Present, mode wording stale | `MECHANICAL_SAFE` | Codex web search. Freshness/configuration remains host-specific; current Codex modes include `disabled`, `cached`, `indexed`, and `live`. |
| `Workflow` | Missing | `REFACTOR_REQUIRED` | Dynamic scripts orchestrating many subagents require workflow redesign, not textual replacement. |
| `Write` | Present | `MECHANICAL_SAFE` | `apply_patch` for repository file creation/overwrite. |

Source: [Anthropic tools reference](https://code.claude.com/docs/en/tools-reference).
The reference explicitly says the exact loaded set still depends on provider,
platform, and settings.

## Safe additions for this update

Only these newly missing rows qualify for unconditional direct addition:

| Claude | Codex | Evidence |
| --- | --- | --- |
| `ListMcpResourcesTool` | `list_mcp_resources` | Anthropic defines resource enumeration; Codex implements the same optional-server/cursor resource listing operation. [Anthropic tools reference](https://code.claude.com/docs/en/tools-reference) [OpenAI MCP resource handler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/mcp_resource.rs) |
| `ReadMcpResourceTool` | `read_mcp_resource` | Both require server and URI identity and return the selected MCP resource. [Anthropic tools reference](https://code.claude.com/docs/en/tools-reference) [OpenAI MCP resource handler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/mcp_resource.rs) |

The existing `Bash`, `Edit`, `Glob`, `Grep`, `TodoWrite`, `WebSearch`, and
`Write` direct mappings remain safe subject to their narrow row wording.

## Newly documented but not directly mapped

The newly observed `Artifact`, `EndConversation`, `PushNotification`,
`RemoteTrigger`, `ReportFindings`, `ScheduleWakeup`, and `SendUserFile` tools
must be recognized by migration validation and emitted as
`MANUAL_REVIEW_REQUIRED`. They are real current Claude built-ins, but each
depends on a client surface, external action, structured rendering contract, or
scheduling lifecycle that a generic Codex primitive cannot preserve.

`ToolSearch`, `PowerShell`, and content-aware `Read` also move to manual review:
their apparent equivalents are only safe after runtime or content conditions
are known. The earlier description of these as "runtime-dependent direct"
mappings was too permissive.

## Stale existing mappings that must be removed

| Existing rule | Why unsafe | Required outcome |
| --- | --- | --- |
| `TaskCreate -> spawn_agent` | Creates a task record, not an agent. | `MANUAL_REVIEW_REQUIRED`; mention `update_plan` only for a proven flat checklist. |
| `TaskGet -> wait_agent` | Reads task metadata, not delegated execution output. | `MANUAL_REVIEW_REQUIRED`. |
| `TaskOutput -> wait_agent` | Reads background-process output and is deprecated; it is not an agent wait. | `MANUAL_REVIEW_REQUIRED`. |
| `TaskStop -> close_agent` | May stop a process, background agent, or teammate; `close_agent` is also not in the current Codex collaboration-v2 surface. | `MANUAL_REVIEW_REQUIRED`. |
| `SendMessage -> send_input` | Claude combines team messaging with subagent resume, while the named Codex action is obsolete. | `REFACTOR_REQUIRED` pending lifecycle classification. |
| `Skill -> none` | Codex natively supports skills. | `MANUAL_REVIEW_REQUIRED` until the named target skill is verified. |
| `Cron* -> none / external scheduler` | Codex desktop/web exposes Scheduled tasks, but not with Claude's session cron contract. | `MANUAL_REVIEW_REQUIRED`. |
| `Read -> terminal text read` | Claude `Read` also accepts images, PDFs, and notebooks. | Content-aware `MANUAL_REVIEW_REQUIRED`; keep a direct text-only subcase. |
| `WebSearch -> cached by default; live/--search` | This presents one product configuration as universal. | Keep direct capability mapping; document host-specific `disabled`, `cached`, `indexed`, and `live` selection. |
| `TeamCreate` / `TeamDelete` entries | These names are not in the current built-in tools catalog, while agent-team behavior remains documented and complex. | Retain only as legacy inputs and mark `REFACTOR_REQUIRED`; do not present them as current universal tools. |

## Related Codex capability notes

- Codex additionally exposes `list_mcp_resource_templates` for parameterized
  MCP resources. Claude has no separate current built-in for that operation, so
  document it as target-only capability rather than inventing a source mapping.
  [OpenAI MCP resource handler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/mcp_resource.rs)
- The current Codex collaboration-v2 action names are `spawn_agent`,
  `followup_task`, `send_message`, `interrupt_agent`, `list_agents`, and
  `wait_agent`. The mapping's `send_input`, `resume_agent`, and `close_agent`
  names are stale. Updating names does not make Claude agent-team workflows
  mechanically safe. [OpenAI collaboration-v2 handler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/multi_agents_v2.rs)
- Codex implements `tool_search` for deferred MCP and dynamic tools, confirming
  capability alignment but not universal availability.
  [OpenAI tool-search handler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/tool_search.rs)
- Codex Scheduled tasks are managed in ChatGPT web/desktop, not the CLI or IDE
  management surface, and may run as standalone tasks or return to an existing
  chat. That differs from Claude's session cron lifecycle.
  [OpenAI Scheduled tasks](https://learn.chatgpt.com/docs/automations?surface=app)
- Claude `ScheduleWakeup` belongs specifically to self-paced `/loop`, while
  `CronCreate`, `CronList`, and `CronDelete` manage session scheduled tasks.
  [Anthropic scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- Claude uses `WaitForMcpServers` only when tool search is unavailable; with
  tool search enabled, waiting happens inside `ToolSearch`.
  [Anthropic MCP documentation](https://code.claude.com/docs/en/mcp#managing-your-servers)

## Source quality and limits

This review uses only first-party Anthropic documentation, first-party OpenAI
documentation, and the official `openai/codex` source tree where public Codex
documentation does not enumerate a tool schema. It is a point-in-time catalog;
both products expose host-, mode-, provider-, and feature-dependent tool sets.
The implementation should therefore recognize every cataloged source
primitive, convert only the `MECHANICAL_SAFE` rows to Codex tool names, and
annotate conditional or complex rows with the existing
`MANUAL_REVIEW_REQUIRED` or `REFACTOR_REQUIRED` outcome names.
