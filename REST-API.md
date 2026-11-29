# REST API

FewohBee provides a REST API to query data through a well-defined interface — e.g. for custom reports or for subscribing to the occupancy calendar from calendar applications. Pricing tools can also set day prices.

### Table of contents
* [Authentication](#authentication)
* [Creating an API token](#creating-an-api-token)
* [Permissions (scopes)](#permissions-scopes)
* [API description (OpenAPI)](#api-description-openapi)
* [Endpoints](#endpoints)
  * [Query reservations](#query-reservations)
  * [Invoices](#invoices)
  * [Rooms](#rooms)
  * [Occupancy calendar (iCal)](#occupancy-calendar-ical)
  * [Public holidays](#public-holidays)
  * [Custom calendars](#custom-calendars)
  * [Branches](#branches)
  * [Availability](#availability)
  * [Prices](#prices)
  * [Day prices](#day-prices)
  * [Tourist tax](#tourist-tax)
  * [Statistics](#statistics)
* [Subscribing to the calendar in Thunderbird](#subscribing-to-the-calendar-in-thunderbird)
* [Error format and limits](#error-format-and-limits)

## Authentication

The API uses personal access tokens. A token always starts with `fwb_` and can be used in two ways:

1. **Bearer header** (recommended for scripts and integrations):
   ```
   Authorization: Bearer fwb_...
   ```
2. **Basic auth** (for applications that only support username/password, e.g. calendar clients): username = your FewohBee username, password = the token. Your actual login password is **never** accepted by the API.

A token never grants more permissions than the user it belongs to. If a role is removed from the user or the user is deactivated, all of their tokens immediately lose access as well.

## Creating an API token

1. Sign in to FewohBee and open your **profile**.
2. In the **API access** section, click **Create API token**.
3. Choose a name, an expiry and the permissions.
4. The token is displayed **only once** — copy it now and store it securely. It cannot be viewed again afterwards.

A token can be revoked (deleted) in the profile at any time.

## Permissions (scopes)

| Scope | Description | Required user role |
|---|---|---|
| `reservations:read` | Read reservations | `ROLE_RESERVATIONS_RO` |
| `calendar:read` | Read calendars: iCal export, public holidays, custom calendars | `ROLE_RESERVATIONS_RO` |
| `statistics:read` | Read statistics | `ROLE_STATISTICS` |
| `invoices:read` | Read invoices | `ROLE_INVOICES` |
| `prices:read` | Read prices: price list, price quote, rate calendar | `ROLE_RESERVATIONS_RO` |
| `tourist-tax:read` | Read tourist tax: settings and monthly report | `ROLE_OPERATIONS` |
| `subsidiaries:read` | Read branch master data, opening hours and check-in times | `ROLE_RESERVATIONS_RO` |
| `apartments:read` | Read room master data and IDs | `ROLE_RESERVATIONS_RO` |
| `availability:read` | Read free, booked and blocked rooms per night, without reservation data (also allowed with `reservations:read`) | `ROLE_RESERVATIONS_RO` |
| `prices:write` | Set and remove day prices | `ROLE_ADMIN` |

## API description (OpenAPI)

The API ships with a machine-readable OpenAPI 3.1 description. It is not public — it is available to authenticated users in two ways:

- **In the browser:** profile → *API access* → **Download API description**. No token needed, your normal login is enough.
- **With a token:** `GET /api/v1/openapi.yaml`. Any valid token works; no particular scope is required.

```bash
curl -H "Authorization: Bearer fwb_..." "https://your-installation/api/v1/openapi.yaml" -o openapi.yaml
```

The file can be imported into API clients such as Postman or Insomnia, opened at [editor.swagger.io](https://editor.swagger.io), or used to generate a client with `openapi-generator`. In the document, set the `baseUrl` server variable to your installation (including a subdirectory if the app is not served from the domain root).

## Endpoints

Base URL: `https://your-installation/api/v1`

**Event spaces.** A room category has a `kind`: `accommodation` or `event_space` (seminar room,
hall, outdoor area). Event spaces are booked per day, but the API keeps the stored dates: a
"night" of such a booking is a day, and `endDate` is the day after the last day. A one-day event
on 4 August has `startDate` `2026-08-04` and `endDate` `2026-08-05`, while the web interface shows
it as 04.08. – 04.08. The same applies to invoice lines (`apartments[].endDate`; `amount` counts
days). Reservations name the kind in `apartment.kind`, invoice lines say `eventSpace: true`, and
the price endpoints return `kind` with every room category. Occupancy figures and tourist tax
leave event spaces out, turnover includes them.

### Query reservations

```
GET /api/v1/reservations
```

Requires the `reservations:read` scope.

| Parameter | Description | Default |
|---|---|---|
| `start` | Start of the date range (`YYYY-MM-DD`) | today |
| `end` | End of the date range (`YYYY-MM-DD`), at most 180 days after `start` | = `start` |
| `objectId` | Restrict to one property/object (ID) | all |
| `apartmentId` | Restrict to one [room](#rooms) by ID | all |
| `statusId` | Reservation status, repeatable (`statusId=1,2` or `statusId[]=1&statusId[]=2`) | all blocking statuses |
| `type` | `arrival`, `departure` or `inhouse` — only arrivals, departures or in-house guests | all |

Example:

```bash
curl -H "Authorization: Bearer fwb_..." \
  "https://your-installation/api/v1/reservations?start=2026-08-01&end=2026-08-31&type=arrival"
```

Response:

```json
{
  "data": [
    {
      "uuid": "d3bd1487-734f-4875-8bc8-48fde331ac80",
      "bookingGroupUuid": null,
      "startDate": "2026-08-04",
      "endDate": "2026-08-06",
      "arrivalTime": null,
      "departureTime": null,
      "persons": 2,
      "guestCounts": {"1": 2},
      "status": {"id": 1, "name": "Confirmed"},
      "apartment": {"id": 22, "number": "18", "description": "Double room", "kind": "accommodation"},
      "object": {"id": 3, "name": "Hotel"},
      "origin": "Website",
      "bookerName": "Doe John",
      "remark": null,
      "optionDate": null,
      "reservationDate": "2026-07-30T15:21:08+02:00",
      "types": ["arrival", "inhouse"],
      "isImported": false,
      "invoices": [
        {"id": 12, "number": "111", "date": "2026-08-06", "status": {"id": 2, "code": "PAID"}}
      ]
    }
  ],
  "meta": {"start": "2026-08-01", "end": "2026-08-31", "count": 1}
}
```

`invoices` lists the invoices linked to the reservation as metadata only (no amounts). It is only filled when the token **also** carries the `invoices:read` scope; otherwise the field is `null`, so a caller can tell "not permitted" apart from "no invoices" (`[]`). Amounts and line items are available through the [invoice endpoints](#invoices).

`types` describes the reservation **relative to the requested date range**: it contains `arrival` if the arrival day falls inside the range, `departure` if the departure day does, and `inhouse` if at least one day of the range lies strictly between arrival and departure. Over a multi-day range a reservation can therefore have several types at once (e.g. `["arrival", "inhouse"]`). When querying a single day (`start` = `end`), exactly one type is returned — matching the front desk view. For a per-day breakdown, query day by day or derive it from `startDate`/`endDate`.

### Invoices

Both invoice endpoints require the `invoices:read` scope and return the same object shape, including line items and the VAT breakdown.

> **Privacy note:** Invoices contain the recipient's name and address. Payment credentials (IBAN, card number, card holder, mandate reference) are **never** returned by the API.

**List invoices in a period:**

```
GET /api/v1/invoices
```

| Parameter | Description | Default |
|---|---|---|
| `start` | First invoice date (`YYYY-MM-DD`) | today |
| `end` | Last invoice date (`YYYY-MM-DD`), range at most 366 days | = `start` |
| `status` | Invoice status IDs, repeatable (1 = open, 2 = paid, 3 = prepaid, 4 = canceled) | all |

**Single invoice:**

```
GET /api/v1/invoices/{id}
```

```bash
curl -H "Authorization: Bearer fwb_..." \
  "https://your-installation/api/v1/invoices?start=2026-08-01&end=2026-08-31&status=1,2"
```

```json
{
  "data": [
    {
      "id": 63,
      "number": "151",
      "date": "2026-08-07",
      "status": {"id": 1, "code": "OPEN"},
      "paymentMeans": {"code": 48, "name": "CARD_PAYMENT"},
      "payment": null,
      "recipient": {
        "salutation": "Herr", "firstname": "Max", "lastname": "Mustermann", "company": null,
        "address": "Musterstr. 1", "zip": "12345", "city": "Musterhausen", "country": "DE",
        "email": "max@example.com", "phone": "987654321",
        "buyerReference": null, "buyerVatId": null
      },
      "remark": null,
      "totals": {"gross": 256.00, "vat": 30.96, "net": 225.04},
      "vatRates": [
        {"rate": 7.0, "gross": 90.00, "vat": 5.89, "net": 84.11},
        {"rate": 19.0, "gross": 157.00, "vat": 25.07, "net": 131.93}
      ],
      "apartments": [
        {"id": 41, "number": "1", "description": "Doppelzimmer", "startDate": "2026-08-03", "endDate": "2026-08-06",
         "eventSpace": false, "beds": 2, "persons": 2, "amount": 3, "price": 90.00, "vat": 7.0,
         "includesVat": true, "isFlatPrice": false, "isPerRoom": true, "total": 270.00}
      ],
      "positions": [
        {"id": 135, "description": "Frühstück", "amount": 3, "price": 10.00, "vat": 19.0,
         "includesVat": true, "isFlatPrice": false, "positionGroup": "misc", "total": 30.00}
      ],
      "reservations": [{"id": 18, "uuid": "658cf1da-c324-4be3-83fd-7e6fcd41a138"}]
    }
  ],
  "meta": {"start": "2026-08-01", "end": "2026-08-31", "status": [1, 2], "count": 1}
}
```

Notes on the amounts: `totals.gross` is the invoice total, `totals.vat` the VAT contained in it, and `totals.net` = gross − vat. The same three values are broken down per VAT rate in `vatRates`. `apartments` holds the accommodation lines (a snapshot of room, period and price at the time of invoicing), `positions` the remaining items. `reservations` links back to the reservations the invoice was created for.

### Rooms

```
GET /api/v1/apartments
```

Requires `apartments:read`. Omit `objectId` to list all rooms, or pass a [branch](#branches)
ID to narrow the list. A branch without rooms returns an empty list. Invalid or unknown
branch IDs return `400`.

```bash
curl -H "Authorization: Bearer fwb_..." \
  "https://your-installation/api/v1/apartments?objectId=3"
```

```json
{"data": [{"id": 42, "number": "007", "description": "Garden room", "objectId": 3, "roomCategoryId": 5, "kind": "accommodation", "active": true}], "meta": {"count": 1}}
```

Use `number` and `description` to identify a room, then use its `id` as `apartmentId` in
other calls, for example `GET /api/v1/reservations?apartmentId=42`. Room numbers are strings
and either label may occur more than once. Inactive rooms are included for historical
references. The `kind` is `accommodation` or `event_space`. Missing branch and category
IDs are returned as `null`.

### Occupancy calendar (iCal)

```
GET /api/v1/apartments/{id}/calendar.ics
```

Requires the `calendar:read` scope. Returns the occupancy calendar of a room in iCal format — even if the calendar is **not** shared publicly. The existing public calendar URL (with UUID) continues to work unchanged.

```bash
curl -u "username:fwb_..." "https://your-installation/api/v1/apartments/22/calendar.ics"
```

### Public holidays

```
GET /api/v1/calendar/holidays
```

Requires the `calendar:read` scope. Returns the public holidays within a date range, computed for a country and optionally a subdivision (state).

| Parameter | Description | Default |
|---|---|---|
| `start` | Start date (`YYYY-MM-DD`) | today |
| `end` | End date (`YYYY-MM-DD`), range at most 731 days | = `start` |
| `country` | ISO 3166-1 country code (e.g. `DE`, `AT`, `CH`) | `DE` |
| `subdivision` | ISO 3166-2 subdivision code belonging to the country (e.g. `DE-SN` for Saxony) | none — all of the country's holidays incl. all subdivisions |
| `locale` | Language of the holiday names | request language |

```bash
curl -H "Authorization: Bearer fwb_..." \
  "https://your-installation/api/v1/calendar/holidays?start=2026-10-01&end=2026-10-31&country=DE&subdivision=DE-SN"
```

```json
{"data": [{"date": "2026-10-03", "name": "Tag der Deutschen Einheit"}, {"date": "2026-10-31", "name": "Reformationstag"}], "meta": {"start": "2026-10-01", "end": "2026-10-31", "country": "DE", "subdivision": "DE-SN", "locale": "de", "count": 2}}
```

### Custom calendars

Requires the `calendar:read` scope. Exposes the user-defined calendars (waste collection, vacations, events, …) and their entries.

**List calendars:**

```
GET /api/v1/calendars
```

```json
{"data": [{"id": 1, "name": "Abfallkalender", "color": "#ffc107", "requiresConfirmation": true, "hasIcsSource": true, "lastSyncedAt": "2026-08-01T06:00:00+02:00"}], "meta": {"count": 1}}
```

**Entries of one calendar:**

```
GET /api/v1/calendars/{id}/entries
```

| Parameter | Description | Default |
|---|---|---|
| `start` | Start date (`YYYY-MM-DD`) | today |
| `end` | End date (`YYYY-MM-DD`), range at most 731 days | = `start` |

```json
{"data": [{"id": 12, "date": "2026-05-10", "title": "Restmüll", "isManuallyCreated": false, "isConfirmed": true}], "meta": {"start": "2026-05-01", "end": "2026-05-31", "calendar": {"id": 1, "name": "Abfallkalender"}, "count": 1}}
```

### Branches

```
GET /api/v1/subsidiaries
```

Requires the `subsidiaries:read` scope. Returns the configured branches and the guest-facing
master data stored for them.

```json
{"data": [{
  "id": 1, "name": "Main house", "description": "Reception building",
  "openingHours": {
    "1": [{"from": "08:00", "to": "12:00"}, {"from": "16:00", "to": "19:00"}],
    "6": [{"from": "09:00", "to": "12:00"}]
  },
  "openingHoursNote": "Outside these hours by arrangement",
  "checkInFrom": "17:00", "checkInUntil": "02:00", "checkOutUntil": "10:00",
  "checkInNote": "Later arrival by arrangement"
}], "meta": {"count": 1}}
```

The keys in `openingHours` use ISO weekday numbers (`1` = Monday through `7` = Sunday).
An omitted weekday is closed; `openingHours` is `null` when no hours are configured at all.
The API returns the stored schedule and does not calculate whether a branch is currently open.

Check-in and check-out values are local clock times in `HH:MM` format, without a date or time
zone. A `checkInUntil` earlier than `checkInFrom`, such as 17:00 to 02:00, means that the window
continues past midnight. These values describe the branch's general policy; a reservation's
`arrivalTime` is the arrival announced for that particular stay.

### Availability

```
GET /api/v1/availability
```

Requires `availability:read` or `reservations:read`. Room counts per night, without any reservation data — enough for a pricing tool.

| Parameter | Description | Default |
|---|---|---|
| `start` | First night (`YYYY-MM-DD`) | today |
| `end` | Last night (`YYYY-MM-DD`), inclusive, at most 500 days | = `start` |
| `objectId` | Only this branch | all |
| `roomCategoryId` | Only this room type | all |

```json
{"data": [{"date": "2026-09-01", "rooms": 3, "booked": 2, "blocked": 0, "available": 1}],
 "meta": {"start": "2026-09-01", "end": "2026-09-01", "objectId": 1, "roomCategoryId": 2, "count": 1}}
```

`booked` counts rooms of reservations that block the room, `blocked` rooms blocked without such a reservation; a room that is both counts as booked. Without `roomCategoryId` only accommodation is counted; event spaces appear only when their own room category is requested.

### Prices

All price endpoints require the `prices:read` scope.

There are three of them, and picking the right one matters:

| Endpoint | Answers | Use it for |
|---|---|---|
| `/prices` | Which price rows are configured? | Rendering a price table, feeding a website |
| `/prices/rates` | Which row applies on which night? | Rate calendars, channel managers |
| `/prices/quote` | What does this stay cost? | Any amount you show a guest |

> **Only `/prices/quote` computes money.** FewohBee's price calculation resolves season
> periods by priority, matches weekdays, picks by minimum stay and applies guest-category
> modifiers and the room type's minimum full-fare guests. Rebuilding that from the fields
> in `/prices` is possible but will drift from what the invoice says. Use the quote.

**Price catalogue:**

```
GET /api/v1/prices
```

| Parameter | Description | Default |
|---|---|---|
| `type` | `apartment` (room prices) or `misc` (extras) | both |
| `roomCategoryId` | Restrict to prices bound to this room type (alone or with others) | all |
| `originId` | Booking origin IDs, repeatable or comma separated | all |
| `active` | `true`, `false` or `all` | `true` |
| `bookableOnline` | `true` or `false` | all |

```json
{"data": [{"id": 12, "type": "apartment", "description": "Double room high season", "price": 119.00,
  "vat": 7.0, "includesVat": true, "isFlatPrice": false, "isPerRoom": false, "numberOfPersons": 2,
  "extraPersonSurcharge": null, "minStay": 3, "active": true,
  "roomCategory": {"id": 2, "name": "Double", "kind": "accommodation"},
  "roomCategories": [{"id": 2, "name": "Double", "kind": "accommodation"}],
  "origins": [{"id": 1, "name": "Website"}], "allDays": true,
  "weekdays": {"monday": false, "tuesday": false, "wednesday": false, "thursday": false, "friday": false, "saturday": false, "sunday": false},
  "allPeriods": false, "periods": [{"startDate": "2026-06-01", "endDate": "2026-09-15"}],
  "seasonStart": "2026-06-01", "seasonEnd": "2026-09-15",
  "isBookableOnline": true, "isMandatoryOnline": false,
  "isDefaultActiveInReservationCreation": false, "isPackage": false, "components": []}],
 "meta": {"type": "apartment", "roomCategoryId": null, "originIds": null,
          "active": true, "bookableOnline": null, "count": 1}}
```

A few fields decide how `price` is to be read: `isFlatPrice` means the amount covers the
whole stay, `isPerRoom` means per room-night regardless of occupancy, and neither set means
per person-night. `includesVat` says whether the amount is gross. `numberOfPersons` is matched
**exactly**, unless a per-room row has an `extraPersonSurcharge`: such a row serves every party
up to the room's beds. Its price includes up to `numberOfPersons`, each further person adds the
surcharge per night (80.00 for two people with a surcharge of 15.00 makes 110.00 for four and
80.00 for one). A row for exactly the booked occupancy takes precedence. Without a surcharge there is no fallback to a
lower occupancy, so a party of three finds no price in a room type that only has rows for one
and two people.

A price can apply to several room types, listed in `roomCategories`; an extra with an empty
list applies to every room type. `roomCategory` is deprecated and only filled when a price has
exactly one room type. The entries in `extras` returned by `/prices/quote` use the same two
fields for compatibility. A price applies either to accommodation or to event spaces, never to
both; for event spaces "per night" means per day.

**Price quote:**

```
GET /api/v1/prices/quote
```

| Parameter | Description | Default |
|---|---|---|
| `apartmentId` | Room to price (required) | — |
| `start` | Arrival date (`YYYY-MM-DD`, required) | — |
| `end` | Departure date (`YYYY-MM-DD`, required), exclusive | — |
| `persons` | Occupancy the room price is matched against | sum of occupancy-counted `guestCounts` |
| `guestCounts[<categoryId>]` | Guests per category, e.g. `guestCounts[1]=2&guestCounts[3]=1` | none |
| `originId` | Booking origin the prices are looked up for | the origin configured for online booking |

`end` is the departure date and therefore exclusive: 1st to 8th is seven nights, exactly as
in a reservation. For an event space `end` is the day after the last day and `nightCount`
counts days: a one-day event on 1 September is `start=2026-09-01&end=2026-09-02`. Prices are linked to booking origins, so different origins legitimately
yield different amounts — pass `originId` explicitly if you care which one is used.

```bash
curl -H "Authorization: Bearer fwb_..." \
  "https://your-installation/api/v1/prices/quote?apartmentId=7&start=2026-09-01&end=2026-09-08&guestCounts[1]=2&guestCounts[3]=1"
```

```json
{"data": {
  "apartment": {"id": 7, "number": "7", "description": "Double room"},
  "object": {"id": 1, "name": "Main house"},
  "roomCategory": {"id": 2, "name": "Double", "kind": "accommodation"},
  "startDate": "2026-09-01", "endDate": "2026-09-08", "nightCount": 7, "persons": 3,
  "guestCounts": {"1": 2, "3": 1},
  "origin": {"id": 1, "name": "Website"},
  "priceFound": true,
  "room": {"gross": 833.00, "net": 778.50, "vat": 54.50, "base": 892.50, "modifiers": -59.50},
  "vatRates": [{"rate": 7.0, "gross": 833.00, "vat": 54.50, "net": 778.50}],
  "nights": [{"startDate": "2026-09-01", "endDate": "2026-09-08", "nights": 7,
              "description": "Double room high season", "unitPrice": 119.00, "amount": 7,
              "total": 833.00, "vat": 7.0, "includesVat": true, "isFlatPrice": false,
              "isPerRoom": false, "persons": 3}],
  "modifiers": [{"description": "Child 6-11 (-50%)", "amount": 7, "unitPrice": -8.50, "total": -59.50, "vat": 7.0, "includesVat": true}],
  "extras": [{"id": 4, "description": "Final cleaning", "calculationType": "flat",
              "unitPrice": 60.00, "validNights": 7, "total": 60.00, "vat": 19.0,
              "includesVat": true, "isBookableOnline": true, "isMandatoryOnline": true,
              "isDefaultActiveInReservationCreation": true, "roomCategory": null,
              "roomCategories": [{"id": 2, "name": "Double"}, {"id": 3, "name": "Suite"}]}],
  "extrasTotal": 60.00,
  "touristTax": {"total": 21.00, "items": [{"taxId": 1, "taxName": "Kurtaxe", "calculationMode": "per_night_flat",
                  "guestCategory": {"id": 1, "name": "Adult"}, "reportGroup": "Full rate",
                  "pricePerNight": 1.50, "nights": 7, "count": 2, "percentageRate": null,
                  "apartmentBase": null, "includesVat": true, "vatRate": 0.0, "total": 21.00}]},
  "grandTotal": 914.00},
 "meta": {"touristTaxIncluded": true}}
```

Points worth knowing:

- **`priceFound: false` is not "free".** It means no price row applies to this room, occupancy
  and period. All totals are `0.00` in that case — never present such a quote as a price.
- **`nights` mirrors the invoice.** A stay crossing a season boundary comes back as two entries,
  not one averaged figure. `nights` is the night span; `amount` is the billed unit count
  (nights × persons for per-person rows, `1` for flat rows).
- **`modifiers` are already part of the room total.** They are listed separately so you can show
  a guest *why* their total differs from the room's list price: guest-category adjustments and
  the surcharge per additional person of a per-room price, e.g. "Surcharge per additional
  person (7 nights × 1 person)". `room.gross`, `room.net` and
  `room.vat` are the VAT-resolved amounts; `room.base` and `room.modifiers` split the same total
  into room rate and adjustments, but in the stored flavour of the price rows — so they add up to
  `room.gross` only where those rows are VAT-inclusive.
- **`extrasTotal` only sums mandatory extras.** Optional ones are listed with their computed
  amount so you can build your own basket, but they are not in the total.
- **`touristTax` and `grandTotal` are `null` without the `tourist-tax:read` scope** — that keeps
  "you may not see this" distinguishable from "no tourist tax applies".
- **A quote is not a document.** For a stay that has been billed, the invoice is authoritative;
  invoice positions can be edited by hand.

**Rate calendar:**

```
GET /api/v1/prices/rates
```

| Parameter | Description | Default |
|---|---|---|
| `roomCategoryId` | Room type to report (required unless `apartmentId` is given) | — |
| `apartmentId` | Alternative: the room's type and branch are used | — |
| `objectId` | Branch whose price rules and day prices apply | branch of `apartmentId`, else a branch with a room of the type |
| `start` | First night (`YYYY-MM-DD`) | today |
| `end` | Last night (`YYYY-MM-DD`), inclusive, at most 500 days | = `start` |
| `nights` | Intended stay length — decides which minimum-stay rows qualify | `1` |
| `occupancy` | Report a single occupancy | every occupancy that has a price |
| `originId` | Booking origin | the origin configured for online booking |

```json
{"data": [{"date": "2026-09-01", "rates": [
   {"occupancy": 2, "priceId": 12, "description": "Double room high season",
    "pricingModel": "per_person_night", "unitPrice": 59.50, "perNight": 119.00,
    "stayPrice": null, "minStay": 3, "vat": 7.0, "includesVat": true, "isBookableOnline": true}]}],
 "meta": {"start": "2026-09-01", "end": "2026-09-01", "nights": 1,
          "roomCategoryId": 2, "occupancies": [1, 2],
          "origin": {"id": 1, "name": "Website"}, "count": 1}}
```

`nights` is not cosmetic: candidate prices are filtered by their minimum stay, so the rate
reported for `nights=7` can legitimately differ from the one for `nights=1`. A night with no
applicable price comes back with an empty `rates` array. `perNight` is the room total for that
night at that occupancy; for a flat price there is no meaningful per-night figure, so `perNight`
is `null` and the stay amount is in `stayPrice` instead.

Price rules and day prices change the rates: `baseUnitPrice` is the amount of the price row,
`unitPrice` the amount after them, `adjustmentPercent` the total change. `priceRules` lists the
rules that applied, `dayPrice` the day price that replaced them (`null` otherwise), `limited`
whether the change was held within the configured limits. Both can differ per branch, so pass
`objectId` when you have more than one.

A per-room row with a surcharge reports `includedPersons` (the persons its price includes) and
`extraPersonSurcharge` (per further person and night, after price rules or a day price). Its
`perNight` already contains the surcharge for the reported occupancy. Without `occupancy` the
calendar lists the occupancies that have a price row of their own; pass another `occupancy` to
see what a surcharge row makes of it.

### Day prices

A day price sets the room price of one night for a room type in a branch, stated for a number
of guests. Other occupancies and booking origins change in proportion, and on that night it takes
the place of the price rules. Existing bookings keep the price they were booked at.

**Read** (`prices:read`):

```
GET /api/v1/day-prices?start=2027-03-01&end=2027-03-31&objectId=1&roomCategoryId=2
```

`start` defaults to today, `end` to 499 days later; `objectId` and `roomCategoryId` are optional.
Each entry has `objectId`, `roomCategoryId`, `night`, `amount`, `persons`, `source`
(`manual`, `assistant` or `api`), `sourceLabel` (e.g. the token name) and `updatedAt`.

**Set or remove** (`prices:write`, administrators only):

```bash
curl -X PUT -H "Authorization: Bearer fwb_..." -H "Content-Type: application/json" \
  "https://your-installation/api/v1/day-prices" \
  -d '{"objectId": 1, "roomCategoryId": 2, "persons": 2,
       "nights": [{"night": "2027-03-12", "amount": 129}, {"night": "2027-03-13", "amount": null}]}'
```

| Field | Description |
|---|---|
| `objectId` | Branch; may be left out when there is only one |
| `roomCategoryId` | Room type |
| `persons` | Guests the amounts are for; one of the occupancies with a room price. Default: 2 if priced, else the smallest |
| `nights` | 1 to 1000 entries `{night, amount}`, at most 730 days ahead; `amount: null` removes the day price |
| `overwriteManual` | Also replace day prices set by hand in FewohBee (default `false`) |

```json
{"data": {"created": 1, "updated": 0, "removed": 0, "unchanged": 1,
          "skipped": {"past": [], "noPrice": [], "manual": []},
          "limited": [{"night": "2027-03-12", "requested": 129.0, "applied": 120.0}]},
 "meta": {"objectId": 1, "roomCategoryId": 2, "persons": 2, "limits": {"minPercent": -30, "maxPercent": 50}}}
```

- Nights not listed stay as they are; sending the same prices again changes nothing.
- Day prices from programs are held within the limits of the price rules; `limited` lists the
  nights where that happened and the price that applies.
- Past nights, nights without a room price and day prices set by hand are skipped.
- Only with a bearer token (HTTP Basic is refused) and a JSON body. At most 60 requests per hour
  per token.
- If one entry is invalid, nothing is saved: the answer is `422` with every invalid field in
  `error.details` (e.g. `nights[3].amount`).

### Tourist tax

All tourist-tax endpoints require the `tourist-tax:read` scope.

**Configured taxes:**

```
GET /api/v1/tourist-taxes
```

```json
{"data": [{"id": 1, "name": "Kurtaxe", "active": true, "calculationMode": "per_night_flat",
  "percentageRate": null, "percentageBase": null, "appliesOnlyToAdult": false, "includesVat": true,
  "validFrom": "2026-01-01", "validTo": null, "sortOrder": 0, "subsidiaries": [],
  "taxRate": {"id": 3, "name": "Exempt", "rate": 0.0},
  "rates": [{"guestCategory": {"id": 1, "name": "Adult"}, "pricePerNight": 1.50, "reportGroup": "Full rate"}]}],
 "meta": {"count": 1}}
```

Two calculation modes exist. `per_night_flat` (the classic Kurtaxe) charges a tariff per guest
category and night, listed in `rates`. `percent_per_room` (city-tax models such as Dresden or
Berlin) charges a percentage of the room total instead and has no per-night tariff at all —
`rates` is empty and `percentageRate`/`percentageBase` carry the configuration. An empty
`subsidiaries` list means the tax applies to every property.

**Monthly report:**

```
GET /api/v1/tourist-taxes/report
```

| Parameter | Description | Default |
|---|---|---|
| `start` | First month (`YYYY-MM`) | current month |
| `end` | Last month (`YYYY-MM`), range at most 36 months | = `start` |
| `objectId` | Restrict to one property/object (ID) | all |
| `statusId` | Reservation status, repeatable | all blocking statuses |

```json
{"data": [{"month": "2026-09", "total": 1284.00, "taxes": [
   {"taxId": 1, "name": "Kurtaxe", "calculationMode": "per_night_flat",
    "sortOrder": 0, "appliesOnlyToAdult": false, "percentageRate": null,
    "percentageBase": null, "totalNights": 856, "totalAmount": 1284.00,
    "groups": [{"label": "Full rate", "reportGroup": "Full rate", "pricePerNight": 1.50,
                "pricePerNightConsistent": true, "totalNights": 856, "totalCount": 214,
                "totalAmount": 1284.00, "categoryIds": [1]}]}]}],
 "meta": {"start": "2026-09", "end": "2026-09", "objectId": null, "guestCategories": [], "count": 1}}
```

This is the same aggregation the operations report template renders — the figures are
calculated live per reservation through the same service the invoice uses, not read off
invoices, so the report and your invoices cannot drift apart.

Rows are grouped per tax and per **report group**, falling back to the guest category when a
rate defines no group. That mirrors how municipalities declare tariffs: several guest
categories charged the same rate collapse into one reportable line. `totalNights` counts
guest-nights (nights × heads), and `pricePerNightConsistent: false` warns that categories with
*different* tariffs were merged into one group — then `pricePerNight` is only one of them and
the configuration is worth a second look.

A tax that is valid in a month but had no matching reservations still appears, with zero
totals — an explicit nil return rather than a missing row.

### Statistics

All statistics endpoints require the `statistics:read` scope. Unlike the chart endpoints used by the web UI, the responses are locale-independent (ISO month keys like `2026-08` instead of localized month names). Utilization and booking origins cover the accommodation only; the turnover includes event spaces.

**Bed utilization per month (percent):**

```
GET /api/v1/statistics/utilization
```

| Parameter | Description | Default |
|---|---|---|
| `start` | First month (`YYYY-MM`) | current month |
| `end` | Last month (`YYYY-MM`), range at most 60 months | = `start` |
| `objectId` | Restrict to one property/object (ID) | all |
| `statusId` | Reservation status, repeatable | all blocking statuses |

```json
{"data": [{"month": "2026-07", "utilization": 42.34}], "meta": {"start": "2026-07", "end": "2026-07", "objectId": null, "beds": 40, "count": 1}}
```

**Reservations per booking origin/channel:**

```
GET /api/v1/statistics/origins
```

Same parameters as utilization (`start`, `end`, `objectId`, `statusId`).

```json
{"data": [{"id": 6, "name": "Website", "count": 33}], "meta": {"start": "2026-01", "end": "2026-12", "objectId": null, "count": 1}}
```

**Turnover (gross, based on invoices):**

```
GET /api/v1/statistics/turnover
```

| Parameter | Description | Default |
|---|---|---|
| `start` | First year (`YYYY`) | current year |
| `end` | Last year (`YYYY`), range at most 5 years | = `start` |
| `granularity` | `year` or `month` | `year` |
| `invoiceStatus` | Invoice status IDs, repeatable (1 = open, 2 = paid, 3 = prepaid, 4 = canceled) | `1,2,3` (everything except canceled) |

```json
{"data": [{"year": 2026, "turnover": 10088.20}], "meta": {"start": 2026, "end": 2026, "granularity": "year", "invoiceStatus": [1, 2, 3], "count": 1}}
```

> **Note:** The older session-based JSON endpoints under `/statistics/*` continue to work for the web UI, but they are considered internal: their format (chart-oriented, localized labels) may change without notice. New integrations should use the `/api/v1/statistics/*` endpoints described here.

## Subscribing to the calendar in Thunderbird

1. In your profile, create an API token with the **Read occupancy calendar (iCal)** permission.
2. In Thunderbird: **New calendar → On the network → iCalendar (ICS)**.
3. URL: `https://your-installation/api/v1/apartments/{id}/calendar.ics` (the room ID can be found in the room settings).
4. When prompted for credentials: enter your FewohBee username and the token as the password.

## Error format and limits

Errors are returned as a consistent JSON structure:

```json
{"error": {"code": 400, "message": "Invalid parameter 'start': expected format Y-m-d."}}
```

| Code | Meaning |
|---|---|
| 400 | Invalid parameters (e.g. wrong date format, date range > 180 days) |
| 401 | Missing or invalid token |
| 403 | Token lacks the required scope or the user lacks the role |
| 415 | A writing request without a JSON body |
| 422 | Invalid entries in a writing request; nothing was saved |
| 429 | Too many requests (rate limit: 300 requests / 5 minutes per token, 60 writing requests / hour) |
