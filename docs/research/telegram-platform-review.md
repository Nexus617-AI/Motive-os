# Telegram Platform Review для SI-AI

- **Дата проверки:** 2026-12-04
- **Автор:** ИИ-архитектор (Claude), Фаза 0
- **Статус:** исследование для решения; не является утверждённой архитектурой
- **Принцип:** официальная документация Telegram важнее блогов, README библиотек и памяти модели. Каждое существенное утверждение снабжено источником и степенью уверенности.

Обозначения уверенности:
- **[V]** — прочитано дословно на официальной странице в день проверки.
- **[S]** — получено из машинного пересказа длинной официальной страницы (страница обрезалась при чтении). Факт вероятен, но формулировку надо сверить перед реализацией.
- **ПРОВЕРИТЬ** — не подтверждено или противоречиво.

---

## 1. Источники и их версии на дату проверки

| Источник | URL | Что зафиксировано |
|---|---|---|
| Bot API changelog | https://core.telegram.org/bots/api-changelog | Последняя версия — **Bot API 10.5, 22.11.2026** [V] |
| Bot API reference | https://core.telegram.org/bots/api | Соответствует 10.5 [V] |
| Mini Apps | https://core.telegram.org/bots/webapps | Последняя запись в разделе «Recent changes» — **Bot API 10.1, 11.06.2026** [V] |
| Bot Features | https://core.telegram.org/bots/features | Без даты; описывает drafts, rich, ephemeral, guest, managed bots, topics [V] |
| Connected Business Bots | https://core.telegram.org/api/bots/connected-business-bots | Premium не нужен; один business-бот на аккаунт [V] |
| Bot FAQ | https://core.telegram.org/bots/faq | Лимиты сообщений и файлов, privacy mode [V] |
| Stars / digital goods | https://core.telegram.org/bots/payments-stars | Digital goods только в XTR [V] |
| Physical goods payments | https://core.telegram.org/bots/payments | Сторонние провайдеры только для физических товаров [V] |
| Bot Developer Terms | https://telegram.org/tos/bot-developers | Даты редакции на странице нет [V] |
| Mini App Terms | https://telegram.org/tos/mini-apps | Даты редакции нет [V] |
| Standard Bot Privacy Policy | https://telegram.org/privacy-tpa | Даты редакции нет [V] |
| Telegram API Terms (MTProto) | https://core.telegram.org/api/terms | Даты редакции нет [V] |
| Obtaining api_id | https://core.telegram.org/api/obtaining_api_id | Предупреждение о наблюдении за неофициальными клиентами [V] |

Снимок в мастер-промпте (10.5 от 22.11.2026; 10.4 от 09.11.2026; Mini Apps до 10.1 от 11.06.2026) **подтверждён**. Более новых версий на 04.12.2026 нет.

---

## 2. Хронология Bot API 9.0 → 10.5 (что важно для SI-AI)

| Версия | Дата | Существенное для SI-AI |
|---|---|---|
| 9.0 | 2025-04-11 | `BusinessBotRights` (вместо `can_reply`); Mini Apps: **DeviceStorage**, **SecureStorage** [V] |
| 9.1 | 2025-07-03 | Checklists (`sendChecklist`, только от имени business-аккаунта [S]); Mini App `hideKeyboard` [V] |
| 9.2 | 2025-08-15 | Direct messages в каналах, suggested posts — для SI-AI не нужно [V] |
| 9.3 | 2025-12-31 | **Topics в личных чатах** (`message_thread_id` в private); **`sendMessageDraft`** (стриминг) [V] |
| 9.4 | 2026-02-09 | `createForumTopic` в личных чатах; настройка запрета пользователям создавать/удалять темы; стили кнопок [V] |
| 9.5 | 2026-03-01 | `sendMessageDraft` доступен **всем** ботам; сущность `date_time` [V] |
| 9.6 | 2026-04-03 | Managed bots; Mini App `requestChat`; квизы с несколькими ответами [V] |
| 10.0 | 2026-05-08 | **Guest mode**; Business-боты **без Premium**; bot-to-bot; пустой текст в draft («Thinking…») [V] |
| 10.1 | 2026-06-11 | **Rich Messages** (`sendRichMessage`, `sendRichMessageDraft`); join-request queries [V] |
| 10.2 | 2026-07-14 | **Ephemeral messages**; `BotSubscriptionUpdated`; **Mini App origin hardening** (с 20.07.2026 методы Mini App запрещены с чужих origin) [V] |
| 10.3 | 2026-08-24 | Draft: `can_stop`, `keep_on_stop`; апдейт `stopped_message_generation`; кнопки в rich-сообщениях; `DisabledButton` [V] |
| 10.4 | 2026-11-09 | **HTML Widgets** (`sendWidget`, `sendSharedWidget`, `WidgetQuery`); ephemeral-ответы на callback; ссылки на темы `t.me/<bot>/<thread_id>` [V] |
| 10.5 | 2026-11-22 | **`setMySettings`**; `has_topic_sidebar`; `callback_query_mode`; `getMe` теперь возвращает `BotFullInfo`; **owner invite** до 10 пользователей через `t.me/botinvite/<bot>` [V] |

