---
id: APP-09
title: Организационная структура
phase: "1"
status: Уточнено
discussion: Готово
depends_on: [APP-10, PLT-02]
owns_tables: [org_units]
source: ТЗ v0.4, п. 4.4
---

# APP-09. Организационная структура

Компании и подразделения. Древовидное хранение через ltree + parent_id.

## Требования

- иерархия компаний и подразделений;
- связь пользователей с подразделением (users.primary_org_unit_id);
- связь заявок с подразделением;
- привязка руководителей (manager_id);
- Customer-Подразделение привязывается к OrgUnit; все потомки наследуют;
- path включает tenant_id как первый элемент;
- один родитель в v1; DAG — v2;
- глубина ≤ 20; запрет циклов; деактивация вместо удаления;
- GiST-индекс для быстрых запросов.

## Таблица org_units

Схема — `db/dbml/APP-09.dbml`.

Поля: id, tenant_id, parent_id, type (COMPANY/DEPARTMENT/REGION/DIVISION), name, code, status, address_id (FK на addresses), location_id (FK на locations), manager_id, path (LTREE), depth, valid_from, valid_to.

Индексы: GiST по path, (tenant_id, parent_id), (tenant_id, status), unique (tenant_id, path).

## Бизнес-правила

- один родитель;
- запрет циклов;
- глубина ≤ 20;
- path начинается с tenant_<id>;
- деактивация запрещена при активных Customer, пользователях, подписках, дочерних узлах.

## Связи

APP-19 (Customer привязывается к OrgUnit; customer_depth — по дереву), APP-10 (address_id, location_id), PLT-02 (users.primary_org_unit_id, manager_id).

## Открытые вопросы

По исходному ТЗ отдельно не перечислены. Статус «Готово» сохранён (раздел 13 ТЗ его не меняет); вопросы R-04/R-05 по tenant_id и глобальным справочникам относятся ко всему проекту.
