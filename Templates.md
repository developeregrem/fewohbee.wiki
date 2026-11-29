# Templates

This page documents the technical usage of the template editor in **Settings → Templates**.

## Editor Modes
- **Visual Mode**: WYSIWYG with toolbar, drag & drop snippets, and other format actions.
- **Code Mode**: edit HTML/Twig directly (CodeMirror syntax highlighting + autocomplete).


> Important: If you write complex Twig logic in Code Mode and then switch to Visual Mode, code can be removed. Visual Mode only preserves valid HTML structures.

## Snippets
- Snippets are shown in the left panel and can be inserted via drag & drop.
- Available snippets depend on the selected **template type**.

## Control Attributes for Simple Logic
Simple logic is represented with `data-*` attributes on HTML elements and transformed to Twig blocks on the backend before rendering.

### Repeats
- `data-repeat="collectionPath"`
- `data-repeat-as="itemVar"`
- optional: `data-repeat-key="keyVar"` (for key/value arrays)

Example outside a table:
```html
<span data-repeat="miscPositions" data-repeat-as="position">
  [[ position.description ]]: [[ position.totalPrice ]] €<br>
</span>
```

Example inside a table:
```html
<tr data-repeat="apartmentPositions" data-repeat-as="position">
  <td>[[ position.startDate|date('d.m.Y') ]]</td>
  <td>[[ position.totalPrice ]] €</td>
</tr>
```

### Conditions
- `data-if="expression"`

Example:
```html
<tr data-if="address.company">
  <td>[[ address.company ]]</td>
</tr>
```

## Pseudo-Twig Syntax
The system supports the existing placeholder syntax:
- `[[ ... ]]` → expression
- `[% ... %]` → block
- `[# ... #]` → comment

Example:
```twig
[% for reservation in reservations %]
  [[ reservation.booker.lastname ]]
[% endfor %]
```

Regular Twig syntax (`{{ }}`, `{% %}`) works as well.

### Allowed Twig Features
Templates run in a sandbox. They can read data, but cannot change it, load files or other
templates, or run program code. Allowed are:

- **Tags:** `if`, `for`, `set`, `apply`
- **Filters:** `abs`, `batch`, `capitalize`, `column`, `date`, `date_modify`, `default`, `escape`/`e`,
  `filter`, `find`, `first`, `format`, `join`, `json_encode`, `keys`, `last`, `length`, `lower`,
  `map`, `merge`, `nl2br`, `number_format`, `raw`, `reduce`, `replace`, `reverse`, `round`,
  `slice`, `sort`, `spaceless`, `split`, `striptags`, `title`, `trim`, `upper`, `url_encode`,
  `trans`, `localized`, `localized_amount`, `salutation_label`, `display_name`,
  `calendar_entry_time`, `toBase64`, `toHex`
- **Functions:** `date`, `range`, `min`, `max`, `cycle`, `payment_qr`, `guest_checkin_url`,
  `guest_checkin_qr`, `getLocalizedMonth`, `getLocalizedDate`, `date_difference`,
  `get_date_diff_amount`, `is_decimal_place_0`, `check_in_times`, `opening_hours`
- **Tests:** `defined`, `empty`, `null`/`none`, `even`, `odd`, `iterable`, `divisible by`,
  `same as`, `sequence`, `mapping`, `true`
- **Data:** values of the documented variables, e.g. `reservation1.booker.lastname`. Only read
  access works (getters starting with `get`, `is` or `has`); user accounts are not accessible.
- `filter`, `map`, `sort`, `reduce` and `find` take arrow functions, e.g.
  `[[ reservations|filter(r => r.persons > 2)|length ]]`.
- Of the `app` variable, only `app.request.locale` remains available.

Saving a template that uses anything else shows which tag, filter or function is not allowed.
Operators can list all affected templates with `php bin/console app:templates:check`.

## Code Mode Autocomplete
- Autocomplete shows suggestions for variables when you are inside of  `[[  ]]` or by using shortcut `ctrl + space`
- Suggestions are type-aware (Entity, Collection, Array, Scalar, Date).
- Selecting collection suggestions can generate a `data-repeat` block automatically.
- date types are inserted with `|date("d.m.Y")`automatically

## Custom PDF Fonts

Administrators can add their own fonts through the gear button on the **Settings → Templates**
overview. FewohBee accepts TrueType (`.ttf`) and compatible OpenType (`.otf`) files up to 10 MB.
Uploaded font families become available in the template editor and are embedded in generated PDF
documents.