### API migration notes (влияют на выбор SDK)
1. **10.5:** `getMe` возвращает `BotFullInfo`; поля, которые раньше приходили только в `getMe`, убраны из `User`. Типизированный SDK, не обновлённый до 10.5, может сломать проверку типов. [V]
2. **10.3:** параметры ephemeral (`receiver_user_id`, `callback_query_id`) перенесены в `ephemeral_message_parameters`. [V]
3. **10.2:** Mini App origin hardening. Любые встраивания/редиректы на сторонние домены внутри Mini App должны это учитывать. [V]
4. **9.0:** `BusinessConnection.can_reply` заменён на `rights`. [V]
5. Скорость изменений: **11 минорных версий за 2026 год**. Вывод: Telegram-адаптер должен быть изолирован, а SDK должен позволять «сырые» вызовы новых методов до появления типизированной поддержки.

---

## 3. Mini Apps: что доступно и что нам нужно

### 3.1. Способы запуска [V]
Официально семь способов (+ join requests):

| Способ | Особенности | Для SI-AI |
|---|---|---|
| **Main Mini App** (кнопка «Launch app» в профиле бота, `t.me/<bot>?startapp=…`) | Настраивается в BotFather; доступен контекст чата; полная высота по умолчанию, `mode=compact` | **MVP** — основной вход |
| **Menu Button** | Как inline-запуск; настраивается для всех или по пользователю (`setChatMenuButton`) | **MVP** — постоянный вход из чата |
| **Direct link** `t.me/<bot>/<appname>?startapp=…` | Нет доступа к чату; для маршрутизации в сценарий | **MVP** (через opaque nonce) |
| **Inline-кнопка** `web_app` | Даёт `query_id`; ответ через `answerWebAppQuery` | **MVP** — «открыть задачу/обзор» под сообщением |
| **Keyboard-кнопка** `web_app` | Единственный режим с `sendData` (≤4096 байт), после чего Mini App закрывается | Не нужен |
| **Inline mode** | Mini App без доступа к чату | Later |
| **Attachment menu** | В production — **только для крупных рекламодателей**; на тестовом сервере — всем | **Не использовать** |

### 3.2. Проверка `initData` [V]
- `initDataUnsafe` **не доверять**; на сервер передаётся только сырая строка `initData`.
- Первая сторона (наш backend знает bot token): `secret_key = HMAC_SHA256(<bot_token>, "WebAppData")` (ключ — строка `WebAppData`), `data_check_string` — все поля кроме `hash`, отсортированные по алфавиту, `key=value`, через `\n`; сравнить `hex(HMAC_SHA256(data_check_string, secret_key))` с `hash`.
- Третья сторона (без bot token): поле `signature` (Ed25519, base64url); строка начинается с `<bot_id>:WebAppData`; публичные ключи production/test опубликованы на странице. **Нам не нужна** — проверку делает собственный backend.
- Максимальный возраст `auth_date` Telegram **не задаёт**. Решение (наше): принимать `initData` не старше 1 часа и только для обмена на собственную сессию SI-AI; сравнение подписи — constant-time.

### 3.3. Возможности клиента, релевантные SI-AI [V]

