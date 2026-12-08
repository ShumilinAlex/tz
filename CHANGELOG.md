# Changelog ТЗ

| Дата | Автор | Модуль | Изменение |
| --- | --- | --- | --- |
| 2026-12-01 | рабочая группа | — | Создан документ: глоссарий, контекст, роли, реестр, этапы, NFR, DoD |
| 2026-12-01 | рабочая группа | APP-19 | Проработан, статус Готово |
| 2026-12-01 | рабочая группа | APP-09, APP-10 | Добавлены org_units, addresses, locations с ltree, статус Готово |
| 2026-12-01 | рабочая группа | — | Добавлен раздел «Схема данных» (DBML), «Правила оформления ТЗ» |
| 2026-12-01 | рабочая группа | APP-19 | Добавлены portal_visibility, exclude_filter_json, SubscriptionExclusion (v2); обновлены разделы 5–18 |
| 2026-12-01 | рабочая группа | APP-08 | Добавлен portal_visibility |
| 2026-12-02 | рабочая группа | — | Приняты 10 решений по интеграции концепции каталога |
| 2026-12-02 | рабочая группа | — | Обновлён глоссарий: добавлены ServiceOffering, SupportingService, OLA/UC-профили, XLA, Catalog Layer, Delivery Source, Delivery Mode, Workflow, Workflow Step, Service Contract, Service Category Owner; обновлены Subscription, Resolution Order, Portal Visibility |
| 2026-12-02 | рабочая группа | APP-08 | Полное описание: service_categories, services, service_offerings, service_dependencies, service_category_links; статус Готово |
| 2026-12-03 | рабочая группа | APP-19 | Приведён к модели Subscription → ServiceOffering: offering_id, sla_override_id, трёхуровневый portal_visibility; фильтры по любым полям User |
| 2026-12-03 | рабочая группа | — | Добавлены APP-20 (Service Contract), обновлён реестр модулей, DBML; APP-06 переведён в статус «Требует обсуждения» |
| 2026-12-03 | рабочая группа | --- | v0.4: по итогам ревью APP-08, APP-10, APP-19 возвращены в «В работе»; разделены SLA и OLA; exclusion constraint для service_dependencies; уточнены правило tenant_id, NFR, состав Phase 1; добавлен раздел 13 |
| 2026-12-08 | владелец ТЗ | — | Перенос ТЗ v0.4 в репозиторий, часть 1: обзор, глоссарий, соглашения, фазы, NFR, реестр модулей |
| 2026-12-08 | владелец ТЗ | APP-08 | ТЗ v1: решения D-01…D-06 (один SLA на предложение; sla_id nullable в DRAFT; explicit без маршрута; публикация при превышении бюджета SLA с подтверждением; поведение без подписки по каналам; вывод сервиса); SRV-VAL-007 PUBLISHED вместо ACTIVE; добавлены SRV-VAL-010, service_offering.sla_budget_exceeded; DBML: sla_id nullable |
