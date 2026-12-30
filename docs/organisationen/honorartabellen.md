---
title: "Honorartabellen für KFZ-Sachverständige"
description: "Honorartabelle in ZEIT.IO anlegen, per CSV importieren und aktualisieren. So wird das Gutachterhonorar aus der Bemessungsgrundlage berechnet, mit Beispielen."
---

# Honorartabellen für KFZ-Sachverständige

Eine Honorartabelle legt fest, welches Gutachterhonorar ein KFZ-Sachverständigenbüro bei welcher Schadenshöhe berechnet.
ZEIT.IO schlägt das Honorar für jeden Schadensfall in der Honorartabelle nach und trägt es als Position "Honorar" auf der Rechnung ein.

**Die Berechnung in Kurzform:** Der höhere Wert aus Instandsetzungsaufwand und Wiederbeschaffungswert ist der Fallwert.
Es gilt das Honorar der nächsten Bemessungsgrundlage, die größer oder gleich dem Fallwert ist.

Honorartabellen werden zum Beispiel für Schadensfälle aus CombiPlus und CombiNext verwendet.
Wie Sie diese abrechnen, lesen Sie auf der Seite [CombiSystems-Integration](../integrations/combisystems.md).

!!! note
    Honorartabellen stehen nur zur Verfügung, wenn als Branche Ihrer Organisation "KFZ Sachverständigenbüro"
    eingestellt ist oder die CombiSystems-Integration aktiviert ist.
    Außerdem benötigen Sie die Leserechte für Honorartabellen. Zum Bearbeiten und Importieren benötigen Sie die Schreibrechte.

## Aufbau einer Honorartabelle

Eine Honorartabelle besteht aus mehreren Einträgen. Einträge mit demselben Namen bilden zusammen eine Tabelle.
So können Sie in einer Organisation mehrere Honorartabellen führen, z.B. eine Standard-Tabelle und eine
abweichende Tabelle für einzelne Versicherungen.
Ein Eintrag besteht aus folgenden Feldern:

- **Honorartabelle**: Der Name der Tabelle, zu der dieser Eintrag gehört.
- **Bemessungsgrundlage**: Die Obergrenze des Fallwerts, für den dieser Eintrag gilt.
- **Gutachten mit EDV**: Das Honorar für ein Gutachten mit EDV-gestützten Datensätzen.
- **Gutachten ohne EDV**: Das Honorar für ein Gutachten ohne EDV-gestützte Datensätze.
- **Schadenbericht / Prognose**: Das Honorar für einen Schadenbericht oder eine Prognose.
  Dieser Wert wird für die Rechnung derzeit nicht verwendet.

Innerhalb einer Tabelle darf jede Bemessungsgrundlage nur einmal vorkommen.

Wenn Sie die CombiSystems-Integration aktivieren oder die Branche "KFZ Sachverständigenbüro" einstellen, legt ZEIT.IO
automatisch eine Honorartabelle mit dem Namen "Default" an, falls es noch keine Honorartabelle gibt.

!!! warning
    Die Honorartabelle "Default" ist mit Werten von ZEIT.IO vorbelegt.
    Prüfen Sie diese und passen Sie sie an Ihre eigenen Honorare an, bevor Sie die erste Rechnung abschließen.

## Honorartabellen verwalten

Die Honorartabellen finden Sie im Hauptmenü unter "Buchhaltung" im Bereich "Stammdaten & Bank".
Hier sehen Sie alle Einträge aller Honorartabellen Ihrer Organisation und können sie nach Tabellenname
und Bemessungsgrundlage filtern.

- Mit dem Button "Neuen Eintrag anlegen" fügen Sie einen einzelnen Eintrag hinzu.
- Mit dem Stift-Symbol bearbeiten Sie einen Eintrag, mit dem Papierkorb-Symbol löschen Sie ihn.
- Mit "Ausgewählte löschen" löschen Sie alle Einträge, die Sie in der Liste markiert haben.
- Mit dem Button "CSV importieren" können Sie viele Einträge auf einmal importieren.
- Über "CSV Export" unter der Liste exportieren Sie die aktuell gefilterten Einträge.