| API | Версия | Решение |
|---|---|---|
| `themeParams` + `themeChanged`, CSS-переменные `--tg-theme-*` | ранние версии | **MVP** — синхронизация светлой/тёмной темы |
| `safeAreaInset`, `contentSafeAreaInset`, `viewportStableHeight` | 8.0 | **MVP** — нижние панели и формы |
| `BackButton` / `BottomButton` (Main/Secondary) / `SettingsButton` | 6.1 / 7.10 / 7.0 | **MVP** — нативная навигация и главное действие |
| `HapticFeedback` | 6.1 | **MVP** (отключаемо) |
| `requestWriteAccess` | 6.9 | **MVP** — явное разрешение на сообщения |
| `requestFullscreen` / `exitFullscreen` | 8.0 | Later — только для недельной карты на телефоне |
| `addToHomeScreen` / `checkHomeScreenStatus` | 8.0 | Later |
| `downloadFile` | 8.0 | Later — экспорт PDF/Markdown; для Web нужны заголовки `Content-Disposition` и `Access-Control-Allow-Origin: https://web.telegram.org` |
| `shareMessage` (через `savePreparedInlineMessage`) | 8.0 | Later — только для безопасных карточек, не дневника/финансов |
| `CloudStorage`: ≤1024 ключа, ключ 1–128 символов, значение ≤4096 символов | 6.9 | Только UI-настройки; **не БД** |
| `DeviceStorage`: ≤5 МБ на пользователя на бота, только на устройстве | 9.0 | Кэш для offline-чтения в Mini App (не чувствительные данные) |
| `SecureStorage`: ≤10 элементов, iOS Keychain / Android Keystore | 9.0 | Возможно — хранение device-bound refresh token; **не** ключи LLM. ПРОВЕРИТЬ поддержку на Desktop/Web (не описана) |
| `BiometricManager` | 7.2 | Later — дополнительная блокировка дневника на устройстве, не замена серверной авторизации |
| `LocationManager`, сенсоры, emoji status, `shareToStory` | 7.8–8.0 | **Не использовать** — нет пользовательской ценности |

### 3.4. Тестирование и отладка [V]
- Отдельная тестовая среда Telegram (свой аккаунт, свой бот через тестовый BotFather), формат вызова `https://api.telegram.org/bot<token>/test/METHOD`; на тесте допустим HTTP без TLS.
- Отладка WebView: iOS (Safari Web Inspector), Android (`chrome://inspect`), Telegram Desktop — **только Beta на Windows/Linux**; macOS-клиент — отдельный режим Debug Mini Apps.

---

## 4. Bot features: оценка по методу мастер-промпта

