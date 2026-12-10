# ТОиР-Проф — руководство по REST API

Версия API: **0.1.0** · Milestone 4
Базовый адрес: `http://127.0.0.1:8000` · Swagger UI: `/api/docs` · OpenAPI: `/api/openapi.json`
Машиночитаемый контракт: [`openapi.json`](openapi.json) (снят с работающего приложения: 61 путь / 89 операций).

---

## 1. Аутентификация

1. `POST /api/auth/login` с `{ "email", "password" }` → JWT (HS256, TTL 8 часов).
2. Дальше каждый запрос — с заголовком:

```
Authorization: Bearer <accessToken>
```

Демо-учётные записи (пароль `toirprof`):

| Email | Роль | Область |
|---|---|---|
| `admin@pmz.ru` | admin | всё |
| `gromov@pmz.ru` | manager | чтение и отчёты |
| `belov@pmz.ru` | engineer | справочники, заявки, аналитика |
| `ivanov@pmz.ru` | master | только свой цех (МСЦ) |
| `kuznetsov@pmz.ru` | crew_member | свои заявки |

Роли: `admin`, `manager`, `engineer`, `master`, `crew_member`.
Нет токена/просрочен → **401**, роль не подходит или мастер чужого цеха → **403**.

Самостоятельная регистрация: `POST /api/auth/register` — роль всегда
`crew_member`, учётная запись активна; дубль email/телефона → **409**.

---

## 2. Формат ответа (envelope)

Любой ответ — объект:

```json
{
  "success": true,
  "data": { },
  "message": "OK",
  "error_code": null
}
```

Ошибка:

```json
{
  "success": false,
  "data": null,
  "message": "Поле 'dateTo': окончание периода раньше начала",
  "error_code": "VALIDATION_ERROR"
}
```

Исключение — бинарные ответы (`GET /api/reports/download/{token}`) и поток SSE.

### Коды

| Код | Когда | `error_code` |
|---|---|---|
| 200 | чтение/операция | — |
| 201 | создание (заявка, пользователь, регистрация) | — |
| 400 | валидация, в `data.field` — проблемное поле | `VALIDATION_ERROR` |
| 401 | нет/просрочен/неверен токен, неверный пароль | `UNAUTHORIZED`, `TOKEN_EXPIRED`, `INVALID_CREDENTIALS` |
| 403 | RBAC, чужой цех, деактивированный счёт | `FORBIDDEN`, `USER_DISABLED` |
| 404 | объект/токен не найден | `NOT_FOUND` |
| 409 | уникальность, FK, триггеры БД | `CONFLICT` |
| 410 | ссылка на отчёт истекла | `REPORT_EXPIRED` |
| 429 | превышен rate limit | `RATE_LIMIT_EXCEEDED` |
| 500 | внутренняя ошибка (без стектрейса) | `INTERNAL_ERROR` |

---

## 3. Rate limit

Не более `RATE_LIMIT_PER_MINUTE` запросов в минуту с одного клиента
(по умолчанию 120). Клиент определяется по токену, без токена — по IP.
Превышение → **429** с заголовком `Retry-After` (секунды до освобождения окна).

Не считаются: `GET /api/health`, SSE-поток, OpenAPI, CORS preflight.
Отключается переменной `RATE_LIMIT_ENABLED=false` (тесты работают с выключенным).

---

