# Implement skill — workflow

This document defines the workflow for the `implement` skill. Agent instructions are in `../../agents/implementer.md` and `../../agents/verifier.md`.

## Input and scope

The user supplies an approved design document path and may supply an implementation step number.

- If a step number is supplied, the scope is that step only. Tell both agents to implement or verify only that step, treating earlier steps as already present and leaving later steps alone.
- If no step is supplied, the scope is the whole design document.
- Never infer approval from the existence of a design file. If approval is unclear, ask the user before code changes.

## Step 0 — Validate the design and repository

Read the design document and the relevant project instructions. The design must provide enough information to implement the assigned scope, including:

- goal and scope,
- affected files or modules,
- interfaces and data model where relevant,
- ordered implementation steps,
- verification or test strategy,
- risks and known open questions.

Check consistency with the existing codebase. If the assigned scope is missing a required decision, contradicts project instructions, or cannot be implemented without guessing, stop and ask the user a focused question.

Record the diff base with `git rev-parse HEAD`. Check `git status --short` before work. If the working tree is dirty or contains untracked files, stop before editing and ask the user to commit, stash, or otherwise identify which changes belong to this task. Do not risk mixing the user's changes into the implementation diff.

## Step 1 — Implement

When multi-agent delegation is available, delegate to the `implementer` agent. Pass it only:

- the full approved design document,
- the assigned scope (step number or "whole document"),
- relevant repository instructions and the minimum project context needed to implement it.

Wait for its Implementation Report. If its report or actual command output shows that required tests or the build fail, send the same implementer the failure output and ask it to fix only issues caused by its changes. Allow at most three implementation repair rounds, then stop and report the remaining failure.

If multi-agent delegation is unavailable, do not claim that a separate agent implemented the work. Tell the user that this workflow requires agent delegation and ask whether to proceed with a single-agent implementation instead.

## Step 2 — Verify independently

Start a new verifier agent with a fresh context. Pass it only:

- the approved design document,
- the assigned scope,
- the Implementation Report,
- the change diff from the recorded base,
- `git status --short` so it can identify new files.

Do not pass the implementer's reasoning or the orchestrator's conclusions. The verifier must run its own relevant tests and build where possible, inspect the diff against the design, and return a Verification Report.

## Step 3 — Route the verdict

- **PASS:** continue to the handoff.
- **FAIL, root cause `implementation`:** delegate the Verification Report and design to a new implementer agent, limited to fixing the listed implementation defects. Then run a fresh verification cycle. Allow at most two verification rounds; if still failing, stop and report the remaining findings.
- **FAIL, root cause `design`:** stop. Summarize the design issue for the user and request an update or decision. Do not redesign the application or patch code around a contradictory design.

Keep a concise log of each implementation and verification round: agent role, scope, result, and any returned findings.

## Step 4 — Human handoff

Do not commit, push, merge, publish, or open an external pull request unless the user explicitly asks. Provide a concise implementation handoff containing:

- summary of changes,
- link or path to the design document,
- final Verification Report,
- deviations from the design,
- test/build commands and actual results,
- the round log.