Upload each required font face separately. A regular face is required before the family can be
used for PDF generation; bold, italic and bold-italic faces are optional. Upload the corresponding
face when templates should use one of these styles with the intended typeface.

> By uploading a font, you confirm that it is used only within the scope permitted by its licence
> terms and may be embedded in PDF documents. FewohBee validates the file technically, but does not
> verify its licence.

Storage configuration, backups and multi-server setups are described under
[Image Storage](https://github.com/developeregrem/fewohbee/wiki/Image-Storage).

## Header and Footer
All PDF types provide header/footer snippets (`<div class="header">`, `<div class="footer">`).
Note: If a template would result in more than one PDF page, you should place the footer at the top of your template otherwise it will be visible only on the last page of the generated PDF.

## Templates in Templates
Templates can be embedded into other templates and used as reusable building blocks. A typical use case is a shared footer based on `TEMPLATE_FILE_PDF` that is included in multiple PDF templates such as invoices or reservations.

### Usage
- Open the snippets sidebar and use the **Templates** section.
- The sidebar only shows templates that are embeddable into the currently edited template.
- Clicking or dragging an entry inserts a template include placeholder.
- In Visual Mode, the include is rendered as a non-editable pill.
- In Code Mode, the include is stored as HTML:

```html
<span data-template-id="42" class="template-include">Footer</span>
```

- During preview/rendering, the referenced template is resolved and replaced with its rendered content.

### Compatibility Rules
- `TEMPLATE_FILE_PDF` can be embedded into any template type.
- `TEMPLATE_GENERAL_EMAIL` can be embedded into any email template type. It is rendered without a reservation or invoice, which makes it the right type for a shared mail signature.
- All other template combinations require the same base type. Example: `TEMPLATE_RESERVATION_PDF` and `TEMPLATE_RESERVATION_EMAIL` are compatible with each other, but not with unrelated types.
- Circular references are detected automatically.
- Template includes are limited to a maximum nesting depth of 5 levels.

## Language Variants
With more than one guest language (**Settings → General → Guests**), every template in the list offers **Add language variant** (language icon). The variant starts as a copy of the template and is edited like any other template.

- A variant is always rendered in its language: application texts (`{{ '...'|trans }}`), dates and the filters below follow it, also in the preview. Snippets inserted into a variant use its language.
- Automatic mails to the booker (workflow action *Send email*, recipient *booker*) use the variant in the booker's language (**Customer → Language for mails**, set automatically by online booking and online check-in), for the mail itself and for attached PDF templates and invoice layouts. Without a matching variant the configured template is used. The attachment's file name comes from the variant's name, so name it the way guests should read it. Every other recipient gets the configured template.
- An embedded template follows the language of the template it is embedded into: a variant shows the embedded template's variant in the same language, without one the embedded template itself. The sidebar therefore lists only the base template, not its variants.
- A variant is never the default template and is not bound to a payment means. A template with variants can be deleted only after its variants.

### Guest-language filters

| Expression | Output |
|---|---|
| `[[ reservation1.booker.salutation\|salutation_label ]]` | The salutation in the language of the template, e.g. "Ms" for the stored "Frau". |
| `[[ reservation1.appartment.roomCategory\|localized('name') ]]` | An operator text in the language of the template, falling back to the stored text. |

`localized` works for the translatable fields: room category `name` and `details`, room `description`, price `description`, guest category `name`, tourist tax `name` and property (object) `checkInNote`.

## Example Templates

Ready-to-use example templates for all template types are available at:
[github.com/developeregrem/fewohbee-examples/tree/master/templates](https://github.com/developeregrem/fewohbee-examples/tree/master/templates)

## Template Types
- [Reservation PDF / Registration PDF / Reservation Email](https://github.com/developeregrem/fewohbee/wiki/Templates-Reservation)
- [Invoice PDF](https://github.com/developeregrem/fewohbee/wiki/Templates-Invoice)
- [Operations PDF](https://github.com/developeregrem/fewohbee/wiki/Verwendung-Operations-Report-Templates)
- [Booking Journal PDF](https://github.com/developeregrem/fewohbee/wiki/Templates-BookingJournal)
- [GDPR Export PDF](https://github.com/developeregrem/fewohbee/wiki/Templates-GDPR)
- [Generic File PDF](https://github.com/developeregrem/fewohbee/wiki/Templates-File-PDF)
