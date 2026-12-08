---
id: APP-06
title: SLA/OLA/UC/XLA
phase: "1"
status: Уточнено
discussion: Требует обсуждения
blocks: [APP-08, APP-10, APP-19]
depends_on: [APP-03, APP-05, APP-07, APP-08, APP-16]
owns_tables: [slas, xla_policies, ola_profiles, uc_profiles, offering_ola_commitments, offering_uc_commitments]
source: ТЗ v0.4, п. 4.2 (APP-06), п. 13.1 (R-02, R-14), п. 13.4
---

# APP-06. SLA/OLA/UC/XLA

> Статус: **требует обсуждения**. Модуль блокирует APP-08, APP-10 и APP-19 (они ссылаются на `slas`). Детальная проработка — после обсуждения.

## 1. Назначение (из ТЗ v0.4)

Универсальный учёт соглашений:

- SLA-политики (P1–P4, календарь, эскалации);
- OLA/UC-профили как библиотеки на SupportingService и SupportGroup;
- XLA (CSAT/NPS);
- форма «Согласование обязательств» (Commitment Alignment);
- валидация обязательств (sum для последовательных, max для параллельных шагов).

SLA привязывается к ServiceOffering (default), override — на Subscription.

## 2. Минимальный контракт для разблокировки APP-08 и APP-19 (предложено, п. 13.4)

Статус: **предложено**, требует подтверждения владельца.

- **slas:** id, tenant_id, name, type (SLA | UC), calendar_id, status, цели по приоритетам в отдельной таблице `sla_targets` (sla_id, priority_id, response_minutes, resolution_minutes).
- **ola_profiles:** цели по SupportGroup; владелец задаётся двумя FK (support_group_id, supporting_service_id) с CHECK «ровно одно не NULL» вместо полиморфного owner_type/owner_id.
- **Пауза таймера:** статусы с признаком pauses_sla в APP-03.
- **Остаётся на обсуждение:** XLA, форма согласования, эскалации, UC с внешними поставщиками.

## 3. Замечания ревью, касающиеся модуля

- **R-02** (применено в DBML как note; миграция — предложено): slas.type ограничен значениями SLA и UC через CHECK; OLA хранится только в ola_profiles; FK sla_id и sla_override_id проверяют type = SLA.
- **R-14** (предложено): валидация OLA суммирует цели в рабочих минутах календаря исполняющей группы; при разных календарях сравнение — на эталонном интервале (5 рабочих дней). Паузы не входят в валидацию и учитываются только в таймере.
- **Полиморфный owner_type/owner_id в ola_profiles:** выбор между этой схемой и двумя отдельными таблицами (supporting_service_ola_profiles, support_group_ola_profiles) — на этапе проектирования APP-06. Предложенный контракт (раздел 2) выбирает вариант с двумя FK.

## 4. Таблицы (текущая редакция DBML v0.4)

Схема — `db/dbml/APP-06.dbml`. Таблицы: slas, xla_policies, ola_profiles, uc_profiles, offering_ola_commitments, offering_uc_commitments.

В DBML v0.4 таблицы `sla_targets` и два FK вместо полиморфного владельца пока нет: они описаны только в предложении п. 13.4. После подтверждения контракта DBML нужно обновить.

## 5. Связи

- APP-08: service_offerings.sla_id, xla_id; OLA/UC-профили на SupportingService.
- APP-19: subscriptions.sla_override_id.
- APP-05: библиотека OLA-профилей на SupportGroup (таблица support_group_ola_profiles).
- APP-16: шаги маршрута, к которым привязываются обязательства.
- APP-03: паузы SLA (pauses_sla).
- APP-07: календари.

## 6. Открытые вопросы

1. Состав SLA-политик: метрики, эскалации, календари.
2. Выбор схемы владельца ola_profiles (полиморфная или два FK).
3. Форма «Согласование обязательств»: UX и валидация (см. R-14).
4. UC с внешними поставщиками.
5. XLA в MVP (CSAT/NPS) — источник данных и агрегаты (NFR-MODEL-005).
6. Нет подтверждения числовых значений R-12.
