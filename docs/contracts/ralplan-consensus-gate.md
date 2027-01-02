# Ralplan consensus and Autopilot advisory contract

The hard `ralplan -> ultragoal` host-receipt gate was removed by #3492. Restoring
Autopilot's canonical chain does not restore a host-authority gate: ordinary
progression may continue when phase, review, or consensus evidence is incomplete,
but that omission must remain visible.

## Authority boundary

Local lifecycle evidence, repository files, environment variables, transcripts,
trackers, markers, task names, prompts, and review artifacts are not host-issued
authority. They are evidence for workflow quality, not security claims.

Identity, scope, and corruption checks remain fail-closed. A foreign session or
workspace, an invalid ownership/provenance binding, or malformed state must still
reject the write without mutation. The advisory policy never weakens those checks.

## Routing and lifecycle evidence

Review artifacts can describe native lifecycle observations using:

- `agent_role`: `architect` or `critic`
- `provenance_kind`: `native_subagent`; `omx_adapted` is rejected
- `session_id`: the transition session id
- `thread_id`: the native lane thread id
- `tracker_path`: `.omx/state/subagent-tracking.json`

`agent_type`, `agent_role`, `provenance_kind`, session/thread IDs, tracker
roles/modes/completion, task names, routing markers, transcripts, and local
review artifacts are routing, lifecycle, or diagnostic data only. They may inform
review, and missing or incomplete records produce an advisory rather than a
workflow refusal.

Typed `native_subagent` Architect and Critic lanes may still be tracked for
diagnostics and review quality. Their lifecycle does not create a host-security
boundary around ordinary progression.

## Whole-plan Planner revisions

Planner lane continuity follows assigned responsibility. A draft marked
`assignment_responsibility: "whole-plan"` owns the complete saved Ralplan plan;
role labels and participation in the planning phase alone do not establish that
responsibility. The initial draft may use a fresh lane. Revisions to that same
plan receive the saved Planner lane when available and the current saved plan
plus the complete relevant structured review history. A replacement lane is
allowed when the host cannot continue the saved lane, with `new_lane_reason`
recorded on the draft entry in the planning receipt. Bounded collaborators and
quality gates remain Leader discretion for lane reuse. This does not change the
independent Architect/Critic clean first-review and same-reviewer re-review
lifecycle, or require chain-of-thought or transcript retention.

## Autopilot and native Ralplan dispatch paths

Two dispatch paths exist, and only the first reaches the programmatic lane guard:

- **Programmatic runtime:** `omx ralplan run --task ...` enters
  `runRalplanConsensus()` only when a `consensusExecutor` is supplied. The
  runtime carries `reusableRoleLanes` into each iteration and applies
  `assertRoleLaneReuse` / `assertPlannerLaneReuse` to executor results.
- **Native skill path:** without a consensus executor, `omx ralplan run` starts
  or reads Ralplan state and returns leader instructions. On supported native
  Codex surfaces under `$autopilot`, the Leader follows
  `skills/ralplan/SKILL.md` and dispatches role subagents directly through the
  host's native tools (`spawn_agent`, and `followup_task` or another exposed
  continuation operation). Native hooks observe those calls through
  `PreToolUse`/`PostToolUse` tool names and track child lifecycle through
  `SubagentStart`, `SubagentStop`, and child-scoped hook activity. That path
  does not invoke `assertRoleLaneReuse`; lane reuse remains skill guidance and
  descriptive lifecycle observation. A child id or role label is a handle, not
  proof of assignment identity.

## Native-skill dispatch telemetry and replacement advisory

While Ralplan is active (standalone or as the active Autopilot phase), native
hooks record privacy-safe dispatch decisions for Architect and Critic in the
existing subagent tracker state (`sessions.<session>.ralplan_dispatch`) and in
the existing `.omx/logs/omx-YYYY-MM-DD.jsonl` hook log. Each decision records
`decision_id`, `timestamp`, `action` (`spawn`/`continue`), `dispatch_path`
(`native-skill`), `role`, `prior_child_id`, `resulting_child_id`,
`review_cycle`, `continuation_capability` (`available`/`unavailable`/`unknown`),
`continuation_attempted` and `reason_code`. Unobservable values are recorded as
`unknown`; `resulting_child_id` is correlated when `SubagentStart` identifies
the child. These records never contain prompts, task text, messages, or
transcripts, and are descriptive transport/dispatch metadata rather than proof
of assignment, reviewer response, review completion, or verdict.

