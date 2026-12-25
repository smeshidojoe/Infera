# ADR-0001 — Windows Input Architecture

**Status:** Proposed; must be approved after Stage 1 spikes.

## Context

The product needs to work across unrelated Windows applications. Keyboard events, actual text, caret position and insertion are different capabilities. A simple global keyboard hook cannot guarantee access to real field text or caret location. UI Automation is provider-dependent; TSF is deeper but requires native COM/C++ integration.

## Options

### A. Python-only global keyboard hook

Pros: fast prototype, low setup.

Cons: callback timing risk, no reliable current text buffer, difficult IME/dead-key handling, hard to know caret/selection and paste changes, not sufficient for a robust global product.

**Disposition:** not selected as product architecture. May be used only as a temporary laboratory comparison.

### B. Native Raw Input + UI Automation + injector bridge

Pros: separates physical event observation from text/caret access; can receive keyboard events in background; UIA may expose text and caret; a native process can manage message loop and Win32 APIs.

Cons: Raw Input is not text; UIA provider support varies; injection has limits; many special cases.

**Disposition:** recommended first implementation candidate after spike.

### C. TSF text service

Pros: system text-input framework designed to provide text services to TSF-enabled applications; can interact with text providers without application-specific code.

Cons: C++/COM in-process service, registration/installer/bitness/signing, only TSF-enabled apps, significant native complexity.

**Disposition:** evaluate as long-term or complementary route; do not install/register before approval.

## Proposed direction

Build a separate native Windows bridge and Python/PySide6 application core. Prove Raw Input + UIA + injection in a small set of real apps. In parallel, inspect a minimal TSF sample and estimate coverage. The user approves the post-spike architecture before implementation expands.

## Consequences

- Do not promise universal compatibility.
- Maintain capability flags and app compatibility registry.
- Keep predictor engine independent from Windows input APIs.
- All native integration has dedicated tests and review.
- Future TSF adapter can be added without changing prediction and storage layers.

## Required evidence before acceptance

- Raw Input tests, including background capture.
- RU/EN layout translation tests.
- UIA caret/text results for target apps.
- Password field suppression.
- SendInput/UIA/clipboard injection tests, including UIPI behavior.
- TSF feasibility report.
- Measured impact on normal keyboard latency.
