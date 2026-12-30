---
title: "CombiSystems-Integration für CombiPlus und CombiNext"
description: "Schadensfälle aus CombiPlus und CombiNext in ZEIT.IO abrechnen: Integration aktivieren, Honorartabelle importieren und das Gutachterhonorar nachrechnen."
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

Beim Aktivieren legt ZEIT.IO automatisch den Artikel "Bilder" an und, falls Ihre Organisation noch keine Honorartabelle hat,
die Honorartabelle "Default".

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

- **Honorar**: Das Gutachterhonorar, siehe [So wird das Honorar berechnet](#so-wird-das-honorar-berechnet).
- **Bilder**: Die Anzahl der Bilder aus dem Schadensfall, multipliziert mit dem Preis des Artikels "Bilder".
  Voreingestellt sind 2,00 € netto pro Bild. Den Preis können Sie bei den [Rechnungsartikeln](../organisationen/rechnungsartikel.md) ändern.

Fallnummer, Schadennummer, Kennzeichen und die Nummern der Versicherung werden ebenfalls auf die Rechnung übernommen.

Pro Schadensfall ist nur eine Rechnung möglich. Wenn Sie die Rechnung stornieren, können Sie den Fall erneut abrechnen.
Falls die Übermittlung an CombiSystems einmal nicht funktioniert hat, können Sie sie im Aktionsmenü der Rechnung mit
"Senden an CombiSystems" wiederholen.

## Honorartabelle

Die Honorartabelle legt fest, welches Honorar bei welcher Schadenshöhe berechnet wird.
Sie finden die Honorartabellen im Hauptmenü unter "Buchhaltung" im Bereich "Stammdaten & Bank".
Jeder Eintrag besteht aus einer **Bemessungsgrundlage**, also der Obergrenze des Fallwerts, und den dazugehörigen Honoraren.
Alle Einträge mit demselben Namen bilden zusammen eine Tabelle.
Die einzelnen Felder sind auf der Seite [Honorartabellen](../organisationen/honorartabellen.md) beschrieben.

!!! warning
    Die automatisch angelegte Honorartabelle "Default" ist mit Werten von ZEIT.IO vorbelegt.
    Prüfen Sie diese und passen Sie sie an Ihre eigenen Honorare an, bevor Sie die erste Rechnung abschließen.

### Einzelne Einträge ändern

- Klicken Sie in der Liste auf den Namen oder das Stift-Symbol eines Eintrags, um ihn zu bearbeiten.
- Mit "Neuen Eintrag anlegen" fügen Sie eine weitere Bemessungsgrundlage hinzu.
- Mit "Ausgewählte löschen" löschen Sie alle Einträge, die Sie in der Liste markiert haben.

Änderungen gelten für alle Rechnungen, die Sie danach erstellen. Bereits erstellte Rechnungen und Entwürfe bleiben unverändert.

### Honorartabelle per CSV importieren

Das Importformat entspricht dem Exportformat. Am einfachsten verwenden Sie daher einen Export als Vorlage:

1. Klicken Sie unter der Liste der Honorartabellen auf "CSV Export". Es werden die aktuell gefilterten Einträge exportiert.
2. Bearbeiten Sie die Datei in einer Tabellenkalkulation, z.B. in Excel oder LibreOffice.
3. Speichern Sie die Datei als CSV mit Semikolon als Trennzeichen und der Kodierung UTF-8.
4. Klicken Sie auf "CSV importieren", wählen Sie die Datei aus und klicken Sie erneut auf "CSV importieren".

Eine CSV-Datei sieht zum Beispiel so aus:

```
Honorartabelle;Bemessungsgrundlage;Gutachten mit EDV;Gutachten ohne EDV;Schadenbericht / Prognose;Erstellt am;Aktualisiert am
Tabelle 2027;2.000,00;410,00;492,00;0,00;;
Tabelle 2027;2.250,00;430,00;516,00;0,00;;
```

Bitte beachten Sie dabei:

- Die Kopfzeile muss unverändert bleiben. An ihr erkennt ZEIT.IO, ob die Zahlen im deutschen (`2.000,00`)
  oder im englischen Format (`2,000.00`) geschrieben sind.
- Jede Zeile muss alle 7 Spalten enthalten. "Erstellt am" und "Aktualisiert am" werden nicht ausgewertet und dürfen leer sein.
- Beträge stehen ohne Währungszeichen in der Datei.
- Der Name der Honorartabelle darf kein Semikolon enthalten.

### Bestehende Honorartabelle per CSV aktualisieren

Der Import legt nur **neue** Einträge an. Gibt es in einer Honorartabelle bereits einen Eintrag mit derselben Bemessungsgrundlage,
dann wird die Zeile als Fehler gemeldet und der vorhandene Eintrag **nicht** überschrieben.
Um viele Honorare auf einmal zu ändern, haben Sie zwei Möglichkeiten:

- **Neue Tabelle anlegen (empfohlen)**: Vergeben Sie in der CSV-Datei einen neuen Namen, z.B. "Tabelle 2027", und importieren Sie sie.
  Ordnen Sie die neue Tabelle danach Ihren Kunden zu. Die alte Tabelle bleibt so zum Nachrechnen älterer Rechnungen erhalten.
- **Einträge ersetzen**: Exportieren Sie die Tabelle zuerst als Sicherung. Löschen Sie dann die alten Einträge
  und importieren Sie die geänderte Datei unter demselben Namen. Die Zuordnung zu den Kunden bleibt dabei erhalten.

### Welche Honorartabelle wird verwendet?

Beim Erstellen der Rechnung ist eine Honorartabelle vorausgewählt. Sie können dort jederzeit eine andere auswählen.
Die Vorauswahl ergibt sich in dieser Reihenfolge:

1. die Honorartabelle, die beim Schadensfall gespeichert ist
2. die Honorartabelle aus den Stammdaten des Kunden
3. die "Honorartabelle für neue Kunden" aus den Einstellungen Ihrer Organisation

Ist beim Schadensfall keine Honorartabelle, aber bereits ein Gutachterhonorar gespeichert, dann ist keine Tabelle vorausgewählt.

Die "Honorartabelle für neue Kunden" ändern Sie in den Einstellungen unter "Honorartabelle".
Dieser Menüpunkt und das Feld "Honorartabelle" in den Stammdaten des Kunden erscheinen nur, wenn als Branche "KFZ Sachverständigenbüro" eingestellt ist.

## So wird das Honorar berechnet

Mit den folgenden Schritten können Sie die Position "Honorar" auf jeder Rechnung nachrechnen.

### Schritt 1: Fallwert ermitteln

ZEIT.IO vergleicht zwei Werte aus dem Schadensfall:

- **Instandsetzungsaufwand** = Instandsetzung netto + Wertminderung
- **Wiederbeschaffungswert brutto**

Der **höhere** der beiden Werte ist der Fallwert. Der Restwert spielt keine Rolle,
und Abzüge, z.B. aufgrund von Vorschäden, werden nicht berücksichtigt.

### Schritt 2: Eintrag in der Honorartabelle suchen

Es gilt der Eintrag mit der kleinsten Bemessungsgrundlage, die **größer oder gleich** dem Fallwert ist.
Es wird also immer auf die nächste Stufe aufgerundet und nicht zwischen zwei Stufen interpoliert.
Liegt der Fallwert über der höchsten Bemessungsgrundlage, dann gilt der Eintrag mit der höchsten Bemessungsgrundlage.

### Schritt 3: Honorar ablesen

Welche Spalte gilt, hängt von der Auswahl beim Erstellen der Rechnung ab:

- **Gutachten mit EDV**: Es gilt der Betrag aus der Spalte "Gutachten mit EDV".
- **Gutachten ohne EDV**: Es gilt der Betrag aus der Spalte "Gutachten ohne EDV".

Dieser Betrag steht als Nettobetrag mit der Menge 1 in der Position "Honorar". Die Umsatzsteuer kommt noch hinzu.
Die Spalte "Schadenbericht / Prognose" wird für die Rechnung derzeit nicht verwendet.

### Beispiele

Die Honorartabelle enthält unter anderem diese drei Einträge:

| Bemessungsgrundlage | Gutachten mit EDV | Gutachten ohne EDV |
|--------------------:|------------------:|-------------------:|
|          1.750,00 € |          383,57 € |           460,28 € |
|          2.000,00 € |          402,75 € |           483,30 € |
|          2.250,00 € |          422,89 € |           507,47 € |

|                                  |      Beispiel 1 |      Beispiel 2 |       Beispiel 3 |
|----------------------------------|----------------:|----------------:|-----------------:|
| Instandsetzung netto             |      2.000,00 € |      1.700,00 € |       1.700,00 € |
| + Wertminderung                  |        100,00 € |        100,00 € |         100,00 € |
| = Instandsetzungsaufwand         |      2.100,00 € |      1.800,00 € |       1.800,00 € |
| Wiederbeschaffungswert brutto    |      1.900,00 € |      2.000,00 € |       2.000,00 € |
| **Fallwert** (höherer Wert)      |      2.100,00 € |      2.000,00 € |       2.000,00 € |
| Passende Bemessungsgrundlage     |      2.250,00 € |      2.000,00 € |       2.000,00 € |
| Art des Gutachtens               |         mit EDV |         mit EDV |         ohne EDV |
| **Honorar netto**                |    **422,89 €** |    **402,75 €** |     **483,30 €** |

### Wo finde ich die Werte?

- **Honorartabelle**: Der Name steht in der Beschreibung der Position "Honorar", z.B. "gem. Honorartabelle Default".
- **Falldaten**: Klicken Sie unter "Schadensfälle" auf "CSV Export". Der Export enthält für jeden Fall unter anderem die Spalten
  "Instandsetzung netto", "Wertminderung", "Instandsetzungsaufwand", "Wiederbeschaffungswert brutto" und "Gutachterhonorar".

Wenn das Honorar nicht mit der Honorartabelle übereinstimmt, wurde die Tabelle möglicherweise nach dem Erstellen der Rechnung geändert,
oder die Position wurde im Entwurf von Hand angepasst.
Um einen Entwurf neu zu berechnen, löschen Sie ihn und klicken beim Schadensfall erneut auf "Fakturieren".

### Honorar ohne Honorartabelle

- **Eigenes Honorar**: Wählen Sie bei der Honorartabelle "Keine" und tragen Sie das "Gutachterhonorar" von Hand ein.
  Es wird genau dieser Betrag berechnet, und der Hinweis "gem. Honorartabelle" entfällt.
- **Kein Honorar**: Wählen Sie "Keine" und lassen Sie das Gutachterhonorar leer. Die Rechnung enthält dann keine Position "Honorar".

Die Position "Honorar" fehlt auch, wenn die gewählte Honorartabelle keine Einträge hat oder das Honorar im passenden Eintrag 0,00 € beträgt.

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

### Wie wird das Honorar auf der Rechnung berechnet?

ZEIT.IO nimmt den höheren Wert aus Instandsetzungsaufwand (Instandsetzung netto plus Wertminderung) und Wiederbeschaffungswert brutto. In der Honorartabelle gilt dann der Eintrag mit der nächsten Bemessungsgrundlage, die größer oder gleich diesem Wert ist. Je nach Auswahl wird das Honorar für ein Gutachten mit EDV oder ohne EDV berechnet.

### Wie aktualisiere ich eine Honorartabelle per CSV?

Importieren Sie die geänderten Honorare unter einem neuen Tabellennamen und ordnen Sie die neue Tabelle Ihren Kunden zu. Alternativ löschen Sie die alten Einträge und importieren die Datei unter demselben Namen. Vorhandene Einträge werden beim Import nicht überschrieben.

### Warum fehlt die Position "Honorar" auf der Rechnung?

Die Position "Honorar" fehlt, wenn als Honorartabelle "Keine" ausgewählt und kein Gutachterhonorar eingetragen ist, wenn die Honorartabelle keine Einträge hat oder wenn das Honorar im passenden Eintrag 0,00 € beträgt.

### Wird die Rechnung automatisch an CombiSystems übertragen?

Ja. Sobald Sie die Rechnung abschließen, übermittelt ZEIT.IO die Rechnungsnummer, die Beträge und das Rechnungsdokument an CombiSystems.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "CombiSystems-Integration für CombiPlus und CombiNext",
      "description": "Schadensfälle aus CombiPlus und CombiNext in ZEIT.IO abrechnen: Integration aktivieren, Honorartabelle importieren und das Gutachterhonorar nachrechnen.",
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
          "name": "Wie wird das Honorar auf der Rechnung berechnet?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ZEIT.IO nimmt den höheren Wert aus Instandsetzungsaufwand (Instandsetzung netto plus Wertminderung) und Wiederbeschaffungswert brutto. In der Honorartabelle gilt dann der Eintrag mit der nächsten Bemessungsgrundlage, die größer oder gleich diesem Wert ist. Je nach Auswahl wird das Honorar für ein Gutachten mit EDV oder ohne EDV berechnet."
          }
        },
        {
          "@type": "Question",
          "name": "Wie aktualisiere ich eine Honorartabelle per CSV?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Importieren Sie die geänderten Honorare unter einem neuen Tabellennamen und ordnen Sie die neue Tabelle Ihren Kunden zu. Alternativ löschen Sie die alten Einträge und importieren die Datei unter demselben Namen. Vorhandene Einträge werden beim Import nicht überschrieben."
          }
        },
        {
          "@type": "Question",
          "name": "Warum fehlt die Position \"Honorar\" auf der Rechnung?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Die Position \"Honorar\" fehlt, wenn als Honorartabelle \"Keine\" ausgewählt und kein Gutachterhonorar eingetragen ist, wenn die Honorartabelle keine Einträge hat oder wenn das Honorar im passenden Eintrag 0,00 € beträgt."
          }
        },
        {
          "@type": "Question",
          "name": "Wird die Rechnung automatisch an CombiSystems übertragen?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Ja. Sobald Sie die Rechnung abschließen, übermittelt ZEIT.IO die Rechnungsnummer, die Beträge und das Rechnungsdokument an CombiSystems."
          }
        }
      ]
    }
  ]
}
</script>
