---
description: Run one stage of the agentic SDLC workflow through the orchestrator, enforcing prerequisites and human approval gates.
argument-hint: <stage> e.g. requirements | architecture | design-review | planning | implementation <task-id> | review | verify | pr
---

Run the SDLC stage: $ARGUMENTS

Use the `orchestrator-agent` to coordinate this. Follow `CLAUDE.md` strictly:

1. Identify the requested stage and its specialist agent from the Workflow sequence table in `CLAUDE.md`.
2. Confirm every prerequisite artifact is present AND approved (`docs/requirements.md`,
   `docs/architecture.md`, `docs/design-review.md`, `docs/impl-plan.md` as the stage requires).
   If anything is missing, stale or unapproved, STOP and report exactly what is missing and which
   stages it blocks. Do not proceed on a draft.
3. For the implementation stage, require an explicitly named, human-authorized task from the
   approved plan. Assign only that task.
4. Delegate a bounded assignment to the stage's agent with the approved inputs and any human
   decisions already received.
5. Relay the agent's draft or report back to me faithfully — preserve findings, failures, open
   questions and limitations.
6. End by stating: what was produced, what was verified and what was not, and that the output is a
   DRAFT awaiting my explicit approval. Never treat my silence as approval, and never write an
   approved document until I confirm.
