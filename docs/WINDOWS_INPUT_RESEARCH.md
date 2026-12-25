# Windows Input Research

**Дата проверки источников:** 2026-12-17. Это техническая оценка по публичной документации Microsoft, не гарантия совместимости с каждой версией Windows и приложением.

## 1. Главный вывод

Для глобальной системы автодополнения нужно различать получение события физической клавиши и получение реального текста из активного контрола. События клавиатуры дают scan/virtual-key information; для Unicode-текста нужно учитывать раскладку, dead keys, IME, composition, paste, диктовку, selection и изменения в самом приложении.

**Не начинать с предположения, что один глобальный hook обеспечивает текстовый контекст.** Сначала провести spike с Raw Input + UI Automation и отдельно оценить TSF.

## 2. Raw Input — первый кандидат для аппаратных событий

Microsoft описывает Raw Input как отдельную модель, где приложение регистрирует нужные устройства и получает `WM_INPUT`. Можно получать сообщения в фоне через `RIDEV_INPUTSINK`; `WM_INPUT` различает foreground и background input.

Преимущества:
- события приходят от HID устройства;
- поддерживается регистрация клавиатуры;
- можно получать события, когда наше окно не foreground;
- не требуется глобальный low-level callback в каждом событии.

Ограничения:
- Raw Input сообщает аппаратные данные, а не готовую строку из активного текстового поля;
- требуется собственный message loop;
- в одном процессе только одно окно на класс raw input device может быть зарегистрировано; не регистрировать Raw Input из случайной общей библиотеки;
- нужно учитывать несколько устройств, injected input, экранную клавиатуру и иные источники, которые не обязаны вести себя как обычная физическая клавиатура.

**Проектное решение для spike:** отдельный native input process с HWND/message loop; register keyboard TLC (`UsagePage=0x01`, `Usage=0x06`), включить `RIDEV_INPUTSINK`, отслеживать foreground process и оценить поведение при переключении окон.

## 3. WH_KEYBOARD_LL / LowLevelKeyboardProc

Microsoft указывает, что callback вызывается перед помещением события в очередь ввода потока. Он должен выполняться быстрее `LowLevelHooksTimeout`; если callback зависает, начиная с Windows 7 hook может быть молча удалён. Microsoft советует держать callback на выделенном потоке, быстро передавать работу worker thread; в большинстве случаев рекомендует рассмотреть Raw Input.

Следствия:
- не запускать prediction, DB-запросы, IPC wait или UI обновление в callback;
- если hook используется как резервный источник, callback только копирует минимальные key event данные в неблокирующую очередь и сразу вызывает `CallNextHookEx`;
- нужен watchdog/проверка факта жизни интеграции;
- не блокировать системные сочетания клавиш.

Hook не решает задачу реального текста поля и не должен превращаться в запись клавиатурной истории.

## 4. Unicode, раскладки, dead keys и IME

`ToUnicodeEx` переводит virtual key + keyboard state с учётом input locale/layout. Но Microsoft отмечает побочные эффекты: функция изменяет состояние системного keyboard buffer, затрагивая dead keys, ligatures и Alt+numpad. Новые версии поддерживают флаг, который предотвращает изменение keyboard state, однако конкретный сценарий всё равно нужно проверить.

Риски:
- русская/английская раскладка;
- Shift, Caps Lock, AltGr;
- dead keys и сочетания диакритики;
- IME composition и языки с input method;
- surrogate pairs и несколько Unicode code units на одно событие;
- экранная клавиатура, диктовка, paste и программное изменение текста.

Не считать `ToUnicodeEx` универсальным способом узнать фактически вставленный текст. Использовать его как ограниченный translator для тестируемых обычных клавиатурных сценариев.

## 5. UI Automation: text и caret

`IUIAutomationTextPattern2::GetCaretRange` возвращает zero-length range в позиции caret, если текстовый control предоставляет TextPattern2. API позволяет получать bounding rectangle caret и текст рядом с caret. Но поддержка зависит от конкретного UI Automation provider приложения.

Использование:
- проверить control patterns для активного окна;
- при наличии TextPattern/TextPattern2 читать небольшой контекст вокруг caret;
- получать позицию caret для inline overlay;
- проверять свойства control, включая password/sensitive state, прежде чем учить/показывать подсказку.

Ограничения:
- не все controls предоставляют TextPattern2;
- некоторые custom-rendered поля, игры, canvas, remote desktops и специализированные приложения могут не раскрывать нужный текст;
- UIA вызовы не выполнять в hook callback;
- при `isActive=false` не считать caret range надёжной активной позицией.

Для fallback проверять Win32 focus/caret APIs, но каждую стратегию валидировать отдельно.