## 4. Отчёты

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/reports` | каталог типов отчётов |
| POST | `/api/reports/export` | сформировать файл, вернуть временную ссылку |
| GET | `/api/reports/download/{token}` | скачать файл, пока живёт ссылка |

Типы: `workshop-summary` (PDF), `downtime` (PDF), `work-orders` (XLSX),
`materials` (XLSX), `materials-report` (PDF), `equipment-card` (PDF),
`work-order-card` (PDF), `crew-efficiency` (PDF).

Параметры `params`: `dateFrom` и `dateTo` — обязательны для отчётов за период
(`workshop-summary`, `downtime`, `work-orders`, `materials`, `materials-report`,
`crew-efficiency`); `workshopId` необязателен (мастеру подставляется его цех);
`equipmentId` — для `equipment-card`; `orderId` — для `work-order-card`.
Отсутствующий обязательный параметр → **400** с указанием поля.

Ответ экспорта:

```json
{
  "success": true,
  "data": {
    "url": "/api/reports/download/60782b8db4a04516b49b8e1057b70961",
    "token": "60782b8db4a04516b49b8e1057b70961",
    "expiresAt": "2026-12-01T00:30:15+00:00",
    "fileName": "workshop-summary_2026-01-01_2026-12-31.pdf",
    "contentType": "application/pdf",
    "sizeBytes": 50559,
    "ttlSeconds": 15
  },
  "message": "Отчёт сформирован: ссылка действует ограниченное время",
  "error_code": null
}
```

Ссылка живёт `REPORT_TTL_SECONDS` секунд (по умолчанию **15**). Файл лежит в
`api/var/reports/` под именем UUID. После истечения — **410 Gone**; неизвестный
токен — **404**. Ссылка самодостаточна: токен и есть право доступа.


---

## 5. Реестр эндпоинтов

Полный список — 61 путь / 89 операций — в [openapi.json](openapi.json).
В столбце «Обязательные параметры» указаны параметры пути и тела запроса;
все необязательные query-параметры перечислены в описании операции.

### 5.1 Аутентификация и профиль

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| POST | `/api/auth/login` | вход, выдаёт JWT | body: `email`, `password` |
| POST | `/api/auth/register` | саморегистрация (роль `crew_member`) | body: `email`, `phone`, `lastName`, `firstName`, `password` |
| GET | `/api/auth/me` | профиль текущего пользователя | — |

### 5.2 Система

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/health` | проверка живости и состояния БД | — |
| GET | `/api/dashboard/events` | SSE-поток событий (токен в `?token=`) | — |

### 5.3 Оборудование

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/equipment` | список; фильтры `workshopId`, `status`, `model`, `criticality`, `search`, `includeRetired` | — |
| POST | `/api/equipment` | добавить единицу | body |
| GET | `/api/equipment/select` | лёгкий список для выпадающих списков | — |
| GET | `/api/equipment/{equipment_id}` | карточка: паспорт, история статусов, заявки | `equipment_id` |
| PUT | `/api/equipment/{equipment_id}` | изменить паспортные данные | `equipment_id`, body |
| DELETE | `/api/equipment/{equipment_id}` | удалить (при связях — 409) | `equipment_id` |
| PATCH | `/api/equipment/{equipment_id}/status` | сменить статус | `equipment_id`, body |

### 5.4 Виды ТО

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/maintenance-types` | список видов ТО (`includeInactive`) | — |
| POST | `/api/maintenance-types` | создать вид ТО | body |
| GET | `/api/maintenance-types/{type_id}` | карточка вида ТО | `type_id` |
| PUT | `/api/maintenance-types/{type_id}` | изменить вид ТО | `type_id`, body |
| DELETE | `/api/maintenance-types/{type_id}` | удалить (используемый — 409) | `type_id` |

