# Roadmap

## Stage 0 — Intake & repository audit

**Цель:** проверить среду и согласованность проекта до кода.

- [ ] Проверить OS build, Python, PowerShell, compiler/SDK, CMake.
- [ ] Проверить Git status/branch/HEAD.
- [ ] Проверить Pi project trust и доступные orchestration tools.
- [ ] Уточнить реальные target apps и основные сценарии.
- [ ] Уточнить существующие папки/конфликты.
- [ ] Обновить CURRENT_STATE и OPEN_DECISIONS.

**Выход:** подтверждённая среда, список неизвестных, план spike. Код не менять.

## Stage 1 — Windows Input Feasibility Spike

**Цель:** проверить, можно ли безопасно получить актуальный текст/caret и вставить предложение.

- [ ] Raw Input background observer.
- [ ] Input translation RU/EN, Shift/AltGr/dead keys.
- [ ] UIA TextPattern/TextPattern2 + GetCaretRange.
- [ ] Password/sensitive field classification.
- [ ] SendInput / UIA insertion / clipboard fallback.
- [ ] TSF minimal sample research/prototype.
- [ ] Test matrix: Notepad, browser, Discord, editor/IDE, Premiere (на доступных версиях).
- [ ] Сравнить native bridge vs TSF route.

**Выход:** отчёт с точной матрицей compatibility и решение пользователя по ADR. Не устанавливать системный TSF service без approval.

## Stage 2 — Minimal vertical prototype

- [ ] Native observer process + minimal IPC.
- [ ] Python app bootstrap + tray.
- [ ] Один поддержанный text control.
- [ ] Синхронизация текста/caret без обучения.
- [ ] Детерминированная вставка test candidate и undo.

**Выход:** стабильный end-to-end прототип без ML.

## Stage 3 — Statistical autocomplete

- [ ] Tokenization RU/EN.
- [ ] Lexical prefix index.
- [ ] SQLite schema/migrations.
- [ ] Word frequency and recency.
- [ ] Phrase capture threshold.
- [ ] N-gram next-token predictor.
- [ ] Candidate ranking + feedback.

**Выход:** базовые персональные слова/фразы и контекстные continuations.

## Stage 4 — Suggestion UX

- [ ] Inline overlay.
- [ ] Popup alternatives.
- [ ] Tab acceptance, arrow navigation, Escape.
- [ ] Safe focus handling.
- [ ] Caret positioning and DPI/multi-monitor tests.
- [ ] Rollback accepted suggestion.

**Выход:** usable MVP interaction.

## Stage 5 — Compatibility / privacy hardening

- [ ] App profiles and allow/deny list.
- [ ] Password-field detection matrix.
- [ ] Focus/caret desync recovery.
- [ ] UIPI/elevation behavior.
- [ ] CPU/latency/idle memory.
- [ ] Crash/restart of native bridge.
- [ ] Security/privacy review.

**Выход:** release candidate for explicitly supported app matrix.

## Stage 6 — Packaging & release

- [ ] Installer/update/clean uninstall.
- [ ] Autostart opt-in.
- [ ] Local data location and backup/export.
- [ ] Signed native binaries if distributing.
- [ ] App compatibility disclosure.
- [ ] User guide.

## Stage 7 — Future

- [ ] Optional local LLM for unseen continuations.
- [ ] Context dictionary with TTL and explicit opt-in.
- [ ] User-managed text replacements.
- [ ] Additional languages.
- [ ] Cross-device sync only if separately approved and privacy/patent review completed.
