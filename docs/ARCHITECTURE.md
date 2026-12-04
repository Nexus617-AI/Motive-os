# SI-AI — архитектура (предложение Фазы 0)

- **Статус:** Proposed — **не утверждена**. Код не пишется до письменного «архитектура утверждена».
- **Дата:** 2026-12-04
- **Связано:** `docs/phase-0/PHASE-0-REPORT.md`, `docs/adr/`, `docs/research/`

## 1. Рекомендуемый вариант

**Вариант A (уточнённый): модульный монолит на TypeScript** — один репозиторий, один доменный слой и один Action Layer; два процесса:

1. **web** — Next.js (App Router): web/PWA-интерфейс, Telegram Mini App (тот же код, отдельная группа маршрутов `/tg`), HTTP API Action Layer, приём Telegram webhook.
2. **worker** — Node.js-процесс: очередь и планировщик (Postgres-очередь), обработка Telegram updates, отправка уведомлений, AI-задачи (аудиты, обзоры, классификация), бэкапы.

Данные — Postgres (+pgvector) как единственный источник истины; файлы — S3-совместимое хранилище. Telegram — канал интерфейса и уведомлений.

Почему не другие варианты — см. сравнение в `docs/phase-0/PHASE-0-REPORT.md`, раздел 3.

## 2. Схема компонентов

```mermaid
flowchart LR
  subgraph Clients["Клиенты (недоверенная зона)"]
    TGC["Telegram-клиент<br/>Android / iOS / Desktop / Web"]
    PWA["Браузер / PWA"]
    MCPC["MCP-клиент<br/>(Фаза 6+)"]
  end

  subgraph TG["Серверы Telegram"]
    BOTAPI["Bot API"]
  end

  subgraph Web["Процесс web (Next.js)"]
    MA["Mini App UI<br/>/tg/*"]
    UI["Web/PWA UI"]
    WH["Webhook endpoint<br/>secret_token, быстрый 200"]
    AUTH["Auth: Google OAuth +<br/>Telegram initData → сессия"]
    API["Action API"]
  end

  subgraph Core["Ядро (packages/core)"]
    AL["Action Layer<br/>реестр действий: schema, authz,<br/>autonomy, audit, undo, idempotency"]
    DOM["Доменные сервисы<br/>цели, задачи, карта, дневник,<br/>привычки, финансы, книги"]
    CTX["Context Builder<br/>минимизация, согласия"]
  end

  subgraph Worker["Процесс worker"]
    Q["Очередь / планировщик<br/>(pg-boss)"]
    TGA["Telegram Adapter<br/>update → событие → Action"]
    NOTIF["Notification service<br/>TZ, тихие часы, retry, лог"]
    AGENTS["AI-оркестратор и агенты<br/>whitelist инструментов, бюджеты"]
  end

  subgraph Data["Данные"]
    PG[("Postgres + pgvector<br/>RLS, источник истины")]
    S3[("Объектное хранилище<br/>файлы, книги")]
    SEC[("Секреты<br/>env / зашифрованные поля")]
  end

  subgraph Ext["Внешние провайдеры (по согласию)"]
    LLM["LLM: Anthropic / OpenAI /<br/>Gemini / OpenAI-compatible"]
    STT["STT"]
    PUSH["Web Push"]
  end

  TGC <--> BOTAPI
  TGC -->|"открывает"| MA
  PWA --> UI
  BOTAPI -->|"webhook"| WH
  WH -->|"enqueue"| Q
  Q --> TGA --> AL
  MA --> AUTH
  UI --> AUTH
  MA --> API
  UI --> API
  MCPC --> API
  API --> AL
  AL --> DOM --> PG
  DOM --> S3
  AGENTS --> CTX --> LLM
  AGENTS -->|"те же действия"| AL
  Q --> NOTIF
  NOTIF -->|"sendMessage / draft"| BOTAPI
  NOTIF --> PUSH
  TGA --> STT
  AL -.->|"секреты только на сервере"| SEC
```

Ключевые правила:
- UI, Mini App, бот, ИИ-агенты и MCP вызывают **одни и те же** действия Action Layer — никакой обходной логики.
- Telegram Adapter не содержит бизнес-логики: нормализует update, маркирует источник (`telegram:private`, `telegram:forwarded`, `telegram:voice`), вызывает действие.
- Секреты (bot token, ключи LLM пользователей, ключ шифрования) никогда не попадают в клиентский код и Mini App bundle.

