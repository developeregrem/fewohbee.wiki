# Operations Report Templates

This page documents operations-specific template data.
General editor behavior is documented here:
- [Templates (Overview)](https://github.com/developeregrem/fewohbee/wiki/Templates)

## Purpose
Operations report templates generate PDF output (e.g. housekeeping, frontdesk, meals, management summaries) from the selected date range, subsidiary, and occupancy filters.

## Root Variables
- `filters` (array)
- `rangeView` (array)
- `dayViews` (array, alias of `rangeView.dayViews`)
- `reservations` (array, alias of `rangeView.reservations`)
- `occupancyLabels` (array)
- `statusLabels` (array)
- `invoiceStatusLabels` (array)
- `simple` (array)
- `statistics` (array, optional; only added if template text contains `statistics.`)

## Why `simple` Exists
`simple` keeps complex logic in PHP and provides template-safe, flat data for visual editing (`data-repeat`, `data-if`).

## `simple` Structure

### `simple.meta`
- `simple.meta.periodLabel` (string, `d.m.Y` or `d.m.Y - d.m.Y`)
- `simple.meta.generatedAt` (string, `d.m.Y H:i`)
- `simple.meta.subsidiaryName` (string|null, concrete subsidiary name when a subsidiary is selected)
- `simple.meta.subsidiaryAllLabelKey` (translation key; default: `housekeeping.subsidiary.all`)
- `simple.meta.occupancyTypeLabelKeys` (`string[]`)
- `simple.meta.dayKey` (string, `Y-m-d`)

### `simple.days`
Shared day list for week-like tables.

`simple.days[]`:
- `day.date` (`DateTimeImmutable`)
- `day.dateKey` (string, `Y-m-d`)
- `day.label` (string, `d.m.`)

### `simple.reservations`
Normalized reservation rows reused across reports.

`simple.reservations[]`:
- `row.roomNumber` (string)
- `row.roomLabel` (string)
- `row.guest` (string)
- `row.persons` (int|string)
- `row.start` (`DateTimeImmutable`)
- `row.end` (`DateTimeImmutable`)
- `row.period` (string)
- `row.frontdeskSectionKey` (string|null)
- `row.invoiceStatusLabelKey` (string|null)
- `row.apartmentId` (int|null)

### `simple.views`
Report-specific shaped data based on the shared structures above.

#### `simple.views.housekeepingDay`
- `simple.views.housekeepingDay.date` (`DateTimeImmutable`)
- `simple.views.housekeepingDay.rows[]` with:
- `row.date` (string, `Y-m-d`)
- `row.room` (string)
- `row.occupancyLabelKey` (string)
- `row.guests` (int|string)
- `row.reservationSummary` (string)
- `row.statusLabelKey` (string|null)
- `row.assignedTo` (string)
- `row.note` (string)

#### `simple.views.housekeepingWeek`
- `simple.views.housekeepingWeek.rows[]`
- `row.apartmentLabel` (string)
- `row.cells[]` with:
- `cell.occupancyLabelKey` (string)
- `cell.statusLabelKey` (string)
- `cell.guests` (string)

#### `simple.views.frontdesk`
- `simple.views.frontdesk.sections[]`
- `section.titleKey` (translation key)
- `section.rows[]` with:
- `row.guest` (string)
- `row.persons` (int|string)
- `row.room` (string)
- `row.period` (string)
- `row.invoiceStatusLabelKey` (string|null)

#### `simple.views.mealsChecklist`
- `simple.views.mealsChecklist.rows[]`
- `row.room` (string)
- `row.guest` (string)
- `row.cells` (string[])

## Other Root Variables

### `filters`
- `filters.start` (`DateTimeImmutable`)
- `filters.end` (`DateTimeImmutable`)
- `filters.subsidiary` (`Subsidiary|null`)
- `filters.occupancyTypes` (`string[]`)
- `filters.template` (`Template`, export only)
- `filters.subsidiaryId` (`string`, e.g. `"all"`)

### `rangeView`
Built by `HousekeepingViewService::buildRangeView()`:
- `rangeView.start` (`DateTimeImmutable`)
- `rangeView.end` (`DateTimeImmutable`)
- `rangeView.days` (`DateTimeImmutable[]`)
- `rangeView.apartments` (`Appartment[]`)
- `rangeView.reservations` (`Reservation[]`)
- `rangeView.dayViews` (`array<string, DayView>`)

`DayView` rows include:
- `row.apartment` (`Appartment`)
- `row.occupancyType` (`FREE|STAYOVER|ARRIVAL|DEPARTURE|TURNOVER`)
- `row.guestCount` (`int|null`)
- `row.reservationSummary` (`string|null`)
- `row.status` (`RoomDayStatus|null`)
- `row.apartmentReservations` (`Reservation[]`)

### Label Maps
- `occupancyLabels`: occupancy type value -> translation key
- `statusLabels`: housekeeping status value -> translation key
- `invoiceStatusLabels`: invoice status value -> translation key

### `statistics` (optional)
Only present when template text contains `statistics.`.

- `statistics.range.start` (`DateTimeImmutable`)
- `statistics.range.end` (`DateTimeImmutable`)
- `statistics.months[]`:
- `entry.year` (int)
- `entry.month` (int)
- `entry.metrics` (array)
- `entry.warnings` (string[])

## Example Snippets (Easy Mode)

### Shared header
```html
<div class="header">
  <div style="text-align:center; color:#666; font-size:11px;">
    [[ simple.meta.periodLabel ]]
    <span data-repeat="simple.meta.occupancyTypeLabelKeys" data-repeat-as="type">
      | [[ occupancyLabels[type]|trans({}, 'Housekeeping') ]]
    </span>
    | [[ simple.meta.subsidiaryName ?: (simple.meta.subsidiaryAllLabelKey|trans({}, 'Housekeeping')) ]]
    | [[ simple.meta.generatedAt ]]
  </div>
</div>
```

### Housekeeping week table
```html
<table>
  <tr>
    <th>Room</th>
    <th data-repeat="simple.days" data-repeat-as="day">[[ day.label ]]</th>
  </tr>
  <tr data-repeat="simple.views.housekeepingWeek.rows" data-repeat-as="row">
    <td>[[ row.apartmentLabel ]]</td>
    <td data-repeat="row.cells" data-repeat-as="cell">
      [[ cell.occupancyLabelKey ? (cell.occupancyLabelKey|trans({}, 'Housekeeping')) : '' ]]
    </td>
  </tr>
</table>
```

### Frontdesk sections
```html
<div data-repeat="simple.views.frontdesk.sections" data-repeat-as="section">
  <h3>[[ section.titleKey|trans ]]</h3>
  <table>
    <tr data-repeat="section.rows" data-repeat-as="row">
      <td>[[ row.guest ]]</td>
      <td>[[ row.room ]]</td>
      <td>[[ row.period ]]</td>
      <td>[[ row.invoiceStatusLabelKey ? (row.invoiceStatusLabelKey|trans) : '-' ]]</td>
    </tr>
    <tr data-if="section.rows is empty"><td colspan="4">-</td></tr>
  </table>
</div>
```
