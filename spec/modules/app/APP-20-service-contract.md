---
id: APP-20
title: Service Contract
phase: "2"
status: Заготовка
discussion: Не начато
depends_on: [APP-19]
owns_tables: [service_contracts]
source: ТЗ v0.4, п. 4.2 (APP-20), R-15
---

# APP-20. Service Contract

Договор как юридическая оболочка (Phase 2). В MVP — только Subscription.contract_ref (мягкая ссылка).

Поля: id, customer_id, terms, sla_overrides_ref, billing_terms.

Таблицы: service_contracts (`db/dbml/APP-20.dbml`).

R-15 (предложено): в v1 один ACTIVE Customer на OrgUnit; в Phase 2 уникальность меняется на (org_unit_id, service_contract_id); поля contract_number и billing_info в customers помечаются deprecated в пользу APP-20.

Связи: APP-19 (Customer, Subscription), APP-06 (SLA overrides).
