---
id: APP-19
title: Управление подписками
phase: "1"
status: Уточнено
discussion: В работе
blocked_by: [APP-06]
depends_on: [APP-06, APP-08, APP-09, APP-10, PLT-05, PLT-06, PLT-07, PLT-11, APP-20]
owns_tables: [customers, subscriptions, user_subscription_membership, subscription_membership_audit, subscription_exclusions, subscription_exclusion_audit]
source: ТЗ v0.4, п. 4.6
note: Порядок резолвинга в разделе 8 противоречит предложению R-06 / п. 13.5 — требуется решение (ADR)
---

# APP-19. Управление подписками

> Внимание: раздел 8 ниже описывает порядок «приоритет → глубина → условия → active_from → id». В п. 13.5 ТЗ (R-06) предложен другой: depth → priority (только внутри одного Customer) → specificity («=» весит 2, «IN» и диапазон — 1) → active_from → id. Решение не принято; пример «Ромашка / Продажи» нужно пересчитать.

## 1. Назначение и границы

Модуль отвечает на вопросы: **какой сервис и по какому SLA получает пользователь** и **показывается ли сервис на портале**.

**Кто получает:** User через Customer (Подразделение или Пользователь B2C). Customer привязан к OrgUnit (ORGANIZATION) или User (INDIVIDUAL). Subscription привязана к Customer + ServiceOffering.

**Формула:**

```text
User → {Customer-Пользователь, Customer-Подразделение (через OrgUnit и предков)}
  → Subscription (include / not excluded)
  → ServiceOffering
  → Service + SLA (override или default) + portal_visibility
```

**Входит:**

- Customer (ORG/INDIVIDUAL);
- Subscription (customer_id + offering_id + sla_override_id + filter_json + exclude_filter_json + portal_visibility + priority + период);
- SubscriptionFilter (include);
- SubscriptionExcludeFilter (exclude);
- SubscriptionExclusion (v2);
- SubscriptionPriority;
- PortalVisibility — трёхуровневый (Subscription → ServiceOffering → Service);
- алгоритм определения Customer;
- наследование по дереву;
- резолвинг;
- разрешение конфликтов;
- Resolution Trace и аудит;
- материализация (UserSubscriptionMembership);
- инкрементальное обновление;
- кэширование.

**Не входит:**

- карточки сервисов/офферинги — APP-08;
- SLA/OLA/UC/XLA-политики — APP-06;
- оргструктура — APP-09;
- адреса/локации — APP-10;
- динамические поля как схема — PLT-05;
- аудит как платформа — PLT-06;
- фоновые задачи как платформа — PLT-07;
- ServiceContract — APP-20 (Phase 2).

## 2. Концептуальная модель

```text
OrgUnit ──┐
         ├──► Customer (ровно одно из двух)
User ────┘
             │
             ▼
        Subscription ──► ServiceOffering ──► Service + SLA + portal_visibility
             │
             ├──► filter_json (include)
             ├──► exclude_filter_json (exclude)
             └──► SubscriptionExclusion (v2)
```

**Ключевые принципы:**

1. Customer — бизнес-сущность, привязанная к OrgUnit или User.
2. Customer-Подразделение наследует подписки всем пользователям поддерева.
3. Customer-Пользователь действует только на одного (B2C).
4. Subscription связывает Customer + ServiceOffering + sla_override_id (опционально).
5. Фильтры задаются только на Subscription.
6. При резолвинге — все Customer в цепочке.
7. **Include пропускает, exclude и exclusion отсекают. Exclude перебивает include.**
8. portal_visibility — трёхуровневый с INHERIT.

## 3. Customer: две формы

**Customer-Подразделение (ORGANIZATION)** — привязан к OrgUnit. Наследуется всеми пользователями поддерева. Создаётся при онбординге. status: ACTIVE / SUSPENDED / TERMINATED. Ограничения: один ACTIVE клиент на OrgUnit; OrgUnit с ACTIVE клиентом нельзя деактивировать или переместить без пересчёта.

**Customer-Пользователь (INDIVIDUAL, v2)** — привязан к User. Без наследования. customer_depth = 0. В v1 API не создаёт, модель заложена.

**Общие правила:** ровно один из org_unit_id или user_id (CHECK); customer_type соответствует; физическое удаление запрещено.

## 4. Наследование по дереву

Подписка на Customer-Подразделение X действует на всех пользователей поддерева X, отсекается фильтром, отсекается при наличии более подходящего Customer (по Resolution Order).

**Взаимодействие с фильтром:** наследование → include → exclude → выбор.

## 5. Жизненный цикл подписки