V2 `followup_task` and V1 `resume_agent` remain valid review continuation
evidence. `send_input` payloads are opaque and are never inspected. A standalone
`PostToolUse` observation may be appended to the existing log only when the
outer envelope proves the exact canonical `tool_name`
(`multi_agent_v1.send_input`), a canonical `session_id`, and a nonempty
`tool_use_id`, and the existing session/thread state resolves to an active
standalone Ralplan or Autopilot Ralplan phase. The body-free record is
non-authoritative and carries this identity tuple, the phase, and
`transport_status: unknown`. Without a proven
exact matching `PreToolUse` tuple, status stays unknown and no response field is
read. The observation does not prove child delivery, assignment, reviewer
response, review completion, or verdict. The hook appends the event without
scanning general JSONL logs or storing new state. A spawn that fails before child
correlation removes its pending decision and restores any consumed reason; a
spawn denied before execution consumes neither. A failed continuation is marked
`continuation_failed` and does not count as corrective review evidence. When the active run has no
observable `started_at`, earlier same-role children are not assumed to belong to
the current run.

A replacement Architect or Critic `spawn_agent` while a prior same-role child
is tracked live in the same canonical session and active Ralplan run emits a
visible, non-blocking `PreToolUse` advisory through the existing hook advisory
output. Continuation capability and `new_lane_reason` do not suppress it; the
spawn and handoff remain allowed. Planner spawns are exempt, an opaque or
missing role is treated as unknown without a false warning, and spawns outside
an active Ralplan phase produce no additional output. Independent consensus
and explicit approval checks remain in force.

The Leader supplies a structured reason through the existing Ralplan state write
surface before spawning:

```sh
omx state write --input '{"mode":"ralplan","new_lane_reason":{"role":"architect","reason_code":"continuation_unavailable"}}' --json
```

`reason_code` is one of `requirements_changed` or
`continuation_unavailable`. A matching supplied reason is consumed once and
recorded on the dispatch decision. A `requirements_changed` replacement starts
a new review cycle without erasing earlier dispatch lineage. A missing,
mismatched, or invalid reason still emits the PreToolUse advisory.
A later successful continuation of the prior same-run lane, a later replacement
carrying a recorded reason, or a recorded structured reason reconciles an earlier
replacement in descriptive telemetry. Failed continuations are ignored for
reconciliation, and structured reason corrections are persisted per role on
dispatch decisions. Advisory cancellation and failure closeout remain allowed.
This adds no
PreToolUse hard gate, lock, separate ledger, state file, retry mechanism, or
configuration.

## Visible advisory behavior

The Autopilot completion transition helper returns either `null` or exactly one
structured advisory:

```ts
interface AutopilotCompletionAdvisory {
  skippedGate: string;
  missingEvidence: string;
  message: string;
  outcome?: "skipped" | "skip-unwaived";
  reason?: string;
  waiverReason?: string;
}
```

The first matching phase/review/consensus check wins. Each permitted-but-
incomplete transition appends that object to the persisted `skipped_gates` array
without duplicating an existing `skippedGate`. The mode update, state operation,
and keyword transports all expose the same advisory. A terminal state carrying a
skipped gate stores `completion_status: "complete-with-skipped-gates"` and must be
reported as **complete with skipped gates**, never clean success.

Diagnostics may report tracker schema, session/thread existence, completion,
distinctness, ordering, and remediation. They describe review quality only; they
must not be converted into a missing-receipt blocker or weaken authority-
decreasing recovery.

UltraQA completion distinguishes an executed clean QA pass from a skipped QA run
and from missing QA evidence. A policy-permitted skip (persisted skip reason plus
distinct durable QA locator) is allowed but recorded as `ultraqa-skip` with
`outcome: "skipped"` and the preserved reason, so terminal status reports the
skip instead of clean completion; accepted skips also sync completion evidence
and clear `return_to_ralplan_reason`.

A plan or verification boundary requires an executed UltraQA run when the
Autopilot state has `qa_required: true` or a `verification_boundary` record with
`qa_required: true` (in state or in the ralplan/ultragoal handoff artifact). A
skipped run without a valid `qa_waiver: { "reason": "<text>", "session_id"?: "<id>" }`
in Autopilot state records `ultraqa-skip-unwaived` with
`outcome: "skip-unwaived"`. A matching waiver preserves both the skip reason and
`waiverReason` on `ultraqa-skip`. An empty waiver reason or a `session_id` that
does not match the state session is not a waiver. Missing or malformed QA
evidence keeps the existing `ultraqa-evidence` advisory.

## Current contract

Keep typed routing and lifecycle records non-authoritative while allowing the
canonical Autopilot progression to proceed. Security-sensitive capabilities may
define their own documented authority checks, but they must not reintroduce the
retired project-wide Ralplan/Autopilot host-receipt gate.

See [ADR 3212](../adr/3212-same-user-native-child-auth-boundary.md) and [ADR 3194](../adr/3194-codex-01445-documented-leader-proof.md).
