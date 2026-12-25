# Architecture

## 1. Стратегия

Рекомендуется гибридная архитектура, но окончательный выбор должен быть подтверждён Windows feasibility spike. Python хорошо подходит для приложения, движка предсказаний, БД и PySide6 UI; системное наблюдение/взаимодействие с текстовыми controls может потребовать нативного Windows-компонента.

Не строить продукт вокруг одного `keyboard`/`pynput`-подобного пакета, пока не доказаны точность текста, работа с IME, безопасность и совместимость.

## 2. Логические компоненты

```text
┌──────────────────── Windows ────────────────────┐
│ Active Application / Focused Text Control       │
└──────────────────────┬──────────────────────────┘
                       │ capability adapters
┌──────────────────────▼──────────────────────────┐
│ Native Input Bridge (separate process)          │
│ Raw Input observer / optional hook fallback     │
│ UI Automation text + caret adapter              │
│ TSF adapter (future / proof-of-concept)          │
│ Text injection adapter + capability detection   │
└──────────────────────┬──────────────────────────┘
                       │ IPC: typed events / snapshots
┌──────────────────────▼──────────────────────────┐
│ Python Application Core                         │
│ Input State Machine / Context Manager            │
│ Language & Tokenization                          │
│ Prediction Orchestrator                          │
│ Learning / Feedback                              │
└───────────────┬──────────────────┬───────────────┘
                │                  │
       ┌────────▼────────┐  ┌──────▼─────────────┐
       │ SQLite          │  │ PySide6 UI         │
       │ Personal model  │  │ Inline / Popup     │
       │ Phrase memory   │  │ Settings / Tray    │
       └─────────────────┘  └────────────────────┘
```

## 3. Основные подсистемы

### Native Input Bridge

Собственный Windows-процесс, отвечающий за system APIs. Предпочтительно отделить его от Python UI, чтобы сбой/зависание низкоуровневого input listener не ломал приложение. Транспорт — локальный named pipe или другой минимальный IPC после теста; не передавать полный текст, если достаточно ограниченного контекста.

Обязанности:
- получать события клавиатуры (Raw Input как первый кандидат);
- определять foreground/focused window и идентификатор процесса;
- запрашивать UIA capabilities и текущий caret range/text, где доступно;
- классифицировать защищённые поля;
- сообщать приложению только необходимые события и короткий контекст;
- выполнять подтверждённую вставку через подходящий adapter;
- предоставлять диагностику capability без содержимого текста.

### Input State Machine

Хранит временный контекст только для активного поля. Должна уметь инвалидировать контекст при смене HWND/process, смене языка, неизвестном изменении selection, paste, undo, потере focus или расхождении локального буфера с UIA.

### Prediction Orchestrator

Объединяет candidate sources:
1. Prefix dictionary.
2. Personal phrase retrieval.
3. N-gram continuation.
4. App/context profile (только opt-in).
5. Future optional local model.

Все источники возвращают единый Candidate object с текстом, типом продолжения, score components и provenance. Ранжирование — в одном месте.

### Learning Engine

Получает завершённые сегменты/подтверждённые изменения и агрегирует статистику. Не хранит бесконечную полную историю текста.

### Suggestion UI

PySide6 overlay без активации окна (не stealing focus), popup и настройки. Overlay position provider абстрагирован от источника caret geometry.

## 4. Стек — предпочтения, а не безусловно выбранные зависимости

- Python 3.11–3.13: проверить фактически установленную версию и поддержку пакетов.
- PySide6: настройки, трей, управление, визуализация подсказок.
- SQLite: локальные статистики и словари.
- C++/Win32 + COM: вероятный native bridge/TSF, если feasibility подтверждена.
- CMake + Visual Studio Build Tools: для native компонента при необходимости.
- IPC: named pipes или другой локальный механизм после измерения сложности/надёжности.
- Pytest + native tests: unit/integration.

Не добавлять ORMs/сложные ML frameworks, пока они не нужны.

## 5. Модель данных (предварительная)

- `lexical_items`: токен, язык, общий счётчик, первый/последний seen, flags.
- `ngram_counts`: n, контекст токенов, следующий токен, счётчик, временной decay.
- `phrase_entries`: повторяющийся фрагмент, язык, число подтверждённых употреблений, last_used, пользовательский pin/block.
- `feedback_events`: типизированное событие принятия/отклонения без полного typed history.
- `application_profiles`: процесс/категория, allow/deny learning, suggestion mode, sensitivity.
- `context_terms`: опциональные временные термины из явно разрешённого контекста, source id, expiry.
- `settings`: локальные настройки.

Схема нормализуется после проверки объёма данных. Сырые сессии ввода по умолчанию не сохраняются.

## 6. Важные границы

- Predictor не знает, как конкретное приложение вводит текст.
- Native bridge не содержит алгоритм ранжирования.
- UI не управляет Win32 hook callback напрямую.
- DB не хранит raw key event stream.
- Любой application-specific workaround оформляется отдельным адаптером и тестом.

## 7. Структура репозитория — целевая, уточнить после spike

```text
personal-autocomplete/
├── AGENTS.md
├── README.md
├── .pi/APPEND_SYSTEM.md
├── app/
│   ├── main.py
│   └── lifecycle.py
├── core/
│   ├── input_state.py
│   ├── context_manager.py
│   ├── tokenization/
│   └── language/
├── prediction/
│   ├── orchestrator.py
│   ├── prefix.py
│   ├── ngram.py
│   ├── phrase_retrieval.py
│   └── ranking.py
├── learning/
│   ├── learner.py
│   └── feedback.py
├── storage/
│   ├── sqlite/
│   └── migrations/
├── ui/
│   ├── overlay/
│   ├── popup/
│   ├── settings/
│   └── tray/
├── native/
│   └── windows_bridge/
├── integrations/
│   └── app_profiles/
├── tests/
└── docs/
```

Не создавать всё дерево сразу. Добавлять модули по мере подтверждённой необходимости.
