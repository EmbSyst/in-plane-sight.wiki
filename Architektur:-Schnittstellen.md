# Recherche & Evaluation: Datenaustausch RasPi 5 ↔ Pico W


---

## 1. Zielsetzung & Kontext
Der Raspberry Pi 5 fungiert als Backend und sammelt die Flugzeugdaten (über `dump1090`). Der Raspberry Pi Pico W steuert den Holo Globe (LEDs & Magnetsensor). Sobald auf dem Touchdisplay am RasPi 5 ein Flugzeug ausgewählt wird (oder sich dessen Koordinaten aktualisieren), müssen diese Daten drahtlos (WLAN) an den Pico W gesendet werden.

**Anforderungen an die Schnittstelle:**
* **Geringe Latenz:** Die Koordinaten müssen schnell auf dem Globus aufblitzen.
* **Geringer Overhead:** Der Pico W hat begrenzte Ressourcen und muss primär das exakte Timing der LEDs (Interrupts vom Magnetsensor) berechnen. Das Netzwerkprotokoll darf ihn nicht blockieren.
* **Einseitig vs. Bidirektional:** Primär fließen die Daten in eine Richtung (RasPi 5 $\rightarrow$ Pico W). Eventuell braucht der RasPi 5 nur ein "Ack" (Bestätigung), dass der Pico W bereit ist.

---

## 2. Recherche: Mögliche Protokolle (Übertragungsarten)

### A. UDP (User Datagram Protocol)
Verbindungsloses Netzwerkprotokoll. Der RasPi 5 schickt Datenpakete einfach "blind" an die IP-Adresse des Pico W.
* **Pro:** Extrem schnell, minimaler Overhead, blockiert den Pico W kaum.
* **Contra:** Keine Garantie, dass die Pakete ankommen (Fire-and-Forget). Keine automatische Sortierung bei Netzwerkverzögerungen.

### B. TCP Sockets (Transmission Control Protocol)
Verbindungsorientiertes Protokoll. RasPi 5 und Pico W bauen eine feste Verbindung auf und halten diese offen.
* **Pro:** Garantiert, dass die Daten ankommen und zwar in der richtigen Reihenfolge.
* **Contra:** Etwas mehr Overhead beim Verbindungsaufbau. Wenn die WLAN-Verbindung kurz abbricht, muss die Socket-Verbindung im Code aufwendig neu aufgebaut werden.

### C. MQTT (Message Queuing Telemetry Transport)
Ein leichtgewichtiges Pub/Sub-Protokoll, der Standard im IoT-Bereich.
* **Pro:** Sehr sauber strukturiert. Der Pico W "abonniert" einfach ein Topic (z.B. `hologlobe/coordinates`). Verbindungsabbrüche werden vom Protokoll automatisch gemanagt.
* **Contra:** Benötigt einen sogenannten "Broker" (z.B. Eclipse Mosquitto), der zusätzlich auf dem RasPi 5 installiert und konfiguriert werden muss.

### D. HTTP / REST API
Der RasPi 5 sendet klassische HTTP POST Requests an einen kleinen Webserver, der auf dem Pico W läuft.
* **Pro:** Sehr einfach zu implementieren, da Web-Technologien bekannt sind.
* **Contra:** Katastrophal hoher Overhead für Microcontroller. Das Parsen von HTTP-Headern verschwendet unnötig Rechenzeit, die der Pico W für das LED-Timing braucht.

### E. WebSockets
Ermöglicht eine bidirektionale Echtzeitverbindung über HTTP, die nach dem Handshake offen bleibt.
* **Pro:** Echtzeitfähig, geringer Overhead nach dem Start.
* **Contra:** Komplexer auf dem Pico W in C/C++ oder MicroPython zu implementieren als pure TCP/UDP-Sockets.

---

## 3. Evaluation & Vergleichsmatrix

| Kriterium | UDP | TCP | MQTT | HTTP |
| :--- | :--- | :--- | :--- | :--- |
| **Latenz (Geschwindigkeit)** | Sehr niedrig | Niedrig | Niedrig | Hoch |
| **Overhead für Pico W** | Minimal | Moderat | Moderat | Hoch |
| **Zuverlässigkeit (Zustellung)** | Keine Garantie | Garantiert | Garantiert | Garantiert |
| **Implementierungsaufwand** | Sehr einfach | Mittel | Broker nötig | Einfach |

---

## 4. Fazit 

Für die Ansteuerung von Echtzeit-Visualisierungen (wie LEDs) ist in den meisten Fällen **UDP die beste Wahl**. 
* **Begründung:** Wenn ein Koordinaten-Paket im WLAN verloren geht, ist das für unser System meistens nicht schlimm, da beim nächsten Zyklus (bzw. in der nächsten Sekunde) ohnehin das nächste, aktualisierte Datenpaket vom RasPi 5 kommt. Die extreme Geschwindigkeit von UDP und der geringe Parsing-Aufwand für den Pico W (der seine volle Rechenleistung für das LED-Multiplexing und den Magnetsensor braucht) überwiegen den Nachteil der fehlenden Zustellungsgarantie.

**Alternative bei Problemen:** Sollte sich UDP als zu unzuverlässig herausstellen (z.B. weil der Globus nur einmalig getriggert wird und dann ewig das gleiche Flugzeug anzeigt), ist ein Wechsel auf einfache **TCP Sockets** der logische nächste Schritt.

---

