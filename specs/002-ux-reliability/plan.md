# Implementation Plan: UX and reliability pass

**Feature ID**: `002-ux-reliability` | **Git Branch**: `main` | **Date**: 2026-11-16 | **Spec**: [spec.md](./spec.md) | **Audit**: [audit.md](./audit.md)

## Summary

Три релиза. 0.3.8 чинит потерю и заклинивание доставки и убирает шум, не меняя видимого формата. 0.4.0 добавляет видимость состояния и ускоряет доставку. 0.5.0 расширяет типы контента за настройками, выключенными по умолчанию там, где меняется вид записи.

## Technical Context

Без изменений относительно 001: TypeScript, Obsidian 1.13.1 API, Vitest, esbuild. Новых зависимостей нет. Схема настроек поднимается до v4 (0.3.8), v5 (0.4.0), v6 (0.5.0) через существующий `MIGRATIONS`.

## Constitution Check

Каждый пункт проверяется против INV-1..INV-8 из spec.md. Регрессионный тест пишется до правки (RED -> GREEN), как в 001.

## Изменения по модулям

### Release 0.3.8

| Модуль | Изменение | FR |
|---|---|---|
| `settings.ts` | v4: поле `botId: string \| null`; миграция 3->4 выводит `botId` из текущего токена, чтобы обновление не сбросило cursor у действующих пользователей. Хелпер `botIdOf(token)`. | FR-001 |
| `main.ts` | `reconnect(token)`: сравнить `botIdOf`, при отличии `cursor = undefined`; записать токен и `botId` одной операцией сохранения. `syncNow` - Notice по причине пропуска для `manual`. Дедуп Notice по ключу ошибки (Set, очищается при успехе и в `saveSettings`). Пауза таймера при `auth_required`. | FR-001, 005, 006, 011 |
| `settings-tab.ts` | Поле токена держит черновик в замыкании; Connect и Enter передают его в `plugin.reconnect(draft)`. `renderFilenameRow`: валидация перед сохранением, класс `vtb-invalid`. | FR-002, 009 |
| `sync/engine.ts` | `run` возвращает `SyncResult \| { skipped: reason }`. `lastSync` - поле движка; `persist` вызывается по правилу FR-007. Карта `sttAttempts: Map<string, number>`; при исчерпании - запись без транскрипта. | FR-003, 006, 007 |
| `transcription.ts` | Читать `Retry-After`; `errRateLimited(seconds)` с реальным значением. Экспорт `nextAllowedAt` не нужен - время хранит движок. | FR-004 |
| `telegram/bot-client.ts` | `status >= 500` -> `errNetwork()` в `call` и `fetchFile`. `parseUpdates`: одиночный `/start` -> привязка без сообщения. | FR-008, 010 |
| `i18n/en.ts`, `ru.ts` | `notice.nothingNew`, `notice.alreadyRunning`, `notice.offline`, `entry.transcriptionPending`. Удалить неиспользуемые ключи. | FR-003, 006 |

Риск FR-002: сейчас токен сохраняется при вводе, и кто-то мог привыкнуть не нажимать Connect. Смягчение: пока черновик отличается от применённого токена, под полем видна строка "Токен не применён, нажмите Connect".

Риск FR-008: вечный 5xx на одном файле заклинит проход. Смягчение: тот же счётчик попыток, что в FR-003, по `markerKey`; после 5 проходов - заглушка как сейчас.

### Release 0.4.0

| Модуль | Изменение | FR |
|---|---|---|
| `main.ts` | `registerDomEvent` для `visibilitychange` и `online`, троттлинг по `Date.now()`. Status bar, ribbon, две команды. Кликабельный Notice через `notice.messageEl` (`noticeEl` помечен deprecated в d.ts 1.13.1). | FR-020, 024, 025 |
| `sync/engine.ts` | `pass` в цикле: записать страницу -> `persist({cursor})` -> следующий `poll`; выход на пустой пачке или 10 страницах. `SyncResult.lastPath` для перехода из Notice. | FR-021, 025 |
| `telegram/bot-client.ts` | `TgMessage.chat` + `title, first_name, username`; `onBind(chatId, label)`. Ленивая `identity` через `getMe`. | FR-022, 023 |
| `settings.ts` | v5: `botName`, `boundChatLabel`, `notifications`, `showIndicator`. | FR-022..025 |
| `settings-tab.ts` | Блок статуса и онбординга первым элементом; `onReorder`; пустая новая строка роута; `AbstractInputSuggest` для пути; кнопка диагностики. | FR-026..028 |

