# Templates: Reservation / Registration / Reservation Email

Applies to:
- `TEMPLATE_RESERVATION_PDF`
- `TEMPLATE_REGISTRATION_PDF`
- `TEMPLATE_RESERVATION_EMAIL`

## Root Variables (Render Context)
- `reservation1` (Reservation, the first selected reservation)
- `reservations` (`Collection<Reservation>`)
- `address` (CustomerAddresses)
- `sumApartment`, `sumMisc`, `totalPrice` (formatted totals)
- `sumApartmentRaw`, `sumMiscRaw`, `totalPriceRaw` (raw values)
- `apartmentPositions` (`Collection<InvoiceAppartment>`)
- `miscPositions` (`Collection<InvoicePosition>`)

## Examples
Address block:
```html
<p>[[ reservation1.booker.salutation ]] [[ reservation1.booker.lastname ]]<br>
[[ address.address ]]<br>
[[ address.zip ]] [[ address.city ]]</p>
```

Table loop:
```html
<tr data-repeat="apartmentPositions" data-repeat-as="position">
  <td>[[ position.description ]]</td>
  <td>[[ position.totalPrice ]] €</td>
</tr>
```

Loop outside a table:
```html
<span data-repeat="miscPositions" data-repeat-as="position">
  [[ position.description ]]: [[ position.totalPrice ]] €<br>
</span>
```

## Event Spaces (`eventSpace`, `visibleEndDate`)
Rooms whose category has the kind *Event space* (seminar room, hall) are booked per day, but the reservation stores the day after the last day as `endDate`, like a departure. Reservations and `apartmentPositions` therefore offer two fields:

- `eventSpace` – `true` for an event space.
- `visibleEndDate` – the end as the web interface shows it: the last day of an event, otherwise the same as `endDate`.

```html
<p>[[ reservation1.startDate|date('d.m.Y') ]] – [[ reservation1.visibleEndDate|date('d.m.Y') ]]</p>
```
