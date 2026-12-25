# Open Decisions

These items require discussion/approval. Do not silently choose a final answer.

| ID | Question | Initial recommendation | Why it remains open |
|---|---|---|---|
| OD-001 | Product name | Keep Personal Autocomplete as working title | Branding not chosen |
| OD-002 | Minimum Windows version | Start with user's actual Windows 10/11 build, then define supported versions | Need environment audit and API tests |
| OD-003 | Core input path | Raw Input + UIA native bridge for first PoC; TSF evaluated in parallel | Must validate actual target apps |
| OD-004 | TSF implementation timing | Native C++ sample only during spike; no system install before approval | COM/installer complexity |
| OD-005 | Primary acceptance key | Tab default, configurable | Conflicts with editors and form navigation |
| OD-006 | Phrase storage threshold | Store only repeated fragments after configurable threshold; pin manually | Privacy vs recall trade-off |
| OD-007 | Retention | N-gram aggregates long-lived; contextual terms expire; phrase deletion user-controlled | Need privacy preference |
| OD-008 | App profiles | Global default with explicit exclusions; unknown controls fail closed for learning | Coverage vs privacy |
| OD-009 | Context dictionary | P2, opt-in, local-only, source allowlist and TTL | Requires UIA/provider feasibility and privacy review |
| OD-010 | LLM | No LLM in MVP; optional local backend later | Hardware/latency/quality trade-off |
| OD-011 | Data encryption | Decide after storage threat model; do not claim encryption prematurely | SQLCipher/DPAPI complexity |
| OD-012 | Text Replacement | P2 separate deterministic feature | Scope control |
| OD-013 | Sync | Not in MVP | Cloud/privacy/patent review |
| OD-014 | Language support | RU/EN first | Tokenizer and IME testing |
| OD-015 | Distribution | Portable app first vs installer/TSF registration | Depends on native architecture |

## Decisions made in conversation

- Scope: target everywhere across Windows applications, subject to explicit compatibility limits.
- Learning: whole sentences and contextual continuations, not just single words.
- UI: both inline and popup.
- Prediction blend: personal repeated phrases first plus contextually plausible continuations not previously typed.
- Default acceptance: Tab, but only while a suggestion is active.
- Initial processing: local; no cloud dependency.
