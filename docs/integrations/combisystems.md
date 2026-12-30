---
title: "CombiSystems-Integration für CombiPlus und CombiNext"
description: "Schadensfälle aus CombiPlus und CombiNext in ZEIT.IO abrechnen: So aktivieren Sie die CombiSystems-Integration und erstellen Rechnungen für Schadensfälle."
---

# CombiSystems-Integration für CombiPlus und CombiNext

Mit der CombiSystems-Integration rechnen KFZ-Sachverständigenbüros ihre Schadensfälle aus **CombiPlus** und **CombiNext** direkt in ZEIT.IO ab.
Die Integration muss auf beiden Seiten aktiviert werden: in CombiPlus oder CombiNext **und** in ZEIT.IO.

Das übernimmt die Integration für Sie:

- ZEIT.IO lädt die Falldaten und den Rechnungskontakt aus CombiSystems.
- Das Gutachterhonorar wird anhand einer Honorartabelle ermittelt.
- Die abgeschlossene Rechnung wird automatisch an CombiSystems zurück übermittelt.

## Unterstützte CombiSystems-Produkte

CombiSystems ist ein Hersteller von Software für KFZ-Sachverständigenbüros.
Die beiden Online-Produkte unterstützen die Integration mit ZEIT.IO, die alte Desktop-Version nicht:

| Produkt von CombiSystems | Art                        | Integration mit ZEIT.IO |
|--------------------------|----------------------------|-------------------------|
| CombiNext                | Online, das neuere Produkt | Ja                      |
| CombiPlus                | Online                     | Ja                      |
| Alte Desktop-Version     | Desktop                    | Nein                    |

## Integration aktivieren

Die Integration ist nicht automatisch aktiv. Sie müssen sie sowohl in Ihrem CombiSystems-Produkt als auch in ZEIT.IO aktivieren.

### In CombiPlus oder CombiNext aktivieren

Aktivieren Sie die ZEIT.IO-Integration in dem Produkt, mit dem Sie arbeiten. Das ist in CombiPlus und in CombiNext erforderlich.
Wenn Sie die Einstellung nicht finden, wenden Sie sich bitte an CombiSystems.

### In ZEIT.IO aktivieren

Für die Aktivierung benötigen Sie Admin-Rechte in Ihrer Organisation sowie die Mandanten-ID und die Kunden-ID,
unter denen Ihre Organisation bei CombiSystems geführt wird.

1. Öffnen Sie die Einstellungen Ihrer Organisation und klicken Sie auf "AddOns".
2. Klicken Sie bei "CombiSystems" auf "Konfigurieren".
3. Tragen Sie die **Mandanten-ID** und die **Kunden-ID** ein.
4. Schalten Sie "Integration mit CombiSystems aktivieren" ein.
5. Klicken Sie auf "Speichern".

Wenn Sie über einen Link aus CombiPlus oder CombiNext zu ZEIT.IO kommen, dann sind die beiden IDs bereits ausgefüllt.
Prüfen Sie in diesem Fall die Angaben und klicken Sie auf "Speichern".

Die folgenden Angaben sind optional:

- **Weiteren Mandanten hinzufügen**: Sie können bis zu 5 weitere Paare aus Mandanten-ID und Kunden-ID angeben.
  ZEIT.IO sucht einen Schadensfall zuerst beim ersten Mandanten und danach bei den weiteren.
- **API-URL** und **API-Key**: Füllen Sie diese Felder nur aus, wenn Ihre Organisation eine eigene CombiSystems-Instanz nutzt.
  Es müssen immer beide Felder zusammen angegeben werden.