Änderungen gelten für alle Rechnungen, die Sie danach erstellen. Bereits erstellte Rechnungen und Entwürfe bleiben unverändert.

## Honorartabelle per CSV importieren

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

## Bestehende Honorartabelle per CSV aktualisieren

Der Import legt nur **neue** Einträge an. Gibt es in einer Honorartabelle bereits einen Eintrag mit derselben Bemessungsgrundlage,
dann wird die Zeile als Fehler gemeldet und der vorhandene Eintrag **nicht** überschrieben.
Um viele Honorare auf einmal zu ändern, haben Sie zwei Möglichkeiten:

- **Neue Tabelle anlegen (empfohlen)**: Vergeben Sie in der CSV-Datei einen neuen Namen, z.B. "Tabelle 2027", und importieren Sie sie.
  Ordnen Sie die neue Tabelle danach Ihren Kunden zu. Die alte Tabelle bleibt so zum Nachrechnen älterer Rechnungen erhalten.
- **Einträge ersetzen**: Exportieren Sie die Tabelle zuerst als Sicherung. Löschen Sie dann die alten Einträge
  und importieren Sie die geänderte Datei unter demselben Namen. Die Zuordnung zu den Kunden bleibt dabei erhalten.

## Honorartabelle einem Kunden zuordnen

Jeder Kunde hat genau eine Honorartabelle. Sie wählen sie in den Stammdaten des Kunden im Feld "Honorartabelle" aus.
Wählen Sie "Keine", wenn für diesen Kunden kein Honorar berechnet werden soll.

Welche Honorartabelle ein neu angelegter Kunde erhält, legen Sie in den Organisationseinstellungen unter
"Honorartabelle" fest. Eine Änderung dieser Einstellung wirkt nur auf neue Kunden, bestehende Kunden bleiben unverändert.

!!! note
    Das Feld "Honorartabelle" beim Kunden und der Menüpunkt in den Organisationseinstellungen sind nur sichtbar,
    wenn als Branche "KFZ Sachverständigenbüro" eingestellt ist.

## Welche Honorartabelle wird verwendet?

Beim Erstellen der Rechnung ist eine Honorartabelle vorausgewählt. Sie können dort jederzeit eine andere auswählen.
Die Vorauswahl ergibt sich in dieser Reihenfolge:

1. die Honorartabelle, die beim Schadensfall gespeichert ist
2. die Honorartabelle aus den Stammdaten des Kunden
3. die "Honorartabelle für neue Kunden" aus den Organisationseinstellungen

Ist beim Schadensfall keine Honorartabelle, aber bereits ein Gutachterhonorar gespeichert, dann ist keine Tabelle vorausgewählt.

## So wird das Honorar berechnet

Mit den folgenden Schritten können Sie die Position "Honorar" auf jeder Rechnung nachrechnen.

### Schritt 1: Fallwert ermitteln

ZEIT.IO vergleicht zwei Werte aus dem Schadensfall:

- **Instandsetzungsaufwand** = Instandsetzung (netto) + Wertminderung (netto)
- **Wiederbeschaffungswert (brutto)**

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
| Instandsetzung (netto)           |      2.000,00 € |      1.700,00 € |       1.700,00 € |
| + Wertminderung (netto)          |        100,00 € |        100,00 € |         100,00 € |
| = Instandsetzungsaufwand         |      2.100,00 € |      1.800,00 € |       1.800,00 € |
| Wiederbeschaffungswert (brutto)  |      1.900,00 € |      2.000,00 € |       2.000,00 € |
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

## Häufige Fragen

### Was ist eine Honorartabelle?

Eine Honorartabelle ordnet jeder Bemessungsgrundlage ein Gutachterhonorar zu. KFZ-Sachverständigenbüros berechnen damit ihr Honorar abhängig von der Schadenshöhe.

