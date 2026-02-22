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
