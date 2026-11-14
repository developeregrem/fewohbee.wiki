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
- `paymentDueDate` (`DateTimeImmutable|null`)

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

Hiding the 0% bucket on display:
The `vats` array intentionally keeps a `0` bucket when zero-rated positions exist — its `brutto` is still part of the invoice total and is summed up in `brutto` / `netto`. If you want to hide it use `filter` as shown below:

```html
<tr data-repeat="vats|filter((v, k) => k > 0)" data-repeat-key="key" data-repeat-as="value">
  <td>[[ key ]] %</td>
  <td>[[ value.nettoFormated ]] €</td>
</tr>
```


Apartment positions:
```html
<tr data-repeat="invoice.appartments" data-repeat-as="appartment">
  <td>[[ appartment.description ]]</td>
  <td>[[ appartment.totalPrice ]] €</td>
</tr>
```

## Event Spaces (`eventSpace`, `visibleEndDate`)
Rooms whose category has the kind *Event space* (seminar room, hall) are booked per day. Each apartment position remembers this when it is created:

- `appartment.eventSpace` – `true` for an event space, `false` for accommodation and for positions created before FewohBee 4.14.0.
- `appartment.endDate` – stays the day after the last day, like a departure. A one-day event on 4 August ends on 5 August.
- `appartment.visibleEndDate` – the end as the web interface shows it: the last day of an event (4 August in the example), otherwise the same as `endDate`.
- `appartment.amount` – counts days instead of nights.

To print the period as the web interface does:
```html
<td>[[ appartment.startDate|date('d.m.Y') ]] – [[ appartment.visibleEndDate|date('d.m.Y') ]]</td>
```

## Payment Due Date

`paymentDueDate` is calculated from the invoice date and the payment period configured for the invoice’s issuer. In installations with multiple subsidiaries, the settings assigned to the invoice’s subsidiary are used.

```html
<p data-if="paymentDueDate">
  Payment due date: [[ paymentDueDate|date('d.m.Y') ]]
</p>
```

The value is `null` when the invoice settings contain no payment period, for example when they only provide free-text payment terms. Guard the output with `data-if` so no empty due-date line is rendered. The same calculation is used for the due date in the electronic invoice.

## Payment QR Code (GiroCode)

Invoice templates can generate an EPC QR code for a SEPA credit transfer with the `payment_qr` function:

```html
<div data-if="payment_qr(invoice)">
  <img src="[[ payment_qr(invoice, 300) ]]" alt="Payment QR code" width="30mm">
</div>
```

### Function signature

```twig
payment_qr(invoice, size = 300)
```

- `invoice` is the current `Invoice` entity.
- `size` is the PNG edge length in pixels. It defaults to `300` and is clamped to `100`–`1000`.
- The function returns a base64-encoded PNG `data:` URI suitable for an image `src`.
- It returns an empty string when no valid QR code can be generated. The surrounding `data-if` therefore prevents an empty image from appearing.

The QR code contains the beneficiary name, IBAN, optional BIC, invoice gross total, and the invoice number as remittance information. Bank details are resolved from the invoice's settings.

A code is generated only when:

- the application currency is EUR;
- invoice settings provide an account holder and IBAN; and
- the gross amount is between EUR 0.01 and EUR 999,999,999.99.

The pixel `size` controls image resolution, not its physical size in the document. Set the displayed size with the image's `width` attribute or the resize handle in the visual editor. The example uses `300` pixels rendered at `30mm`.

The function deliberately does not check the invoice payment method or payment status. Templates may add their own `data-if` condition when the QR code should only appear for particular invoices.

The function is available to invoice PDF and invoice email templates because both share the same invoice context. For email, be aware that support for inline `data:` images depends on the receiving mail client; invoice PDFs are the reliable use case.

## Position Groups (`invoice.positions`)
Every entry of `invoice.positions` (an `InvoicePosition`) carries an optional `positionGroup` marker that allows you to render different kinds of positions in dedicated tables. Possible values:

- `apartment_modifier` — surcharges / discounts attached to an apartment (e.g. guest-category discounts, the surcharge per additional person of a per-room price). Rendered in the UI in a separate table above the tourist-tax table.
- `tourist_tax` — tourist tax / accommodation tax (Kurtaxe / Beherbergungsabgabe). One position per guest/night bucket; rendered in the UI in a dedicated table.
- `null` or any other value — ancillary services / "weitere Leistungen" (breakfast, cleaning fee, …).

The total `miscTotal` is the sum of **all** entries of `invoice.positions`, including modifier and tourist-tax positions. If you split them into separate tables, decide whether you want a single grand total at the bottom (recommended, keep using `[[ bruttoFormated ]]`) or per-group subtotals via Twig `{% set %}`.

### Filtering by position group
Use Twig's `|filter` inside `data-repeat` and `data-if`:

```html
<!-- Beherbergungsabgabe / Kurtaxe -->
<table data-if="invoice.positions|filter(p => p.positionGroup == 'tourist_tax')|length > 0" style="width: 100%;">
  <thead>
    <tr><th>Beherbergungsabgabe</th><th>Anzahl</th><th>Einzelpreis</th><th>MwSt.</th><th>Gesamt</th></tr>
  </thead>
  <tbody>
    <tr data-repeat="invoice.positions|filter(p => p.positionGroup == 'tourist_tax')" data-repeat-as="position">
      <td>[[ position.description ]]</td>
      <td>[[ position.amount ]]</td>
      <td>[[ position.priceFormated ]] €</td>
      <td>[[ position.vat ]]</td>
      <td>[[ position.totalPrice ]] €</td>
    </tr>
  </tbody>
</table>

<!-- Aufschläge / Ermäßigungen -->
<table data-if="invoice.positions|filter(p => p.positionGroup == 'apartment_modifier')|length > 0" style="width: 100%;">
  <thead>
    <tr><th>Aufschläge / Ermäßigungen</th><th>Anzahl</th><th>Einzelpreis</th><th>MwSt.</th><th>Gesamt</th></tr>
  </thead>
  <tbody>
    <tr data-repeat="invoice.positions|filter(p => p.positionGroup == 'apartment_modifier')" data-repeat-as="position">
      <td>[[ position.description ]]</td>
      <td>[[ position.amount ]]</td>
      <td>[[ position.priceFormated ]] €</td>
      <td>[[ position.vat ]]</td>
      <td>[[ position.totalPrice ]] €</td>
    </tr>
  </tbody>
</table>

<!-- weitere Leistungen (alles außer tourist_tax und apartment_modifier) -->
<tr data-repeat="invoice.positions|filter(p => p.positionGroup != 'tourist_tax' and p.positionGroup != 'apartment_modifier')" data-repeat-as="position">
  <td>[[ position.description ]]</td>
  <td>[[ position.totalPrice ]] €</td>
</tr>
```

Notes:
- `data-if` evaluates a plain Twig expression, so `|filter(...)|length > 0` is the idiomatic way to hide an entire table when no positions of that group exist.
- Filter expressions used in `data-repeat` are written verbatim into the generated `{% for %}`, so any Twig-compatible expression (`|filter`, `|sort`, `|slice`, …) is allowed.
