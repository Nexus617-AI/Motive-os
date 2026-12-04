# PROJECT_STATE

_Обновлено: 2026-12-04_

## Где мы

**Фаза 0 — консультация и архитектура.** Исследование завершено, рекомендации подготовлены, ждём ответов Владельца на анкету и письменного утверждения архитектуры. **Код приложения не писался.**

## Сделано

- Проверены официальные источники Telegram на 04.12.2026: Bot API 10.5 (22.11.2026) — последняя версия; Mini Apps changelog — до 10.1 (11.06.2026).
- Подготовлены документы Фазы 0:
  - `docs/phase-0/PHASE-0-REPORT.md` — сводный отчёт
  - `docs/phase-0/QUESTIONNAIRE.md` — анкета Владельцу
  - `docs/ARCHITECTURE.md` — предлагаемая архитектура (Proposed)
  - `docs/research/telegram-platform-review.md`, `docs/research/infrastructure-costs.md`
  - `docs/adr/telegram-integration.md`, `docs/adr/planner-independent-design.md` (оба Proposed)
  - `docs/security/telegram-data-flow.md`
  - `docs/legal/planner-originality.md`, `docs/legal/questions-for-ip-counsel.md`
  - `docs/RISK_REGISTER.md`, `docs/ROADMAP.md`, `BACKLOG.md`

## Принятые решения

_Пока нет. Все решения в статусе Proposed._

## Ключевые находки, влияющие на решения

1. Репозиторий `Nexus617-AI/Motive-os` **публичный** — рекомендовано сделать приватным до чек-листа публикации.
2. Telegram Developer Terms §6.2.6: включение topics в личных чатах → 15% невозвратной комиссии на покупки за Stars.
3. Telegram Developer Terms §4.3 и §5.4: условия согласия на ИИ-обработку и запрет передачи Business-данных сторонним API без авторизации.
4. Бесплатные тарифы Render/Vercel/Railway/Neon не подходят для минутных напоминаний и worker.
5. Закон Узбекистана о персональных данных (ЗРУ-547, поправки 2026) — ПРОВЕРИТЬ до публичного запуска.

## Открытые вопросы

См. `docs/phase-0/QUESTIONNAIRE.md` (24 вопроса, сгруппированы) и решения D1–D15 в `docs/phase-0/PHASE-0-REPORT.md`, раздел 10.

## Следующий шаг

1. Владелец отвечает на анкету.
2. Архитектор обновляет ARCHITECTURE/ADR по ответам и переводит решения в Accepted.
3. Владелец пишет «архитектура утверждена» → старт Фазы 1.

## Для нового чата

«Прочитай MASTER_PROMPT.md (у Владельца; в репозиторий пока не добавлен — ждёт согласия) и PROJECT_STATE.md, продолжаем».