**Создание:** customer_id, offering_id, sla_override_id (опционально), filter_json, exclude_filter_json, portal_visibility (VISIBLE/HIDDEN/INHERIT), priority, active_from, active_to. Валидация: FK того же тенанта, Customer.status = ACTIVE, ServiceOffering.status = PUBLISHED, SLA.status = ACTIVE, active_to > active_from, filter_json/exclude_filter_json валидны, portal_visibility ∈ enum, **уникальность** priority **в** (customer_id, offering_id) **среди** ACTIVE.

**Изменение:** PATCH /subscriptions/{id} — можно sla_override_id, filter_json, exclude_filter_json, portal_visibility, priority, active_from, active_to. Нельзя customer_id и offering_id. При изменении фильтров — пересчёт (v2); sla_override_id — обновление matched_at/match_version.

**Деактивация:** DELETE /subscriptions/{id} → INACTIVE; записи из user_subscription_membership удаляются; аудит REMOVED с SUBSCRIPTION_CHANGED.

**Ограничения:** priority уникален в (customer_id, offering_id) среди ACTIVE; композиция подписок не поддерживается.

## 6. Фильтры и исключения

| Уровень | Поле | Смысл |
| --- | --- | --- |
| Include | filter_json | Должен пройти |
| Exclude (простой) | exclude_filter_json | Если прошёл — не применяется |
| Exclude (гибкий, v2) | SubscriptionExclusion | Явное исключение OrgUnit/User/FILTER |

**Include-фильтр v1:** список AND-условий на **любые атрибуты** User — стандартные (position, location, org_unit, company, status, locale, timezone) и динамические (PLT-05). Операторы: =, !=, IN, NOT IN, IS NULL, IS NOT NULL. v2 — дерево AND/OR/NOT.

**Exclude-фильтр:** тот же формат, инвертированный. Применяется после include.

**SubscriptionExclusion (v2):** exclude_type (ORG_UNIT / USER / FILTER), exclude_value, include_descendants (для ORG_UNIT), reason, active_from/active_to, created_by. Аудит — subscription_exclusion_audit. Иерархия исключений на Customer наследуется.

**Приоритет:** exclude перебивает include.

## 7. Приоритеты и конфликты

priority — числовой, уникален в (customer_id, offering_id) среди ACTIVE. Partial unique index. При нарушении — 422 subscription.priority_conflict. Конфликт — несколько ACTIVE на один offering с одинаковым priority. Runtime tie-breaker — раздел 8.

## 8. Резолвинг подписки

**Шаг 1. Получить все подписки пользователя на офферинг, прошедшие gate.**

- v2: из user_subscription_membership (активные, offering_id совпадает).
- v1: runtime — все Customer (напрямую + предки), активные подписки, три gate (include → exclude → exclusion).

**Если пусто:** service_id задан — 422 subscription.service_not_subscribed; иначе — 422 subscription.customer_not_found.

**Шаг 2. Max** priority**.** Если одна — победитель.
**Шаг 3. Min** customer_depth**.** Если одна — победитель.
**Шаг 4. Max** conditions_count (количество условий в include-фильтре). Если одна — победитель.
**Шаг 5. Tie-breaker:** active_from DESC, id ASC.
**Шаг 6. Зафиксировать:** applied_subscription_id, applied_customer_id, applied_customer_type, customer_depth, applied_portal_visibility, resolution_trace, resolved_at.
**Шаг 7. Аудит** subscription.resolved с trace_id.

**Детерминированный порядок:**

| Шаг | Критерий | Направление | Смысл |
| --- | --- | --- | --- |
| Gate | include / exclude / exclusion | — | Exclude перебивает |
| 1 | priority | DESC | Явное намерение админа |
| 2 | customer_depth | ASC | Ближайший клиент |
| 3 | conditions_count | DESC | Более специфичный фильтр |
| 4 | active_from | DESC | Свежая подписка |
| 5 | id | ASC | Стабильный детерминизм |

**Пример: пять подписок — приоритет перебивает глубину.**

- 1: depth 1, priority 100, 0 условий
- 2: depth 1, priority 100, 1 условие
- 3: depth 2, priority 200, 0 условий
- 4: depth 3, priority 200, 0 условий
- 5: depth 3, priority 200, 1 условие

Шаги: max priority = 200 (3, 4, 5) → min depth = 2 (3) → победитель — подписка 3.

**Пример: пользователь исключён.**

- Подписка «Ромашка» (priority 100, exclude_filter: org_unit IN [dept-X]).
- Подписка «Продажи» (priority 200, filter: position IN [director]).
- Джон — директор, в dept-X.

Gate 1: обе прошли include. Gate 2: «Ромашка» отсеяна exclude. Остаётся «Продажи» (priority 200). Победитель — «Продажи».

