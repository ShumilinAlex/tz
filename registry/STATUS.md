# Статус проработки ТЗ по модулям

_Данные — из `registry/modules.yaml`. Состояние на 2026-12-08 (ТЗ v0.4). В будущем файл генерируется скриптом._

Уровни проработки: **full** — подробное ТЗ; **draft** — рабочий файл начат; **none** — есть только справочное описание в реестре.

## Итоги

| Уровень | Кол-во | Модули |
| --- | --- | --- |
| full | 4 | APP-08, APP-09, APP-10, APP-19 |
| draft | 1 | APP-06 |
| none | 32 | остальные (PLT-01–16, APP-01–05, 07, 11–18, 20, 21) |

Всего модулей: 37 (16 PLT + 21 APP).

## Блокеры

- **APP-06** (требует обсуждения) блокирует APP-08, APP-10, APP-19.

## Модули с подробным ТЗ

| Модуль | Файл | DBML | Обсуждение |
| --- | --- | --- | --- |
| APP-08 Каталог сервисов | `spec/modules/app/APP-08-service-catalog.md` | `db/dbml/APP-08.dbml` | В работе |
| APP-09 Организационная структура | `spec/modules/app/APP-09-org-structure.md` | `db/dbml/APP-09.dbml` | Готово |
| APP-10 Адреса и локации | `spec/modules/app/APP-10-addresses-locations.md` | `db/dbml/APP-10.dbml` | В работе |
| APP-19 Управление подписками | `spec/modules/app/APP-19-subscriptions.md` | `db/dbml/APP-19.dbml` | В работе |

## Рабочий файл (draft)

| Модуль | Файл | DBML | Обсуждение |
| --- | --- | --- | --- |
| APP-06 SLA/OLA/UC/XLA | `spec/modules/app/APP-06-sla-ola-uc-xla.md` | `db/dbml/APP-06.dbml` | Требует обсуждения |

## Только схема без ТЗ модуля

- APP-16 Workflow — `db/dbml/APP-16.dbml`
- APP-20 Service Contract — `db/dbml/APP-20.dbml`
- PLT-02, PLT-03 — частично в `db/dbml/core.dbml` (users, tenants)

## Добавлено после ТЗ v0.4

- APP-21 Учёт трудозатрат — заготовка (2026-12-08, по прототипу UI-01); в ТЗ v0.4 модуля нет.

## По фазам: что ещё не проработано (Phase 1 / 1a)

Ядро Phase 1a без подробного ТЗ: APP-01 (заявки), APP-02, APP-03, APP-05, APP-07, APP-14; платформа PLT-01–13, PLT-16.
