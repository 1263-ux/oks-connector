# Project rules for Codex

## External actions

- Every push, Pull Request create/update/close, Merge, Pages/Release publication, deployment, remote setting change, or external message requires explicit user authorization for that exact action.
- General instructions such as "continue" do not authorize an external action. Without exact authorization, stop after local edits, validation, diff review, and read-only remote inspection.

## Context continuity

- Context compaction is controlled by the client or runtime. Do not claim that this file can set an automatic threshold or that an unexposed usage percentage is known.
- If the client explicitly reports 80% usage, or at major milestones and around unusually large tool output, preserve a structured checkpoint with the goal, decisions, authorization boundary, changed files, verification, open issues, and exact next step.
- Invoke a supported compaction mechanism only when it is actually available; otherwise tell the user what client action is required.

## Development and evidence

- Reuse existing parser capabilities and keep `oks-connector` an independent CLI; Studio owns orchestration.
- Make surgical changes, preserve unrelated user work, and verify every change proportionally.
- Keep source evidence, mechanical extraction, AI interpretation, human review, and Wiki promotion distinct and traceable.
- Preserve `partial`, `failed`, and `skipped` states honestly.
