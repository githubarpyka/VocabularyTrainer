# VocabularyTrainer

# 📚 Vokabeltrainer – Englisch ↔ Deutsch

Ein schlanker, **offline nutzbarer** Vokabeltrainer in einer einzigen HTML-Datei. Vokabeln werden aus Excel (CSV oder Copy & Paste) geladen und in verschiedenen Übungsmodi abgefragt – mit **eindeutiger, regelbasierter Auswertung** (keine KI-Schätzung), Aussprache des englischen Wortes und exportierbaren Ergebnissen.

> **Hinweis:** Nur für den persönlichen Gebrauch – Kontakt: arpyka@hotmail.com
>
> **Aktuelle Version:** v. 1.0.2 – siehe [Versionshinweise](#-versionshinweise).

---

## Inhaltsverzeichnis

- [Funktionen](#-funktionen)
- [Schnellstart](#-schnellstart)
- [Bedienung Schritt für Schritt](#-bedienung-schritt-für-schritt)
  - [1. Vokabeln](#1-vokabeln)
  - [2. Quiz-Einstellungen](#2-quiz-einstellungen)
  - [3. Üben](#3-üben)
  - [4. Ergebnisse](#4-ergebnisse)
- [Wortbereich und Anzahl der Fragen](#-wortbereich-und-anzahl-der-fragen)
- [Prüfung auf neue Versionen](#-prüfung-auf-neue-versionen)
- [Datenformat (CSV / Excel)](#-datenformat-csv--excel)
- [Regeln für die Auswertung](#-regeln-für-die-auswertung)
- [Aussprache](#-aussprache)
- [Tastaturbedienung](#-tastaturbedienung)
- [Datenschutz](#-datenschutz)
- [Fehlerbehebung (FAQ)](#-fehlerbehebung-faq)
- [Bekannte Einschränkungen](#-bekannte-einschränkungen)
- [Versionshinweise](#-versionshinweise)

---

## ✨ Funktionen

- **Keine Installation, kein Server** – einfach die HTML-Datei im Browser öffnen.
- **Vokabeln laden** per CSV-Datei (Drag & Drop oder Dateiauswahl) oder direkt aus Excel einfügen.
- **Automatische Validierung** mit Vorschau-Tabelle, Fehlerzählung und markierten Fehlerzeilen.
- **Fünf Übungsmodi:** zufällige Aufgabentypen, Englisch → Deutsch, Deutsch → Englisch, Sätze ergänzen, Übersetzungen eintippen.
- **Kategorien** zum gezielten Üben einzelner Themen.
- **Wortbereich** *(neu in v. 1.0.2)* – nur einen Ausschnitt der geladenen Liste üben (vom ersten bis zum letzten gewählten Wort); standardmäßig werden alle Wörter verwendet.
- **Genaue Anzahl der Fragen** *(neu in v. 1.0.2)* – die Anzahl passt sich automatisch an den Wortbereich an; bei einer höheren Anzahl werden Wörter aus dem Bereich zufällig wiederholt, wenn möglich mit anderem Aufgabentyp.
- **Prüfung auf neue Versionen** *(neu in v. 1.0.2)* – beim Start prüft die App bei bestehender Internetverbindung, ob auf GitHub eine neuere Version verfügbar ist, und zeigt den Download-Link an.
- **Alternative Antworten** (Synonyme) pro Wort definierbar.
- **Wiederholung** falsch beantworteter Wörter am Ende der Sitzung.
- **Aussprache** des englischen Wortes (britisch oder amerikanisch) über die Sprachausgabe des Browsers.
- **Live-Statistik:** Punktzahl, richtig/falsch, aktuelle und beste Serie.
- **Ergebnis-Export** als CSV.
- **Zweisprachige Oberfläche** (Deutsch/Englisch) per Umschalt-Button – inklusive aller Meldungen, Hinweise und Regeln.
- **Dark Mode** – passt sich automatisch der Systemeinstellung an.
- **Responsive** – funktioniert auf Desktop, Tablet und Smartphone.

---

## 🚀 Schnellstart

1. Datei `vocabulary_trainer.html` herunterladen.
2. Per Doppelklick in einem aktuellen Browser öffnen (Edge, Chrome, Firefox oder Safari).
3. Beim Start sind bereits **15 Beispielwörter** geladen – du kannst sofort ausprobieren:
   **2. Quiz-Einstellungen** → **Quiz starten**.
4. Für eigene Vokabeln: unter **1. Vokabeln** eine CSV-Datei laden oder Daten aus Excel einfügen.

> 💡 Mit dem Button **English / Deutsch** oben rechts wechselst du die Sprache der Oberfläche.
>
> 🔔 Unter dem Kontakthinweis im Kopfbereich zeigt die App an, ob du die neueste Version verwendest (siehe [Prüfung auf neue Versionen](#-prüfung-auf-neue-versionen)).

---

## 🧭 Bedienung Schritt für Schritt

Die App ist in vier Reiter gegliedert, die der Reihe nach durchlaufen werden.

### 1. Vokabeln

Hier werden die Vokabeln geladen und geprüft.

| Aktion | Beschreibung |
|---|---|
| **CSV-Datei hier ablegen** / **CSV auswählen** | Eine aus Excel exportierte CSV-Datei per Drag & Drop oder Dateidialog laden. Nur Dateien mit der Endung `.csv` werden akzeptiert. |
| **Direkt aus Excel einfügen** | Zellen in Excel markieren (inkl. Überschriftenzeile), kopieren und in das Textfeld einfügen. Dann **Eingefügte Daten laden** klicken. |
| **Beispieldaten laden** | Lädt die integrierten Beispielvokabeln erneut. |
| **Leeren** | Entfernt alle geladenen Vokabeln und leert das Textfeld. |
| **CSV-Vorlage herunterladen** | Lädt `vocabulary_template.csv` mit allen unterstützten Spalten und einer Beispielzeile herunter. |

Rechts im Bereich **Validierung** siehst du die Anzahl der **gültigen Wörter** und der **Fehler**. Die Tabelle **Validierte Vokabeln** zeigt alle Zeilen; abgelehnte Zeilen sind rot markiert und nennen den Grund in der Spalte *Status*:

- **Englischer oder deutscher Wert fehlt** (*Missing English or German value*) – Englisch- oder Deutschwert fehlt.
- **Doppeltes Paar** (*Duplicate pair*) – das Englisch-Deutsch-Paar ist bereits vorhanden (Groß-/Kleinschreibung wird dabei ignoriert).

Die Nummer in der Spalte **#** ist zugleich die Nummer, die im **Wortbereich** der Quiz-Einstellungen verwendet wird.

### 2. Quiz-Einstellungen

| Einstellung | Optionen | Beschreibung |
|---|---|---|
| **Übungsmodus** | Zufällige Aufgabentypen | Mischt Englisch → Deutsch, Deutsch → Englisch und – wenn möglich – Satzergänzungen (Multiple Choice). |
| | Nur Englisch → Deutsch | Englisches Wort wird gezeigt, deutsche Übersetzung auswählen. |
| | Nur Deutsch → Englisch | Deutsches Wort wird gezeigt, englische Übersetzung auswählen. |
| | Nur Sätze ergänzen | Zwei englische Beispielsätze mit Lücke (`...`) – das fehlende englische Wort auswählen. |
| | Übersetzungen eintippen (gemischt) | Übersetzung frei eintippen; Richtung (EN → DE oder DE → EN) wird pro Frage zufällig gewählt. |
| **Anzahl der Fragen** | 1–1000 | Wird bei jeder Änderung des Wortbereichs oder der Kategorie automatisch auf die Anzahl der verfügbaren Wörter gesetzt und kann danach frei geändert werden. Das Quiz erzeugt **immer genau diese Anzahl** von Fragen (Details siehe [Wortbereich und Anzahl der Fragen](#-wortbereich-und-anzahl-der-fragen)). |
| **Antwortmöglichkeiten pro Frage** | 2, 3 oder 4 (Standard: 4) | Gilt für Multiple-Choice-Aufgaben. |
| **Kategorie** | Alle Kategorien oder eine einzelne | Fragt nur Wörter der gewählten Kategorie ab. |
| **Wortbereich** – *Erstes Wort* / *Letztes Wort* | Jedes geladene Wort (Standard: erstes bis letztes Wort der Liste) | Begrenzt das Quiz auf einen Ausschnitt der geladenen Liste. Ein Button **Alle Wörter verwenden** setzt den Bereich zurück. |

Zusätzliche Optionen:

- ☑️ **Falsch beantwortete Wörter am Ende einmal wiederholen** (Standard: an) – jedes falsch beantwortete Wort wird einmal ans Ende der Sitzung angehängt. Diese Wiederholungen kommen **zusätzlich** zur eingestellten Anzahl der Fragen hinzu.
- ☐ **Bei eingetippten Antworten Groß- und Kleinschreibung beachten** (Standard: aus).
- ☑️ **Englisches Wort nach einer richtigen Antwort automatisch vorlesen** (Standard: an).

Mit **Quiz starten** beginnt die Übung und die App wechselt automatisch zum Reiter **3. Üben**.

### 3. Üben

- Oben: aktuelle Frage (*Frage X von Y*, wobei Y der eingestellten Anzahl der Fragen entspricht), aktuelle **Serie** und Fortschrittsbalken.
- Wiederholungen falsch beantworteter Wörter am Ende werden gesondert als *Wiederholung X von Y* angezeigt.
- **Multiple Choice:** auf die richtige Antwort klicken. Die richtige Antwort wird grün, eine falsche Auswahl rot markiert.
- **Eintippen:** Antwort ins Feld schreiben und **Prüfen** klicken (oder `Enter` drücken).
- Nach jeder Antwort erscheinen:
  - eine Rückmeldung mit dem korrekten Wortpaar,
  - der **Beispielsatz** (Englisch und Deutsch), sofern vorhanden,
  - der Button **🔊 Wort erneut anhören**.
- Bei falscher Antwort ertönt ein kurzer Signalton.
- **Nächste Frage** führt weiter; **Sitzung beenden** bricht ab und zeigt sofort die Ergebnisse.

Rechts zeigt **Aktuelle Sitzung** live: Punktzahl in %, richtig, falsch und beste Serie.

### 4. Ergebnisse

- Übersicht: **Punktzahl**, **richtig**, **falsch**, **beantwortet**.
- Ab 80 % erscheint eine Lob-Nachricht, darunter ein Hinweis zum Wiederholen.
- **Zu wiederholende Wörter:** Liste aller falsch beantworteten Wortpaare.
- **Erneut üben** führt zurück zu den Quiz-Einstellungen.
- **Ergebnisse als CSV exportieren** speichert `vocabulary_results.csv` mit den Spalten:

  `Question, English, German, Direction, English sentence, German sentence, Given answer, Correct`

---

## 🎯 Wortbereich und Anzahl der Fragen

*Neu in v. 1.0.2*

### Wortbereich festlegen

Unter **2. Quiz-Einstellungen** → **Wortbereich (bezogen auf die geladene Liste)** wählst du mit den Auswahllisten **Erstes Wort** und **Letztes Wort** einen Ausschnitt der geladenen Vokabeln.

- Jeder Eintrag zeigt Nummer, englisches und deutsches Wort, z. B. `3. door — Tür`. Die Nummer entspricht der Spalte **#** in der Tabelle *Validierte Vokabeln* (Reihenfolge der geladenen Liste).
- **Standard:** Es werden **alle geladenen Wörter** verwendet. Beim Laden neuer Vokabeln (oder nach **Leeren**) wird der Bereich automatisch wieder auf alle Wörter gesetzt.
- **Alle Wörter verwenden** setzt den Bereich jederzeit auf die vollständige Liste zurück.
- Unter den Auswahllisten wird der gewählte Bereich mit **erstem und letztem Wort** angezeigt, z. B.:
  > 4 von 15 Wörtern (Nr. 3–6). Erstes Wort: door — Tür. Letztes Wort: school — Schule.

  Ist eine Kategorie gewählt, steht dort zusätzlich, wie viele Wörter des Bereichs zu dieser Kategorie gehören.
- **Schutz vor ungültigen Bereichen:** Wird als erstes Wort ein Wort nach dem letzten Wort gewählt (oder umgekehrt), passt die App die andere Auswahl automatisch an. Ein umgekehrter Bereich ist daher nicht möglich.
- **Kombination mit Kategorie:** Abgefragt werden nur Wörter, die **im Bereich liegen und** zur gewählten Kategorie gehören. Enthält der Bereich keine Wörter dieser Kategorie, startet das Quiz nicht und die App zeigt einen Hinweis.
- Der Bereich wird **beim Start des Quiz festgelegt**; spätere Änderungen in den Einstellungen wirken sich erst auf das nächste Quiz aus.

### Anzahl der Fragen

- Bei **jeder Änderung des Wortbereichs oder der Kategorie** (sowie beim Laden neuer Vokabeln oder mit **Alle Wörter verwenden**) wird das Feld **Anzahl der Fragen** automatisch auf die Anzahl der verfügbaren Wörter gesetzt. Im Modus *Nur Sätze ergänzen* zählen dabei nur Wörter mit geeigneten Beispielsätzen.
- Danach kann die Anzahl **manuell** geändert werden (1–1000). Ein Wechsel der Oberflächensprache verändert eine manuell eingegebene Anzahl nicht.
- Das Quiz erzeugt **immer genau die eingestellte Anzahl** von Fragen:

| Eingestellte Anzahl | Verhalten |
|---|---|
| **gleich** der Anzahl verfügbarer Wörter | Jedes Wort im Bereich wird genau einmal abgefragt (in zufälliger Reihenfolge). |
| **kleiner** | Die Wörter werden zufällig aus dem Bereich ausgewählt – ohne Wiederholung. |
| **größer** | Jedes Wort wird zunächst einmal abgefragt; die restlichen Fragen wiederholen zufällig gewählte Wörter aus dem Bereich. Alle Wörter kommen dabei möglichst gleich oft vor, und dasselbe Wort erscheint nicht zweimal direkt hintereinander (außer der Bereich enthält nur ein Wort). |

- Bei Wiederholungen wird – in den Modi *Zufällige Aufgabentypen* und *Übersetzungen eintippen (gemischt)* – **wenn möglich ein anderer Aufgabentyp** verwendet als beim vorherigen Abfragen desselben Wortes (z. B. erst Englisch → Deutsch, dann Deutsch → Englisch oder Satzergänzung).
- Ist das Feld leer oder enthält 0, wird es beim Start auf die Anzahl der verfügbaren Wörter gesetzt.
- Unter dem Feld zeigt die App, was passieren wird, z. B.:
  > 10 Fragen – alle 4 Wörter einmal, dazu 6 zufällige Wiederholung(en) aus dem Bereich, wenn möglich mit anderem Aufgabentyp.
- **Wiederholung falsch beantworteter Wörter:** Ist die Option aktiviert, werden falsch beantwortete Wörter **zusätzlich** zur eingestellten Anzahl am Ende einmal wiederholt und als *Wiederholung X von Y* angezeigt. Jedes Wort wird dabei höchstens einmal zur Wiederholung vorgemerkt.

### Antwortmöglichkeiten bei kleinen Bereichen

Enthält der Bereich weniger Wörter, als Antwortmöglichkeiten eingestellt sind (z. B. nur 2 Wörter bei 4 Antwortmöglichkeiten), werden die fehlenden **falschen** Antworten aus den übrigen geladenen Wörtern derselben Kategorie ergänzt. **Abgefragt** werden trotzdem nur Wörter aus dem Bereich. So lassen sich auch sehr kleine Bereiche im Multiple-Choice-Modus üben.

---

## 🔔 Prüfung auf neue Versionen

*Neu in v. 1.0.2*

Beim Start prüft die App, ob eine neuere Version auf GitHub veröffentlicht wurde:
[github.com/githubarpyka/VocabularyTrainer/releases](https://github.com/githubarpyka/VocabularyTrainer/releases)

### Ablauf

1. **Internetverbindung prüfen:** Ist keine Verbindung vorhanden, wird die Prüfung übersprungen. Sobald die Verbindung wieder besteht, prüft die App automatisch erneut.
2. **Releases abrufen:** Die Liste der Releases wird über die öffentliche GitHub-Schnittstelle (`api.github.com`) gelesen. Die Releases-Webseite selbst darf aus Sicherheitsgründen nicht direkt von einer Browser-App ausgelesen werden; die Schnittstelle liefert dieselben Releases.
3. **Versionen vergleichen:** Die Versionsnummer wird aus dem **Release-Namen** gelesen (z. B. `VocabularyTrainer v. 1.0.1` → `1.0.1`) und Stelle für Stelle mit der fest in der App hinterlegten Version verglichen. Dadurch gilt z. B. `1.0.10` korrekt als neuer als `1.0.9`. Vorabversionen (Pre-Releases), Entwürfe und Release-Namen ohne Versionsnummer werden ignoriert.
4. **Ergebnis anzeigen:** Im Kopfbereich unter dem Kontakthinweis erscheint eine kurze Meldung.

### Meldungen

| Situation | Deutsch | Englisch |
|---|---|---|
| Neuere Version verfügbar | ⚠ Neue Version verfügbar: *VocabularyTrainer v. x.y.z* – **Herunterladen** | ⚠ New version available: *VocabularyTrainer v. x.y.z* – **Download** |
| Keine neuere Version | Neueste Version. | Latest version. |
| Prüfung läuft | Suche nach einer neuen Version … | Checking for a new version… |
| Keine Internetverbindung | Keine Internetverbindung – Versionsprüfung nicht möglich. | No internet connection – version check not possible. |
| GitHub nicht erreichbar | Versionsprüfung nicht möglich (GitHub nicht erreichbar). | Version check not possible (GitHub not reachable). |

- Eine neuere Version wird **gelb hervorgehoben** und von Bildschirmlesern als Warnung angesagt.
- **Download-Link:** Enthält das Release eine angehängte `.html`-Datei, führt der Link direkt zu dieser Datei, sonst zur Release-Seite. Der Link führt ausschließlich zum Repository *githubarpyka/VocabularyTrainer* auf GitHub.
- Die Meldungen folgen der eingestellten **Oberflächensprache**.

### Hinweise für neue Releases

- Release-Namen immer im Format **`VocabularyTrainer v. x.y.z`** vergeben – die Version wird nur aus dem Namen gelesen, nicht aus dem Tag.
- Vor dem Veröffentlichen die **Versionsnummer in der App** anpassen (Konstante `APP_VERSION` im Skript sowie die Versionsangabe in der Fußzeile). Andernfalls meldet die App ihr eigenes Release als neuere Version.
- GitHub erlaubt ohne Anmeldung etwa **60 Abfragen pro Stunde** je Internetanschluss. Wird das Limit überschritten, erscheint vorübergehend „Versionsprüfung nicht möglich (GitHub nicht erreichbar).“

---

## 📄 Datenformat (CSV / Excel)

### Spalten

| Spalte | Pflicht | Beschreibung |
|---|:---:|---|
| `English` | ✅ | Englisches Wort (auch `Englisch` oder `EN` wird erkannt). |
| `German` | ✅ | Deutsche Übersetzung (auch `Deutsch` oder `DE`). |
| `Accepted English` | – | Weitere zulässige englische Antworten, getrennt durch `\|` oder `/`. |
| `Accepted German` | – | Weitere zulässige deutsche Antworten, getrennt durch `\|` oder `/`. |
| `Category` / `Kategorie` | – | Thema/Kategorie. Ohne Angabe: `General`. |
| `English_Sentence` / `German_Sentence` | – | Beispielsatzpaar. |
| `English_Sentence1` … `English_Sentence3` / `German_Sentence1` … `German_Sentence3` | – | Bis zu drei weitere Beispielsatzpaare. |

**Hinweise:**

- Die erste Zeile muss die **Spaltenüberschriften** enthalten. Groß-/Kleinschreibung, Leer- und Sonderzeichen in den Überschriften spielen keine Rolle.
- Das **Trennzeichen** wird automatisch erkannt: Komma `,`, Semikolon `;` oder Tabulator. Damit funktionieren auch CSV-Exporte aus deutschem Excel (Semikolon).
- Felder, die das Trennzeichen (z. B. ein Komma) enthalten, müssen in **Anführungszeichen** stehen.
- Datei als **CSV UTF-8** speichern, damit Umlaute (ä, ö, ü, ß) korrekt erscheinen.
- Die alternativen Antworten (`Accepted …`) werden nur bei **eingetippten** Antworten berücksichtigt.

### Beispiel

```csv
English,German,Accepted English,Accepted German,Category,English_Sentence,German_Sentence,English_Sentence1,German_Sentence1
window,Fenster,,,House,The window is open.,Das Fenster ist offen.,Open the window.,Öffne das Fenster.
house,Haus,home,,House,,,,
street,Straße,road,Gasse|Weg,Outside,,,,
children (pl),Kinder,,,People,,,,
apartment (AE),Wohnung,flat,,House,,,,
```

### Excel → CSV exportieren

1. In Excel: **Datei** → **Speichern unter** (bzw. **Kopie speichern**).
2. Dateityp **CSV UTF-8 (durch Trennzeichen getrennt) (*.csv)** wählen.
3. Die Datei in der App unter **1. Vokabeln** laden.

### Markierungen im englischen Wort

| Markierung | Bedeutung |
|---|---|
| `(pl)` | Pluralform – wird angezeigt, aber **nicht vorgelesen**. |
| `(AE)` | Amerikanisches Englisch – Aussprache erfolgt mit US-Stimme, Markierung wird nicht vorgelesen. |

---

## ✅ Regeln für die Auswertung

Die Bewertung ist **deterministisch** – die Richtigkeit wird nie durch KI geschätzt.

- Jede Antwort bleibt der zugehörigen Vokabelzeile (ID) zugeordnet.
- Bei Multiple Choice wird zuerst die richtige Antwort festgelegt, danach werden die Antwortmöglichkeiten gemischt. Die falschen Optionen stammen aus dem gewählten Wortbereich und derselben Kategorie; reicht der Bereich nicht aus, werden sie aus den übrigen geladenen Wörtern derselben Kategorie ergänzt.
- **Wortbereich:** Fragen werden nur aus dem gewählten Wortbereich (vom ersten bis zum letzten Wort, in der Reihenfolge der geladenen Liste) und der gewählten Kategorie gebildet. Standardmäßig werden alle geladenen Wörter verwendet; beim Laden neuer Vokabeln wird der Bereich auf alle Wörter zurückgesetzt. Der Bereich wird beim Start des Quiz festgelegt.
- **Anzahl der Fragen:** Bei jeder Änderung des Wortbereichs oder der Kategorie wird die Anzahl auf die Anzahl der verfügbaren Wörter gesetzt. Das Quiz erzeugt immer genau die eingestellte Anzahl: weniger Fragen → zufällige Auswahl ohne Wiederholung; mehr Fragen → jedes Wort einmal, danach zufällige Wiederholungen aus dem Bereich, wenn möglich mit anderem Aufgabentyp. Wiederholungen falsch beantworteter Wörter kommen (falls aktiviert) zusätzlich hinzu.
- **Eingetippte Antworten** werden vor dem Vergleich vereinheitlicht:
  - Leerzeichen am Anfang/Ende entfernt, mehrfache Leerzeichen zusammengefasst,
  - Satzzeichen `.`, `!`, `?` **am Ende** ignoriert,
  - Groß-/Kleinschreibung ignoriert (sofern die Option nicht aktiviert ist).
- Als richtig gilt das Hauptwort **oder** eine der zulässigen Alternativen aus `Accepted English` / `Accepted German`.
- **Satzergänzung:** Ein Wort ist nur dafür geeignet, wenn **mindestens zwei** seiner englischen Beispielsätze das Wort als ganzes Wort enthalten. Es werden zwei solcher Sätze mit Lücke gezeigt; nach der Antwort erscheinen beide deutschen Übersetzungen.
- Die Punktzahl ist der Anteil richtiger Antworten an allen beantworteten Fragen (inkl. Wiederholungen).

---

## 🔊 Aussprache

- Nach einer **richtigen** Antwort wird das englische Wort automatisch vorgelesen (abschaltbar in den Einstellungen).
- Nach **jeder** ausgewerteten Antwort kann das Wort mit **🔊 Wort erneut anhören** abgespielt werden.
- Standard ist **britisches Englisch** (`en-GB`); Wörter mit `(AE)` werden **amerikanisch** (`en-US`) ausgesprochen.
- Die Sprechgeschwindigkeit ist leicht reduziert, um das Mitsprechen zu erleichtern.
- Genutzt wird die Sprachausgabe des Browsers bzw. Betriebssystems. Ist keine passende Stimme installiert, nutzt der Browser seine Standardstimme.

---

## ⌨️ Tastaturbedienung

| Taste | Funktion |
|---|---|
| `Enter` (im Eingabefeld) | Antwort prüfen – nach der Auswertung: nächste Frage |
| `Tab` / `Shift + Tab` | Zwischen Buttons und Antwortmöglichkeiten wechseln |
| `Leertaste` / `Enter` (auf Button) | Antwortmöglichkeit oder Button auslösen |

---

## 🔒 Datenschutz

- Die gesamte Verarbeitung erfolgt **lokal im Browser-Tab** – Vokabeln, Antworten und Ergebnisse werden an keinen Server gesendet.
- **Einzige Netzwerkverbindung:** Beim Start fragt die App bei GitHub (`api.github.com`) die Liste der veröffentlichten Releases ab, um nach einer neueren Version zu suchen. Dabei werden keine Vokabeln oder persönlichen Daten übertragen; wie bei jedem Webseitenaufruf sieht GitHub die IP-Adresse. Ohne Internetverbindung funktioniert die App vollständig – nur die Versionsprüfung entfällt.
- Es werden keine Daten dauerhaft gespeichert. **Beim Schließen oder Neuladen der Seite wird die Sitzung gelöscht** (inkl. geladener Vokabeln).
- Tipp: Ergebnisse vor dem Schließen über **Ergebnisse als CSV exportieren** sichern.

---

## ❓ Fehlerbehebung (FAQ)

**„Erforderliche Spalten nicht gefunden …“** (*Required columns not found …*)
Die Überschriftenzeile fehlt oder die Pflichtspalten heißen anders. Verwende `English` und `German` (oder `Englisch`/`Deutsch`).

**„Bitte exportiere das Excel-Arbeitsblatt als CSV UTF-8 …“** (*Please export the Excel sheet as CSV UTF-8 …*)
Es wurde eine Datei geladen, die nicht auf `.csv` endet (z. B. `.xlsx`). Die Tabelle zuerst als CSV UTF-8 speichern.

**Umlaute werden falsch angezeigt (z. B. `Ã¼` statt `ü`).**
Die CSV wurde nicht als UTF-8 gespeichert. In Excel den Dateityp **CSV UTF-8** wählen.

**„Für diesen Modus werden mindestens N Wörter in der gewählten Kategorie benötigt.“** (*This mode needs at least N words in the selected category.*)
Für Multiple Choice werden in der gewählten Kategorie (über alle geladenen Wörter, nicht nur im Wortbereich) mindestens so viele Wörter benötigt, wie Antwortmöglichkeiten eingestellt sind. Mehr Wörter laden, eine andere Kategorie wählen oder die Anzahl der Antwortmöglichkeiten verringern. Der Modus *Übersetzungen eintippen* hat diese Einschränkung nicht.

**„Keine geeigneten Satzergänzungsaufgaben im gewählten Wortbereich gefunden.“**
Für den Modus *Nur Sätze ergänzen* braucht ein Wort im gewählten Wortbereich mindestens zwei englische Beispielsätze, die das Wort exakt enthalten (z. B. `window` in „The **window** is open.“ – aber nicht in „The windows are open.“).

**„Im gewählten Wortbereich gibt es keine Wörter der gewählten Kategorie.“**
Der Bereich enthält kein Wort der gewählten Kategorie. Bereich erweitern (z. B. **Alle Wörter verwenden**) oder eine andere Kategorie wählen.

**Die Anzahl der Fragen hat sich von selbst geändert.**
Das ist beabsichtigt: Bei jeder Änderung des Wortbereichs oder der Kategorie wird die Anzahl auf die Anzahl der verfügbaren Wörter gesetzt. Gewünschte Anzahl danach einfach erneut eintragen.

**Es werden mehr Fragen gestellt als eingestellt.**
Die zusätzlichen Fragen sind Wiederholungen falsch beantworteter Wörter (*Wiederholung X von Y*). Wer das nicht möchte, deaktiviert die Option „Falsch beantwortete Wörter am Ende einmal wiederholen“.

**Dasselbe Wort kommt mehrmals vor.**
Die eingestellte Anzahl der Fragen ist größer als die Anzahl der Wörter im Bereich. Die App wiederholt dann Wörter zufällig, um genau die eingestellte Anzahl zu erreichen.

**„Versionsprüfung nicht möglich (GitHub nicht erreichbar).“**
GitHub ist gerade nicht erreichbar, die Verbindung wird blockiert (z. B. durch eine Firewall) oder das Abfragelimit von etwa 60 Prüfungen pro Stunde ist erreicht. Die App funktioniert trotzdem normal; später erneut öffnen.

**Die App meldet eine neue Version, obwohl ich die neueste nutze.**
Die Versionsnummer in der App wurde beim Veröffentlichen nicht angepasst (siehe [Hinweise für neue Releases](#hinweise-für-neue-releases)).

**Es ist kein Ton zu hören.**
Lautstärke prüfen, die Option „Englisches Wort … automatisch vorlesen“ aktivieren und sicherstellen, dass das Betriebssystem eine englische Stimme installiert hat (Windows: *Einstellungen → Zeit und Sprache → Sprache*).

---

## ⚠️ Bekannte Einschränkungen

- Der ausführliche Hilfetext im Reiter **1. Vokabeln** (erforderliche und optionale Spalten) ist nur auf Deutsch verfügbar. Alle übrigen Beschriftungen und Meldungen folgen der gewählten Oberflächensprache.
- Der Hinweistext „mindestens vier gültige Zeilen“ bezieht sich auf die Standardeinstellung von 4 Antwortmöglichkeiten; tatsächlich richtet sich das Minimum nach der eingestellten Anzahl (2–4).
- Excel-Dateien (`.xlsx`) können nicht direkt geladen werden – bitte als CSV exportieren oder per Copy & Paste einfügen.
- Kein dauerhafter Lernfortschritt: Jede Sitzung startet neu.
- Der Wortbereich ist ein zusammenhängender Ausschnitt der Liste (von–bis); einzelne Wörter können nicht gezielt an- oder abgewählt werden.
- Die Versionsprüfung benötigt eine Internetverbindung und Zugriff auf `api.github.com`; die neue Version muss manuell heruntergeladen werden (kein automatisches Update).

---

## 🛠️ Technik

- Eine einzige, eigenständige HTML-Datei (HTML, CSS, JavaScript) ohne externe Abhängigkeiten.
- Versionsprüfung über die **GitHub REST API** (`GET /repos/githubarpyka/VocabularyTrainer/releases`) mit 8 Sekunden Zeitlimit.
- Sprachausgabe über die **Web Speech API** (`speechSynthesis`), Signalton über die **Web Audio API**.
- Läuft in aktuellen Browsern (Edge, Chrome, Firefox, Safari); die verfügbaren Stimmen für die Aussprache hängen vom Betriebssystem ab.

---

## 📝 Versionshinweise

### v. 1.0.2

- **Neu: Wortbereich** – in den Quiz-Einstellungen lässt sich ein Bereich der geladenen Wörter (erstes bis letztes Wort) festlegen; erstes und letztes Wort werden angezeigt. Standard: alle Wörter.
- **Neu: Anzahl der Fragen folgt dem Wortbereich** – wird bei jeder Änderung von Bereich oder Kategorie automatisch angepasst; das Quiz erzeugt immer genau die eingestellte Anzahl, bei Bedarf mit zufälligen Wiederholungen und wechselndem Aufgabentyp. Höchstwert von 100 auf 1000 erhöht.
- **Neu: Prüfung auf neue Versionen** – beim Start wird auf GitHub nach einer neueren Version gesucht; Hinweis mit Versionsname und Download-Link bzw. „Neueste Version.“.
- Wiederholungen falsch beantworteter Wörter werden gesondert als *Wiederholung X von Y* angezeigt und pro Wort nur einmal vorgemerkt.
- Regeln für die Auswertung um Wortbereich und Anzahl der Fragen ergänzt.
- Weitere Meldungen ins Deutsche übersetzt (Lade- und Dateifehler, Status der Vokabelzeilen, fehlende Beispielsätze).

### v. 1.0.1

- Vorherige Version.

---

## 📬 Kontakt & Nutzung

Nur für den persönlichen Gebrauch. Fragen oder Anregungen: **arpyka@hotmail.com**