### Wie wird das Gutachterhonorar berechnet?

ZEIT.IO nimmt den höheren Wert aus Instandsetzungsaufwand, also Instandsetzung (netto) plus Wertminderung (netto), und Wiederbeschaffungswert (brutto). In der Honorartabelle gilt der Eintrag mit der nächsten Bemessungsgrundlage, die größer oder gleich diesem Wert ist.

### Was passiert, wenn der Fallwert über der höchsten Bemessungsgrundlage liegt?

Dann gilt das Honorar des Eintrags mit der höchsten Bemessungsgrundlage.

### Überschreibt der CSV-Import vorhandene Einträge?

Nein. Der Import legt nur neue Einträge an. Einträge, deren Bemessungsgrundlage es in der Honorartabelle schon gibt, werden als Fehler gemeldet und nicht verändert.

### Ist das Honorar in der Honorartabelle netto oder brutto?

Die Honorare in der Honorartabelle sind Nettobeträge. Die Umsatzsteuer kommt auf der Rechnung noch hinzu.

### Warum fehlt die Position "Honorar" auf der Rechnung?

Entweder wurde "Keine" ausgewählt und kein Gutachterhonorar eingetragen, oder die Honorartabelle hat keine Einträge, oder das Honorar im passenden Eintrag beträgt 0,00 €.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "headline": "Honorartabellen für KFZ-Sachverständige",
      "description": "Honorartabelle in ZEIT.IO anlegen, per CSV importieren und aktualisieren. So wird das Gutachterhonorar aus der Bemessungsgrundlage berechnet, mit Beispielen.",
      "inLanguage": "de",
      "url": "https://docs.zeit.io/organisationen/honorartabellen/",
      "mainEntityOfPage": "https://docs.zeit.io/organisationen/honorartabellen/",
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
          "name": "Honorartabelle"
        },
        {
          "@type": "Thing",
          "name": "Gutachterhonorar"
        }
      ]
    },
    {
      "@type": "FAQPage",
      "inLanguage": "de",
      "url": "https://docs.zeit.io/organisationen/honorartabellen/",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Was ist eine Honorartabelle?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Eine Honorartabelle ordnet jeder Bemessungsgrundlage ein Gutachterhonorar zu. KFZ-Sachverständigenbüros berechnen damit ihr Honorar abhängig von der Schadenshöhe."
          }
        },
        {
          "@type": "Question",
          "name": "Wie wird das Gutachterhonorar berechnet?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ZEIT.IO nimmt den höheren Wert aus Instandsetzungsaufwand, also Instandsetzung (netto) plus Wertminderung (netto), und Wiederbeschaffungswert (brutto). In der Honorartabelle gilt der Eintrag mit der nächsten Bemessungsgrundlage, die größer oder gleich diesem Wert ist."
          }
        },
        {
          "@type": "Question",
          "name": "Was passiert, wenn der Fallwert über der höchsten Bemessungsgrundlage liegt?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Dann gilt das Honorar des Eintrags mit der höchsten Bemessungsgrundlage."
          }
        },
        {
          "@type": "Question",
          "name": "Überschreibt der CSV-Import vorhandene Einträge?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Nein. Der Import legt nur neue Einträge an. Einträge, deren Bemessungsgrundlage es in der Honorartabelle schon gibt, werden als Fehler gemeldet und nicht verändert."
          }
        },
        {
          "@type": "Question",
          "name": "Ist das Honorar in der Honorartabelle netto oder brutto?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Die Honorare in der Honorartabelle sind Nettobeträge. Die Umsatzsteuer kommt auf der Rechnung noch hinzu."
          }
        },
        {
          "@type": "Question",
          "name": "Warum fehlt die Position \"Honorar\" auf der Rechnung?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Entweder wurde \"Keine\" ausgewählt und kein Gutachterhonorar eingetragen, oder die Honorartabelle hat keine Einträge, oder das Honorar im passenden Eintrag beträgt 0,00 €."
          }
        }
      ]
    }
  ]
}
</script>
