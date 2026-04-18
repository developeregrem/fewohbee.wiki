# Templates: Booking Journal PDF

Applies to:
- `TEMPLATE_CASHJOURNAL_PDF`

## Root Variables (Render Context)
- `journal` (BookingBatch) – the booking batch for the selected month

## `journal` Attributes (BookingBatch)

| Attribute | Type | Description |
|---|---|---|
| `journal.year` | int | Booking year |
| `journal.month` | int | Booking month (1–12) |
| `journal.isClosed` | bool | Batch has been closed |
| `journal.isExported` | bool | Batch has been exported/posted |
| `journal.cashStart` | float\|null | Opening cash balance (if set) |
| `journal.cashEnd` | float\|null | Closing cash balance (if set) |
| `journal.cashStartF` | string | `cashStart` formatted (e.g. `1.234,56`) |
| `journal.cashEndF` | string | `cashEnd` formatted (e.g. `1.234,56`) |
| `journal.entries` | Collection\<BookingEntry\> | All booking entries of the batch |
| `journal.cashJournalEntries` | CashJournalEntryAdapter[] | **Legacy** – cash-account entries only, filtered to the cash account (see below) |

### Legacy Aliases (Cash Journal Compatibility)

| Attribute | Equivalent to |
|---|---|
| `journal.cashYear` | `journal.year` |
| `journal.cashMonth` | `journal.month` |
| `journal.isBooked` | `journal.isExported` |

## `journal.entries` – Booking Entries (BookingEntry)

All booking entries of the batch.

| Attribute | Type | Description |
|---|---|---|
| `entry.date` | DateTime | Booking date |
| `entry.documentNumber` | int | Document number (raw value) |
| `entry.documentNumberF` | string | Document number formatted, zero-padded to 4 digits (e.g. `0042`) |
| `entry.amount` | string | Amount as decimal string (e.g. `"245.00"`) |
| `entry.amountF` | string | Amount formatted (e.g. `245,00`) |
| `entry.amountFloat` | float | Amount as float |
| `entry.debitAccount` | AccountingAccount\|null | Debit account |
| `entry.creditAccount` | AccountingAccount\|null | Credit account |
| `entry.taxRate` | TaxRate\|null | Tax rate |
| `entry.invoiceNumber` | string\|null | Invoice number |
| `entry.remark` | string\|null | Remark |
| `entry.sourceType` | string\|null | Origin: `manual`, `workflow`, `migration` |

### AccountingAccount (Debit / Credit Account)

| Attribute | Type | Description |
|---|---|---|
| `account.accountNumber` | string | Account number (e.g. `1200`) |
| `account.name` | string | Account name (e.g. `Bank`) |
| `account.label` | string | Display label: `"1200 - Bank"` |

### TaxRate

| Attribute | Type | Description |
|---|---|---|
| `taxRate.name` | string | Name (e.g. `19 % USt`) |
| `taxRate.rate` | string | Rate as decimal string (e.g. `19.00`) |
| `taxRate.rateFloat` | float | Rate as float |
| `taxRate.label` | string | Display label including DATEV BU key (if set) |

## `journal.cashJournalEntries` – Legacy Cash Entries (CashJournalEntryAdapter)

For cash-journal-style templates only. Returns entries where either the debit or credit account is marked as a cash account. Each entry carries a running cash balance.

| Attribute | Type | Description |
|---|---|---|
| `entry.date` | DateTime | Booking date |
| `entry.documentNumber` | int | Document number (raw value) |
| `entry.documentNumberF` | string | Document number formatted, zero-padded to 4 digits |
| `entry.incomes` | float | Income amount (entry amount if debit = cash, else 0) |
| `entry.incomesF` | string | Income amount formatted |
| `entry.expenses` | float | Expense amount (entry amount if credit = cash, else 0) |
| `entry.expensesF` | string | Expense amount formatted |
| `entry.inventory` | float | Running cash balance after this entry |
| `entry.inventoryF` | string | Running cash balance formatted |
| `entry.counterAccount` | string | Counter-account label (non-cash side) |
| `entry.invoiceNumber` | string\|null | Invoice number |
| `entry.remark` | string\|null | Remark |

## Twig Helper Functions

| Function | Description |
|---|---|
| `getLocalizedMonth(month, format, locale)` | Returns the localized month name (e.g. `getLocalizedMonth(journal.month, 'MMMM', app.request.locale)`) |

## Examples

### Header (month / year)
```html
<p>Booking Journal [[ getLocalizedMonth(journal.month, 'MMMM', app.request.locale) ]] [[ journal.year ]]</p>
```

### Booking Journal – full entry table
```html
<table>
  <tr>
    <th>Doc</th>
    <th>Date</th>
    <th>Debit Account</th>
    <th>Credit Account</th>
    <th>Amount</th>
    <th>Tax</th>
    <th>Invoice</th>
    <th>Remark</th>
  </tr>
  <tr data-repeat="journal.entries" data-repeat-as="entry">
    <td>[[ entry.documentNumberF ]]</td>
    <td>[[ entry.date|date('d.m.Y') ]]</td>
    <td>[[ entry.debitAccount ? entry.debitAccount.label : '–' ]]</td>
    <td>[[ entry.creditAccount ? entry.creditAccount.label : '–' ]]</td>
    <td>[[ entry.amountF ]] €</td>
    <td>[[ entry.taxRate ? entry.taxRate.rate : '0.00' ]] %</td>
    <td>[[ entry.invoiceNumber ?: '–' ]]</td>
    <td>[[ entry.remark ?: '–' ]]</td>
  </tr>
</table>
```

### Cash Journal (Legacy) – cash entries with running balance
```html
<table>
  <tr>
    <th>#</th>
    <th>Incomes</th>
    <th>Expenses</th>
    <th>Balance</th>
    <th>Counter Acct.</th>
    <th>Invoice No.</th>
    <th>Doc No.</th>
    <th>Date</th>
    <th>Remark</th>
  </tr>
  <tr data-repeat="journal.cashJournalEntries" data-repeat-as="entry">
    <td>[[ loop.index ]]</td>
    <td>[[ entry.incomesF ]]</td>
    <td>[[ entry.expensesF ]]</td>
    <td>[[ entry.inventoryF ]]</td>
    <td>[[ entry.counterAccount ]]</td>
    <td>[[ entry.invoiceNumber ]]</td>
    <td>[[ entry.documentNumberF ]]</td>
    <td>[[ entry.date|date('d.m.Y') ]]</td>
    <td>[[ entry.remark ]]</td>
  </tr>
</table>

<p>Opening balance: [[ journal.cashStartF ]] €</p>
<p>Closing balance: [[ journal.cashEndF ]] €</p>
```

> **Note:** The cash journal example ([kassenblatt.html](https://github.com/developeregrem/fewohbee-examples/tree/master/templates/kassenblatt.html)) exists as legacy support for users who only use the cash book feature. The primary reference template is [buchungsjournal.html](https://github.com/developeregrem/fewohbee-examples/tree/master/templates/buchungsjournal.html).