| Возможность | Источник | Дата/версия | Клиенты и условия | Польза для SI-AI | Риски/ограничения | Решение | Fallback |
|---|---|---|---|---|---|---|---|
| Команды + scopes + `language_code` | features, api | давно | все клиенты | меню команд ru/en | scope не приходит в update → проверка на backend | **MVP** | ввод текста |
| Inline-клавиатуры, `editMessageReplyMarkup` | features | давно | все | подтверждения действий ИИ, переключение состояний | callback data ≤64 байт (ПРОВЕРИТЬ) → хранить opaque id | **MVP** | ссылка в Mini App |
| Deep links `start`/`startapp` | features, webapps | давно | все | маршрутизация в сценарий | параметр ≤64 символа, `[A-Za-z0-9_-]` [V] | **MVP** (opaque nonce) | `/start` без параметра |
| `sendMessageDraft` (стриминг) | api, features | 9.3 → 10.3 | **только private chats** [V]; draft — временное превью ~30 с [V] | прогресс AI-ответа, кнопка Stop | draft не сохраняется; клиентская поддержка не задокументирована — ПРОВЕРИТЬ на устройствах | **MVP** для AI-чата | `sendChatAction` typing + финальное сообщение |
| Stop generation (`can_stop` → `stopped_message_generation`) | api | 10.3 | private | отмена дорогой генерации | нужно прокинуть отмену в LLM (AbortController) | **MVP** | кнопка «Отменить» inline |
| Rich Messages (`sendRichMessage`) | api, features | 10.1–10.5 | лимиты: 32768 символов, 500 блоков, 50 медиа, 20 колонок [S] | красивые недельные отчёты, таблицы | новая и быстро меняющаяся функция (меняли в 10.5); поддержка клиентами — ПРОВЕРИТЬ | **Later** (после MVP) | HTML-разметка обычного сообщения + ссылка в Mini App |
| Topics в личных чатах | api, terms | 9.3–10.5 | включается в BotFather/`setMySettings` | раздельные потоки Inbox / AI / Обзоры | **Developer Terms §6.2.6: после включения — невозвратная комиссия 15% на все последующие покупки за Stars** [V]; контекст по темам ≠ ACL | **Later**, решение Владельца | один чат + команды/кнопки |
| `has_topic_sidebar` | api | 10.5 | — | вид боковой панели тем | только косметика | Later (вместе с topics) | — |
| Ephemeral messages | api, features | 10.2–10.4 | группы; ответ на ephemeral только в течение 15 с [V]; срок жизни не задокументирован | приватные ответы в группе | не механизм секретности | **Later** (если будут группы) | ответ в личку |
| HTML Widgets | api | 10.4 | **в production только private chats**, protected content, не пересылаются, нельзя в inline [V]; HTML ≤32768 байт и ≤4096 байт после zlib [V]; `WidgetQuery` ≤5 за 5 с [V]; типы запросов ориентированы на TON-кошелёк [V] | мини-индикатор прогресса в чате | очень новая функция, малый бюджет HTML, неясная поддержка клиентами, акцент на TON | **Не использовать в MVP** (BACKLOG) | Mini App |
| Checklists | api | 9.1 | отправка требует `business_connection_id` [S] | — | недоступно обычному боту | **Не использовать** | inline-кнопки «сделано» |
| Guest mode | features, api | 10.0 | бота упоминают в чужом чате; один ответ; нет истории [V] | захват сообщения из другого чата | в обработку попадает чужое (replied-to) сообщение третьего лица → вопрос согласия; ответ бота виден собеседникам | **Later**, после privacy-review | пересылка сообщения боту |
| Inline mode | features | давно | нужен `/setinline` | поделиться карточкой цели | не даёт доступа к чату | Later | — |
| `setMySettings` | api | 10.5 | — | декларативная настройка бота из кода (privacy mode, группы, topics, business) | — | **MVP** (скрипт деплоя) | BotFather вручную |
| Owner invite `t.me/botinvite/<bot>` | changelog | 10.5 | до 10 пользователей за раз; бот получает право писать (`WriteAccessAllowed.inviter`) [V] | приглашение бета-тестеров | не рассылка, не обход согласия | Later (закрытая бета) | обычная ссылка `t.me/<bot>` |
| Managed bots / bot-to-bot | features | 9.6 / 10.0 | — | — | — | Не использовать | — |
| Paid broadcasts | terms 6.2.5 | — | ≥100 000 Stars и ≥100 000 MAU [V] | — | — | Не нужно | — |

---

## 5. Лимиты и эксплуатация [V]

| Параметр | Значение | Источник |
|---|---|---|
| Сообщения в один чат | не более ~1 в секунду (короткие всплески допустимы) | FAQ |
| Сообщения в группу | не более 20 в минуту | FAQ |
| Массовая отправка | ~30 сообщений в секунду (выше — только paid broadcasts) | FAQ, Terms 6.2.5 |
| Загрузка файла ботом (send) | до 50 МБ (фото — до 10 МБ) | FAQ, api |
| Скачивание файла ботом (`getFile`) | до 20 МБ | FAQ |
| Local Bot API server | скачивание без лимита, загрузка до 2000 МБ | api |
| Порты webhook | 443, 80, 88, 8443; валидный TLS; без редиректов | FAQ |
| `max_connections` webhook | 1–100, по умолчанию 40 | FAQ |
| Webhook и long polling одновременно | невозможно | FAQ |
| Длина параметра deep link | ≤64 символов | features |

Следствия: книги (EPUB/PDF) >20 МБ через Telegram не скачать стандартным Bot API — fallback: загрузка через Mini App/web напрямую в объектное хранилище. Голосовые до 20 МБ — достаточно.

---

## 6. Ограничения бота в личных чатах и группах