## 9. Трассировка резолвинга

Структура: resolved_at, user_id, offering_id, customer_chain, checked (по каждой подписке: filter, exclude_filter, exclusions, status, portal_visibility), steps, selected.

Хранится: в заявке (applied_subscription_id, applied_customer_id, applied_customer_type, customer_depth, applied_portal_visibility, resolution_trace), в аудите PLT-06 (subscription.resolved), в subscription_membership_audit (при пересчёте).

Использование: разбор инцидентов, отладка через POST /users/{id}/subscriptions/resolve, аудит.

## 10. Материализация членства

**v1** — runtime, таблица user_subscription_membership создана, но не заполняется. Флаг subscription.materialization.enabled = false.

**v2** — инкрементальное обновление. Источники: изменение атрибутов User, Subscription/SubscriptionExclusion, перемещение User/OrgUnit, смена Customer.org_unit_id, деактивация Customer, изменение portal_visibility (Subscription/ServiceOffering/Service). Механизмы: pg_ivm или триггеры + outbox + фоновые воркеры. Батчинг 1000, event_id, монотонный match_version, eventually ≤ 30 с, fallback на runtime, сверка 1%, backfill.

**v3** — Redis-кэш (ключ sub:memb:{tenant_id}:{user_id}, TTL 5 мин, распределённая блокировка, fallback).

**Аудит:** matched_at = now(), portal_visibility фиксируется, retention 12 месяцев. Причины: FILTER_MATCH, FILTER_MISMATCH, EXCLUDE_FILTER_MATCH, EXCLUDED, USER_ATTR_CHANGED, SUBSCRIPTION_CHANGED, ORG_CHANGED, CUSTOMER_CHANGED, DELETED, MANUAL, BACKFILL.

## 11. Обработка ошибок и fallback

Ошибки резолвинга: subscription.customer_not_found, subscription.service_not_subscribed, subscription.not_found, subscription.inactive, user.not_found, service.dependencies_unavailable.

Fallback: устаревшая материализация → runtime + задача пересчёта; Redis недоступен → БД; БД недоступна → 503.

## 12. Граничные случаи

- Пользователь без primary_org_unit_id — только через Customer-Пользователь.
- Деактивация OrgUnit с активным Customer — запрещена (422 org_unit.has_active_customer).
- Смена подразделения у Customer-Подразделение — пересчёт (v2), аудит customer.org_unit_changed.
- Перемещение OrgUnit в дереве — пересчёт customer_depth, аудит org_unit.moved.
- Перемещение User — пересчёт, аудит user.org_unit_changed.
- Удаление User — REMOVED с reason = DELETED; Customer-Пользователь → TERMINATED.
- B2C — v2.
- Пустой фильтр — на всех получателей.
- Подписка с active_from в будущем — включается автоматически.
- Подписка с active_to в прошлом — деактивируется; членство удаляется.
- Конкурентное изменение подписки — optimistic locking, 409 subscription.concurrent_modification.
- Массовое изменение — батчами, runtime-fallback.
- Одновременное создание заявки и изменение — snapshot на момент чтения.
- Пользователь с Customer-Пользователь и Customer-Подразделение — оба участвуют; при равном приоритете Customer-Пользователь (depth 0) побеждает.
- Исключение из подписки — exclusion_id в trace.
- Техническая подписка — portal_visibility = HIDDEN, сервис не показывается.
- Изменение portal_visibility — v1 фиксируется сразу, v2 пересчитывается.
- Исключение с include_descendants — исключается поддерево (если true) или только сам OrgUnit (если false).

## 13. Связи

- APP-06 — SLA/OLA/UC/XLA.
- APP-08 — ServiceOffering.
- APP-09 — дерево OrgUnit.
- APP-10 — локации в фильтрах.
- PLT-05 — поля для фильтров.
- PLT-06 — аудит.
- PLT-07 — пересчёт.
- PLT-11 — поиск.
- APP-20 — ServiceContract (Phase 2).

## 14. Метрики

subscription.resolve.latency, subscription.resolve.fallback_to_runtime, subscription.resolve.error, subscription.membership.staleness, subscription.membership.refresh.duration, subscription.membership.refresh.batch_size, subscription.membership.reconciliation.diff, subscription.cache.hit_rate, subscription.cache.error, subscription.conflict.count, subscription.overlaps.count, subscription.priority_conflict.rejected, subscription.excluded.count, subscription.visibility.hidden.count, subscription.visibility.changed, subscription.customer.organization, subscription.customer.individual.

## 15. Ограничения v1