### 5.5 График ТО

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/maintenance-schedule` | список; фильтры `workshopId`, `equipmentId`, `maintenanceTypeId`, `status`, `dateFrom`, `dateTo` | — |
| POST | `/api/maintenance-schedule` | создать запись графика | body |
| GET | `/api/maintenance-schedule/upcoming` | ближайшие ТО (`days`) | — |
| GET | `/api/maintenance-schedule/overdue` | просроченные ТО | — |
| GET | `/api/maintenance-schedule/{schedule_id}` | карточка записи | `schedule_id` |
| PUT | `/api/maintenance-schedule/{schedule_id}` | изменить запись | `schedule_id`, body |
| DELETE | `/api/maintenance-schedule/{schedule_id}` | удалить запись (есть заявка — 409) | `schedule_id` |
| PATCH | `/api/maintenance-schedule/{schedule_id}/status` | сменить статус записи | `schedule_id`, body |
| POST | `/api/maintenance-schedule/{schedule_id}/plan` | создать заявку из записи | `schedule_id` |
| POST | `/api/schedule/{schedule_id}/create-order` | алиас `plan` | `schedule_id` |
| POST | `/api/maintenance-schedule/{schedule_id}/complete` | отметить ТО выполненной; планирует следующую запись | `schedule_id`, body (опционально: `completedDate`, `notes`) |

### 5.6 Заявки

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/work-orders` | список; фильтры `workshopId`, `status`, `priority`, `orderType`, `assignedCrewId`, `equipmentId`, `dateFrom`, `dateTo`, `search` | — |
| POST | `/api/work-orders` | создать заявку | body: `equipmentId`, `title` |
| GET | `/api/work-orders/select` | лёгкий список для выпадающих списков | — |
| GET | `/api/work-orders/by-number/{number}` | заявка по номеру `Z-ГГГГ-NNNN` | `number` |
| GET | `/api/work-orders/{order_id}` | карточка заявки с таймлайном | `order_id` |
| PUT | `/api/work-orders/{order_id}` | изменить заявку | `order_id`, body |
| DELETE | `/api/work-orders/{order_id}` | удалить заявку (только «Создана») | `order_id` |
| PATCH | `/api/work-orders/{order_id}/status` | сменить статус по матрице переходов | `order_id`, body |
| POST | `/api/work-orders/{order_id}/crew` | назначить бригаду | `order_id`, body: `crewId` |
| POST | `/api/work-orders/{order_id}/start` | начать работы | `order_id` |
| POST | `/api/work-orders/{order_id}/complete` | завершить работы со списанием | `order_id`, body: `completionReport` |
| POST | `/api/work-orders/{order_id}/close` | закрыть заявку | `order_id`, body (опционально: `comment`) |
| GET | `/api/work-orders/{order_id}/materials` | списания материалов по заявке | `order_id` |
| GET | `/api/work-orders/{order_id}/cost` | стоимость материалов заявки | `order_id` |

### 5.7 Материалы

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/materials` | список; `search`, `includeInactive`, `onlyShortage` | — |
| POST | `/api/materials` | создать материал | body |
| GET | `/api/materials/select` | лёгкий список | — |
| GET | `/api/materials/shortages` | позиции с дефицитом | — |
| GET | `/api/materials/{material_id}` | карточка материала | `material_id` |
| PUT | `/api/materials/{material_id}` | изменить (остаток — только поступлением) | `material_id`, body |
| DELETE | `/api/materials/{material_id}` | удалить (использован — 409) | `material_id` |
| POST | `/api/materials/{material_id}/receipt` | поступление на склад | `material_id`, body: `quantity` |

### 5.8 Бригады

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/crews` | список бригад (состав, активные заявки, загрузка) | — |
| POST | `/api/crews` | создать бригаду | body |
| GET | `/api/crews/select` | лёгкий список | — |
| GET | `/api/crews/{crew_id}` | карточка бригады с загрузкой | `crew_id` |
| PUT | `/api/crews/{crew_id}` | изменить бригаду | `crew_id`, body |
| DELETE | `/api/crews/{crew_id}` | удалить бригаду | `crew_id` |
| POST | `/api/crews/{crew_id}/members` | добавить участника | `crew_id`, body: `userId` |
| POST | `/api/crews/{crew_id}/members/{user_id}` | добавить участника (id в пути) | `crew_id`, `user_id` |
| DELETE | `/api/crews/{crew_id}/members/{user_id}` | убрать участника | `crew_id`, `user_id` |

