---
title: "CombiSystems integration for CombiPlus and CombiNext"
description: "Invoice damage cases from CombiPlus and CombiNext in ZEIT.IO: activate the integration, import your fee table and verify how the expert fee is calculated."
---

# CombiSystems integration for CombiPlus and CombiNext

With the CombiSystems integration, motor vehicle expert offices invoice their damage cases from **CombiPlus** and **CombiNext** directly in ZEIT.IO.
The integration has to be activated on both sides: in CombiPlus or CombiNext **and** in ZEIT.IO.

This is what the integration does for you:

- ZEIT.IO loads the case data and the invoice contact from CombiSystems.
- The expert fee is determined from a fee table ("Honorartabelle").
- The finalized invoice is automatically transmitted back to CombiSystems.

## Supported CombiSystems products

CombiSystems is a vendor of software for motor vehicle expert offices.
The two online products support the integration with ZEIT.IO, the old desktop version does not:

| CombiSystems product | Type                      | Integration with ZEIT.IO |
|----------------------|---------------------------|--------------------------|
| CombiNext            | Online, the newer product | Yes                      |
| CombiPlus            | Online                    | Yes                      |
| Old desktop version  | Desktop                   | No                       |

## Activate the integration

The integration is not active automatically. You have to activate it in your CombiSystems product as well as in ZEIT.IO.

### Activate it in CombiPlus or CombiNext

Activate the ZEIT.IO integration in the product you work with. This is required in both CombiPlus and CombiNext.
If you cannot find the setting, please contact CombiSystems.

### Activate it in ZEIT.IO

To activate the integration you need admin permissions in your organisation, as well as the client ID and the customer ID
under which your organisation is registered at CombiSystems.

1. Open the settings of your organisation and click on "AddOns".
2. Click on "Configure" in the "CombiSystems" box.
3. Enter the **Client ID** and the **Customer ID**.
4. Switch on "Activate the integration with CombiSystems".
5. Click on "Update".

If you come to ZEIT.IO through a link from CombiPlus or CombiNext, both IDs are already filled in.
In this case check the values and click on "Update".

The following settings are optional:

- **Add another client**: You can add up to 5 additional pairs of client ID and customer ID.
  ZEIT.IO looks for a damage case at the first client and then at the additional ones.
- **API URL** and **API key**: Only fill in these fields if your organisation uses its own CombiSystems instance.
  Both fields always have to be given together.

On activation, ZEIT.IO automatically creates the product item "Bilder" (images) and, if your organisation has no fee table yet,
the fee table "Default".

!!! note
    Is the menu item "Damage cases" missing in the main menu? Then activate it in the settings of your organisation
    under "Main menu". Your bank details also have to be stored in the settings before you can create invoices.

### Permissions

Admins are allowed to do everything. You can grant these permissions individually to all other members of the organisation:

| Task                                    | Required permission                  |
|-----------------------------------------|--------------------------------------|
| Configure the integration               | Admin                                |
| View / edit damage cases                | Read / write for damage cases        |
| View / edit and import fee tables       | Read / write for fee tables          |
| Create an invoice for a damage case     | Write for outgoing invoices          |

## Invoice a damage case

1. Open the damage case through the link from CombiPlus or CombiNext, or click on "Invoice" next to the case
   under "Damage cases" in ZEIT.IO. ZEIT.IO then loads the current case data from CombiSystems.
2. Check the customer and the invoice recipient. If the customer does not exist yet, ZEIT.IO creates it automatically
   from the invoice contact in CombiSystems.
3. Select the **fee table** and the report type: **Report with EDV** or **Report without EDV**.
   EDV stands for electronic data processing.
4. Click on "Create invoice". ZEIT.IO creates a draft invoice which you can still edit.
5. Finalize the invoice. ZEIT.IO then automatically transmits the invoice number, the amounts and the invoice document
   to CombiSystems.

The draft invoice contains these line items:

- **Honorar**: The expert fee, see [How the fee is calculated](#how-the-fee-is-calculated).
- **Bilder**: The number of images in the damage case, multiplied by the price of the product item "Bilder".
  The default is 2.00 € net per image. You can change the price in the [invoice items](../organisationen/rechnungsartikel.en.md).

The case number, damage number, license plate and the insurance numbers are put on the invoice as well.

Only one invoice per damage case is possible. If you cancel the invoice, you can invoice the case again.
If the transmission to CombiSystems failed, you can repeat it with "Send to CombiSystems" in the action menu of the invoice.

## Fee table (Honorartabelle)

The fee table defines which fee is charged for which amount of damage.
You find the fee tables in the main menu under "Accounting" in the section "Master data & bank".
Each entry consists of an **assessment basis**, which is the upper limit of the case value, and the corresponding fees.
All entries with the same name together form one table.
The individual fields are described on the page [Fee tables](../organisationen/honorartabellen.en.md).

!!! warning
    The automatically created fee table "Default" is prefilled with values from ZEIT.IO.
    Check them and adjust them to your own fees before you finalize the first invoice.

### Change single entries

- Click on the name or the pencil icon of an entry in the list to edit it.
- With "Add new entry" you add another assessment basis.
- With "Delete selected" you delete all entries you have ticked in the list.

Changes apply to all invoices you create afterwards. Existing invoices and drafts remain unchanged.

### Import a fee table via CSV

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

### Update an existing fee table via CSV

The import only creates **new** entries. If a fee table already has an entry with the same assessment basis,
the line is reported as an error and the existing entry is **not** overwritten.
There are two ways to change many fees at once:

- **Create a new table (recommended)**: Use a new name in the CSV file, e.g. "Table 2027", and import it.
  Then assign the new table to your customers. This way the old table is kept for verifying older invoices.
- **Replace entries**: First export the table as a backup. Then delete the old entries
  and import the changed file with the same name. The assignment to the customers is kept.

### Which fee table is used?

A fee table is preselected when you create the invoice. You can always select another one there.
The preselection is determined in this order:

1. the fee table stored on the damage case
2. the fee table in the master data of the customer
3. the "Fee table for new customers" in the settings of your organisation

If no fee table but an expert fee is already stored on the damage case, no table is preselected.

You change the "Fee table for new customers" in the settings under "Fee table".
This menu item and the field "Fee table" in the master data of the customer are only shown if the industry is set to "Motor vehicle expert office".

## How the fee is calculated

With the following steps you can reproduce the line item "Honorar" of every invoice.

### Step 1: Determine the case value

ZEIT.IO compares two values of the damage case:

- **Repair effort** = repair cost net + depreciation
- **Replacement value gross**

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
| Repair cost net                 |   2,000.00 € |   1,700.00 € |    1,700.00 € |
| + Depreciation                  |     100.00 € |     100.00 € |      100.00 € |
| = Repair effort                 |   2,100.00 € |   1,800.00 € |    1,800.00 € |
| Replacement value gross         |   1,900.00 € |   2,000.00 € |    2,000.00 € |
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

## Error messages when loading a damage case

| Message                                          | What you can do                                                                        |
|--------------------------------------------------|----------------------------------------------------------------------------------------|
| The case was not found at CombiSystems           | Check the client ID and the customer ID, otherwise contact CombiSystems.               |
| CombiSystems denied access to the case           | Check the client ID and the customer ID, otherwise contact CombiSystems.               |
| CombiSystems did not respond within 30 seconds   | Click on "Try again" later.                                                            |
| No invoice contact was delivered                 | ZEIT.IO has set another customer instead. Check the invoice recipient in the draft.    |

## Frequently asked questions

### Which CombiSystems products support the integration with ZEIT.IO?

CombiPlus and CombiNext support the integration with ZEIT.IO. The old desktop version from CombiSystems is not supported.

### Do I have to activate the integration in CombiPlus or CombiNext?

Yes. The ZEIT.IO integration has to be switched on actively in both CombiPlus and CombiNext. It also has to be activated in ZEIT.IO, in the settings of the organisation under "AddOns".

### How is the fee on the invoice calculated?

ZEIT.IO takes the higher value of the repair effort (repair cost net plus depreciation) and the replacement value gross. In the fee table, the entry with the next assessment basis that is greater than or equal to this value applies. Depending on the selection, the fee for a report with EDV or without EDV is charged.

### How do I update a fee table via CSV?

Import the changed fees under a new table name and assign the new table to your customers. Alternatively, delete the old entries and import the file with the same name. Existing entries are not overwritten by the import.

### Why is the line item "Honorar" missing on the invoice?

The line item "Honorar" is missing if "None" is selected as the fee table and no expert fee is entered, if the fee table has no entries, or if the fee in the matching entry is 0.00 €.

### Is the invoice transmitted to CombiSystems automatically?

Yes. As soon as you finalize the invoice, ZEIT.IO transmits the invoice number, the amounts and the invoice document to CombiSystems.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "CombiSystems integration for CombiPlus and CombiNext",
      "description": "Invoice damage cases from CombiPlus and CombiNext in ZEIT.IO: activate the integration, import your fee table and verify how the expert fee is calculated.",
      "inLanguage": "en",
      "url": "https://docs.zeit.io/integrations/combisystems.en/",
      "mainEntityOfPage": "https://docs.zeit.io/integrations/combisystems.en/",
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
          "@type": "Organization",
          "name": "CombiSystems"
        },
        {
          "@type": "SoftwareApplication",
          "name": "CombiPlus",
          "applicationCategory": "BusinessApplication"
        },
        {
          "@type": "SoftwareApplication",
          "name": "CombiNext",
          "applicationCategory": "BusinessApplication"
        }
      ]
    },
    {
      "@type": "FAQPage",
      "inLanguage": "en",
      "url": "https://docs.zeit.io/integrations/combisystems.en/",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Which CombiSystems products support the integration with ZEIT.IO?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "CombiPlus and CombiNext support the integration with ZEIT.IO. The old desktop version from CombiSystems is not supported."
          }
        },
        {
          "@type": "Question",
          "name": "Do I have to activate the integration in CombiPlus or CombiNext?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. The ZEIT.IO integration has to be switched on actively in both CombiPlus and CombiNext. It also has to be activated in ZEIT.IO, in the settings of the organisation under \"AddOns\"."
          }
        },
        {
          "@type": "Question",
          "name": "How is the fee on the invoice calculated?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ZEIT.IO takes the higher value of the repair effort (repair cost net plus depreciation) and the replacement value gross. In the fee table, the entry with the next assessment basis that is greater than or equal to this value applies. Depending on the selection, the fee for a report with EDV or without EDV is charged."
          }
        },
        {
          "@type": "Question",
          "name": "How do I update a fee table via CSV?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Import the changed fees under a new table name and assign the new table to your customers. Alternatively, delete the old entries and import the file with the same name. Existing entries are not overwritten by the import."
          }
        },
        {
          "@type": "Question",
          "name": "Why is the line item \"Honorar\" missing on the invoice?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "The line item \"Honorar\" is missing if \"None\" is selected as the fee table and no expert fee is entered, if the fee table has no entries, or if the fee in the matching entry is 0.00 €."
          }
        },
        {
          "@type": "Question",
          "name": "Is the invoice transmitted to CombiSystems automatically?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. As soon as you finalize the invoice, ZEIT.IO transmits the invoice number, the amounts and the invoice document to CombiSystems."
          }
        }
      ]
    }
  ]
}
</script>