**Личный чат.**
- Бот получает все сообщения личного чата с ним [V].
- Бот не может начать диалог «из ниоткуда». Основания писать: пользователь нажал Start/написал; запуск Mini App по ссылке; явное согласие через `requestWriteAccess`; owner invite (10.5) — это фиксируется сервисным сообщением `write_access_allowed` [V]. Официальная страница features не формулирует общее правило явно — ПРОВЕРИТЬ на тестовом боте поведение `403 Forbidden` до `/start`.
- Пользователь может заблокировать бота или отключить уведомления; Bot API гарантирует только приём сообщения сервером Telegram, но не показ push.

**Группы.**
- Privacy mode включён по умолчанию. С ним бот получает: команды, адресованные ему (`/cmd@bot`), общие команды, если он последним писал в группу, сообщения, отправленные через него (inline), ответы на его сообщения [V].
- Бот-администратор или бот с выключенным privacy mode получает все сообщения (кроме сообщений других ботов) [V]; изменение privacy mode вступает в силу после повторного добавления в группу [V].
- Историю до добавления бот не получает.
- Рекомендация: privacy mode **включён**, `can_join_groups=false` на MVP; группы — отдельный opt-in модуль позже.

---

## 7. Telegram Business (Connected Business Bots)

- Подключение через настройки аккаунта (MTProto `account.updateConnectedBot`), **Telegram Premium не требуется** («Connecting a business bot does not require Telegram Premium») [V]; changelog 10.0 подтверждает, что Business-боты работают без Premium [V].
- **Один** business-бот на аккаунт [V].
- Получатели: `existing_chats`, `new_chats`, `contacts`, `non_contacts`, `exclude_selected`, списки `users`/`exclude_users` [V]; пауза отдельного чата (`toggleConnectedBotPaused`) и отключение чата [V].
- Права `BusinessBotRights`: `can_reply`, `can_read_messages`, `can_delete_sent_messages`, `can_delete_all_messages`, `can_edit_name/bio/profile_photo/username`, права на подарки/Stars, `can_manage_stories` [S].
- `can_reply`: отправка/редактирование в личных чатах, где были входящие сообщения за последние 24 часа [S, единственная формулировка — ПРОВЕРИТЬ].
- Апдейты: `business_connection`, `business_message`, `edited_business_message`, `deleted_business_messages` [V].
- **Developer Terms §5.4** [V]: правдиво описывать сервис; раскрывать, какие данные хранятся, сколько и зачем; использовать данные Business-чатов только для этого сервиса; **не раскрывать третьим лицам, включая сторонние API, без авторизации пользователя**; не скрывать действия от владельца; уведомлять об изменениях. Нарушение — перманентный бан и юридические меры.

Вывод: для SI-AI Business даёт доступ к переписке **с другими людьми** — это данные третьих лиц, которые не давали согласия на обработку в SI-AI и тем более во внешнем LLM. Ценность для саморазвития ниже риска. Рекомендация — **не включать в MVP**; рассматривать только как отдельный модуль с ADR и privacy review.

---

## 8. MTProto / userbot

- Telegram API (MTProto) предназначен для создания клиентов; нужен собственный `api_id` [V].
- «all accounts that log in using unofficial Telegram API clients are automatically put under observation» — страница Obtaining api_id [V].
- За флуд/спам/накрутку — «banned forever» [V]. Прямого запрета автоматизации личного аккаунта на просмотренных страницах **нет** — формулировка «userbot запрещён» была бы неточной.
- API Terms §1.4: запрещено совершать действия от имени пользователя без его ведома и согласия; §1.5: запрет использовать данные платформы для обучения/разработки/развёртывания ИИ-моделей [V].
- Вывод: другой класс интеграции с высоким риском для аккаунта, сессии и приватности; для SI-AI **не использовать**.

---

## 9. Платежи и Telegram Stars

