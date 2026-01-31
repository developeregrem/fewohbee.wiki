# Operations Report Templates

Operations report templates are HTML/Twig snippets used in **Operations → Reports**. They are rendered server‑side and converted to PDF (mPDF). You can create and edit them in **Settings → Templates** with the template type `TEMPLATE_OPERATIONS_PDF`.

## Purpose
Templates let you generate custom operational PDFs (housekeeping lists, frontdesk checklists, management summaries, meals lists, etc.) using the filters selected on the reports page.

## Available Variables (Template Context)
Below is the main context passed into every Operations report template. Types are provided to clarify when a value is an application Entity or a primitive type.

### filters (array)
- `filters.start` → `DateTimeImmutable`
- `filters.end` → `DateTimeImmutable`
- `filters.subsidiary` → `Subsidiary|null` (Entity)
- `filters.occupancyTypes` → `string[]` (e.g. `FREE`, `ARRIVAL`, `DEPARTURE`, `STAYOVER`, `TURNOVER`)
- `filters.template` → `Template` (Entity, only on export)
- `filters.subsidiaryId` → `string` (e.g. `"all"` or numeric id)

### rangeView (array)
Computed by `HousekeepingViewService::buildRangeView()`.
- `rangeView.start` → `DateTimeImmutable`
- `rangeView.end` → `DateTimeImmutable`
- `rangeView.days` → `DateTimeImmutable[]`
- `rangeView.apartments` → `Appartment[]` (Entity)
- `rangeView.reservations` → `Reservation[]` (Entity)
- `rangeView.dayViews` → `array<string, DayView>` (see below)

### dayViews (array)
Alias of `rangeView.dayViews`, keyed by `YYYY-MM-DD`.

**DayView structure**
- `dayView.date` → `DateTimeImmutable`
- `dayView.apartments` → `Appartment[]` (Entity)
- `dayView.rows` → `array<int, DayRow>`

**DayRow structure**
- `row.apartment` → `Appartment` (Entity)
- `row.occupancyType` → `string`
- `row.guestCount` → `int|null`
- `row.reservationSummary` → `string|null`
- `row.status` → `RoomDayStatus|null` (Entity)
- `row.apartmentReservations` → `Reservation[]` (Entity, filtered to the day)

### reservations (array)
- `reservations` → `Reservation[]` (Entity)

### occupancyLabels (array)
- `occupancyLabels[type]` → translation key (`Housekeeping` domain)

### statusLabels (array)
- `statusLabels[value]` → translation key (`Housekeeping` domain)

### invoiceStatusLabels (array)
- `invoiceStatusLabels[intStatus]` → translation key (`messages` domain)

### statistics (array, optional)
`statistics` is only added **if your template text contains `statistics.`** (lazy loading). Structure:
- `statistics.range.start` → `DateTimeImmutable`
- `statistics.range.end` → `DateTimeImmutable`
- `statistics.months` → `array<int, MonthStats>`

**MonthStats structure**
- `year` → `int`
- `month` → `int`
- `metrics` → `array` (from `MonthlyStatsService::buildMetrics()`)
- `warnings` → `string[]`

## Example Snippets

### Daily rows for a single day
```twig
{% set dayKey = filters.start|date('Y-m-d') %}
{% set dayView = dayViews[dayKey] ?? null %}
{% set rows = dayView ? dayView.rows : [] %}

<table>
  <tr>
    <th>Date</th>
    <th>Room</th>
    <th>Occupancy</th>
    <th>Status</th>
  </tr>
  {% for row in rows %}
    {% set statusValue = row.status ? row.status.hkStatus.value : '' %}
    {% set statusKey = statusValue ? (statusLabels[statusValue] ?? statusValue) : '' %}
    <tr>
      <td>{{ dayView.date|date('d.m.Y') }}</td>
      <td>{{ row.apartment.number }} {{ row.apartment.description }}</td>
      <td>{{ occupancyLabels[row.occupancyType]|trans({}, 'Housekeeping') }}</td>
      <td>{{ statusKey ? (statusKey|trans({}, 'Housekeeping')) : '' }}</td>
    </tr>
  {% endfor %}
</table>
```

### Use statistics (monthly metrics)
```twig
<h3>Monthly Summary</h3>
{% for entry in statistics.months %}
  <p>{{ entry.month }}/{{ entry.year }}: {{ entry.metrics.summary.reservations_total ?? '-' }}</p>
{% endfor %}
```

## Notes
- Entity access in Twig follows property getters (e.g. `reservation.startDate`, `apartment.number`).
- Keep templates minimal; heavy logic should stay in services.
- If you need additional data in templates, open a ticket
- Further examples of templates can be found [here](https://github.com/developeregrem/fewohbee-examples/tree/master/templates).
