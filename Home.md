# Systemarchitektur: Gesamtsystem

**Status:** 🟡 In Bearbeitung (Draft)  
**Zuletzt aktualisiert:** 31.03.2026[Datum einfügen]  
**Verantwortlich:** Noa Kähling

---

## 1. High-Level Übersicht
Dieses Dokument beschreibt die Architektur des "SDR Holo Globe"-Projekts. Das System besteht aus zwei Hauptkomponenten: Der Empfangs- und Verarbeitungseinheit (Raspberry Pi + HackRF) und der Visualisierungseinheit (Holo Globe + Microcontroller).

### Architektur-Diagramm

```mermaid
flowchart TD
    subgraph Empfangseinheit [SDR & RasPi]
        A[HackRF One] -->|"RF Signale / USB"| B(Raspberry Pi)
        B -->|Dekodierung| C[dump1090]
        C -->|JSON| D{Lokaler Webserver / API}
        D -->|HTTP/WebSocket| E[Touchdisplay Frontend]
    end

    subgraph Visualisierung [Holo Globe]
        D -->|"WiFi / [Protokoll einfügen]"| F(Microcontroller)
        F -->|"SPI / Datenleitung"| G[LED Streifen]
        H[Magnetsensor] -->|"Interrupt / GPIO"| F
        I[Stromversorgung / Kondensator] -.-> F
        I -.-> G
    end
```

---

## 2. Hardware-Komponenten
* **Raspberry Pi [Version einfügen]:** Fungiert als Zentralrechner. Verarbeitet die SDR-Daten, hostet das Frontend und leitet die Daten an den Globus weiter.
* **HackRF One:** Empfängt die ADS-B Signale (1090 MHz) der Flugzeuge.
* **Touchdisplay:** Dient als User-Interface zur Anzeige der 2D-Karte und zur Flugzeug-Selektion.
* **Microcontroller [Typ einfügen, z.B. ESP32]:** Steuert das Timing der LEDs basierend auf der Rotation des Globus.
* **Holo Globe Hardware:** Beinhaltet den Magnetsensor (zur Nullpunkt-Erkennung der Rotation), Kondensatoren (Glättung der Spannungsspitzen) und die LED-Streifen.

---

## 3. Software-Komponenten
* **dump1090:** Ein C-Programm, das die Rohdaten des HackRF demoduliert und dekodiert. Es stellt die Flugzeugdaten (Position, Höhe, Kennung) lokal zur Verfügung.
* **Backend / API:** [Kurz beschreiben, z.B. ein Python Flask Server oder Node.js], der die JSON-Daten von dump1090 aufbereitet und für das Frontend sowie den Globus bereitstellt.
* **Frontend:** [Kurz beschreiben, z.B. HTML/JS/CSS oder React], läuft auf dem Touchdisplay und ermöglicht das Filtern/Extrahieren einzelner Flugzeuge.
* **Microcontroller Firmware:** [Kurz beschreiben, z.B. C++ / Arduino], übersetzt die empfangenen Koordinaten (Längen-/Breitengrad) in LED-Blinkmuster und synchronisiert diese mit den Interrupts des Magnetsensors.

---

## 4. Datenfluss (Step-by-Step)
1. **Signalempfang:** HackRF empfängt das ADS-B Signal eines Flugzeugs.
2. **Dekodierung:** `dump1090` auf dem RasPi wandelt das Signal in ein lesbares JSON-Format um.
3. **Verteilung:** Die API auf dem RasPi sendet das JSON an das Touchdisplay und parallel über WiFi an den Microcontroller des Holo Globe.
4. **Mapping:** Der Microcontroller rechnet die GPS-Koordinaten auf die LED-Matrix um.
5. **Visualisierung:** Sobald der Magnetsensor den Startpunkt der Rotation meldet, blitzt die entsprechende LED am Globus im perfekten Timing auf, um das Flugzeug als Hologramm darzustellen.

---
**Verwandte Wiki-Seiten:**
* [[Hardware: Schaltplan & Pinout]]
* [[Architektur: Schnittstellen]]
* [[SW-Globe: Koordinaten-Mapping]]