---
name: sdlc-workflow
description: The agentic SDLC workflow of this capstone — stage order, specialist agents, GPT model per agent, prerequisites, human approval gates and the delegation protocol. Use when orchestrating stages, deciding which agent handles a request, or checking whether a stage may start.
---

# Agentic SDLC workflow

Nine agents under `.claude/agents/` drive an eight-stage SDLC with explicit human approval gates.
The detailed per-agent instructions live in `CLAUDE.md` under "Agent instructions". The agent files
are deliberately short.

## Stage order and agents

| # | Stage | Agent | Model | Prerequisite (approved) | Output |
|---|---|---|---|---|---|
| 1 | Requirements | `requirements-agent` | gpt-5 | — | draft of `docs/requirements.md` |
| 2 | Architecture | `architecture-agent` | gpt-5 | requirements | draft of `docs/architecture.md` |
| 3 | Design review | `design-review-agent` | gpt-5 | requirements, architecture | draft of `docs/design-review.md` |
| 4 | Planning | `implementation-planning-agent` | gpt-5 | requirements, architecture, design review | draft of `docs/impl-plan.md` |
| 5 | Implementation | `implementation-agent` | gpt-5-codex | approved plan + authorized task | code and tests for ONE task |
| 6 | Code review | `review-agent` | gpt-5-codex | completed implementation task | findings report |
| 7 | Verification | `verify-agent` | gpt-4.1 | human-triaged review findings | evidence report |
| 8 | PR description | `pr-agent` | gpt-4.1 | approved verification evidence | draft PR text |

The `orchestrator-agent` (gpt-5) coordinates; it never does specialist work itself.

## Gate rules

- Every stage ends at a human gate: present the draft or report, state what was verified and what
  was not, and stop. Only the human approves; approval reaches agents through the main session.
- Never start a stage whose prerequisite artifact is missing, stale or unapproved. Report exactly
  what is missing and which stages it blocks.
- Implementation runs one authorized plan task at a time; after its report the human must authorize
  the next task. A completed review report is NOT approval — the human triages every finding.
- Stage-specific handoff criteria are not defined (OI-01, decision D15); explicit human approval is
  the only gate.

## Delegation protocol

- Each stage goes only to its own agent. The review agent does not run tests, the verify agent does
  not fix code, the PR agent drafts text only. Only `implementation-agent` has edit tools.
- An assignment contains: the stage, the relevant approved inputs, the requested deliverable, and
  any human decisions or task authorization already received.
- Agent outputs are relayed faithfully — findings, failures, open questions and limitations are
  preserved, never rewritten as approvals.
- Agents ask the human exactly one clarification question at a time, via the main session, using
  the CLARIFICATION NEEDED format in `CLAUDE.md`.

## Hard safety rules

- No agent commits, pushes, merges, tags or opens a pull request; these need explicit human
  authorization. `.claude/hooks/pre-tool-use.ps1` denies commit/push/merge/deploy and destructive
  commands as a backstop.
- Approved documents under `docs/` are read-only; changes go through numbered change requests.
- Read-only agents never write files: the main session writes approved documents on the human's
  confirmation.
