## GDT-Feldkennungen
Zur Übermittlung des Assessments an das Praxisverwaltungssystem verwendet ScoreGDT die folgenden spezifischen GDT-Feldkennungen (GDT-Version 2.1):
* 8402: ALLG00 (gerätespezifisches Kennfeld)
* 8410: Testident des jeweiligen Score-Feldes
* 8411: Bezeichnung des jeweiligen Score-Feldes
* 8420: Ergebnis des jeweiligen Score-Feldes
* 8421: Einheit des jeweiligen Score-Feldes (z. B. "Punkte")
* 6220: Ergebnis des Scores
* 6220: Gegebenenfalls Auswertung/Beurteilung des Score-Ergebnisses
* 6227: Kürzel der dokumentierenden Person

## Benutzerspezifische Einstellungen - config.ini
Damit benutzerspezifischen Einstellungen wie beispielsweise die GDT-Schnittstellenkonfiguration durch ein ScoreGDT-Update nicht verloren gehen, werden diese in der Datei config.ini außerhalb des Programmordners bzw. des .app-Bundles gesichert:
* Windows: %localappdata%\scoregdt\config.ini
* MacOS/Linux: /Users/&#x003c;username&#x003e;/.config/scoregdt/config.ini