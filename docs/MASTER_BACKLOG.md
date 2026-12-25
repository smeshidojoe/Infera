# Master Backlog

Legend: `TODO` / `IN_PROGRESS` / `BLOCKED` / `DONE` / `DEFERRED`. No item is DONE until its acceptance criteria are verified.

## EPIC 0 — Repository and environment

- [ ] **PA-001** Verify working tree, branch, OS, Python, compiler and SDK. Acceptance: recorded versions and commands in CURRENT_STATE.
- [ ] **PA-002** Create test matrix for target apps. Acceptance: exact names/versions and priority order.
- [ ] **PA-003** Resolve first architecture decisions. Acceptance: approved ADR.

## EPIC 1 — Input feasibility

- [ ] **PA-010** Raw Input observer PoC. Acceptance: background physical-key events recorded as event metadata only; no text log; no dropped input.
- [ ] **PA-011** Keyboard translation PoC. Acceptance: test matrix for RU/EN, Shift, AltGr, dead keys, layout switch and IME behavior.
- [ ] **PA-012** UIA TextPattern/TextPattern2 probe. Acceptance: reports provider support and obtains bounded caret context where supported.
- [ ] **PA-013** Password/sensitive control probe. Acceptance: controls from test matrix are classified or safely suppressed.
- [ ] **PA-014** Injection PoC. Acceptance: correct insertion, no clipboard loss, UIPI failure handled safely.
- [ ] **PA-015** TSF feasibility report/sample. Acceptance: installation and removal risks, supported controls, build architecture, decision recommendation.
- [ ] **PA-016** Consolidated compatibility matrix and ADR. Acceptance: user approves route.

## EPIC 2 — Core app

- [ ] **PA-020** Python/PySide6 lifecycle and system tray.
- [ ] **PA-021** Native bridge process and IPC protocol.
- [ ] **PA-022** Input state machine and context invalidation.
- [ ] **PA-023** Capability registry per target control.

## EPIC 3 — Personal prediction

- [ ] **PA-030** RU/EN tokenizer and normalization tests.
- [ ] **PA-031** Prefix dictionary.
- [ ] **PA-032** SQLite schema/migrations and repositories.
- [ ] **PA-033** Word frequency + recency model.
- [ ] **PA-034** Phrase memory with repeated-fragment threshold.
- [ ] **PA-035** N-gram continuation (2–5 token context).
- [ ] **PA-036** Candidate ranking and provenance.
- [ ] **PA-037** Accept/reject feedback model.

## EPIC 4 — UI

- [ ] **PA-040** Inline overlay.
- [ ] **PA-041** Popup alternatives.
- [ ] **PA-042** Keyboard navigation and safe Tab handling.
- [ ] **PA-043** Undo/rollback of accepted candidate.
- [ ] **PA-044** Settings, app profiles and dictionary manager.

## EPIC 5 — Reliability and release

- [ ] **PA-050** App compatibility regression suite.
- [ ] **PA-051** Privacy/password review.
- [ ] **PA-052** Performance and memory budget.
- [ ] **PA-053** Crash recovery/native bridge watchdog.
- [ ] **PA-054** Installer/autostart/uninstall.
- [ ] **PA-055** User documentation and release notes.

## Deferred

- [ ] **PA-100** Local LLM candidate backend.
- [ ] **PA-101** Context dictionary from permitted documents/apps with TTL.
- [ ] **PA-102** Text Replacement shortcut rules.
- [ ] **PA-103** Cross-device sync (requires separate approval, threat model and patent review).
