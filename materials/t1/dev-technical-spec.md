# Переговорні — технічна специфікація для розробників

> Документ для команди, що реалізує продукт **із макета** (`booking-mockup.html`) і тікетів BOOK-01…04.
> Читається разом із `product-overview.md` (там модель даних, глосарій, наскрізні правила) — тут **як саме це збудувати**: стек, конфіг, конкурентність, повний API-референс, фронтенд, безпека, тести.

---

## Зміст

1. [Загальне та принципи](#1-загальне-та-принципи)
2. [Стек і структура проєкту](#2-стек-і-структура-проєкту)
3. [Конфігурація, автентифікація, серверний час](#3-конфігурація-автентифікація-серверний-час)
4. [Шар даних: схеми, індекси, інваріанти](#4-шар-даних-схеми-індекси-інваріанти)
5. [Робота з часом (office ↔ UTC, DST, сітка 15 хв)](#5-робота-з-часом-office--utc-dst-сітка-15-хв)
6. [Конкурентність та атомарність](#6-конкурентність-та-атомарність)
7. [Шар валідації (перевикористовувані правила)](#7-шар-валідації-перевикористовувані-правила)
8. [Безпека вводу](#8-безпека-вводу)
9. [API-референс (повний)](#9-api-референс-повний)
10. [Audit: реалізація історії](#10-audit-реалізація-історії)
11. [Фронтенд-архітектура (за макетом)](#11-фронтенд-архітектура-за-макетом)
12. [Нефункціональні вимоги](#12-нефункціональні-вимоги)
13. [Тестування](#13-тестування)
14. [Definition of Done](#14-definition-of-done)

---

## 1. Загальне та принципи

1. **Сервер — джерело правди.** Будь-яке правило, яке перевіряє фронт, **обов'язково** перевіряється на бекенді. Фронт-валідація лише для UX.
2. **Серверний час.** Усі часові порівняння беруть `serverNow` з єдиного інжектованого джерела часу (див. §3), ніколи з клієнта.
3. **Офісний час на вході/виході UI, UTC у сховищі** (див. §5).
4. **Ownership-доступ.** `ownerId` береться з сесії; клієнт не може його задати чи підмінити.
5. **Fail-closed валідація.** Приймаємо тільки відоме; усе інше → `400`, без запису.
6. **Детермінований порядок помилок** (precedence) — однаковий у коді й тестах (див. кожен ендпоінт).

---

## 2. Стек і структура проєкту

Рекомендований стек (можна адаптувати, якщо курс задає інший — головне зберегти контракти):

| Шар | Рекомендація | Альтернатива |
| --- | --- | --- |
| Frontend | React 18 + Vite, TypeScript | Vue 3 / Svelte |
| HTTP-клієнт | fetch-обгортка / TanStack Query | axios |
| Час (клієнт і сервер) | **Luxon** (IANA-зони, DST) | dayjs + plugin `timezone` |
| Backend | Node.js + Express (або Nest) | Fastify |
| БД | **MongoDB 6+ у replica set** (потрібні транзакції) | — |
| Драйвер | офіційний `mongodb` driver | Mongoose |
| Валідація DTO | Zod / Joi | ручні валідатори |
| Тести | Vitest/Jest + Supertest; Playwright для e2e | — |

> **Чому replica set:** транзакції MongoDB (для атомарної перевірки перетину/ліміту та запису події) працюють лише на replica set. Локально — `mongod --replSet rs0` + `rs.initiate()` або docker-compose.

**Структура (приклад, монорепо):**

```
/server
  /src
    /modules/bookings      # контролери, сервіс, репозиторій
    /modules/rooms         # availability
    /lib/time.ts           # office<->UTC, сітка 15хв, DST
    /lib/validation.ts     # перевикористовувані правила + коди
    /lib/errors.ts         # ApiError {code, message, fieldErrors}
    /lib/clock.ts          # Clock (інжектований час)
    /lib/db.ts             # connection, індекси
    app.ts
  /test
/client
  /src
    /api                   # api-клієнт, мапінг помилок
    /features/bookings     # List, Detail, Form, Cancel, Audit
    /features/availability # Search, RoomCard
    /lib/time.ts           # формат офісного часу для UI
    /lib/i18n              # укр. рядки, тексти помилок
```

---

## 3. Конфігурація, автентифікація, серверний час

### 3.1. Конфіг (env)

```
MONGODB_URI=mongodb://localhost:27017/?replicaSet=rs0
DB_NAME=rooms
OFFICE_TZ=Europe/Warsaw
OFFICE_OPEN=09:00
OFFICE_CLOSE=18:00
BOOKING_MIN_LEAD_MIN=30
BOOKING_HORIZON_DAYS=30
DURATION_MIN=30
DURATION_MAX=240
SLOT_STEP_MIN=15
ACTIVE_BOOKING_LIMIT=3
CANCEL_REASON_MAX=250
TITLE_MAX=100
DESCRIPTION_MAX=1000
# тест-режим:
CLOCK_OVERRIDE=            # ISO-рядок для фіксованого серверного часу (лише у тест-середовищі)
```

Усі бізнес-константи — **з конфігу**, не хардкод (тікети позначають їх як «review values», що можуть змінитися).

### 3.2. Автентифікація → `ownerId`

- Застосунок за автентифікаційним middleware. Будь-який ендпоінт без валідної сесії → `401` (до будь-яких інших перевірок).
- `req.auth = { userId }` формує middleware. `ownerId` для створення = `req.auth.userId`. Тіло запиту **не читає** `ownerId`.

```ts
function requireAuth(req, res, next) {
  const userId = resolveSession(req); // cookie/JWT — поза межами цих задач
  if (!userId) throw new ApiError(401, "UNAUTHENTICATED", "Потрібна автентифікація");
  req.auth = { userId };
  next();
}
```

### 3.3. Інжектований годинник

```ts
// lib/clock.ts
export interface Clock { now(): Date }                // UTC «зараз»
export const systemClock: Clock = { now: () => new Date() };
export const fixedClock = (iso: string): Clock => ({ now: () => new Date(iso) });
```

У бойовому середовищі — `systemClock`; у тестах/демо — `fixedClock(CLOCK_OVERRIDE)`. Сервіс отримує `Clock` через DI, ніколи не викликає `new Date()` безпосередньо в бізнес-логіці.

---

## 4. Шар даних: схеми, індекси, інваріанти

### 4.1. `rooms` (існує; для availability тільки читаємо)

```jsonc
{ "_id": "uuid", "name": "Смарагд", "capacity": 8, "isActive": true }
```

### 4.2. `bookings`

```jsonc
{
  "_id": "uuid",                     // назовні віддаємо як "id"
  "ownerId": "uuid",
  "roomId": "uuid",
  "title": "Планування спринту",
  "description": "…" ,               // або null
  "attendeeCount": 6,
  "startAt": ISODate("...Z"),        // UTC BSON Date
  "endAt":   ISODate("...Z"),
  "timeZone": "Europe/Warsaw",
  "status": "Confirmed",             // | "Cancelled"
  "version": 1,
  "createdAt": ISODate, "updatedAt": ISODate,
  "cancelledAt": null, "cancelledBy": null, "cancellationReason": null,
  "audit": [ /* події, див. §10 — НІКОЛИ не віддається у звичайній моделі */ ]
}
```

### 4.3. Індекси (створювати при старті)

```js
// перетин та availability: броні кімнати за часом
db.bookings.createIndex({ roomId: 1, status: 1, startAt: 1, endAt: 1 });
// список власника + сортування за startAt
db.bookings.createIndex({ ownerId: 1, startAt: 1 });
// сортування за createdAt
db.bookings.createIndex({ ownerId: 1, createdAt: 1 });
// підрахунок ліміту активних
db.bookings.createIndex({ ownerId: 1, status: 1, endAt: 1 });
db.rooms.createIndex({ isActive: 1, capacity: 1 });
```

> Перетин інтервалів **не можна** виразити унікальним індексом — тому запобігання перетину живе в транзакції (§6), а індекс лише пришвидшує перевірку.

### 4.4. Ключові інваріанти (мають виконуватись завжди)

- `1 <= attendeeCount <= room.capacity`;
- `endAt > startAt`, тривалість у `[30,240]`, обидва кратні 15 хв;
- `version >= 1`, монотонно зростає на реальних змінах;
- для `Confirmed`: `cancelledAt == null && cancelledBy == null`;
- для `Cancelled`: `cancelledAt != null && cancelledBy != null`;
- кожна операція зі зміною стану додає рівно одну подію в `audit`.

---

## 5. Робота з часом (office ↔ UTC, DST, сітка 15 хв)

**Правило:** офісний `date`+`HH:mm` інтерпретуємо в `OFFICE_TZ` і конвертуємо в UTC **лише через IANA-зону** (Luxon), **ніколи** через фіксований offset `+01:00/+02:00` — інакше зламається на переході DST.

```ts
import { DateTime } from "luxon";

/** Офісний date+time -> UTC Date. Кидає 400, якщо час не існує (DST-діра). */
export function officeToUtc(date: string, time: string): Date {
  const dt = DateTime.fromFormat(`${date} ${time}`, "yyyy-MM-dd HH:mm", { zone: OFFICE_TZ });
  if (!dt.isValid) throw new ApiError(400, "INVALID_REQUEST", "Некоректні дата/час");
  return dt.toUTC().toJSDate();
}
export function utcToOffice(d: Date) {
  return DateTime.fromJSDate(d, { zone: "utc" }).setZone(OFFICE_TZ);
}
export const toMin = (t: string) => +t.slice(0,2)*60 + +t.slice(3,5);
export const onGrid = (t: string) => toMin(t) % SLOT_STEP_MIN === 0;
/** офісна локальна дата для старту броні (для фільтра дат у BOOK-04) */
export const officeDateOf = (startAt: Date) => utcToOffice(startAt).toFormat("yyyy-MM-dd");
```

**DST-нюанси:**
- Перехід у `Europe/Warsaw` відбувається о 02:00–03:00 — **поза** робочими годинами 09–18, тож на валідних бронях діри/дублі не трапляються. Але конвертацію все одно робимо через зону (не offset), бо тривалість у хвилинах рахуємо **в офісних годинах**, а `endAt-startAt` в UTC у дні переходу може відрізнятись на годину.
- **Висновок для коду:** тривалість перевіряй за **офісними** `startTime/endTime` (`toMin(end)-toMin(start)`), а `startAt/endAt` зберігай сконвертованими в UTC. Не рахуй тривалість як різницю UTC-дат.

---

## 6. Конкурентність та атомарність

Три місця, де можлива гонка: **версія** (edit/cancel), **перетин** (create/edit transfer), **ліміт активних** (create). Плюс вимога **атомарності стану й події**.

### 6.1. Атомарність «стан + подія audit»

Оскільки `audit` **вбудований** у документ броні, зміна стану і запис події — це **одна** операція над одним документом → атомарна за замовчуванням:

```ts
// CREATE: один insert із початковою подією
await bookings.insertOne({ ...doc, version: 1, audit: [createdEvent] });

// CANCEL / EDIT: один update із $set + $inc + $push події
await bookings.updateOne(
  { _id: id, version: expectedVersion /* + умови статусу */ },
  { $set: {...changes, updatedAt: now}, $inc: { version: 1 }, $push: { audit: event } }
);
```

Саме тому модель тримає `audit` у документі, а не в окремій колекції — не треба двофазного коміту для «ніколи не репортуй успіх, якщо збережено лише одну частину».

### 6.2. Оптимістична конкурентність (версія)

`PATCH`/`cancel` використовують `version` у фільтрі update. Якщо `matchedCount === 0` — розрізняємо причину **додатковим читанням**:

```ts
const res = await bookings.updateOne(
  { _id: id, version: expectedVersion, status: "Confirmed" },
  { $set, $inc: { version: 1 }, $push: { audit } }
);
if (res.matchedCount === 0) {
  const cur = await bookings.findOne({ _id: id }, { projection: { version:1, status:1, ownerId:1 } });
  if (!cur) throw new ApiError(404, "BOOKING_NOT_FOUND");
  if (cur.ownerId !== ownerId) throw new ApiError(403, "FORBIDDEN");
  if (cur.status !== "Confirmed") throw new ApiError(422, "BOOKING_NOT_EDITABLE");
  throw new ApiError(409, "VERSION_CONFLICT");     // версії різні
}
```

> Фільтр по `version` гарантує, що **два однакові `expectedVersion` не можуть обидва закомітитись** — другий отримає `matchedCount === 0` → `409`.

### 6.3. Перетин і ліміт — у транзакції

Перетин/ліміт вимагають «прочитати-потім-записати», тож обгортаємо в транзакцію з повтором на `WriteConflict`:

```ts
await withTxnRetry(async (session) => {
  // ліміт (лише create)
  const active = await bookings.countDocuments(
    { ownerId, status: "Confirmed", endAt: { $gt: now } }, { session });
  if (active >= ACTIVE_BOOKING_LIMIT) throw new ApiError(422, "ACTIVE_BOOKING_LIMIT");

  // перетин: будь-яка Confirmed бронь кімнати з [start,end), крім себе
  const clash = await bookings.findOne({
    roomId, status: "Confirmed",
    _id: { $ne: id },                 // для create умову з _id прибрати
    startAt: { $lt: endAt }, endAt: { $gt: startAt }   // half-open overlap
  }, { session });
  if (clash) throw new ApiError(409, "ROOM_UNAVAILABLE");

  await bookings.insertOne(doc, { session }); // або updateOne для edit
});
```

- Запит перетину `startAt < endAt_new && endAt > startAt_new` — це і є `[start,end)` overlap; суміжні (`endAt == startAt_new`) **не** ловляться — коректно.
- `withTxnRetry` ловить `TransientTransactionError`/`WriteConflict` і повторює транзакцію (до N разів).
- Для edit із `version` — об'єднати §6.2 і §6.3 в одній транзакції: спершу умовний update по версії, потім перевірка перетину перед комітом (або навпаки, зберігаючи precedence §9).

---

## 7. Шар валідації (перевикористовувані правила)

Один модуль, який викликають і BOOK-01, і BOOK-02 (edit), і BOOK-04 (availability). Кожна функція повертає `ApiError` або нічого.

```ts
export function validateTitle(raw: string) {
  const t = raw.trim();
  if ([...t].length === 0) return err(422, "TITLE_REQUIRED", { title: "Вкажіть назву" });
  if ([...t].length > TITLE_MAX) return err(422, "TITLE_TOO_LONG", { title: `Максимум ${TITLE_MAX}` });
  return { value: t };
}
export function normalizeDescription(raw: string|null|undefined) {
  if (raw == null) return { value: null };
  const d = raw.trim();
  if (d === "") return { value: null };
  if ([...d].length > DESCRIPTION_MAX) return err(422, "DESCRIPTION_TOO_LONG", { description: "Задовге" });
  return { value: d };
}
export function validateAttendees(n: number, capacity: number) {
  if (!Number.isInteger(n)) return err(400, "INVALID_REQUEST");
  if (n < 1) return err(422, "ATTENDEE_COUNT_OUT_OF_RANGE", { attendeeCount: "Мінімум 1" });
  if (n > capacity) return err(422, "CAPACITY_EXCEEDED", { attendeeCount: `Місткість ${capacity}` });
}
export function validateInterval(date, start, end) {
  if (!onGrid(start) || !onGrid(end)) return err(422, "INVALID_TIME_RANGE", { endTime: "Крок 15 хв" });
  const dur = toMin(end) - toMin(start);
  if (dur <= 0) return err(422, "INVALID_TIME_RANGE", { endTime: "Кінець пізніше за початок" });
  if (dur < DURATION_MIN || dur > DURATION_MAX) return err(422, "INVALID_TIME_RANGE", { endTime: `30–240 хв` });
}
export function validateOfficeHours(date, start, end) {
  const dow = DateTime.fromISO(date, { zone: OFFICE_TZ }).weekday; // 6,7 = сб,нд
  if (dow >= 6) return err(422, "OUTSIDE_OFFICE_HOURS", { date: "Лише Пн–Пт" });
  if (toMin(start) < toMin(OFFICE_OPEN) || toMin(end) > toMin(OFFICE_CLOSE))
    return err(422, "OUTSIDE_OFFICE_HOURS", { endTime: "09:00–18:00" });
}
export function validateWindow(startAt: Date, officeDate: string, now: Date) {
  if (startAt.getTime() < now.getTime() + BOOKING_MIN_LEAD_MIN*60000)
    return err(422, "OUTSIDE_BOOKING_WINDOW", { startTime: "Мінімум за 30 хв" });
  const maxDate = utcToOffice(now).plus({ days: BOOKING_HORIZON_DAYS }).toFormat("yyyy-MM-dd");
  if (officeDate > maxDate) return err(422, "OUTSIDE_BOOKING_WINDOW", { date: "Не далі 30 днів" });
}
```

---

## 8. Безпека вводу

1. **Whitelist полів.** DTO-схема (Zod/Joi) `.strict()` — невідоме поле → `400 INVALID_REQUEST`, без запису.
2. **Типи строго.** Об'єкт у скалярному полі, дробовий `attendeeCount`, рядок замість числа → `400`.
3. **Анти-mass-assignment.** Явно забороняємо `ownerId/status/version/createdAt/audit/cancelledAt` у тілі запиту (навіть якщо збіглись за ім'ям) → `400`.
4. **NoSQL-injection.** Ніколи не кладемо сире тіло/квері у фільтр. Значення з `q`, `roomId` тощо передаємо тільки як **значення**, не як під-об'єкти; `roomId[$ne]=...`, `{"$gt":...}` → `400 INVALID_QUERY`. Парсимо query вручну, не довіряємо вкладеним структурам.
5. **XSS.** Зберігаємо текст як є; екрануємо **при рендері** (React робить це за замовчуванням; не використовувати `dangerouslySetInnerHTML`). HTML/`<script>`/оператори в `title`, `description`, `reason` лишаються літеральним текстом усюди: API, БД, список, деталі, історія.
6. **`q` — літеральний підрядок.** Для пошуку екрануємо regex-метасимволи або використовуємо `$regexMatch`/case-folding без інтерпретації символів користувача як патерну.

---

## 9. API-референс (повний)

Загальне: усі відповіді-помилки — `{ "code": "...", "message": "...", "fieldErrors": { "<поле>": "<текст>" } }`. Усі дати у відповідях — ISO 8601 UTC (`...Z`). Модель броні назовні — з `id` (без `_id` і без `audit`).

### 9.1. `POST /api/bookings` — створення (BOOK-01)

**Тіло:**
```json
{ "roomId":"uuid","title":"Планування","description":null,
  "attendeeCount":4,"date":"2030-11-05","startTime":"10:00","endTime":"11:00" }
```
**Порядок валідації:** auth → структура/типи тіла → існування кімнати (`404 ROOM_NOT_FOUND`) / активність (`422 ROOM_INACTIVE`) → title/description/attendees/час/години/вікно → **[txn]** ліміт → перетин.

**201 Created** (`Location: /api/bookings/{id}`):
```json
{ "id":"...","ownerId":"...","roomId":"...","title":"Планування","description":null,
  "attendeeCount":4,"startAt":"2030-11-05T09:00:00Z","endAt":"2030-11-05T10:00:00Z",
  "timeZone":"Europe/Warsaw","status":"Confirmed","version":1,
  "createdAt":"...Z","updatedAt":"...Z","cancelledAt":null,"cancelledBy":null,"cancellationReason":null }
```
**Помилки:** `401`, `400 INVALID_REQUEST`, `404 ROOM_NOT_FOUND`, `422 ROOM_INACTIVE|TITLE_*|DESCRIPTION_TOO_LONG|ATTENDEE_*|CAPACITY_EXCEEDED|INVALID_TIME_RANGE|OUTSIDE_OFFICE_HOURS|OUTSIDE_BOOKING_WINDOW|ACTIVE_BOOKING_LIMIT`, `409 ROOM_UNAVAILABLE`.

**Псевдокод:**
```ts
async function create(req) {
  const dto = CreateSchema.strict().parse(req.body);        // 400 на зайве/типи
  const room = await rooms.findOne({ _id: dto.roomId });
  if (!room) throw ApiError(404,"ROOM_NOT_FOUND");
  if (!room.isActive) throw ApiError(422,"ROOM_INACTIVE");
  const title = must(validateTitle(dto.title));
  const description = must(normalizeDescription(dto.description));
  must(validateAttendees(dto.attendeeCount, room.capacity));
  must(validateInterval(dto.date, dto.startTime, dto.endTime));
  must(validateOfficeHours(dto.date, dto.startTime, dto.endTime));
  const startAt = officeToUtc(dto.date, dto.startTime), endAt = officeToUtc(dto.date, dto.endTime);
  must(validateWindow(startAt, dto.date, clock.now()));
  const saved = await repo.insertWithChecks({ ...doc, startAt, endAt }, clock.now()); // §6.3 txn
  return res(201, { location:`/api/bookings/${saved.id}`, body: present(saved) });
}
```

### 9.2. `PATCH /api/bookings/{id}` — редагування (BOOK-02)

**Тіло (часткове):** `expectedVersion` обов'язковий; інші поля — опціональні; `date/startTime/endTime` — **тільки всі разом**.
```json
{ "expectedVersion":3, "title":"Оновлена назва" }
```
**Порядок:** auth → структура → існування (`404`) → доступ (`403`) → версія (`409 VERSION_CONFLICT`) → статус/вікно (`422 BOOKING_NOT_EDITABLE|EDIT_WINDOW_CLOSED`) → валідація результуючих полів → перетин (`409`).

**Спец-правила:**
- порожній бізнес-патч → `400 EMPTY_PATCH`; неповний час → `400 INCOMPLETE_TIME_PATCH`; `null` у будь-чому, крім `description` → `400`.
- Вікно редагування: `serverNow <= збережений_startAt − 30 хв` (equality дозволена).
- **No-op:** якщо після нормалізації нічого не змінилось → `200` з поточною моделлю, **без** `version++` і **без** audit-події.
- Реальна зміна → `version += 1`, `updatedAt = now`, одна подія `Updated`.

**200 OK** — оновлена модель (як у 9.1, з новою `version`).

### 9.3. `POST /api/bookings/{id}/cancel` — скасування (BOOK-03)

**Тіло:** `{ "expectedVersion":4, "reason":"Перенесено" }` (`reason` опціональний, ≤250).
**Порядок:** auth → структура → існування → доступ → **already-cancelled retry** → версія → часове вікно → reason.
- **Вікно:** `serverNow < startAt` (рівність/пізніше → `422 CANCEL_WINDOW_CLOSED`).
- **Retry (ідемпотентність):** якщо бронь уже `Cancelled` і запит структурно валідний від власника → `200` з поточною моделлю, **без** нової події, зберігаючи стару причину; версію/вікно/reason не перевіряємо.
- Перше скасування: `status=Cancelled`, `cancelledAt=updatedAt=now`, `cancelledBy=actor`, `cancellationReason=норм(reason)`, `version++`, одна подія `Cancelled`.
- Після успіху — звільнення (ліміт/overlap/availability перестають враховувати цю бронь).

**200 OK** — модель із `cancelledBy`/`cancellationReason`.

### 9.4. `GET /api/bookings/{id}/audit` — історія (BOOK-03)

Доступ: лише власник (`401/404/403` як у деталях). **200:**
```json
{ "items":[
  { "id":"...","type":"Created","actorId":"...","occurredAt":"...Z","bookingVersion":1,
    "before":null,"after":{ /* snapshot */ } },
  { "type":"Updated","bookingVersion":2, "before":{...}, "after":{...} },
  { "type":"Cancelled","bookingVersion":3, "before":{...}, "after":{...} }
]}
```
Сортування — за `bookingVersion` **ascending** (стабільно навіть за однакових `occurredAt`). Публічний API не вміє редагувати/видаляти події.

### 9.5. `GET /api/bookings` — список (BOOK-04)

**Query (усі опціональні):** `dateFrom,dateTo` (офісна дата), `roomId`, `ownerId` (лише власний), `status`, `q` (≤100, літеральний), `sortBy=startAt|createdAt`, `sortDirection=asc|desc`, `page>=1`, `pageSize 1..50`.
**Скоуп:** лише свої броні — до `items` і до `total`, **до** пагінації.
**Відповідь:**
```json
{ "items":[ /* модель + roomName (null→покажи UUID) */ ], "total":3, "page":2, "pageSize":2 }
```
Помилки: `401`, `403 FORBIDDEN` (чужий `ownerId`), `400 INVALID_QUERY` (формати/`dateFrom>dateTo`/невідомий sort/`pageSize>50`/нецілі).
- Фільтр дат — за **офісною** датою `startAt` (конвертуй межі зони в UTC-діапазон для запиту, або зберігай денормалізоване `officeDate`).
- Сортування за UTC-таймстампом, тай-брейк за `id asc`. Out-of-range сторінка → `200`, `items:[]`, реальний `total`.

### 9.6. `GET /api/rooms/availability` — вільні кімнати (BOOK-04)

**Query (усі обов'язкові):** `date,startTime,endTime,attendeeCount`.
Валідація часу — як BOOK-01 (`400 INVALID_QUERY` на структуру; бізнес-порушення → відповідні `422`). **Ліміт активних тут не застосовується.**
**Відповідь:**
```json
{ "items":[ { "roomId":"...","name":"Рубін","capacity":4 } ] }
```
- Повертаємо лише активні кімнати з `capacity>=attendeeCount` і **без** перетину з `Confirmed` бронню **будь-якого** власника (`[start,end)`, суміжність дозволена, скасовані ігноруємо).
- Сортування: `capacity asc`, потім `roomId asc`. Жодних деталей чужих зустрічей. Пошук **не резервує** — створення після нього повторно перевіряє (`409` можливий).

---

## 10. Audit: реалізація історії

- `audit` — масив у документі броні (НЕ окрема колекція, НЕ в звичайній моделі).
- **Пишеться в тій самій операції**, що змінює стан (§6.1) → ніколи «успіх із записаною лише однією частиною».
- Події:
  - `Created` — на кожному успішному `POST /bookings`: `bookingVersion:1`, `before:null`, `after:<initial snapshot>`.
  - `Updated` — на кожному **реальному** `PATCH`: актор, серверний час, нова версія, **фактичний** попередній snapshot, нормалізований новий. Багатопольна зміна = **одна** подія. Rejected/no-op → подій немає.
  - `Cancelled` — на першому скасуванні. Повторне → без події.
- Snapshot містить поля з §4.3 `product-overview`.
- **Інтеграція заднім числом:** BOOK-03 дописує генерацію `Created`/`Updated` у вже готові create/edit — закладай хук/виклик `appendAudit()` у цих операціях одразу (навіть якщо BOOK-03 ще не робиться), щоб не переписувати їх потім.

---

## 11. Фронтенд-архітектура (за макетом)

Макет `booking-mockup.html` — референс UX і станів. Розбивка на компоненти:

| Екран / компонент | Джерело в макеті | API |
| --- | --- | --- |
| `AppHeader` (таби, офісний час, тема) | хедер | — |
| `BookingList` + `Filters` + `Pager` | «Мої бронювання» | `GET /api/bookings` |
| `BookingCard` (час, кімната, статус-пігулка) | карта в списку | — |
| `BookingDetail` (дровери + дії) | модалка деталей | `GET /api/bookings/{id}` |
| `BookingForm` (create/edit, помилки по полях) | модалка форми | `POST`/`PATCH` |
| `CancelDialog` (причина, підтвердження) | модалка скасування | `POST /cancel` |
| `AuditTimeline` (Created/Updated/Cancelled, before→after) | «Історія змін» | `GET /audit` |
| `AvailabilitySearch` + `RoomCard` | «Пошук кімнат» | `GET /rooms/availability` |

**Правила фронта (з тікетів):**
1. **Мапінг помилок:** читати `fieldErrors` і показувати під відповідними інпутами; `code` без поля — загальний банер. Тексти — українською, з i18n-словника.
2. **Оптимістична конкурентність:** форма тримає `expectedVersion`, прочитаний при відкритті. На `409 VERSION_CONFLICT` — **не перезаписувати**, а запропонувати перезавантажити актуальні дані.
3. **Стан форми:** блокувати submit поки pending; на успіх — закрити, показати підтвердження, оновити список/деталі значеннями з сервера; на бізнес-помилку — **зберегти введене**; на невідомий мережевий результат — запропонувати оновити перед повтором, **ніколи** авто-повтор POST.
4. **Гонка відповідей (availability/список):** відповідь на застарілі параметри **не має** замінювати результат поточних (версіонуй запити / AbortController).
5. **Стани завантаження/порожньо/помилка** — окремі, явні (є в макеті).
6. **Prefill:** вибір вільної кімнати відкриває форму створення з підставленими кімнатою/датою/часом/учасниками; користувач вводить лише назву.
7. **Видимість:** список показує лише свої броні, включно зі скасованими; дія «Редагувати» зникає для скасованих; скасований запис лишається у списку.
8. **Час:** увесь ввід/відображення — офісний; конвертацію робить бекенд. Фронт показує те, що віддав API (офісні години для людини).

**Приклад мапінгу помилок:**
```ts
async function submit(body) {
  const r = await api.post("/api/bookings", body);
  if (r.ok) return onSuccess(await r.json());
  const { code, message, fieldErrors } = await r.json();
  if (fieldErrors) setFieldErrors(fieldErrors);   // під інпути
  else setBanner(message);                          // загальний банер (409/422 без поля)
}
```

---

## 12. Нефункціональні вимоги

- **Пагінація:** `pageSize` ≤ 50; без clamping — некоректне значення → `400`.
- **Продуктивність:** усі списки/overlap через індекси §4.3; `count` для `total` і для ліміту — по індексованих полях.
- **Приватність:** у відповідях немає email/секретів, чужих полів, пояснень «ким зайнято».
- **i18n:** UI українською; тексти помилок — на фронті за `code` (бекенд може віддавати нейтральний `message`).
- **Сумісність часових поясів:** клієнт показує офісний час незалежно від поясу пристрою.
- **Логи:** не логувати сирі токени/сесії; аудит бізнес-дій — через `audit`, не через app-логи.

---

## 13. Тестування

**Рівні:** unit (валідація, час/DST, конвертації) → integration (ендпоінти через Supertest на тестовій БД) → e2e (Playwright по сценаріях макета).

**Обов'язкові групи кейсів:**
- **Межі часу:** 09:00 старт / 18:00 кінець — ок; 18:00 старт — ні; тривалість 30 і 240 — ок, 29/241 — ні; крок 15.
- **Вікна:** `now+30хв` рівно; `startAt-30хв` для edit (рівність дозволена); `now<startAt` для cancel (рівність — ні); горизонт 30 днів включно.
- **Перетин:** суміжні не конфліктують; скасовані ігноруються; інша кімната — ок; **конкурентні** create/edit не створюють накладень.
- **Версія:** два PATCH з однаковою `expectedVersion` — один `200`, другий `409`.
- **Ліміт:** 3 активні — ок, 4-та `422`; скасування звільняє слот; конкурентність не обходить ліміт.
- **Idempotent cancel:** повтор → `200`, без нової події; стара причина збережена.
- **No-op PATCH:** `200`, без `version++` і без події.
- **Audit:** 1 подія на реальну зміну; багатопольний edit — 1 подія; порядок за версією за однакових timestamp.
- **Безпека:** `roomId[$ne]`, `$set`, зайві поля, спроба задати `ownerId/status` → `400`, без запису; HTML/скрипт у title/reason лишається текстом у всіх в'ю.
- **Доступ:** чужа бронь — `403` без розкриття; неавтентифікований — `401` перед усім.
- **Список:** скоуп own у `items` і `total`; фільтр за офісною датою; out-of-range сторінка; тай-брейк сортування.

**Інфраструктура тестів:** `fixedClock` через `CLOCK_OVERRIDE`; відновлювані seed-дані (див. §10 `product-overview`); replica set для транзакцій.

---

## 14. Definition of Done

Фіча вважається готовою, коли:

- [ ] Усі acceptance-критерії відповідного тікета (REQ-01…15) покриті тестами й проходять.
- [ ] Контракти (коди, формати, precedence) збігаються з §9 цього документа.
- [ ] Серверна валідація дублює клієнтську; клієнт нічого не вирішує одноосібно.
- [ ] Конкурентні сценарії (версія/перетин/ліміт) покриті й зелені.
- [ ] Атомарність «стан+подія» підтверджена тестом (немає стану без події й навпаки).
- [ ] Індекси створюються при старті; запити не роблять повних сканувань.
- [ ] Безпека вводу (whitelist, injection, XSS) перевірена негативними тестами.
- [ ] UI відтворює стани макета (loading/empty/error, мапінг помилок, 409-reload, prefill, збереження вводу).
- [ ] Жодних хардкод-констант бізнес-правил — усе з конфігу.

---

### Пов'язані документи
- `product-overview.md` — оглядова карта продукту (модель, правила, глосарій).
- `booking-mockup.html` — інтерактивний макет (референс UX і станів).
- `01…04-*.md` — тікети BOOK-01…04 (точні вимоги й приклади).
