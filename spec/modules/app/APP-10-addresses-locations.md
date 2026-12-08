---
id: APP-10
title: Адреса и локации
phase: "1/2"
status: Уточнено
discussion: В работе
blocked_by: [APP-06]
depends_on: [APP-09, APP-19]
owns_tables: [addresses, locations]
source: ТЗ v0.4, п. 4.5
---

# APP-10. Адреса и локации

Адресный справочник (ФИАС) и логические локации. Дерево через ltree.

## Таблицы

Схема — `db/dbml/APP-10.dbml`.

**addresses:** id, tenant_id (NULL для глобального ФИАС), parent_id, fias_id, fias_level, type (REGION/DISTRICT/CITY/STREET/HOUSE/ROOM), name, full_name, postal_code, path (LTREE), depth, status.

**locations:** id, tenant_id, address_id, name, type (OFFICE/WAREHOUSE/DATACENTER), status.

## Бизнес-правила

- tenant_id = NULL — только глобальный ФИАС (см. R-05: в DB-per-tenant записи с tenant_id = NULL предложено запретить, а ФИАС вынести в общую справочную БД);
- fias_id обязателен для глобальных;
- при синхронизации path пересчитывается, локальные ссылки не ломаются;
- Address/Location не являются Customer;
- один адрес — несколько локаций.

## Связи

APP-09 (org_units.address_id, location_id), APP-19 (локации в фильтрах подписок), users.location_id.

## Открытые вопросы / статус

В v0.4 модуль возвращён в «В работе» до фиксации контракта APP-06 и решения по R-05 (глобальный ФИАС и снимок адреса в БД тенанта: fias_guid + текст на момент сохранения).
