# 0006: Supervised agent writes through proposals

Date: 2026-12-28 · Status: Proposed

Supersedes the no-write rule in [ADR 0003](0003-willow-ai-backend.md), decision 2 ("The model has no write path to any data"). The rest of ADR 0003's guardrails carry forward: no medical advice, the emergency short-circuit, and human approval of appointments.

## Context

Under ADR 0003 Willow can only talk. Guardrails live in the system prompt, and the model has no way to change data. That was the right call for a chatbot.

The rebuild gives agents real work: scheduling, messages and client records. An agent that can't change anything can't do that work, and an agent that can change things freely breaks the project's oldest rule, that a human approves every appointment.

A prompt instruction is not a control. A model can be talked out of it by a patient message, a contact form entry or a record field. The control has to sit where the model can't reach it.

## Decision

We will let agents propose changes and never apply them. The approval service is the only code path that applies an agent's change, and it runs only on a staff member's decision.

1. **Write tools create proposals.** Every agent tool that would change data inserts one row in `proposals` and returns its id. The tool has no code path to the domain tables.
2. **The database enforces it.** The agent runtime connects to Postgres as role `wb_agent`, which has `SELECT` on the tables it reads and `INSERT` only on `proposals` and the trace tables. It has no `INSERT`, `UPDATE` or `DELETE` on appointments, messages, clients or users. A bug or a jailbreak in the agent layer still hits a permission error.
3. **A proposal carries five things staff need.** The exact change as a before and after, the reason, the source it came from (conversation, message and trace ids), the permission it needs, and its blast radius and rollback. Blast radius and rollback are computed by code from the action class. The model writes only the reason.
4. **Idempotency comes from content.** The key is a SHA-256 of the action class, target id, target version and canonical payload. A retry returns the same proposal. No timestamp is part of the key.
5. **Stale proposals expire.** Each proposal stores the target row's version. The approval service locks the row and compares versions inside the executing transaction. A mismatch sets the proposal to `expired` and changes nothing. Proposals also expire after 72 hours.
6. **Approval is a checklist.** Staff confirm three things for each action class before the Approve control works: what the change is, who it reaches, and how to undo it. The answers are stored with the decision.
7. **The agent can't approve.** The decide endpoint requires a staff session. No tool calls it, and `wb_agent` can't update `proposals`.
8. **Verify after commit.** After executing, the service re-reads the target and compares it to the payload. A mismatch marks the proposal `verify_failed` and raises an alert in the approval queue.
9. **Everything is recorded.** Each proposal, decision and execution writes an audit row with who, when and why.
10. **Patients keep direct actions.** A patient canceling their own appointment, or sending a message, goes through the normal API with their own session. Approval applies to what agents do.

Tables, tool contracts and the per-class checklists are in the spec.

## Alternatives considered

- **Keep ADR 0003's no-write rule.** Safest. Rejected because the agents would only draft text for staff to retype, which is not the work the rebuild is for. Revisit if the eval set shows staff approve wrong proposals.
- **Prompt rule plus a confirmation dialog.** Cheap to build. Rejected because the model itself would call the write, so one successful injection applies a change. No revisit.
- **Let agents apply low-risk changes without approval.** Faster for staff. Rejected for now because "low-risk" needs data we don't have, and the project rule is that staff approve what agents propose. Revisit after Phase 6 with measured error rates per action class.
- **Enforce only in the API layer, one database role.** Simpler setup. Rejected because a single missed check in application code becomes a write path. The second role costs one migration.

## Consequences

- No agent change reaches a patient without a staff decision, and tests can prove it at two layers: the tool layer and the database grant.
- Staff carry the load. A busy queue is slower than automation, and the checklist adds clicks. The approval queue shows the oldest pending proposal's age so the cost stays visible.
- Agents can be wrong cheaply. A bad proposal costs one rejection.
- Two database roles mean two connection pools and migrations that manage grants.
- A proposal can expire between drafting and approval when a patient acts first. The agent has to be able to say so plainly.
- Undoing this decision later is easy in one direction (tighten) and needs a new ADR in the other (loosen).

## Related

- ADR 0003: its no-write rule is superseded; its other guardrails stand.
- ADR 0005: the self-contained stack that gives us Postgres roles.
- Library skill `m3-hitl-design`: the propose-then-commit checks this ADR follows.
