---
title: "Fee tables (Honorartabelle) for motor vehicle experts"
description: "Create a fee table (Honorartabelle) in ZEIT.IO, import and update it via CSV, and see how the expert fee is calculated from the assessment basis, with examples."
---

# Fee tables (Honorartabelle) for motor vehicle experts

A fee table (German: Honorartabelle) defines which expert fee a motor vehicle expert office charges for which amount of damage.
ZEIT.IO looks up the fee for every damage case in the fee table and adds it to the invoice as the line item "Honorar".

**The calculation in short:** The higher value of the repair effort and the replacement value is the case value.
The fee of the next assessment basis that is greater than or equal to the case value applies.

Fee tables are used, for example, for damage cases from CombiPlus and CombiNext.
How to invoice them is described on the page [CombiSystems integration](../integrations/combisystems.en.md).

!!! note
    Fee tables are only available if the industry of your organisation is set to "Motor vehicle expert office"
    or the CombiSystems integration is activated.
    You also need read permissions for fee tables. To edit and import them you need write permissions.

## Structure of a fee table

A fee table consists of several entries. Entries with the same name together form one table.
This way you can keep several fee tables in one organisation, e.g. a standard table and a
different table for individual insurance companies.
An entry consists of the following fields:

- **Fee table**: The name of the table this entry belongs to.
- **Assessment basis**: The upper limit of the case value this entry applies to.
- **Report with EDV**: The fee for a report with EDV supported data records. EDV stands for electronic data processing.
- **Report without EDV**: The fee for a report without EDV supported data records.
- **Damage report / forecast**: The fee for a damage report or a forecast.
  This value is currently not used for the invoice.

Within one table, each assessment basis may only occur once.

When you activate the CombiSystems integration or set the industry to "Motor vehicle expert office", ZEIT.IO
automatically creates a fee table named "Default" if there is no fee table yet.

!!! warning
    The fee table "Default" is prefilled with values from ZEIT.IO.
    Check them and adjust them to your own fees before you finalize the first invoice.

## Manage fee tables

You find the fee tables in the main menu under "Accounting" in the section "Master data & bank".
Here you see all entries of all fee tables of your organisation and can filter them by table name
and assessment basis.

- With the "Add new entry" button you add a single entry.
- With the pencil icon you edit an entry, with the trash icon you delete it.
- With "Delete selected" you delete all entries you have ticked in the list.
- With the "Import CSV" button you import many entries at once.
- With "CSV Export" below the list you export the currently filtered entries.

Changes apply to all invoices you create afterwards. Existing invoices and drafts remain unchanged.

## Import a fee table via CSV

The import format is the export format. So the easiest way is to use an export as a template:

1. Click on "CSV Export" below the list of fee tables. The currently filtered entries are exported.
2. Edit the file in a spreadsheet, e.g. in Excel or LibreOffice.
3. Save the file as CSV with semicolons as separators and UTF-8 encoding.
4. Click on "Import CSV", choose the file and click on "Import CSV" again.

A CSV file looks like this, for example:

```
Fee table;Assessment basis;Report with EDV;Report without EDV;Damage report / forecast;Created at;Updated at
Table 2027;2,000.00;410.00;492.00;0.00;;
Table 2027;2,250.00;430.00;516.00;0.00;;
```

Please note:

- The header line must remain unchanged. ZEIT.IO uses it to detect whether the numbers are written in the
  English (`2,000.00`) or in the German format (`2.000,00`).
- Every line must contain all 7 columns. "Created at" and "Updated at" are not evaluated and may be empty.
- Amounts are written without a currency symbol.
- The name of the fee table must not contain a semicolon.

## Update an existing fee table via CSV

The import only creates **new** entries. If a fee table already has an entry with the same assessment basis,
the line is reported as an error and the existing entry is **not** overwritten.
There are two ways to change many fees at once:

- **Create a new table (recommended)**: Use a new name in the CSV file, e.g. "Table 2027", and import it.
  Then assign the new table to your customers. This way the old table is kept for verifying older invoices.
- **Replace entries**: First export the table as a backup. Then delete the old entries
  and import the changed file with the same name. The assignment to the customers is kept.

## Assign a fee table to a customer

Every customer has exactly one fee table. You select it in the customer's master data in the field "Fee table".
Select "None" if no fee should be charged for this customer.

Which fee table a newly created customer gets is set in the organisation settings under
"Fee table". Changing this setting only affects new customers, existing customers remain unchanged.

!!! note
    The field "Fee table" of the customer and the menu item in the organisation settings are only visible
    if the industry is set to "Motor vehicle expert office".

## Which fee table is used?

A fee table is preselected when you create the invoice. You can always select another one there.
The preselection is determined in this order:

1. the fee table stored on the damage case
2. the fee table in the master data of the customer
3. the "Fee table for new customers" in the organisation settings

If no fee table but an expert fee is already stored on the damage case, no table is preselected.

## How the fee is calculated

With the following steps you can reproduce the line item "Honorar" of every invoice.

### Step 1: Determine the case value

ZEIT.IO compares two values of the damage case:

- **Repair effort** = repair cost (net) + depreciation (net)
- **Replacement value (gross)**

The **higher** of the two values is the case value. The salvage value is irrelevant,
and deductions, e.g. due to previous damages, are not taken into account.

### Step 2: Find the entry in the fee table

The entry with the smallest assessment basis that is **greater than or equal to** the case value applies.
So the value is always rounded up to the next step, there is no interpolation between two steps.
If the case value is above the highest assessment basis, the entry with the highest assessment basis applies.

### Step 3: Read the fee

Which column applies depends on the selection made when the invoice was created:

- **Report with EDV**: The amount in the column "Report with EDV" applies.
- **Report without EDV**: The amount in the column "Report without EDV" applies.

This amount is the net amount of the line item "Honorar", with the quantity 1. VAT is added on top.
The column "Damage report / forecast" is currently not used for the invoice.

### Examples

The fee table contains, among others, these three entries:

| Assessment basis | Report with EDV | Report without EDV |
|-----------------:|----------------:|-------------------:|
|       1,750.00 € |        383.57 € |           460.28 € |
|       2,000.00 € |        402.75 € |           483.30 € |
|       2,250.00 € |        422.89 € |           507.47 € |

|                                 |    Example 1 |    Example 2 |     Example 3 |
|---------------------------------|-------------:|-------------:|--------------:|
| Repair cost (net)               |   2,000.00 € |   1,700.00 € |    1,700.00 € |
| + Depreciation (net)            |     100.00 € |     100.00 € |      100.00 € |
| = Repair effort                 |   2,100.00 € |   1,800.00 € |    1,800.00 € |
| Replacement value (gross)       |   1,900.00 € |   2,000.00 € |    2,000.00 € |
| **Case value** (higher value)   |   2,100.00 € |   2,000.00 € |    2,000.00 € |
| Matching assessment basis       |   2,250.00 € |   2,000.00 € |    2,000.00 € |
| Report type                     |     with EDV |     with EDV |   without EDV |
| **Fee net**                     | **422.89 €** | **402.75 €** |  **483.30 €** |

### Where do I find the values?

- **Fee table**: The name is shown in the description of the line item "Honorar", e.g. "according to fee table Default".
- **Case data**: Click on "CSV Export" under "Damage cases". For every case the export contains, among others, the columns
  "Repair cost net", "Depreciation", "Repair effort", "Replacement value gross" and "Expert fee".

If the fee does not match the fee table, the table may have been changed after the invoice was created,
or the line item was edited manually in the draft.
To recalculate a draft, delete it and click on "Invoice" next to the damage case again.

### Fee without a fee table

- **Custom fee**: Select "None" as the fee table and enter the "Expert fee" manually.
  Exactly this amount is charged, and the note "according to fee table" is omitted.
- **No fee**: Select "None" and leave the expert fee empty. The invoice then has no line item "Honorar".

The line item "Honorar" is also missing if the selected fee table has no entries, or if the fee in the matching entry is 0.00 €.

## Frequently asked questions

### What is a fee table (Honorartabelle)?

A fee table assigns an expert fee to every assessment basis. Motor vehicle expert offices use it to charge their fee depending on the amount of damage.

### How is the expert fee calculated?

ZEIT.IO takes the higher value of the repair effort, which is repair cost (net) plus depreciation (net), and the replacement value (gross). In the fee table, the entry with the next assessment basis that is greater than or equal to this value applies.

### What happens if the case value is above the highest assessment basis?

Then the fee of the entry with the highest assessment basis applies.

### Does the CSV import overwrite existing entries?

No. The import only creates new entries. Entries whose assessment basis already exists in the fee table are reported as an error and are not changed.

### Are the fees in the fee table net or gross?

The fees in the fee table are net amounts. VAT is added on top on the invoice.

### Why is the line item "Honorar" missing on the invoice?

Either "None" was selected and no expert fee was entered, or the fee table has no entries, or the fee in the matching entry is 0.00 €.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "Fee tables (Honorartabelle) for motor vehicle experts",
      "description": "Create a fee table (Honorartabelle) in ZEIT.IO, import and update it via CSV, and see how the expert fee is calculated from the assessment basis, with examples.",
      "inLanguage": "en",
      "url": "https://docs.zeit.io/organisationen/honorartabellen.en/",
      "mainEntityOfPage": "https://docs.zeit.io/organisationen/honorartabellen.en/",
      "author": {
        "@type": "Organization",
        "name": "ZEIT.IO",
        "url": "https://zeit.io"
      },
      "publisher": {
        "@type": "Organization",
        "name": "ZEIT.IO",
        "url": "https://zeit.io"
      },
      "about": [
        {
          "@type": "Thing",
          "name": "Fee table (Honorartabelle)"
        },
        {
          "@type": "Thing",
          "name": "Expert fee"
        }
      ]
    },
    {
      "@type": "FAQPage",
      "inLanguage": "en",
      "url": "https://docs.zeit.io/organisationen/honorartabellen.en/",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "What is a fee table (Honorartabelle)?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "A fee table assigns an expert fee to every assessment basis. Motor vehicle expert offices use it to charge their fee depending on the amount of damage."
          }
        },
        {
          "@type": "Question",
          "name": "How is the expert fee calculated?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ZEIT.IO takes the higher value of the repair effort, which is repair cost (net) plus depreciation (net), and the replacement value (gross). In the fee table, the entry with the next assessment basis that is greater than or equal to this value applies."
          }
        },
        {
          "@type": "Question",
          "name": "What happens if the case value is above the highest assessment basis?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Then the fee of the entry with the highest assessment basis applies."
          }
        },
        {
          "@type": "Question",
          "name": "Does the CSV import overwrite existing entries?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No. The import only creates new entries. Entries whose assessment basis already exists in the fee table are reported as an error and are not changed."
          }
        },
        {
          "@type": "Question",
          "name": "Are the fees in the fee table net or gross?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "The fees in the fee table are net amounts. VAT is added on top on the invoice."
          }
        },
        {
          "@type": "Question",
          "name": "Why is the line item \"Honorar\" missing on the invoice?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Either \"None\" was selected and no expert fee was entered, or the fee table has no entries, or the fee in the matching entry is 0.00 €."
          }
        }
      ]
    }
  ]
}
</script>