## 3. Ключевые потоки

### 3.1. Вход через Mini App
```mermaid
sequenceDiagram
  participant C as Telegram-клиент
  participant M as Mini App (/tg)
  participant W as web: Auth
  participant DB as Postgres
  C->>M: запуск (Main App / Menu / startapp)
  M->>W: POST /auth/telegram { initData (сырая строка) }
  W->>W: HMAC-SHA256 проверка, auth_date ≤ 1 ч, constant-time compare
  W->>DB: найти/создать связку telegram_user_id ↔ user_id
  W-->>M: собственная сессия SI-AI (короткий access + httpOnly refresh)
  M->>W: дальнейшие запросы только с сессией SI-AI
```

### 3.2. Быстрый захват из бота
```mermaid
sequenceDiagram
  participant T as Bot API
  participant H as web: webhook
  participant Q as очередь
  participant A as Telegram Adapter
  participant L as Action Layer
  participant AI as LLM (если есть согласие)
  T->>H: update (secret_token)
  H->>Q: enqueue(update_id) — идемпотентно
  H-->>T: 200 OK
  Q->>A: обработать
  A->>L: capture.createDraft {text, source: telegram}
  alt согласие на AI-разбор есть
    L->>AI: classify(text) — текст помечен как недоверенный
    AI-->>L: предложение: задача/идея/цель + цель-кандидат
    L-->>T: сообщение с inline «Создать задачу / Оставить заметкой»
  else согласия нет
    L-->>T: «Сохранено во входящих»
  end
```

### 3.3. Напоминание
Правило напоминания → worker рассчитывает ближайшее время (UTC + часовой пояс пользователя + тихие часы) → задание с ключом идемпотентности `reminder:{id}:{due_at}` → отправка по включённым каналам (Telegram / Web Push / in-app) → лог доставки → следующий запуск. При 429 — повтор после `retry_after`; при 403 — канал помечается недоступным, fallback на другой канал.

### 3.4. Действие ИИ с подтверждением
Агент предлагает `task.move {…}` → Action Layer проверяет права и уровень автономии → если «с подтверждением»: сохраняется pending-действие с TTL и отправляется карточка (в UI и/или Telegram) → пользователь подтверждает → выполнение → запись в audit log с before/after → кнопка «Отменить» вызывает compensating action.

## 4. Action Layer (эскиз контракта)

Каждое действие описывается один раз:
- `name` (`goal.create`), `description` (для людей и LLM);
- `input` / `output` — схемы Zod (из них же генерируется JSON Schema для tool calling и MCP);
- `permission` — кто может вызвать (владелец данных; роль в группе — позже);
- `risk` — `read | write | destructive | external` (внешние: отправка сообщений, платежи — необратимы);
- `autonomyDefault` — `suggest | confirm | auto`; для `destructive` и `external` по умолчанию `confirm`;
- `undo` — функция компенсации или пометка `irreversible`;
- `idempotencyKey` — для повторных вызовов из очереди и Telegram;
- `audit` — кто (user / agent:{name} / telegram / mcp), что, почему (текст агента), до/после.

Многоарендность: `user_id` во всех таблицах; основная проверка — в Action Layer; **Postgres RLS** как вторая линия защиты (`SET LOCAL app.user_id` в транзакции).

## 5. ИИ-слой

- **Адаптер провайдера** (P2): собственный интерфейс `chat / tools / structured output / streaming / embeddings`; реализация — через библиотеку с поддержкой нескольких провайдеров (кандидат: Vercel AI SDK — ПРОВЕРИТЬ версию) или прямые SDK. Модели — только из конфига.
- **Агенты = конфигурации**, а не отдельные сервисы: системный промпт + whitelist действий + уровень автономии + бюджет токенов + расписание. Рекомендация: начать с оркестратора и 2–3 режимов (планировщик, рефлектор, архитектор целей), делить дальше только по результатам оценки качества.
- **Защита от prompt injection:** недоверенный контент передаётся в отдельных помеченных блоках; инструкции — только в system/developer; агент не может менять свои инструкции, память о правилах и права; рискованные действия — только с подтверждением; лимиты действий и расходов на запуск; тесты на «удали все цели» в пересланном тексте.
- **Context Builder:** уровни памяти L0–L4 (мастер-промпт §8.3), бюджет токенов, учёт согласий по источникам (дневник, финансы не уходят без разрешения).
- **Стоимость:** перед запуском аудита показывать оценку стоимости; логировать `usage` каждого вызова.

