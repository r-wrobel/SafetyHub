# SafetyHub
Verwaltung von regelmäßigen Prüfungen (z. B. BetrSichV, DGUV V3), Unterweisungen, Vorsorgeuntersuchungen und Qualifizierungen. 100% offline, kompatibel mit Netzwerkspeicher.

| Fälligkeitskalender | Prüfungsmatrix | Druckansicht Personalblatt | Neue Unterweisung |
|---|---|---|---|
| ![Fälligkeitskalender](01-Fälligkeitskalender.png) | ![Prüfungsmatrix](02-Prüfmatrix.png) | ![Druckansicht Personalblatt](03-Personalblatt-Druck.png) | ![Neue Unterweisung](04-Neue_Unterweisung.png) |


# Features
* Dashboard: Schneller Überblick der anstehenden Prüfungen, Unterweisungen, Vorsorgeuntersuchungen oder fehlenden Qualifikationen
* Fälligkeitskalender: Kalendarische Darstellung der anstehenden Unterweisungen/Vorsorgeuntersuchungen/Prüfungen
* Prüfungen: Prüfungsmatrix, Dokumentation mit Link auf Prüfberich
* Qualifikationen: Qualifikationsmatrix, Dokumentation mit Link auf Nachweis
* Vorsorgeuntersuchungen: Matrix, Dokumentation mit Link auf Bericht
* Unterweisungen: Unterweisungsmatrix, Dokumentation der Teilnehmer
* Unterstützt manuell in Excel angelegte zusätzliche Spalten (z. B. Spalte "Personalnummer" in tblPerson einfügen)
* Undo-Historie: Ausgewählte Änderungen (also nicht chronologisch!) können rückgängig gemacht werden.

# Einstieg
1. HTML-Datei öffnen oder den Link [https://r-wrobel.github.io/SafetyHub/Prüfplan.html](https://r-wrobel.github.io/SafetyHub/Pr%C3%BCfplan.html) aufrufen. Am Besten mit Chrome/Edge/Opera für angenehmeres Speichern/Laden. Andere Browser funktionieren auch, jedoch wird beim Speichern immer ein Download-Dialog angezeigt.
2. In der Kopfleiste den Knopf "Neu", um eine neue Datei anzulegen.
3. Im linken Navigationsbereich zuerst die Stammdaten ausfüllen. Status, Abteilung, Tätigkeit, Personen, Tätigkeitzuordnung bzw. Objekttyp und Objekt.
4. Prüfungen/Qualifikationen/Vorsorge/Unterweisungen anlegen
5. Prüfungen/Qualifikationen/Vorsorge/Unterweisungen in der ...matrix zuordnen
6. In den Einstellungen festlegen, ab wann Termine als "bald fällig" angezeigt werden sollen.
7. In den Einstellungen festlegen, welche Statuswerte als "aktiv" gelten (nur für Aktive werden Termine verfolgt).

# Technik
* Die Bedienung erfolgt rein über die Weboberfläche, sodass kein Excel benötigt wird.
* Alle Daten werden in einer xlsx (Excel) Datei gespeichert und können somit mit Formeln oder anderen Tools weiterverarbeitet werden.
* Die Datenspeicherung erfolgt im Stil einer relationalen Datenbank. Alle "Tabellen" werden als Excel-Arbeitsblätter mit dem Präfix "tbl" gespeichert. Diese Arbeitsblätter sollten nicht manuell verändert werden. Alle anderen Arbeitsblätter können beliebig erstellt und bearbeitet werden.

