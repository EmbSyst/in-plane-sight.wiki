# Systemarchitektur: Gesamtsystem

**Status:** 🟡 In Bearbeitung (Draft)  
**Zuletzt aktualisiert:** [Datum einfügen]  
**Verantwortlich:** [Name einfügen]

---

## 1. High-Level Übersicht
Dieses Dokument beschreibt die Architektur des "SDR Holo Globe"-Projekts. Das System besteht aus zwei Hauptkomponenten: Der Empfangs- und Verarbeitungseinheit (Raspberry Pi + HackRF) und der Visualisierungseinheit (Holo Globe + Microcontroller).

### Architektur-Diagramm
*(Hinweis: Dieses Diagramm wird von GitHub automatisch gerendert)*

```mermaid
flowchart TD
    subgraph Empfangseinheit [SDR & RasPi]
        A[HackRF One] -->|RF Signale / USB| B(Raspberry Pi)
        B -->|Dekodierung| C[dump1090]
        C -->|JSON| D{Lokaler Webserver / API}
        D -->|HTTP/WebSocket| E[Touchdisplay Frontend]
    end

    subgraph Visualisierung [Holo Globe]
        D -->|WiFi / [Protokoll einfügen]| F(Microcontroller)
        F -->|SPI / Datenleitung| G[LED Streifen]
        H[Magnetsensor] -->|Interrupt / GPIO| F
        I[Stromversorgung / Kondensator] -.-> F
        I -.-> G
    end