Beim Aktivieren legt ZEIT.IO automatisch den Artikel "Bilder" und bei Bedarf eine [Honorartabelle](#honorartabelle) an.

!!! note
    Fehlt der Menüpunkt "Schadensfälle" im Hauptmenü? Dann aktivieren Sie ihn in den Einstellungen Ihrer Organisation
    unter "Hauptmenü". Außerdem muss in den Einstellungen eine Bankverbindung hinterlegt sein,
    damit Sie Rechnungen erstellen können.

### Berechtigungen

Admins dürfen alles. Allen anderen Mitgliedern der Organisation können Sie diese Rechte einzeln geben:

| Aufgabe                                                  | Benötigtes Recht                      |
|----------------------------------------------------------|---------------------------------------|
| Integration konfigurieren                                | Admin                                 |
| Schadensfälle einsehen / bearbeiten                      | Lese- / Schreibrecht Schadensfälle    |
| Honorartabellen einsehen / bearbeiten und importieren    | Lese- / Schreibrecht Honorartabellen  |
| Rechnung zu einem Schadensfall erstellen                 | Schreibrecht Ausgangsrechnungen       |

## Schadensfall abrechnen

1. Öffnen Sie den Schadensfall über den Link aus CombiPlus oder CombiNext, oder klicken Sie in ZEIT.IO unter "Schadensfälle"
   beim gewünschten Fall auf "Fakturieren". ZEIT.IO lädt dann die aktuellen Falldaten aus CombiSystems.
2. Prüfen Sie den Kunden und den Rechnungsempfänger. Den Kunden legt ZEIT.IO anhand des Rechnungskontakts
   aus CombiSystems automatisch an, wenn es ihn noch nicht gibt.
3. Wählen Sie die **Honorartabelle** und die Art des Gutachtens: **Gutachten mit EDV** oder **Gutachten ohne EDV**.
4. Klicken Sie auf "Rechnung erstellen". ZEIT.IO erstellt einen Rechnungsentwurf, den Sie noch bearbeiten können.
5. Schließen Sie die Rechnung ab. ZEIT.IO übermittelt danach die Rechnungsnummer, die Beträge und das Rechnungsdokument
   automatisch an CombiSystems.

Der Rechnungsentwurf enthält diese Positionen:

- **Honorar**: Das Gutachterhonorar, siehe [So wird das Honorar berechnet](../organisationen/honorartabellen.md#so-wird-das-honorar-berechnet).
- **Bilder**: Die Anzahl der Bilder aus dem Schadensfall, multipliziert mit dem Preis des Artikels "Bilder".
  Voreingestellt sind 2,00 € netto pro Bild. Den Preis können Sie bei den [Rechnungsartikeln](../organisationen/rechnungsartikel.md) ändern.

Fallnummer, Schadennummer, Kennzeichen und die Nummern der Versicherung werden ebenfalls auf die Rechnung übernommen.

Pro Schadensfall ist nur eine Rechnung möglich. Wenn Sie die Rechnung stornieren, können Sie den Fall erneut abrechnen.
Falls die Übermittlung an CombiSystems einmal nicht funktioniert hat, können Sie sie im Aktionsmenü der Rechnung mit
"Senden an CombiSystems" wiederholen.

## Honorartabelle

Die Honorartabelle legt fest, welches Gutachterhonorar bei welcher Schadenshöhe auf der Rechnung steht.
Beim Aktivieren der Integration legt ZEIT.IO die Honorartabelle "Default" an, falls es noch keine gibt.
Prüfen Sie die vorbelegten Werte und passen Sie sie an, bevor Sie die erste Rechnung abschließen.

Alle Details finden Sie auf der Seite [Honorartabellen](../organisationen/honorartabellen.md):

- [Honorartabelle bearbeiten](../organisationen/honorartabellen.md#honorartabellen-verwalten)
- [Honorartabelle per CSV importieren und aktualisieren](../organisationen/honorartabellen.md#honorartabelle-per-csv-importieren)
- [Honorar auf der Rechnung nachrechnen](../organisationen/honorartabellen.md#so-wird-das-honorar-berechnet)

## Fehlermeldungen beim Laden eines Schadensfalls

| Meldung                                                 | Was Sie tun können                                                                 |
|---------------------------------------------------------|------------------------------------------------------------------------------------|
| Der Schadensfall wurde bei CombiSystems nicht gefunden  | Prüfen Sie Mandanten-ID und Kunden-ID und wenden Sie sich sonst an CombiSystems.   |
| CombiSystems hat den Zugriff verweigert                 | Prüfen Sie Mandanten-ID und Kunden-ID und wenden Sie sich sonst an CombiSystems.   |
| CombiSystems hat nicht innerhalb von 30 Sekunden geantwortet | Klicken Sie später auf "Erneut versuchen".                                    |
| Kein Rechnungskontakt geliefert                         | ZEIT.IO hat ersatzweise einen anderen Kunden eingesetzt. Prüfen Sie den Rechnungsempfänger im Entwurf. |

## Häufige Fragen

### Welche CombiSystems-Produkte unterstützen die Integration mit ZEIT.IO?

CombiPlus und CombiNext unterstützen die Integration mit ZEIT.IO. Die alte Desktop-Version von CombiSystems wird nicht unterstützt.

### Muss ich die Integration in CombiPlus oder CombiNext extra aktivieren?

Ja. Die ZEIT.IO-Integration muss in CombiPlus und in CombiNext aktiv eingeschaltet werden. Zusätzlich muss sie in ZEIT.IO in den Einstellungen der Organisation unter "AddOns" aktiviert werden.

### Wird die Rechnung automatisch an CombiSystems übertragen?

Ja. Sobald Sie die Rechnung abschließen, übermittelt ZEIT.IO die Rechnungsnummer, die Beträge und das Rechnungsdokument an CombiSystems.

### Kann ich mehrere CombiSystems-Mandanten mit einer Organisation verbinden?

Ja. Zusätzlich zum ersten Mandanten können Sie bis zu 5 weitere Paare aus Mandanten-ID und Kunden-ID angeben.

### Kann ich einen Schadensfall mehrfach abrechnen?

Nein. Pro Schadensfall ist nur eine Rechnung möglich. Wenn Sie die Rechnung stornieren, können Sie den Schadensfall erneut abrechnen.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "CombiSystems-Integration für CombiPlus und CombiNext",
      "description": "Schadensfälle aus CombiPlus und CombiNext in ZEIT.IO abrechnen: So aktivieren Sie die CombiSystems-Integration und erstellen Rechnungen für Schadensfälle.",
      "inLanguage": "de",
      "url": "https://docs.zeit.io/integrations/combisystems/",
      "mainEntityOfPage": "https://docs.zeit.io/integrations/combisystems/",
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
      "inLanguage": "de",
      "url": "https://docs.zeit.io/integrations/combisystems/",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Welche CombiSystems-Produkte unterstützen die Integration mit ZEIT.IO?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "CombiPlus und CombiNext unterstützen die Integration mit ZEIT.IO. Die alte Desktop-Version von CombiSystems wird nicht unterstützt."
          }
        },
        {
          "@type": "Question",
          "name": "Muss ich die Integration in CombiPlus oder CombiNext extra aktivieren?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Ja. Die ZEIT.IO-Integration muss in CombiPlus und in CombiNext aktiv eingeschaltet werden. Zusätzlich muss sie in ZEIT.IO in den Einstellungen der Organisation unter \"AddOns\" aktiviert werden."
          }
        },
        {
          "@type": "Question",
          "name": "Wird die Rechnung automatisch an CombiSystems übertragen?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Ja. Sobald Sie die Rechnung abschließen, übermittelt ZEIT.IO die Rechnungsnummer, die Beträge und das Rechnungsdokument an CombiSystems."
          }
        },
        {
          "@type": "Question",
          "name": "Kann ich mehrere CombiSystems-Mandanten mit einer Organisation verbinden?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Ja. Zusätzlich zum ersten Mandanten können Sie bis zu 5 weitere Paare aus Mandanten-ID und Kunden-ID angeben."
          }
        },
        {
          "@type": "Question",
          "name": "Kann ich einen Schadensfall mehrfach abrechnen?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Nein. Pro Schadensfall ist nur eine Rechnung möglich. Wenn Sie die Rechnung stornieren, können Sie den Schadensfall erneut abrechnen."
          }
        }
      ]
    }
  ]
}
</script>