Элемент списка бригад содержит состав (`memberCount`), `activeOrders` —
число заявок в активных статусах (`Создана`, `Назначена`, `В работе`,
`Ожидает материалов`) и `workloadPercent` — их долю в процентах от всех
активных заявок. В карточке бригады эти значения те же.

### 5.9 Пользователи

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/users` | список пользователей; фильтры `search`, `role`, `workshopId`, `includeInactive` | — |
| POST | `/api/users` | создать пользователя | body: `email`, `phone`, `lastName`, `firstName`, `password`, `role` |
| GET | `/api/users/select` | лёгкий список | — |
| GET | `/api/users/{user_id}` | карточка пользователя | `user_id` |
| PUT | `/api/users/{user_id}` | изменить пользователя (в т.ч. роль и цех) | `user_id`, body |
| PATCH | `/api/users/{user_id}/active` | деактивировать/активировать | `user_id`, body: `isActive` |
| DELETE | `/api/users/{user_id}` | запрещено (всегда 409) | `user_id` |

Права: создание, изменение и блокировка — **только admin**. Чтение списка и
карточки доступно администратору и мастеру; мастер видит только сотрудников
своего цеха (включая членов своих бригад), запрос чужого цеха → **403**.

### 5.9a Цеха и роли

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/workshops` | справочник цехов | — |
| GET | `/api/workshops/{workshop_id}` | карточка цеха | `workshop_id` |
| POST | `/api/workshops` | создать цех | body: `code`, `name` |
| PUT | `/api/workshops/{workshop_id}` | изменить цех | `workshop_id`, body |
| DELETE | `/api/workshops/{workshop_id}` | удалить цех (есть зависимые записи — 409) | `workshop_id` |
| GET | `/api/roles` | справочник ролей | — |
| GET | `/api/roles/{role_id}` | карточка роли | `role_id` |
| POST | `/api/roles` | создать роль | body: `code`, `name` |
| PUT | `/api/roles/{role_id}` | изменить роль | `role_id`, body |
| DELETE | `/api/roles/{role_id}` | удалить роль (есть сотрудники — 409) | `role_id` |

Права: **только admin** (справочники цехов и ролей верхнего уровня).

Код роли задаёт права доступа (перечень — в `api/app/core/rbac.py`), поэтому
код системной роли (`admin`, `manager`, `engineer`, `master`,
`crew_member`) и код роли с закреплёнными сотрудниками изменить нельзя —
**409**. Название и описание меняются свободно.

> **Ограничение.** Права в проекте сопоставлены кодам ролей в коде
> (`app/core/rbac.py`), а не записям в таблице `roles`. Роль, созданная
> через `POST /api/roles`, существует в справочнике, но её код ещё не
> входит ни в один набор прав — сотрудник с такой ролью получит **403** на
> закрытых эндпоинтах, пока код не будет добавлен в `rbac.py`. Переименование
> и описание такой роли работают, удаление — свободное (если на неё не
> закреплены сотрудники).

Удаление цеха блокируется (**409**), если на него ссылаются оборудование,
сотрудники или бригады: сначала переведите записи в другой цех.

### 5.9b Журнал операций

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/operation-log` | журнал аудита; фильтры `userId`, `tableName`, `operation`, `dateFrom`, `dateTo` | — |

Права: **admin** и **manager**. Журнал наполняют триггеры БД — приложение
только читает. Таблица `users` намеренно не аудируется, поэтому хешей
паролей в журнале нет. Сортировка — от новых записей к старым.

Ответ — `Page<OperationLogOut>`:

```json
{
  "id": 661,
  "userId": 3,
  "userFullName": "Белов Игорь Алексеевич",
  "tableName": "work_orders",
  "recordId": 205,
  "operation": "INSERT",
  "oldValues": null,
  "newValues": { "number": "Z-2027-0007", "status": "Создана" },
  "createdAt": "2026-12-01T00:48:47.266682+00:00"
}
```

### 5.9c Глобальный поиск

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/search` | поиск по номеру заявки, инвентарному номеру, ФИО | query: `q` (≥ 2 символов) |

