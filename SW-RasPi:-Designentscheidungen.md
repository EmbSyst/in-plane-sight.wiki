# Designentscheidungen & Rationale (ADR)

**Status:** 🟡 In Bearbeitung  
**Zuletzt aktualisiert:** 10.04.2026

Dieses Dokument hält die wichtigsten technischen Entscheidungen unseres Projekts fest. Es dient dazu, unseren Entscheidungsprozess, verworfene Alternativen und die finale Begründung für das "SDR Holo Globe"-System transparent zu dokumentieren.

---

## ADR 01: Architektur der Benutzeroberfläche (Touchdisplay)

**Datum:** [Datum] | **Entscheider:** [Eure Namen]

### 1. Kontext & Herausforderung
Für das 7-8 Zoll Touchdisplay am Raspberry Pi 5 benötigten wir eine Benutzeroberfläche (UI), die die Flugzeugdaten anzeigt und Interaktionen (Auswahl eines Flugzeugs) ermöglicht. Die Herausforderung bestand darin, eine Lösung zu finden, die performant läuft, gut per Touch bedienbar ist und in der kurzen Projektzeit realistisch umsetzbar ist.

### 2. Betrachtete Alternativen
* **Option A: Native Desktop-Anwendung (z.B. Python mit PyQt oder Tkinter)**
    * *Pro:* Direkter Hardwarezugriff, sehr ressourcenschonend.
    * *Contra:* Hoher Einarbeitungsaufwand für moderne, touch-freundliche Designs; Styling (CSS-ähnlich) ist oft unflexibel.
* **Option B: Lokale Webanwendung (Backend + Web-Frontend im Kiosk-Modus)**
    * *Pro:* Nutzung bekannter Webtechnologien (HTML/JS/CSS), extrem flexibles und modernes Design möglich, Kiosk-Modus von Chromium simuliert eine native App perfekt.
    * *Contra:* Browser benötigt mehr Arbeitsspeicher und CPU als eine native App.

### 3. Finale Entscheidung
Wir haben uns für **Option B (Lokale Webanwendung im Kiosk-Modus)** entschieden. Als Backend dient ein leichtgewichtiges Python-Framework (wie FastAPI/Flask), das das Web-Frontend serviert.

### 4. Begründung (Rationale)
Da der Raspberry Pi 5 über mehr als genug Leistungsreserven (CPU/RAM) verfügt, fällt der Overhead des Chromium-Browsers nicht ins Gewicht. Die Entwicklungsgeschwindigkeit für Touch-Interfaces ist mit Webtechnologien deutlich höher. Zudem erlaubt uns die strikte Trennung von Backend (Datenbeschaffung) und Frontend (Anzeige) eine sauberere Softwarearchitektur, bei der Teammitglieder parallel an Logik und Design arbeiten können.

---

## ADR 02: Datenanbindung an dump1090

**Datum:** [Datum] | **Entscheider:** [Eure Namen]

### 1. Kontext & Herausforderung
Die vom HackRF One empfangenen Rohdaten müssen dekodiert und in unsere Python-Middleware eingelesen werden. Wir mussten entscheiden, wie wir mit dem Programm `dump1090` interagieren, das diese Dekodierung übernimmt.

### 2. Betrachtete Alternativen
* **Option A: Auslesen des direkten TCP-Datenstroms (Raw Output)**
    * *Pro:* Minimale Latenz.
    * *Contra:* Wir müssten das komplette State-Management (welches Flugzeug ist noch da, wann verschwindet es?) selbst programmieren.
* **Option B: Polling der lokalen JSON-API (`aircraft.json`)**
    * *Pro:* `dump1090` übernimmt das Tracking und die Aggregation der Flugzeuge und stellt einen sauberen, fertigen JSON-Snapshot zur Verfügung.
    * *Contra:* Leicht erhöhter Overhead durch ständiges HTTP-Polling.

### 3. Finale Entscheidung
Wir haben uns für **Option B (Polling der JSON-API)** entschieden. Unser Backend ruft die Datei `http://127.0.0.1:8080/data/aircraft.json` in festen Intervallen ab.

### 4. Begründung (Rationale)
Die JSON-Schnittstelle ist der De-facto-Standard für Anwendungen, die auf `dump1090` aufbauen. Sie erspart uns die fehleranfällige und zeitaufwändige Implementierung einer eigenen Flugzeug-Verwaltungslogik. Der kleine Overhead des HTTP-Pollings (z.B. alle 1-2 Sekunden) ist für unsere Echtzeitanforderungen (Visualisierung auf dem Globus) absolut tolerierbar.

---

## ADR 03: Datenübertragung zum Holo Globe (Microcontroller)

*Hinweis: Dieses ADR dient als Platzhalter und muss noch detailliert ausformuliert werden, sobald die Recherche abgeschlossen ist.*

* **Kontext:** Wie kommen die Koordinaten vom RasPi zum rotierenden Globus?
* **Alternativen:** Kabelgebunden (Schleifring), Bluetooth, lokales WLAN (UDP vs. TCP/HTTP).
* **Entscheidung:** [Wird in Woche 4 entschieden]
* **Begründung:** [...]