Проверка FR-021 против INV-3: cursor двигается после каждой записанной страницы, а не после всех - это строже текущего поведения только по частоте записи; сбой на странице k оставляет cursor на k-1, страницы k.. перечитываются, дедуп по `tg_ids` их отсекает.

### Release 0.5.0

| Модуль | Изменение | FR |
|---|---|---|
| `telegram/types.ts` | `InboundMessage`: `mediaGroupId?`, `forward?: { label, url? }`. BREAKING-коммит по правилу в шапке файла. | FR-040, 041 |
| `telegram/bot-client.ts` | Чтение `media_group_id`, `forward_origin`, `location`, `venue`, `contact`, `poll`, `sticker`, `dice`; чистая функция `describeService(m)` -> текст. | FR-040..042 |
| `sync/engine.ts` | Группировка по `mediaGroupId` внутри группы назначения перед `toEntry`. | FR-040 |
| `vault/writer.ts` | `NoteEntry.keys: string[]` (старое `key` остаётся как `keys[0]` для совместимости тестов); `applyEntries` фильтрует по любому ключу. | FR-040 |
| `sync/render.ts` | `applyTemplate`: `{time:FMT}`, `{date:FMT}`, `{source}`; `RenderContext` получает форматтер. | FR-041, 043 |
| `vault/frontmatter.ts` | `writeSyncedIds(…, tag)` - тег параметром вместо константы. | FR-044 |
| `transcription.ts` | Поле `language` в multipart, если задано. | FR-045 |

Риск FR-040: частичный альбом (часть ключей уже записана вторым устройством). Решение в spec: дописать только недостающие вложения отдельной записью, а не пытаться вставить их внутрь существующей - тело заметки не переписывается (INV-1, INV-6).

## Порядок

Фаза S (симулятор и golden-fixtures) идёт первой и до любых правок `src/`: fixtures должны быть сняты с кода 0.3.7. Затем фазы 0, 1, 2, 3 из tasks.md. Каждая фаза самодостаточна и может быть выпущена отдельно: 0.3.8 (фаза 1), 0.4.0 (фаза 2), 0.5.0 (фаза 3). Версии и теги ставит человек.

## Стратегия тестирования: ручная проверка заменена симуляцией

Цель: агент доказывает каждое требование командой `npm test`, без Obsidian, телефона и живого Telegram. Для этого в фазе S строятся четыре вещи в `tests/sim/` (только тестовый код, в бандл не попадает).

### Симулятор Bot API - `tests/sim/fake-telegram.ts`

Подключается через `vi.mock('obsidian')` как реализация `requestUrl`, разбирает URL `https://api.telegram.org/bot<token>/<method>` и `/file/bot<token>/<path>`. Обязан соблюдать:

1. У каждого бота (токена) своя очередь и свой ряд `update_id`, стартовое значение задаётся в тесте.
2. `getUpdates(offset)`: все обновления с `update_id < offset` удаляются навсегда; возвращаются оставшиеся, не более `limit`. Без `offset` - все неподтверждённые. Повторный вызов без нового offset возвращает то же самое.
3. Неизвестный или отозванный токен - 401. `revoke(token)` доступен тесту.
4. `getFile` - `file_path`; для файла больше 20 МБ - 400 `file is too big`.
5. Инъекция сбоев по методу и номеру вызова: 429 с `retry_after`, 409, 5xx, transport reject, задержка через deferred.
6. Журнал всех вызовов (метод, токен, offset) для проверок.
7. Билдеры: `text`, `photo`, `voice`, `album`, `forwarded`, `location`, `contact`, `poll`, `sticker`, `command('/start')`, `fromChat(id)`.

### In-memory vault - `tests/sim/fake-vault.ts`

Минимальный `App`: `vault.getAbstractFileByPath/create/createBinary/createFolder/process/cachedRead/readBinary`, `metadataCache.getFirstLinkpathDest`, `fileManager.getAvailablePathForAttachment`. `process` выполняет колбэк над актуальным содержимым. Методы тестов: `snapshot()`, `copyTo(other)` (имитация синка vault), `writeCount(path)`.

### Симулятор STT - `tests/sim/fake-stt.ts`

Реализует `Transcriber`: очередь ответов (текст, 429 с `Retry-After`, 5xx, 401), счётчик вызовов.

### Устройство - `tests/sim/device.ts`