Права: любой авторизованный; мастер и член бригады видят только объекты
своей области (свой цех и цеха своих бригад).

Ответ — сгруппированный список: в каждой позиции есть **тип** и
**идентификатор**, чтобы клиент сразу открыл карточку.

```json
{
  "query": "Z-2026-0001",
  "total": 2,
  "groups": [
    {
      "type": "work_order",
      "label": "Заявки",
      "count": 1,
      "items": [
        {
          "id": 12,
          "type": "work_order",
          "title": "Z-2026-0001",
          "subtitle": "Обрыв ремня привода станка 16К20"
        }
      ]
    }
  ]
}
```

Пустой запрос или запрос короче двух символов → **400** с полем `q`.

### 5.10 Аналитика

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/dashboard/summary` | сводка дашборда; `ordersByStatus` | — |
| GET | `/api/analytics/dashboard-summary` | алиас сводки дашборда | — |
| GET | `/api/analytics` | распределения и тренд; `period`, `orderType` | — |
| GET | `/api/analytics/downtime` | динамика простоев; `period` | — |
| GET | `/api/analytics/downtime-dynamics` | алиас динамики простоев | — |
| GET | `/api/analytics/materials` | расход материалов: `top`, `timeline` | — |
| GET | `/api/analytics/maintenance` | график ТО: план/факт, `byWorkshop`, `timeline` | — |
| GET | `/api/analytics/crews` | рейтинг бригад | — |

Параметры аналитики: `dateFrom`, `dateTo` (период, по умолчанию — последние
30 дней), `workshopId` (цех), `period` = `day|week|month`, `orderType` =
`Плановая|Аварийная|Текущая`.

### 5.11 Отчёты

| Метод | Путь | Назначение | Обязательные параметры |
|---|---|---|---|
| GET | `/api/reports` | каталог типов отчётов и их параметров | — |
| POST | `/api/reports/export` | сформировать файл, вернуть временную ссылку | body: `reportType`, `params` |
| GET | `/api/reports/download/{token}` | скачать отчёт (после TTL — 410) | `token` |

Типы отчётов: `workshop-summary` (PDF), `downtime` (PDF), `work-orders` (XLSX),
`materials` (XLSX), `materials-report` (PDF), `equipment-card` (PDF),
`work-order-card` (PDF), `crew-efficiency` (PDF).

Параметры `params`: `dateFrom` и `dateTo` — обязательны для отчётов за период;
`workshopId` — необязателен (мастеру подставляется его цех); `equipmentId` —
для `equipment-card`; `orderId` — для `work-order-card`.


---

## 6. SSE (реальные события)

`GET /api/dashboard/events?token=<JWT>` → `text/event-stream`.

События: `work_order.created`, `work_order.status_changed`,
`equipment.status_changed`, `schedule.updated`, `material.low_stock`.
Heartbeat — `event: ping` каждые 15 секунд. Авторизация: `?token=` (для
браузерного EventSource) или `Authorization: Bearer`.

```
: connected

event: work_order.created
data: {"event":"work_order.created","timestamp":"2026-12-01T00:15:00+00:00","data":{"id":15,"number":"Z-2027-0007","status":"Создана"}}
```

---

## 7. Примеры curl (10 ключевых сценариев)

Все примеры — из корня проекта, `jq` — только для читаемого вывода.

### 1. Проверка живости

```bash
curl -s http://127.0.0.1:8000/api/health
```

### 2. Вход и сохранение токена

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@pmz.ru","password":"toirprof"}' | jq -r .data.accessToken)
```

### 3. Профиль

```bash
curl -s http://127.0.0.1:8000/api/auth/me -H "Authorization: Bearer $TOKEN"
```

### 4. Регистрация

```bash
curl -s -X POST http://127.0.0.1:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"petrov@pmz.ru","phone":"+79001234567",
       "lastName":"Петров","firstName":"Пётр",
       "password":"secret123","workshopId":1}'
```

