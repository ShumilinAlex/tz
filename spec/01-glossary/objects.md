# Глоссарий: объекты системы

_Источник: ТЗ v0.4, п. 0.2._

| EN | RU | Определение |
| --- | --- | --- |
| Ticket | Заявка | Обращение пользователя с историей, комментариями, вложениями, связями. |
| Incident | Инцидент | Тип заявки: прерывание/снижение качества услуги. |
| Service Request | Запрос на обслуживание | Тип заявки: запрос стандартной услуги. |
| Change | Изменение | Тип заявки: запрос на изменение. |
| Problem | Проблема | Тип заявки: причина инцидентов. |
| Major Incident | Массовый сбой | Инцидент с массовым влиянием. |
| Service | Сервис | Устойчивая способность с владельцем, catalog_layer, delivery_source, жизненным циклом. Узел каталога. |
| Service Category | Категория сервиса | Дерево навигации. Без SLA и операционного владельца; есть владелец категории. |
| Service Catalog | Каталог сервисов | Комбинация: дерево категорий + граф сервисов + набор офферингов. |
| Service Offering (BSO) | Сервисное предложение (офферинг) | Упаковка сервиса: SLA, XLA, сегмент, delivery_mode, requestable. 1:N к сервису. |
| Supporting Service | Поддерживающий сервис | Внутренняя способность (catalog_layer = technical). Узел графа зависимостей. |
| Supporting Offering (TSO) | Уровень поддерживающего сервиса | v2. Гранулярный уровень внутри Supporting Service. |
| Service Dependency | Зависимость сервисов | Направленная связь «поддерживаемый → поддерживающий». Ацикличная. |
| Delivery Mode | Режим предоставления | workflow / explicit. |
| Catalog Layer | Слой каталога | business / technical. |
| Delivery Source | Источник предоставления | internal (OLA) / external (UC). |
| Workflow | Маршрут предоставления | First-class объект: шаги (Supporting Service / Support Group), последовательные/параллельные. MVP — упрощённый; Phase 2 — визуальный конструктор. |
| Workflow Step | Шаг маршрута | Элемент Workflow. |
| Category | Категория | Классификационная единица для заявок. (R-16: предложено переименовать в Ticket Category.) |
| Priority | Приоритет | Порядок обработки заявки. |
| Criticality | Критичность | Важность для бизнеса. |
| Impact | Влияние | Масштаб воздействия. |
| Status | Статус | Состояние заявки. |
| Status Model | Статусная модель | Дерево статусов с переходами. |
| Closing Code | Код закрытия | Причина закрытия. |
| Queue | Очередь | Список заявок, ожидающих назначения. |
| Role | Роль | Набор прав и обязанностей. |
| Permission | Право | Разрешение на действие. |
| Tenant | Тенант | Изолированная организация. |
| Company | Компания | Юридическое лицо. |
| Department | Подразделение | Организационная единица. |
| OrgUnit | Оргюнит | Обобщающий термин для организационной единицы. |
| Address | Адрес | Адресная единица на основе ФИАС. |
| Location | Локация | Физическое/логическое местоположение. |
| Locale | Локаль | Языковой код. |
| Language Pack | Языковой пакет | Пакет для дополнительной локали. |
| Subscription | Подписка | Связь Customer с ServiceOffering. Содержит sla_override_id, filter_json, exclude_filter_json, portal_visibility, priority, период. UI-alias: «Соглашение». |
| Subscription Filter | Фильтр подписки | Include-фильтр: условия AND на любые атрибуты User (стандартные и динамические PLT-05). |
| Subscription Exclude Filter | Exclude-фильтр подписки | Инвертированный фильтр: если пользователь проходит — подписка не применяется. Перебивает include. |
| Subscription Exclusion | Исключение подписки | Явное исключение OrgUnit / User / FILTER (v2). Перебивает include. |
| Subscription Priority | Приоритет подписки | Разрешение конфликтов. Уникален в (customer_id, offering_id). |
| Subscription Conflict | Конфликт подписок | Несколько активных подписок на один офферинг с одинаковым приоритетом. |
| Resolution Trace | Трассировка резолвинга | Запись проверенных подписок, gate-результатов, выбранной подписки. |
| Resolution Order | Порядок разрешения | Приоритет → глубина → условия → active_from → id. Gate до выбора. (См. R-06 / 13.5: предложено depth → priority → specificity → active_from → id.) |
| Portal Visibility | Видимость на портале | VISIBLE / HIDDEN / INHERIT. Иерархия: Subscription → ServiceOffering → Service. |
| Technical Subscription | Техническая подписка | Подписка с итоговым portal_visibility = HIDDEN. |
| User Subscription Membership | Членство в подписке | Материализованная связь user_id ↔ subscription_id. |
| Membership Materialization | Материализация членства | Пересчёт членства. |
| Incremental Refresh | Инкрементальное обновление | Пересчёт только затронутых. |
| Matched At | Метка совпадения | Время вычисления членства. |
| Membership Staleness | Устаревание членства | now() - matched_at. |
| Cache Stampede | Штурм кэша | Массовые промахи кэша. |
| Customer Depth | Глубина клиента | Расстояние от оргюнита пользователя до подразделения Customer. |
| Service Contract | Договор | Юридическая оболочка (APP-20, Phase 2). В MVP — Subscription.contract_ref. |
