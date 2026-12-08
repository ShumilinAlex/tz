---
id: APP-16
title: Workflow
phase: "1/2"
status: Расширим позже
discussion: В работе
depends_on: [APP-06, APP-08, APP-05]
owns_tables: [workflows, workflow_versions, workflow_steps]
source: ТЗ v0.4, п. 4.2 (APP-16), п. 6, раздел 9
---

# APP-16. Workflow

MVP — упрощённый; Phase 2 — полный.

- **MVP (APP-16a):** список шагов (Supporting Service / Support Group), последовательные/параллельные, условия применения.
- **Phase 2 (APP-16b):** визуальный конструктор, объекты на холсте, связи, действия, свойства, создание связанных объектов, уведомления, API-вызовы, таймеры, версионирование.

Таблицы (по реестру ТЗ): workflows, workflow_versions, workflow_steps. В DBML v0.4 описаны workflows и workflow_steps; workflow_versions отсутствует в схеме (в workflows есть поле version).

Связи: APP-08 (workflows.service_id; offering.workflow_id), APP-06 (обязательства по шагам), APP-05 (Support Group как шаг).

Открытые вопросы: версионирование Workflow без ломки активных заявок (вопрос 3 раздела 9); расширенный перечень шагов и триггеров (вопрос 15).