Повторный запрос с тем же email/телефоном → 409.

### 5. Оборудование: фильтры и поиск

```bash
curl -s "http://127.0.0.1:8000/api/equipment?workshopId=1&status=В%20работе&model=16К20&search=стан&page=1&pageSize=10" \
  -H "Authorization: Bearer $TOKEN"
```

### 6. Заявка: полный жизненный цикл

```bash
# создать
curl -s -X POST http://127.0.0.1:8000/api/work-orders \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"orderType":"Плановая","priority":"Средний","equipmentId":2,
       "title":"ТО станка","plannedStart":"2027-02-01","plannedEnd":"2027-02-03"}'

# назначить бригаду → начало → завершение со списанием → закрытие
curl -s -X POST http://127.0.0.1:8000/api/work-orders/15/crew \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"crewId":1}'
curl -s -X POST http://127.0.0.1:8000/api/work-orders/15/start -H "Authorization: Bearer $TOKEN"
curl -s -X POST http://127.0.0.1:8000/api/work-orders/15/complete \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"completionReport":"Готово","materials":[{"materialId":1,"quantity":2}]}'
curl -s -X POST http://127.0.0.1:8000/api/work-orders/15/close \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}'
```

Недопустимый переход, занятая бригада, недостаток материала → 409 с номером
заявки и требуемым количеством.

Заявку на оборудование «Выведено из эксплуатации» создать нельзя → 409 с полем
`equipmentId`. Заявку в статусе «Создана» можно удалить (автор, мастер своего
цеха или администратор); в остальных статусах → 409:

```bash
curl -s -X DELETE "http://127.0.0.1:8000/api/work-orders/15" \
  -H "Authorization: Bearer $TOKEN"
```

### 7. График ТО → заявка

```bash
curl -s "http://127.0.0.1:8000/api/maintenance-schedule/upcoming?days=7" \
  -H "Authorization: Bearer $TOKEN"

# заявка из записи графика (алиас /api/schedule/4/create-order делает то же)
curl -s -X POST http://127.0.0.1:8000/api/maintenance-schedule/4/plan \
  -H "Authorization: Bearer $TOKEN"

# отметка о выполнении ТО: статус «Выполнено» + следующая запись по периодичности
curl -s -X POST http://127.0.0.1:8000/api/maintenance-schedule/4/complete \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}'
```

### 8. Аналитика и дашборд

```bash
curl -s "http://127.0.0.1:8000/api/dashboard/summary" -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/dashboard-summary" -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics?dateFrom=2026-01-01&dateTo=2026-12-31&period=month&orderType=Аварийная" \
  -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/downtime?period=week" -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/downtime-dynamics?period=week" -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/materials?dateFrom=2026-01-01&dateTo=2026-12-31" \
  -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/maintenance?dateFrom=2027-01-01&dateTo=2027-12-31" \
  -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/analytics/crews" -H "Authorization: Bearer $TOKEN"
```

### 9. Отчёт: экспорт и скачивание (ссылка 15 с)

```bash
RESP=$(curl -s -X POST http://127.0.0.1:8000/api/reports/export \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"reportType":"workshop-summary","params":{"dateFrom":"2026-01-01","dateTo":"2026-12-31","workshopId":1}}')
URL=$(echo "$RESP" | jq -r .data.url)

curl -s -o report.pdf "http://127.0.0.1:8000$URL"      # 200, %PDF
sleep 16
curl -s "http://127.0.0.1:8000$URL"                    # 410 REPORT_EXPIRED
```

Типы: `workshop-summary`, `downtime`, `materials-report`, `equipment-card`,
`work-order-card`, `crew-efficiency` (PDF), `work-orders`, `materials` (XLSX).
Карточки требуют id объекта вместо периода:

```bash
curl -s -X POST "http://127.0.0.1:8000/api/reports/export" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"reportType":"equipment-card","params":{"equipmentId":1}}'
```

### 10. SSE-поток

```bash
curl -N "http://127.0.0.1:8000/api/dashboard/events?token=$TOKEN"
```

В другом терминале создайте заявку — в потоке появится `work_order.created`;
раз в 15 с приходит `event: ping`.

### 11. Управление справочниками: цеха и роли

```bash
# создать цех
curl -s -X POST http://127.0.0.1:8000/api/workshops \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"code":"ЦН","name":"Цех новый"}'

# изменить и удалить
curl -s -X PUT http://127.0.0.1:8000/api/workshops/4 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Цех новый (переименован)"}'
curl -s -X DELETE http://127.0.0.1:8000/api/workshops/4 -H "Authorization: Bearer $TOKEN"

# роли: создать, переименовать, удалить
curl -s -X POST http://127.0.0.1:8000/api/roles \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"code":"qa_lead","name":"Инженер ОТК","description":"Приёмка работ"}'
curl -s -X PUT http://127.0.0.1:8000/api/roles/6 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Инженер ОТК (переименован)"}'
curl -s -X DELETE http://127.0.0.1:8000/api/roles/6 -H "Authorization: Bearer $TOKEN"
```

Дубликат кода цеха или роли → **409**. Цех с оборудованием, сотрудниками или
бригадами удалить нельзя → **409**. Код системной роли изменить нельзя →
**409**.

### 12. Журнал операций

```bash
# последние записи журнала
curl -s "http://127.0.0.1:8000/api/operation-log?pageSize=10" -H "Authorization: Bearer $TOKEN"

# правки материалов конкретного пользователя за период
curl -s "http://127.0.0.1:8000/api/operation-log?userId=1&tableName=materials&operation=UPDATE&dateFrom=2026-01-01&dateTo=2026-12-31" \
  -H "Authorization: Bearer $TOKEN"
```

### 13. Глобальный поиск

```bash
curl -s "http://127.0.0.1:8000/api/search?q=Z-2026-0001" -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/search?q=EQ-001"        -H "Authorization: Bearer $TOKEN"
curl -s "http://127.0.0.1:8000/api/search?q=Иванов"        -H "Authorization: Bearer $TOKEN"
```

Ответ — сгруппированный список (`data.groups[]`), в каждой позиции — тип и
идентификатор. Запрос короче двух символов → **400** с полем `q`.

---

## 8. Переменные окружения API

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg://toirprof:toirprof@127.0.0.1:55433/toirprof` | подключение к БД |
| `JWT_SECRET` | dev-значение | подпись токена (обязательна в проде) |
| `JWT_TTL_MINUTES` | `480` | время жизни токена |
| `CORS_ORIGINS` | `http://localhost:5173,...` | источники Web |
| `REPORT_TTL_SECONDS` | `15` | жизнь ссылки на отчёт |
| `REPORT_DIR` | `api/var/reports` | каталог файлов отчётов |
| `SSE_HEARTBEAT_SECONDS` | `15` | период `event: ping` |
| `RATE_LIMIT_ENABLED` | `true` | включён ли rate limit |
| `RATE_LIMIT_PER_MINUTE` | `120` | запросов в минуту с клиента |
| `LOG_LEVEL` | `INFO` | уровень логирования |

---

## 9. Ограничения и замечания

- JSON — camelCase, БД — snake_case; даты — ISO 8601.
- Мастер (`master`) видит только свой цех; в отчётах `workshopId` подставляется
  принудительно, запрос чужого цеха → 403.
- Отчёты хранятся в памяти процесса (токен → файл). При нескольких воркерах
  Uvicorn ссылку нужно открывать на том же воркере, либо использовать файловое
  хранилище — для демонстрации достаточно одного процесса.
- `GET /api/reports/download/{token}` не требует токена: ссылка одноразовая и
  живёт 15 секунд.
