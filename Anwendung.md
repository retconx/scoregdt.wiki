Nach dem Start bietet ScoreGDT eine nach medizinischer Fachrichtung unterteilte Liste der zur Verfügung stehenden bzw. der als Favoriten festgelegten Scores an. Nach Auswahl des entsprechenden Radiobuttons und Klick auf den Ok-Button öffnet sich das Eingabeformular des ausgewählten Scores. Im Suchtextfeld rechts oben besteht die Möglichkeit nach einem Score bzw. dessen Beschreibung zu suchen. Die gefundenen Scores werden grün dargestellt.
<br />Zur Funktion des Buttons _Scoreauswahl für Trendanzeige_ siehe unten.

<img alt="scoreauswahl" src="https://github.com/user-attachments/assets/b3c4d095-2c6c-4683-a67a-609ba2911dd6" />

Über den Button _Score-Favoriten verwalten_ gelangen Sie in die Favoritenverwaltung. Hier können Sie festlegen, welche Scores im Scoreauswahlfenster angezeigt bzw. ausgeblendet werden sollen (siehe unten).

_Anmerkung: Gerne werden Wünsche für die Implementierung weiterer Scores per E-Mail an [info@gdttools.de](mailto:info@gdttools.de?subject=ScoreGDT-Wunsch) entgegengenommen._

<br />**Direktstart mit einem Score ohne vorherige Auswahl:**
Durch Übergabe eines Score-Namens im Format "stsc:<Scorename>" als Startargument kann die Anzeige des Dialogfensters _Score auswählen_ übersprungen werden. ScoreGDT startet dann direkt mit der Anzeige des gewünschten Score-Formulars. Enthält der Score-Name Leer- oder Sonderzeichen, muss er modifiziert als Startargument übergeben werden um als solcher erkannt zu werden. Nutzen Sie daher die Funktion _Startargument für Programmstart mit Score generieren_ im Menü _Scores_. Im sich öffnenden Dialogfenster besteht die Möglichkeit, eine alternative GDT-ID für ScoreGDT für den Programmstart mit Startargument anzugeben, um GDT-Konflikte des Praxisverwaltungssystems (PVS) zu vermeiden. Die GDT-ID muss aus acht Zeichen bestehen. Durch Klick auf den Button _In Zwischenablage kopieren_ wird das Startargument in die Zwischenablage kopiert und kann an entsprechender Stelle in den GDT-Einstellungen des PVS eingetragen werden

<img alt="scoreNameInZwischenablage" src="https://github.com/user-attachments/assets/8c9e33e2-f1a6-4cef-9e76-0c6351de7cd3" />

Im Score-Formular werden oben die vom Praxisverwaltungssystem (PVS) übermittelten PatientInnendaten angezeigt.
<br />Unterhalb davon befindet sich das auzufüllende Score-Formular. Durch Klick auf den Button _Score berechnen_ wird das Ergebnis angezeigt.
<br />Wurde die Option _Bereichsgrenzen erzwingen_ in den Allgemeinen Einstellungen aktiviert, erfolgt eine entsprechender Hinweis, falls ein Textfeld außerhalb der angegebenen Bereichsgrenzen ausgefüllt wurde. Wurde die Option nicht aktiviert, wird der Textfeldinhalt automatisch zur nächst liegenden Bereichsgrenze korrigiert und der Score mit dem korrigierten Wert berechnet. Neben Textfeldern für Laborwerte wird gegebenenfalls ein Button zum Wechsel gängiger Einheiten angezeigt (z. B. mg/dl &#x2194; mmol/l).
<br />Unter dem Ergebnis-Textfeld wird die Gruppenbox _Auswertung_ angezeigt, in der die Einordnung des berechneten Ergebnisses entsprechend grün hervorgehoben wird.
<br />Nach Auswahl des Dokumentationsdatum und der dokumentierenden Person werden die erhobenen Daten durch Klick auf _Daten senden_ an das PVS übertragen. Ist die Übertragung des Score-Ergebnisses als PDF-Datei gewünscht, kann ein Häkchen bei _PDF erzeugen_ gesetzt werden. Der Zustand der Checkbox _PDF erzeugen_ (Häkchen gesetzt oder nicht) wird gespeichert und beim nächsten Programmstart entsprechend übernommen.

![wells](https://github.com/retconx/scoregdt/assets/97043467/d9f984ef-892c-4af6-bf01-50864887c043)

### Scoreauswahl für Trendanzeige
ScoreGDT bietet die Möglichkeit, die letzten drei Ergebnisse und Interpretationen eines Scores* als Trend (Darstellung im zeitlichen Verlauf) anzuzeigen und als PDF-Datei in das Praxisverwaltungssystem zu übertragen. Dazu muss in den _Allgemeinen Einstellungen_ ein Trendverzeichnis ausgewählt werden, in dem die Daten für die Trendanzeige gespeichert werden. Durch Klick auf den Button _Scoreauswahl für Trendanzeige_ können die Scores, für die bereits Trenddaten gespeichert wurden, ausgewählt werden. Wurden bereits Trenddaten mit dem GDT-Tool [GeriGDT](https://github.com/retconx/gerigdt/wiki) (Barthel-Index und Timed "Up and Go"-Test) gespeichert, können diese durch Anhaken der Checkbox in die Trendanzeige einbezogen werden.
<br />* Ab Einrichtung eines Trendverzeichnisses; frühere Score-Ergebnisse werden nicht berücksichtigt.

<img alt="scoreauswahlTrendberechnung" src="https://github.com/user-attachments/assets/cbee23ff-4042-4f77-a053-0e2c9fdaed77" />

Nach Klick auf _Ok_ erscheint ein Dialogfenster mit dem Ergebnis der Trendberechnung. Die Trends werden dabei nach medizinischer Fachrichtung sortiert dargestellt.

![scoreTrend](https://github.com/user-attachments/assets/adc50520-da1f-434c-890b-d39fd0218f13)

Durch Klick auf den Button _Senden_ können die Trends in Form einer PDF-Datei an das PVS übertragen werden. 

![Bildschirmfoto 2024-11-06 um 23 32 12](https://github.com/user-attachments/assets/bf6e28c2-9939-4d3e-93cf-9bf55e2a2cb1)


### Score-Favoriten
Werden nicht alle verfügbaren Scores benötigt bzw. sollen in der Score-Auswahl bei Programmstart aus Übersichtsgründen nicht alle verfügbaren Scores angezeigt werden, können über den Menüpunkt _Favoriten verwalten_ (Menü _Score_) die regelmäßig verwendeten Scores festgelegt werden.

![einstellungenFavoriten](https://github.com/user-attachments/assets/e2ffad08-f982-4b45-a361-ad2b090f7261)



