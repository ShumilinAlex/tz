# Этапы развития

_Источник: ТЗ v0.4, разделы 6 и 13.3._

## Phase 1 — MVP

### Phase 1a — ядро Service Desk

APP-01 (заявки), APP-02, APP-03, APP-05 (группы и очереди), APP-07 (календари), APP-14 (шаблоны ответов), email-канал, базовый SLA (одна политика на приоритет, без OLA/UC), аудит, роли, RU/EN. Одна сборка — RU (152-ФЗ); Western-сборка переносится в конец Phase 1b.

### Phase 1b — каталог и подписки

APP-08, APP-19 в SMB-режиме (NFR-MODEL-004) как основной сценарий; расширенные фильтры и exclude — за флагом функции; OLA-профили на SupportGroup; APP-16 (упрощённый workflow).

Каналы Phase 1: портал и email. Телефония, SMS и соцсети (VK, OK) — Phase 2; FB и IG — только Western-сборка. PLT-08 нужно привести в соответствие.

### Состав Phase 1 (исходный список)

1. Список заявок, фильтры, пагинация.
2. Работа с заявкой: карточка, статусы, назначение, комментарии, история, вложения.
3. Админка: пользователи, роли, справочники, категории, статусы, приоритеты, шаблоны, аудит.
4. Инциденты, приоритизация, SLA-таймеры.
5. Маршрутизация, очереди групп, ручное назначение.
6. SLA/OLA/UC/XLA (детали — после обсуждения APP-06).
7. Каталог сервисов: ServiceCategory, Service, ServiceOffering, ServiceDependency, ServiceCategoryLink.
8. Рабочие группы, членство, очередь, видимость, OLA-профили на SupportGroup.
9. Графики работы.
10. Календари праздников.
11. Заявки по email.
12. Шаблоны ответов.
13. Workflow (упрощённый): список шагов.
14. Подписки (APP-19): Subscription → ServiceOffering, фильтры, exclude, portal_visibility, materialization (заложена), resolution, audit.
15. Service Contract: только contract_ref в Subscription.

### Не входит в Phase 1

Запросы на обслуживание, изменения, массовые сбои, проблемы, полный Workflow, согласования, CMDB, Asset, Capacity, ServiceContract как сущность, SupportingOffering, SubscriptionExclusion, инкрементальное обновление, Redis.

## Phase 2

1. Запросы на обслуживание.
2. Изменения, RFC, кабинет изменений.
3. Массовые сбои.
4. Проблемы.
5. Workflow (полный): визуальный конструктор.
6. Согласования, сложные согласования.
7. SupportingOffering (TSO).
8. ServiceContract как сущность.
9. UserGroup, UserType, VIP Level.
10. SubscriptionExclusion (гибкие исключения).
11. OfferingDependency.
12. Инкрементальное обновление членства (pg_ivm / триггеры + воркеры).
13. XLA UX-метрики.

## Phase 3

1. CMDB, Asset, Capacity.
2. SLA-мониторинг (SLAM, CSI).
3. CMDB-интеграция (Service ↔ CI).
4. Redis-кэш членства.
5. Импорт каталога (CSV/XLSX/CMDB).
6. Мультиязычность карточек.
7. «Другие процессы» — перечень фиксируется отдельно.