## 6. Предлагаемый стек (на утверждение)

| Слой | Предложение | Альтернатива | Комментарий |
|---|---|---|---|
| Язык | TypeScript strict | — | P8 |
| Монорепозиторий | pnpm workspaces + Turborepo | Nx | `apps/web`, `apps/worker`, `packages/core`, `db`, `ai`, `telegram`, `ui` |
| Web + Mini App | Next.js (App Router) | Vite SPA + отдельный API (Hono) | Владелец знает React/Next.js; Mini App — тот же код |
| БД | Postgres 16+ с pgvector | — | Источник истины |
| ORM / миграции | **Drizzle** | Prisma | Ближе к SQL (полезно для обучения), поддержка RLS-политик в схеме; Prisma — тоже рабочий вариант |
| Аутентификация | Better Auth (Google OAuth) + собственный плагин Telegram initData | Auth.js; Supabase Auth | ПРОВЕРИТЬ статус Auth.js (по нашим сведениям проект перешёл под команду Better Auth в 2025) |
| Очередь / планировщик | **pg-boss** в worker | Inngest, Trigger.dev | Без Redis и внешних SaaS; cron, повторы, задержки, singleton-ключи |
| Telegram SDK | grammY | прямые HTTP-вызовы | ПРОВЕРИТЬ поддержку Bot API 10.5 на старте Фазы 7 |
| Валидация | Zod | Valibot | Схемы действий = схемы LLM-инструментов |
| UI | Tailwind + shadcn/ui, иконки с MIT/ISC лицензией | — | Лицензии в `THIRD_PARTY_NOTICES.md` |
| Графики | ECharts или Recharts | — | Выбор в Фазе 5 по доступности |
| PWA | Serwist | — | Офлайн-чтение + очередь быстрых записей |
| i18n | next-intl (ПРОВЕРИТЬ) | — | ru + en |
| Тесты / CI | Vitest, Playwright, GitHub Actions | — | — |
| Файлы | Cloudflare R2 | Hetzner Object Storage, Supabase Storage | 10 ГБ бесплатно, без платы за исходящий трафик |
| Хостинг (Владелец) | Railway Hobby **или** Fly.io | Hetzner VPS + Docker | См. `docs/research/infrastructure-costs.md` |

## 7. Развёртывание по стадиям

| Стадия | Конфигурация |
|---|---|
| Разработка | Docker Compose локально (Postgres + pgvector); тестовый бот в тестовой среде Telegram; long polling допустим |
| Личное использование | web + worker + Postgres на одном PaaS; ежедневный `pg_dump` в R2; production-бот на webhook |
| Публичный запуск | управляемый Postgres с бэкапами/PITR; ≥2 web-инстанса; отдельный worker; мониторинг; регион хостинга — с учётом закона о персональных данных (ПРОВЕРИТЬ) |
| Нативная оболочка (позже) | Capacitor поверх PWA — только при реальной потребности (вариант C) |

## 8. Безопасность (базовый уровень с Фазы 1)

HTTPS везде; CSP; httpOnly/secure cookies; CSRF-защита для cookie-сессий; rate limiting; валидация всех входов; секреты в переменных окружения платформы, ключи пользователей LLM — зашифрованы (ключ шифрования вне БД); проверка секретов в CI (gitleaks или аналог); аудит действий; экспорт и удаление данных; никаких реальных личных данных в репозитории.

## 9. Что сознательно не решено в Фазе 0

- Шифрование дневника на уровне полей и его совместимость с ИИ-анализом (Фаза 4).
- Выбор графической библиотеки (Фаза 5).
- Модель монетизации, Stars, внешний биллинг (после решения Владельца).
- Telegram Business, группы, topics (отдельные ADR при необходимости).
