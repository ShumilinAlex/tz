---
id: APP-08
title: Каталог сервисов
phase: "1"
status: Уточнено
discussion: В работе
blocked_by: [APP-06]
depends_on: [APP-05, APP-06, APP-16, APP-19, PLT-05, PLT-06, PLT-09, PLT-12]
owns_tables: [service_categories, services, service_category_links, service_offerings, service_dependencies]
source: ТЗ v0.4, п. 4.3
---

# APP-08. Каталог сервисов

## 1. Назначение и границы

Модуль отвечает на вопрос: какие сервисы и в каком виде доступны потребителям, из чего состоят, кто за них отвечает. Фундамент для APP-06, APP-16, APP-19.

**Три слоя каталога:**

1. Дерево категорий — навигация и классификация.
2. Граф сервисов и зависимостей — направленные связи «поддерживаемый → поддерживающий».
3. Набор сервисных предложений (BSO) — упаковка для потребителя.

**Формула:** категории — дерево; сервисы — узлы; BSO — упаковка; Supporting Services — направленные связи, не ветка иерархии.

**Входит:**

- ServiceCategory, Service, ServiceOffering, ServiceDependency, ServiceCategoryLink;
- связь Service ↔ Workflow (FK на APP-16);
- бизнес-правила целостности, антипаттерны, валидации.

**Не входит:**

- SLA, OLA/UC-профили, XLA — APP-06;
- Workflow — APP-16;
- Subscription — APP-19;
- OLA-профили на SupportGroup — APP-05 (FK на APP-06);
- ServiceContract — APP-20 (Phase 2);
- CMDB — APP-18 (Phase 3);
- SupportingOffering (TSO), OfferingDependency — v2.

**Два ортогональных признака типизации:** catalog_layer (business / technical), delivery_source (internal / external). Вместо 4 типов SimpleOne.

## 2. Таблицы модуля

Схема — `db/dbml/APP-08.dbml`.

- **service_categories** — дерево через ltree + parent_id, owner_id (владелец категории), status, sort_order. Без SLA и операционного владельца.
- **services** — карточка: name, code, description, owner_id, catalog_layer, delivery_source, lifecycle_status (DRAFT / ACTIVE / DEPRECATED / RETIRED), criticality, portal_visibility (VISIBLE / HIDDEN / INHERIT).
- **service_offerings** (BSO) — service_id, name, description, audience, channel, sla_id, xla_id, delivery_mode (workflow / explicit), workflow_id, requestable, portal_visibility, status (DRAFT / PUBLISHED / RETIRED).
- **service_category_links** — (service_id, category_id) с is_primary. Ровно одна основная категория на ACTIVE сервис.
- **service_dependencies** — supported_service_id, supporting_service_id, dependency_type, criticality, is_required, sla_impact, valid_from, valid_to. Граф ацикличен.

**Связь** Service ↔ Workflow: через workflows.service_id (APP-16) и service_offerings.workflow_id. Правило: workflow.service_id = offering.service_id.

## 3. Бизнес-правила

1. У сервиса один владелец и одна основная категория.
2. ServiceOffering не существует без Service.
3. Зависимости — на уровне Service, не ServiceOffering (кроме исключений — v2).
4. Граф зависимостей ацикличен. Циклы запрещены в v1.
5. Категория не является зависимостью; SupportingService не является категорией.
6. catalog_layer = technical → portal_visibility = HIDDEN принудительно.
7. PUBLISHED офферинг обязан иметь sla_id.
8. delivery_mode = workflow → workflow_id NOT NULL.
9. RETIRED сервис не имеет ACTIVE офферингов и подписок.
10. DEPRECATED сервис не принимает новые подписки.

## 4. Валидации

| ID | Валидация |
| --- | --- |
| SRV-VAL-001 | У ACTIVE сервиса ровно одна основная категория |
| SRV-VAL-002 | PUBLISHED офферинг имеет sla_id |
| SRV-VAL-003 | delivery_mode = workflow → workflow_id задан |
| SRV-VAL-004 | workflow.service_id = offering.service_id |
| SRV-VAL-005 | Граф зависимостей ацикличен |
| SRV-VAL-006 | catalog_layer = technical → portal_visibility = HIDDEN |
| SRV-VAL-007 | RETIRED сервис без ACTIVE офферингов и подписок |
| SRV-VAL-008 | DEPRECATED сервис не принимает новые подписки |
| SRV-VAL-009 | Деактивация категории запрещена при активных дочерних или активных сервисах |

Защита от циклов и пересечения периодов (R-03): EXCLUDE USING gist по tstzrange(valid_from, valid_to); проверка ацикличности в транзакции SERIALIZABLE или под pg_advisory_xact_lock(tenant).

## 5. Антипаттерны (запрещены)

- Категория = сервис.
- ServiceOffering = отдельный сервис.
- SupportingService = подкатегория.
- Зависимости как иерархия категорий.
- Дублирование SupportingService.
- Слишком гранулярные офферинги.
- Смешивание каталога с CMDB и оргструктурой.
- PUBLISHED офферинг без SLA.
- Workflow от другого сервиса.

## 6. API

`/service-categories`, `/services`, `/services/{id}/offerings`, `/service-offerings/{id}`, `/services/{id}/dependencies`, `/service-catalog` (публичный).

## 7. Коды ошибок

service.not_found, service.invalid_layer, service.invalid_source, service.invalid_lifecycle, service.has_active_offerings, service.has_active_subscriptions, service.no_primary_category, service_category.not_found, service_category.cycle_detected, service_category.has_children, service_category.has_services, service_category.depth_exceeded, service_offering.not_found, service_offering.no_sla, service_offering.invalid_delivery_mode, service_offering.workflow_service_mismatch, service_dependency.not_found, service_dependency.self_link, service_dependency.cycle_detected, service_dependency.duplicate, service.dependencies_unavailable.

## 8. Связи

- APP-06 — SLA/XLA на ServiceOffering; OLA/UC-профили на SupportingService.
- APP-05 — OLA-профили на SupportGroup.
- APP-16 — Workflow; workflows.service_id.
- APP-19 — Subscription.offering_id → ServiceOffering.
- APP-20 — ServiceContract (Phase 2).
- APP-09/APP-10 — не входят в каталог.
- PLT-05 — динамические поля для фильтров (не карточки сервиса).
- PLT-06, PLT-09, PLT-12.

## 9. Ограничения v1

- SupportingOffering (TSO) — v2.
- OfferingDependency — v2.
- UserGroup, UserType, VIP Level — v2.
- CMDB-интеграция — Phase 3.
- ServiceContract — APP-20, Phase 2.
- Глобальные шаблоны + overrides — открытый вопрос.
- Мультиязычность карточек — v2.
- Workflow — APP-16a (MVP упрощённый).
- Глубина категорий ≤ 10; граф зависимостей ацикличен.

## 10. Мониторинг

catalog.services.count, catalog.offerings.count, catalog.offerings.publish.rejected, catalog.dependencies.count, catalog.dependencies.cycle_detected, catalog.categories.depth_max, catalog.lifecycle.distribution, catalog.owner.load, catalog.portal.visible.count.

## 11. Открытые вопросы

1. Глобальные шаблоны сервисов + overrides (PLT-09) — v1 или per-tenant?
2. Аттачменты к карточкам сервиса — через PLT-09 или отдельная таблица?
3. Версионирование Workflow — как менять без ломки активных заявок?
4. criticality — фиксированный enum или справочник?
5. Мультиязычность карточек — v2?
6. ServiceOwner — один или несколько (co-owners)?
7. Импорт каталога — v2?
8. OfferingDependency — v2 или не нужен?
