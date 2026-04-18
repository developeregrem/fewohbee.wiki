# Templates: Invoice PDF / Invoice Email

Applies to:
- `TEMPLATE_INVOICE_PDF`
- `TEMPLATE_INVOICE_EMAIL`

Both template types share the same render context. The email variant is used by the workflow engine to send invoice-related emails (e.g. payment reminders). PDF-specific elements like `<div class="header">` / `<div class="footer">` are not supported in email templates.

## Root Variables (Render Context)
- `invoice` (Invoice)
- `vats` (Array, key/value)
- `brutto`, `netto`, `bruttoFormated`, `nettoFormated`
- `periods`, `numbers` (Arrays)
- `appartmentTotal`, `miscTotal`

## `vats` Structure
`vats` is an associative array grouped by VAT rate.

- Key: VAT rate (for example `7`, `19`)
- Value: object with these fields:
- `value.brutto`: gross amount for this VAT rate
- `value.netto`: VAT amount for this VAT rate
- `value.netSum`: net base amount (`brutto - netto`) for this VAT rate
- `value.nettoFormated`: formatted VAT amount (string, `de_DE` number format)

Example shape:
```twig
vats = {
  7:  { brutto: 107.00, netto: 7.00,  netSum: 100.00, nettoFormated: '7,00' },
  19: { brutto: 119.00, netto: 19.00, netSum: 100.00, nettoFormated: '19,00' }
}
```

Note on naming:
- top-level `brutto` = total gross sum
- top-level `netto` = total VAT sum
- top-level `nettoFormated` = formatted net base sum (`brutto - netto`)

## Examples
Header information:
```html
<p>Invoice [[ invoice.number ]] from [[ invoice.date|date('d.m.Y') ]]</p>
```

VAT key/value loop:
```html
<tr data-repeat="vats" data-repeat-key="key" data-repeat-as="value">
  <td>[[ key ]] %</td>
  <td>Net base: [[ value.netSum ]] €</td>
  <td>VAT: [[ value.nettoFormated ]] €</td>
  <td>Gross: [[ value.brutto ]] €</td>
</tr>
```

Apartment positions:
```html
<tr data-repeat="invoice.appartments" data-repeat-as="appartment">
  <td>[[ appartment.description ]]</td>
  <td>[[ appartment.totalPrice ]] €</td>
</tr>
```
