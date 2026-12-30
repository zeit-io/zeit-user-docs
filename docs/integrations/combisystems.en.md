---
title: "CombiSystems integration for CombiPlus and CombiNext"
description: "Invoice damage cases from CombiPlus and CombiNext in ZEIT.IO: how to activate the CombiSystems integration and create invoices for your damage cases."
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

On activation, ZEIT.IO automatically creates the product item "Bilder" (images) and, if needed, a [fee table](#fee-table-honorartabelle).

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

- **Honorar**: The expert fee, see [How the fee is calculated](../organisationen/honorartabellen.en.md#how-the-fee-is-calculated).
- **Bilder**: The number of images in the damage case, multiplied by the price of the product item "Bilder".
  The default is 2.00 € net per image. You can change the price in the [invoice items](../organisationen/rechnungsartikel.en.md).

The case number, damage number, license plate and the insurance numbers are put on the invoice as well.

Only one invoice per damage case is possible. If you cancel the invoice, you can invoice the case again.
If the transmission to CombiSystems failed, you can repeat it with "Send to CombiSystems" in the action menu of the invoice.

## Fee table (Honorartabelle)

The fee table defines which expert fee is put on the invoice for which amount of damage.
When you activate the integration, ZEIT.IO creates the fee table "Default" if there is no fee table yet.
Check the prefilled values and adjust them before you finalize the first invoice.

You find all details on the page [Fee tables](../organisationen/honorartabellen.en.md):

- [Edit a fee table](../organisationen/honorartabellen.en.md#manage-fee-tables)
- [Import and update a fee table via CSV](../organisationen/honorartabellen.en.md#import-a-fee-table-via-csv)
- [Verify the fee on the invoice](../organisationen/honorartabellen.en.md#how-the-fee-is-calculated)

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

### Is the invoice transmitted to CombiSystems automatically?

Yes. As soon as you finalize the invoice, ZEIT.IO transmits the invoice number, the amounts and the invoice document to CombiSystems.

### Can I connect several CombiSystems clients to one organisation?

Yes. In addition to the first client you can add up to 5 more pairs of client ID and customer ID.

### Can I invoice a damage case more than once?

No. Only one invoice per damage case is possible. If you cancel the invoice, you can invoice the damage case again.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "CombiSystems integration for CombiPlus and CombiNext",
      "description": "Invoice damage cases from CombiPlus and CombiNext in ZEIT.IO: how to activate the CombiSystems integration and create invoices for your damage cases.",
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
          "name": "Is the invoice transmitted to CombiSystems automatically?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. As soon as you finalize the invoice, ZEIT.IO transmits the invoice number, the amounts and the invoice document to CombiSystems."
          }
        },
        {
          "@type": "Question",
          "name": "Can I connect several CombiSystems clients to one organisation?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. In addition to the first client you can add up to 5 more pairs of client ID and customer ID."
          }
        },
        {
          "@type": "Question",
          "name": "Can I invoice a damage case more than once?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No. Only one invoice per damage case is possible. If you cancel the invoice, you can invoice the damage case again."
          }
        }
      ]
    }
  ]
}
</script>
