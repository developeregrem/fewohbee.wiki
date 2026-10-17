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
- All other template combinations require the same base type. Example: `TEMPLATE_RESERVATION_PDF` and `TEMPLATE_RESERVATION_EMAIL` are compatible with each other, but not with unrelated types.
- Circular references are detected automatically.
- Template includes are limited to a maximum nesting depth of 5 levels.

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