- Композиции подписок нет.
- scope_type нет.
- Customer-Пользователь — API не создаёт; v2.
- Материализация отключена.
- Инкрементальное обновление — v2.
- Redis — v3.
- Фильтры v1 — AND-список на любые поля User + динамические.
- portal_visibility — v1, трёхуровневый.
- exclude_filter_json — v1.
- SubscriptionExclusion — v2.
- Иерархия исключений на Customer — v2+.
- Уникальность priority в (customer_id, offering_id).
- Порядок разрешения: priority → depth → conditions → active_from → id (см. предупреждение выше).
- Exclude перебивает include.
- UserGroup, UserType, VIP Level — v2.

## 16. Таблицы модуля

Схема — `db/dbml/APP-19.dbml`.

- **customers** — tenant_id, org_unit_id (nullable), user_id (nullable), customer_type (ORGANIZATION/INDIVIDUAL), contract_number, billing_info, status (ACTIVE/SUSPENDED/TERMINATED), onboarded_at, timestamps. CHECK: ровно одно из org_unit_id/user_id; customer_type соответствует. Partial unique на (tenant_id, org_unit_id) WHERE ORGANIZATION AND status <> TERMINATED; partial unique на (tenant_id, user_id) WHERE INDIVIDUAL AND status <> TERMINATED.
- **subscriptions** — tenant_id, customer_id, offering_id, sla_override_id (nullable), filter_json, exclude_filter_json, portal_visibility (VISIBLE/HIDDEN/INHERIT), priority, active_from, active_to, status (ACTIVE/INACTIVE), timestamps. Unique (customer_id, offering_id, priority) WHERE ACTIVE.
- **user_subscription_membership** — user_id, subscription_id, matched_at, match_version, source (RUNTIME/MATERIALIZED/BACKFILL), customer_depth, portal_visibility. PK (user_id, subscription_id). Индексы: по subscription_id, matched_at, (user_id, customer_depth), (user_id, portal_visibility).
- **subscription_membership_audit** — id, tenant_id, user_id, subscription_id, action (ADDED/REMOVED/UPDATED), reason, portal_visibility, matched_at, actor_id, trace_id, created_at. Индексы (user_id, created_at), (subscription_id, created_at).
- **subscription_exclusions** (v2) — id, tenant_id, subscription_id, exclude_type (ORG_UNIT/USER/FILTER), exclude_value (jsonb), include_descendants, reason, active_from, active_to, created_by, timestamps.
- **subscription_exclusion_audit** (v2) — id, tenant_id, exclusion_id, action (CREATED/UPDATED/REMOVED), reason, actor_id, created_at.

## 17. API

`/customers`, `/subscriptions`, `/subscriptions/{id}/recalculate`, `/subscriptions/{id}/members`, `/subscriptions/{id}/audit`, `/subscriptions/{id}/exclusions` (v2), `/users/{id}/subscriptions`, `/users/{id}/subscriptions/resolve`, `/subscriptions/overlaps`, `/subscriptions/{id}/excluded-users` (v2).

## 18. Коды ошибок

subscription.priority_conflict, subscription.filter.unknown_field, subscription.filter.unknown_operator, subscription.filter.invalid_value, subscription.filter.invalid_structure, subscription.exclude_filter.*, subscription.exclusion.not_found, subscription.exclusion.invalid_type, subscription.exclusion.duplicate, subscription.invalid_visibility, subscription.customer_not_found, subscription.service_not_subscribed, subscription.not_found, subscription.inactive, subscription.invalid_tenant, subscription.invalid_period, subscription.concurrent_modification, subscription.service_not_found, subscription.service_inactive, subscription.sla_inactive, customer.not_found, customer.invalid_status, org_unit.has_active_customer, service.dependencies_unavailable.

## 19. Замечания ревью v0.4, касающиеся модуля

- R-06: порядок резолвинга (см. предупреждение в начале).
- R-07: производительность runtime-резолвинга (NFR-MODEL-002): GIN-индекс по users.dynamic_fields, кэш результата на (user_id, offering_id) с инвалидацией по событию, нагрузочный прототип до перевода в «Готово».
- R-08: источник истины для динамических полей User — dynamic_field_definitions + users.dynamic_fields (JSONB, ключ = code определения).
- R-15: один ACTIVE Customer на OrgUnit — в Phase 2 уникальность (org_unit_id, service_contract_id); contract_number и billing_info помечаются deprecated в пользу APP-20.
- Вопрос 14: приоритет portal_visibility при конфликте уровней (предложено: самый строгий выигрывает, HIDDEN > RESTRICTED > VISIBLE; для technical HIDDEN нельзя переопределить). Значение RESTRICTED в текущем enum VISIBLE/HIDDEN/INHERIT отсутствует — требуется решение.
