# Templates: GDPR Export PDF

Applies to:
- `TEMPLATE_GDPR_PDF`

## Root Variables (Render Context)
- `customer` (Customer)

## Examples
Master data:
```html
<p>[[ customer.salutation ]] [[ customer.firstname ]] [[ customer.lastname ]]</p>
```

Addresses loop:
```html
<div data-repeat="customer.customerAddresses" data-repeat-as="address">
  [[ address.address ]]<br>
  [[ address.zip ]] [[ address.city ]]
</div>
```

Reservations with nested loop:
```html
<div data-repeat="customer.reservations" data-repeat-as="reservation">
  <span data-repeat="reservation.invoices" data-repeat-as="invoice">
    [[ invoice.number ]],
  </span>
</div>
```
