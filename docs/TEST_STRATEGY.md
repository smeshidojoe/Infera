# Test Strategy

## 1. Testing layers

### Unit
- tokenizer and normalization (RU/EN, punctuation, quotes, hyphens, emoji, URLs, numbers);
- prefix retrieval;
- n-gram counts/backoff;
- phrase retrieval;
- ranking/recency/feedback;
- state machine invalidation;
- SQLite migrations and repository operations.

### Native Windows integration
- Raw Input foreground/background;
- device add/remove;
- layout changes;
- Shift/Caps/AltGr;
- dead keys and Unicode;
- UIA TextPattern/TextPattern2 detection;
- GetCaretRange and bounding rect;
- password control signals;
- SendInput Unicode and modifiers;
- UIPI/elevation handling;
- clipboard preservation if used;
- focus changes during prediction/insertion.

### UI
- overlay doesn't take focus;
- multi-monitor/DPI scaling;
- popup placement/clipping;
- key navigation;
- Tab does not break editor indentation when no suggestion is active;
- Escape/typing/undo behavior.

## 2. Compatibility matrix template

| App + version | Control type | Raw Input | UIA text | UIA caret | Insert | Password detection | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| Notepad | standard edit | not tested | not tested | not tested | not tested | not tested | not tested | |
| Chrome/Edge | browser input | not tested | not tested | not tested | not tested | not tested | not tested | test iframe and contenteditable separately |
| Discord | Electron text box | not tested | not tested | not tested | not tested | not tested | not tested | test chat, search, settings |
| VS Code | editor | not tested | not tested | not tested | not tested | not tested | not tested | Tab behavior is critical |
| Premiere Pro | custom controls | not tested | not tested | not tested | not tested | not tested | not tested | test panels separately |
| Terminal | terminal control | not tested | not tested | not tested | not tested | not tested | not tested | default disabled until verified |

Statuses: `verified`, `partial`, `unsupported`, `not tested`.

## 3. Manual safety scenarios

- Focus a password field: no suggestion, no learning, no raw text in logs.
- Switch away while popup visible: popup closes; candidate cannot be inserted into new app.
- Move caret into middle of text: context is recalculated, not blindly appended.
- Select existing text: suggestion is suppressed unless replacement semantics are explicitly implemented.
- Paste multi-word text: context is refreshed from target field if possible; do not infer text solely from key events.
- Press Tab when no suggestion: target app receives normal Tab.
- Hold Shift/Ctrl/Alt while switching focus: no stuck modifier injection.
- Run a target app elevated: normal-integrity app does not try to bypass UIPI.
- Native bridge crashes: global input continues normally; app shows integration unavailable and does not block user input.
- Clear data: statistics and phrase entries are removed; logs contain no content.

## 4. Performance

Measure:
- event-to-context p50/p95;
- context-to-candidate p50/p95;
- UI overlay render delay;
- CPU idle and active;
- memory after long session;
- dropped input events and false insertions.

Target budget (initial hypothesis): p95 <= 50 ms for local statistics after context is available. If UIA calls dominate, cache capabilities and use bounded requests; never block keyboard callback.

## 5. Release gate

No release until there is an exact supported-app matrix, successful privacy tests, no accidental text insertion in regression tests, no lost clipboard content, and independent review of native input/injection code.