Собирает настоящие `BotClient`, `SyncEngine`, `VaultNoteWriter`, `VaultAttachmentStore` поверх трёх симуляторов. Хранит `settings`, считает вызовы `saveData`, собирает Notice в массив, управляется fake timers. `tick(n)` выполняет n проходов по таймеру, `manualSync()`, `resume()`, `setToken()`, `restart()` (новые экземпляры клиента и движка на тех же настройках и vault). Два `Device` на одном `FakeTelegram` дают сценарий двух устройств.

Чтобы уведомления, пауза и resume были тестируемы без Obsidian, логика из `main.ts` выносится в чистые модули (поведение то же): `src/app/notice-gate.ts` (дедуп и режим уведомлений), `src/app/scheduler.ts` (интервал, пауза при `auth_required`, троттлинг resume, часы инъецируются), `src/app/status-model.ts` (модель блока статуса, шагов онбординга, диагностики - чистые функции от настроек и состояния). `main.ts` и `settings-tab.ts` остаются тонкой проводкой.

### Golden-fixtures - `tests/fixtures/v0.3.7/`

Снимаются скриптом `tests/sim/make-golden.test.ts` (режим записи по переменной `GOLDEN_WRITE=1`) с неизменённого кода в задаче S05 и коммитятся. Корпус: текст, многострочный текст, форматирование, роут с датой, фото с подписью, голосовое с транскриптом, заглушка больше 20 МБ, три стиля блока, seed из шаблона daily note, заметка с чужим frontmatter. Плюс `data-0.3.7.json` - настройки схемы v3. Тест `tests/golden.test.ts` после каждой фазы требует: при настройках по умолчанию новый код даёт побайтно те же заметки; повторная обработка той же пачки не меняет ни байта; миграция `data-0.3.7.json` сохраняет все старые поля и cursor.

### Smoke загрузки плагина - `tests/plugin-boot.test.ts`

Расширенный stub (`tests/stubs/obsidian.ts`): `Plugin` с `loadData/saveData/addCommand/addSettingTab/registerInterval/registerDomEvent/addStatusBarItem/addRibbonIcon`, записывающий `Setting` с цепочечными методами, `Notice`, собирающий сообщения. Тест создаёт плагин, вызывает `onload`, `getSettingDefinitions()`, прогоняет каждый `render` и `visible` на записывающем `Setting`, вызывает `onunload`. Ловит исключения в проводке и вкладке настроек для трёх состояний: без токена, подключён без привязки, подключён и привязан.

### Чем закрыта каждая бывшая ручная проверка

| Раньше руками | Теперь автоматически |
|---|---|
| Смена токена A -> B на живых ботах | `sim/token-switch.test.ts`: два бота с разными рядами `update_id`, сообщение в очереди B доезжает; перевыпуск токена того же бота не сбрасывает cursor |
| STT с исчерпанной квотой | `sim/stt-quota.test.ts`: вечный 429, текст после голосового записан не позже 3-го прохода, число вызовов STT ограничено |
| Телефон: свернуть, отправить, развернуть | `scheduler.test.ts` (троттлинг, пауза) + `sim/resume.test.ts`: `resume()` даёт запись без ожидания интервала |
| Два устройства, 10 сообщений подряд | `sim/two-devices.test.ts`: после прохода A любой `getUpdates` от B пуст; при синке vault до прохода B и после него дублей нет; суммарно каждое сообщение в заметке ровно один раз |
| `git status` после часа простоя | `sim/idle-churn.test.ts`: 120 пустых проходов, `saveData` вызван 0 раз |
| Обновление с 0.3.7 на реальном vault | `golden.test.ts` |
| Отозванный токен не спамит | `sim/revoked-token.test.ts`: 20 проходов, 1 Notice, запросы прекратились, после нового токена возобновились |
| 502 на файле не оставляет заглушку | `sim/attachment-5xx.test.ts` |
| Вкладка настроек открывается | `plugin-boot.test.ts` + `status-model.test.ts` |
| Плагин работает на мобильном (нет Node API) | уже есть: ESLint `no-restricted-imports` и проверка в `esbuild.config.mjs`, обе входят в `npm run build` |

### Что симуляция не доказывает

Три вещи остаются за человеком и не блокируют агента: как вкладка настроек и status bar выглядят в реальном Obsidian (вёрстка, тема, телефон), поведение `visibilitychange` в конкретной мобильной сборке, и настоящий Telegram. Это одна необязательная проверка на 5 минут перед публикацией тега: открыть настройки, отправить боту текст и фото, свернуть и развернуть приложение. Агент описывает её в `RELEASE-NOTES-DRAFT.md`, но не ждёт её результата.
