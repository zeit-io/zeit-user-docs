# Honorartabellen

Honorartabellen legen fest, welches Gutachterhonorar ZEIT.IO für einen Schadensfall in Rechnung stellt.
Sie werden von KFZ-Sachverständigenbüros verwendet, die ihre Schadensfälle in ZEIT.IO abrechnen,
z.B. über die [CombiSystems-Integration](../integrations/combisystems.md).
Statt das Honorar für jeden Fall von Hand zu ermitteln, schlägt ZEIT.IO es anhand der Schadenshöhe in der
Honorartabelle nach und trägt es als Position "Honorar" auf der Rechnung ein.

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

Ob das Honorar mit oder ohne EDV berechnet wird, wählen Sie beim Erstellen der Rechnung aus.

Innerhalb einer Tabelle darf jede Bemessungsgrundlage nur einmal vorkommen.

Wenn Sie die CombiSystems-Integration aktivieren oder die Branche "KFZ Sachverständigenbüro" einstellen, legt ZEIT.IO
automatisch eine Honorartabelle mit dem Namen "Default" an, falls es noch keine Honorartabelle gibt. Diese können Sie an Ihre eigenen Honorare anpassen.

## Honorartabellen verwalten

Die Honorartabellen finden Sie im Hauptmenü unter "Buchhaltung" im Bereich "Stammdaten & Bank".
Hier sehen Sie alle Einträge aller Honorartabellen Ihrer Organisation und können sie nach Tabellenname
und Bemessungsgrundlage filtern.

- Mit dem Button "Neuen Eintrag anlegen" fügen Sie einen einzelnen Eintrag hinzu.
- Mit dem Stift-Symbol bearbeiten Sie einen Eintrag, mit dem Papierkorb-Symbol löschen Sie ihn.
- Mit "Ausgewählte löschen" löschen Sie alle Einträge, die Sie in der Liste markiert haben.
- Mit dem Button "CSV importieren" können Sie viele Einträge auf einmal importieren.
- Über "CSV Export" unter der Liste exportieren Sie die aktuell gefilterten Einträge.

Das Importformat entspricht dem Exportformat. Sie können also eine Honorartabelle exportieren,
in einer Tabellenkalkulation bearbeiten oder um einen neuen Tabellennamen ergänzen und wieder importieren.
Einträge, die es bereits gibt, werden beim Import als Fehler gemeldet und nicht verändert.

## Honorartabelle einem Kunden zuordnen

Jeder Kunde hat genau eine Honorartabelle. Sie wählen sie in den Stammdaten des Kunden im Feld "Honorartabelle" aus.
Wählen Sie "Keine", wenn für diesen Kunden kein Honorar berechnet werden soll.

Die Honorartabelle des Kunden ist beim Erstellen der Rechnung vorausgewählt. Sie können dort eine andere Honorartabelle auswählen.
Ist beim Schadensfall bereits eine Honorartabelle oder ein Gutachterhonorar gespeichert, dann hat diese Angabe Vorrang.

Welche Honorartabelle ein neu angelegter Kunde erhält, legen Sie in den Organisationseinstellungen unter
"Honorartabelle" fest. Eine Änderung dieser Einstellung wirkt nur auf neue Kunden, bestehende Kunden bleiben unverändert.

!!! note
    Das Feld "Honorartabelle" beim Kunden und der Menüpunkt in den Organisationseinstellungen sind nur sichtbar,
    wenn als Branche "KFZ Sachverständigenbüro" eingestellt ist.

## So wird das Honorar ermittelt

Für jeden Schadensfall ermittelt ZEIT.IO zuerst den Wert, mit dem in der Honorartabelle nachgeschlagen wird.
Dafür werden zwei Werte gegeneinander abgewogen:

- die **Summe aus Reparaturkosten (netto) und Wertminderung (netto)**
- der **Wiederbeschaffungswert (brutto)**

Es gilt immer der **höhere** der beiden Werte:

1. Ist die Summe aus Reparaturkosten und Wertminderung **größer** als der Wiederbeschaffungswert,
   dann wird diese Summe verwendet.
2. Andernfalls wird der Wiederbeschaffungswert verwendet.

Mit diesem Wert sucht ZEIT.IO in der ausgewählten Honorartabelle den ersten Eintrag,
dessen Bemessungsgrundlage **größer oder gleich** dem Wert ist. Je nach Auswahl beim Erstellen der Rechnung
wird das Honorar aus der Spalte "Gutachten mit EDV" oder "Gutachten ohne EDV" dieses Eintrags auf die Rechnung übernommen.
Liegt der Wert über der höchsten Bemessungsgrundlage der Tabelle, dann gilt der Eintrag mit der höchsten Bemessungsgrundlage.

!!! note
    Abzüge, z.B. aufgrund von Vorschäden, werden derzeit noch nicht berücksichtigt.

## Beispiel

Beim Erstellen der Rechnung wurde "Gutachten mit EDV" ausgewählt.
Die ausgewählte Honorartabelle enthält unter anderem diese beiden Einträge:

| Bemessungsgrundlage | Gutachten mit EDV |
|--------------------:|------------------:|
|          2.000,00 € |          510,30 € |
|          2.250,00 € |          536,55 € |

**Fall 1: Reparaturkosten und Wertminderung sind höher als der Wiederbeschaffungswert**

- Reparaturkosten netto: 2.000,00 €
- Wertminderung netto: 100,00 €
- Summe netto: 2.100,00 €
- Wiederbeschaffungswert brutto: 1.900,00 €

Die Summe von 2.100,00 € ist größer als der Wiederbeschaffungswert von 1.900,00 €, also gilt die Summe.
Der erste Eintrag mit einer Bemessungsgrundlage von mindestens 2.100,00 € ist der Eintrag mit 2.250,00 €.
Auf der Rechnung steht ein Honorar von **536,55 €**.

**Fall 2: Der Wiederbeschaffungswert ist höher**

- Reparaturkosten netto: 1.700,00 €
- Wertminderung netto: 100,00 €
- Summe netto: 1.800,00 €
- Wiederbeschaffungswert brutto: 1.900,00 €

Die Summe von 1.800,00 € ist kleiner als der Wiederbeschaffungswert von 1.900,00 €, also gilt der Wiederbeschaffungswert.
Der erste Eintrag mit einer Bemessungsgrundlage von mindestens 1.900,00 € ist der Eintrag mit 2.000,00 €.
Auf der Rechnung steht ein Honorar von **510,30 €**.