## 6. Text Services Framework (TSF)

Microsoft описывает TSF как extensible framework для advanced text input и natural-language services. TSF text service может получать и изменять текст в TSF-enabled applications независимо от конкретного приложения. Архитектурно text service — COM in-process server, регистрируемый в TSF; коммуникацию посредничает TSF Manager.

Преимущества:
- ближе к штатному текстовому контуру Windows;
- text service может работать с текстовыми потоками приложений, которые поддерживают TSF;
- подходит для composition, input processors, multilingual text input и candidate UI.

Сложности:
- нужен COM/C++ уровень и lifecycle TSF service;
- нужно разобраться с registration, x86/x64, installer/signing и безопасным удалением;
- доступность ограничена TSF-enabled applications;
- нельзя считать TSF гарантированным для всех legacy/custom controls.

**Рекомендация:** сделать TSF feasibility spike отдельно от первого Python прототипа. Не устанавливать service в систему до отдельного согласования.

## 7. Вставка: SendInput и альтернативы

`SendInput` вставляет INPUT events последовательно, но ограничен UIPI: приложение может вводить события только в приложения с равным или меньшим integrity level. В случае UIPI failure возвращаемое значение/ошибка не обязаны однозначно сообщить, что причиной была UIPI.

Проектные последствия:
- не пытаться обходить UIPI;
- обычный пользовательский процесс не должен вводить текст в elevated process;
- не запускать всё приложение как admin для «совместимости»;
- протестировать Unicode injection, IME, focus change и held modifiers;
- Clipboard fallback — только после решения, как сохранять/восстанавливать исходное содержимое и форматы clipboard. Не портить clipboard пользователя.
- TSF commit / UI Automation ValuePattern / SendInput — разные adapters с capability checks; не смешивать их.

## 8. Рекомендуемая матрица прототипирования

| Spike | Что проверяем | Критерий успеха |
|---|---|---|
| S1 Raw Input | background input, device registration, foreground app mapping | события физической клавиатуры доходят стабильно без задержки и без вмешательства в ввод |
| S2 Text translation | EN/RU, Shift, AltGr, dead keys, keyboard layout changes | символы корректны в оговорённом наборе сценариев; неопределённые сценарии явно распознаны |
| S3 UIA text | TextPattern, TextPattern2, GetCaretRange | короткий контекст и caret range извлекаются там, где провайдер это поддерживает |
| S4 Injection | SendInput Unicode, UIA, clipboard fallback | точная вставка/отмена, не повреждает clipboard, соблюдает UIPI |
| S5 TSF | минимальный C++ TSF text service sample | зарегистрированный тестовый service работает с TSF-enabled test controls и корректно удаляется |
| S6 Privacy | password detection / app block list | чувствительные поля не учатся и не показывают предложения |

## 9. Предварительный выбор

- Короткий срок: Raw Input + UIA + ограниченный injector, как отдельный native bridge.
- Системный long-term маршрут: TSF service, если spike докажет приемлемую поддержку и стоимость.
- WH_KEYBOARD_LL: fallback/diagnostic option, а не основа архитектуры.
- Python hook libraries: только для лабораторного сравнения, не как архитектурное решение.

## 10. Официальные источники Microsoft

- Raw Input overview: https://learn.microsoft.com/en-us/windows/win32/inputdev/about-raw-input
- RegisterRawInputDevices: https://learn.microsoft.com/en-us/windows/desktop/api/winuser/nf-winuser-registerrawinputdevices
- WM_INPUT: https://learn.microsoft.com/en-us/windows/desktop/inputdev/wm-input
- LowLevelKeyboardProc: https://learn.microsoft.com/en-us/windows/win32/winmsg/lowlevelkeyboardproc
- ToUnicodeEx: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-tounicodeex
- UI Automation TextPattern2: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationclient/nn-uiautomationclient-iuiautomationtextpattern2
- GetCaretRange: https://learn.microsoft.com/en-us/windows/win32/api/uiautomationclient/nf-uiautomationclient-iuiautomationtextpattern2-getcaretrange
- Text Services Framework overview: https://learn.microsoft.com/en-us/windows/desktop/TSF/text-services-framework
- Why use TSF: https://learn.microsoft.com/en-us/windows/win32/tsf/why-use-text-services-framework
- TSF architecture: https://learn.microsoft.com/en-us/windows/win32/tsf/architecture
- SendInput: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput

## 11. Ограничения исследования

Документы описывают API-контракты. Реальная совместимость определяется конкретными приложениями, версиями Windows, providers, integrity levels, keyboard layouts и IME. Spike должен быть выполнен на фактической машине и в согласованной матрице приложений.
