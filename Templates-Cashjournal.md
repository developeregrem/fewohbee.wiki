# Templates: Cash Journal PDF

Applies to:
- `TEMPLATE_CASHJOURNAL_PDF`

## Root Variables (Render Context)
- `journal` (CashJournal)

## Examples
Month/year:
```html
<p>Cash journal [[ journal.cashMonth ]]/[[ journal.cashYear ]]</p>
```

Entries:
```html
<tr data-repeat="journal.cashJournalEntries" data-repeat-as="entry">
  <td>[[ entry.date|date('d.m.Y') ]]</td>
  <td>[[ entry.incomesF ]]</td>
  <td>[[ entry.expensesF ]]</td>
</tr>
```