| Правило | Источник |
|---|---|
| Цифровые товары и услуги внутри Telegram — **исключительно Stars (XTR)**; сторонние провайдеры запрещены; иначе бот могут скрыть в мобильных версиях Telegram | Terms 6.2, payments-stars [V] |
| Подписка: `subscription_period` всегда **2592000** (30 дней), цена ≤10 000 Stars; `editUserStarSubscription`; апдейт `BotSubscriptionUpdated` (10.2) | api [V] |
| Возврат: `refundStarPayment`; обязательна команда `/paysupport` | api, Terms 6.2.1 [V] |
| Выплата разработчику: эквивалент **0.013 USD за Star**, до 21 дня до доступности, через Fragment | Terms 6.2.4 [V] |
| Stars действуют 3 года | Terms 6.2.7 [V] |
| Topics в личных чатах → **15% невозвратная комиссия** на последующие покупки за Stars | Terms 6.2.6 [V] |
| Физические товары — сторонние провайдеры; узбекские провайдеры на странице не перечислены (валюта UZS поддерживается) | payments [V] |

Для SI-AI: если подписка продаётся **внутри** Telegram — только Stars; если на web/PWA — внешний биллинг. Права (entitlements) — единые в backend, без двойных начислений. Внедрять не раньше утверждения бизнес-модели.

---

## 10. Условия и приватность (сводка для data flow)

- Developer Terms §4: обязательна privacy policy (Standard Bot Privacy Policy — по умолчанию и на ответственность разработчика) [V].
- §4.2: удалять данные по запросу и когда они больше не нужны [V].
- §4.3: запрещён сбор данных сверх необходимого; сбор для датасетов/ML/ИИ-продуктов запрещён, **кроме** данных, которые пользователь передал сам, при «individual, explicit, active and revocable consent» и ясном описании цели [V].
- §4.4(a): шифровать данные at rest, ключ хранить отдельно [V].
- §5.2(b): никакого спама и непрошеных сообщений [V].
- §9.1: соблюдать применимое право о персональных данных (например, GDPR) [V].
- Standard Bot Privacy Policy §5.3, §6.2: не передавать данные третьим лицам без явного разрешения пользователя [V].
- Mini App Terms §4.1: Mini App получает IP, user ID, имя, username, фото, язык, premium-статус, тему [V].

---

## 11. Матрица клиентов (что известно и что проверить)

Официальная документация **не публикует** матрицу поддержки по клиентам. Известно только: Keychain/Keystore для SecureStorage (iOS/Android), отладка Desktop только в Beta (Windows/Linux), особые заголовки для `downloadFile` в Web.

| Функция | Android | iOS | Desktop (Win/Linux) | macOS | Web (K/A) |
|---|---|---|---|---|---|
| Main Mini App, Menu Button, inline web_app | ожидается ✔ | ожидается ✔ | ожидается ✔ | ожидается ✔ | ожидается ✔ |
| `sendMessageDraft` / Stop | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ |
| Rich messages | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ |
| Fullscreen, safe area | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ |
| DeviceStorage / SecureStorage | ✔ / ✔ (Keystore) | ✔ / ✔ (Keychain) | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ |
| Topics в личных чатах + sidebar | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ | ПРОВЕРИТЬ |

План: в Фазе 7 прогнать чек-лист на реальных стабильных клиентах; в коде — `WebApp.isVersionAtLeast()` + feature detection; для каждой функции — fallback из таблицы раздела 4.

---

## 12. Итоговая рекомендация

**Минимально сложная комбинация, покрывающая сценарии Владельца:**
Bot API (webhook) + Main Mini App + Menu Button + `startapp` deep links (opaque nonce) + inline-кнопки подтверждения + `sendMessageDraft` со Stop для AI-чата + notification worker + `setMySettings` в скрипте деплоя.

**Later (по доказанной ценности):** rich messages для отчётов; topics (только после решения по Stars из-за комиссии 15%); ephemeral (если будут группы); guest mode (после privacy review); inline mode; `downloadFile`/`shareMessage`; owner invite для закрытой беты; Stars-подписка.

**Не использовать:** MTProto/userbot; attachment menu; checklists (нужен business connection); widgets в MVP; CloudStorage как БД; geolocation/сенсоры/emoji status.

**Отдельный optional scope:** Telegram Business — только по явному решению Владельца, с отдельным ADR.

Подробное обоснование — `docs/adr/telegram-integration.md`; потоки данных и согласия — `docs/security/telegram-data-flow.md`.
