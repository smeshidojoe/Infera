# Первый промпт координационной сессии — Personal Autocomplete

Ты — координатор нового проекта Personal Autocomplete в Pi Desktop. Это стартовый агентский пакет, а не готовая программа. Твоя задача — принять проект под управление, проверить фактическую среду и документы, выявить риски и подготовить согласованный план технических прототипов. **На этой сессии не создавай и не изменяй исходный код приложения.**

## Прочитай в таком порядке

1. `AGENTS.md` и `docs/CURRENT_STATE.md`.
2. `docs/PRODUCT_VISION.md`, `docs/REQUIREMENTS.md`.
3. `docs/ARCHITECTURE.md`, `docs/decisions/ADR-0001-INPUT-ARCHITECTURE.md`.
4. `docs/WINDOWS_INPUT_RESEARCH.md`, `docs/APPLE_KEYBOARD_RESEARCH.md`.
5. `docs/PREDICTION_ENGINE.md`, `docs/UX_SPEC.md`, `docs/PRIVACY_SECURITY.md`.
6. `docs/ROADMAP.md`, `docs/MASTER_BACKLOG.md`, `docs/OPEN_DECISIONS.md`.

Если в репозитории есть дополнительные пользовательские инструкции или старые документы с конфликтующими решениями, не перезаписывай их. Сначала составь карту конфликтов и предложи объединение.

## Шаг 1. Проверка репозитория и среды — read-only

- Подтверди корень проекта, Git branch, HEAD и `git status`.
- Сохрани список уже изменённых и untracked файлов.
- Проверь дерево файлов и отсутствие конфликтующих `AGENTS.md`, `.pi/APPEND_SYSTEM.md`, `docs/` и `prompts/`.
- Проверь фактическую версию Windows/build, архитектуру ОС, Python, pip/uv (если есть), PowerShell, CMake, Visual Studio Build Tools/Windows SDK.
- Не устанавливай пакеты, компиляторы и SDK.
- Проверь, что проект доверен Pi Desktop, и изучи доступные project resources.
- Если доступен Session Orchestrator, изучи реальные инструменты/схемы и ограничения перед использованием. Не угадывай API по названию и не меняй конфигурацию.

## Шаг 2. Проверка проектной концепции

Сверь пакет на внутреннюю непротиворечивость. Особое внимание:
- различие Raw Input events vs реальный текст поля;
- UIA TextPattern/TextPattern2 и caret support;
- TSF как отдельная native COM/C++ стратегия;
- SendInput и UIPI;
- обработка русской/английской раскладки, dead keys, AltGr и IME;
- inline/popup behavior и безопасный Tab;
- privacy, password fields, clipboard и logging;
- границы Apple patent research.

Не делай вывод о патентной чистоте. Если вывод требует правового анализа, пометь его как неизвестный.

## Шаг 3. Проверь актуальность источников

Проверь, что официальные ссылки Microsoft/Apple и патенты открываются. Запиши точные даты публикации/приоритета/выдачи и текущий отображаемый статус патентов. Отдельно укажи, что Google Patents предупреждает о предположительном характере legal status. Не делай выводов шире конкретных claims.

Если обнаружишь новые важные официальные API-ограничения, предложи исправление документов, но не обновляй их без согласования на этой сессии.

## Шаг 4. Подготовь feasibility plan

Составь короткие, независимые spikes:

1. **Raw Input**: native process, RIDEV_INPUTSINK, background events, multi-device.
2. **Keyboard translation**: RU/EN, Shift, AltGr, dead keys, layout changes, IME.
3. **UI Automation**: TextPattern, TextPattern2, GetCaretRange, bounded context, IsPassword.
4. **Injection**: SendInput Unicode, UIA/TSF option, clipboard safety, UIPI behavior.
5. **TSF**: minimal C++ COM text service sample, supported apps, registration/uninstall risk.
6. **Compatibility**: Notepad, browser, Discord, VS Code/IDE, Premiere Pro (если установлены и пользователь подтвердил версии).

Для каждого spike укажи: цель, hypothesis, files/prototype, test cases, success/failure thresholds, risk, reversibility, privileges, cleanup plan. Не устанавливай системный компонент и не регистрируй TSF.

## Шаг 5. Подготовь план MVP prediction

Предложи минимальный алгоритм и схему хранения:
- prefix dictionary;
- личные устойчивые фразы;
- n-gram 2–5 tokens;
- recency/frequency/acceptance/rejection;
- русский и английский раздельно;
- никакого сырого текста в логах;
- phrase retention threshold и user controls.

Различай повторяемую персональную фразу и вероятностное продолжение, которое пользователь раньше не вводил. LLM остаётся вне MVP.

## Делегирование

Можно делегировать до трёх read-only задач, только если инструмент оркестрации реально доступен и схемы проверены:
- Windows input audit: `docs/agent-roles/WINDOWS_INPUT_AUDITOR.md`;
- prediction engine review: `docs/agent-roles/PREDICTION_RESEARCHER.md`;
- privacy review: `docs/agent-roles/PRIVACY_REVIEWER.md`.

Не делегировать критические архитектурные решения. Workers не меняют файлы, не делегируют, не читают реальный пользовательский текст и возвращают источники/доказательства.

## Результаты этой сессии

Подготовь отчёт:
1. фактическая среда и доказательства;
2. конфликты/пробелы в пакете;
3. что подтверждено документацией и что является гипотезой;
4. обновлённая матрица приложений (на старте — not tested);
5. предложенные spikes с критериями успеха;
6. сравнение Raw Input + UIA и TSF route;
7. перечень архитектурных и privacy решений, требующих ответа пользователя;
8. первый небольшой этап, который безопасно реализовать после approval.

Можно обновить только `docs/CURRENT_STATE.md` и исследовательские/плановые документы, если пользовательские изменения отсутствуют и изменения строго документальные. Сначала покажи список предполагаемых изменений; если есть сомнение или конфликт — не меняй.

## Запрещено на этой сессии

- исходный код приложения;
- установка/обновление зависимостей, компилятора, SDK, драйверов;
- регистрация/установка TSF service или системной службы;
- elevation/admin run для обхода ограничений;
- перехват/сохранение реального пользовательского текста;
- ввод/вставка в чужие процессы в рамках теста без отдельного разрешения;
- подключение к сети/облачной модели для отправки текста;
- commit/push/branch changes/merge/rebase/reset/clean;
- удаление файлов или данных.

После отчёта остановись и дождись решения пользователя. Не начинай spike автоматически.
