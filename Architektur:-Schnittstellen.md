# Recherche & Evaluation: Datenaustausch RasPi 5 ↔ Pico W


---

## 1. Zielsetzung & Kontext
Der Raspberry Pi 5 fungiert als Backend und sammelt die Flugzeugdaten (über `dump1090`). Der Raspberry Pi Pico W steuert den Holo Globe (LEDs & Magnetsensor). Sobald auf dem Touchdisplay am RasPi 5 ein Flugzeug ausgewählt wird, müssen diese Daten drahtlos an den Pico W gesendet werden.

**Anforderungen an die Schnittstelle:**
* **Geringe Latenz:** Die Koordinaten müssen ohne spürbare Verzögerung auf dem Globus erscheinen.
* **Mechanische Unabhängigkeit:** Das Übertragungsmedium darf die dauerhafte Rotation des Globus nicht behindern.
* **Geringer Overhead:** Das Protokoll darf den Pico W nicht bei der zeitkritischen LED-Ansteuerung blockieren.

---

## 2. Entscheidung für das physikalische Medium (WLAN)

Bevor das Softwareprotokoll definiert wird, muss die physikalische Übertragung geklärt werden. Wir haben uns für **WLAN (Wi-Fi)** entschieden.

### Begründung (Rationale)
1. **Drahtlos vs. Kabelgebunden:** Da der Holo Globe rotiert, ist eine kabelgebundene Datenübertragung (z. B. I2C, SPI oder UART) vom stationären RasPi zum rotierenden Microcontroller mechanisch extrem fehleranfällig. Zwar lässt sich die reine Stromversorgung noch über einfache mechanische Schleifringe lösen, hochfrequente Datensignale würden darüber aber stark durch elektrisches Rauschen (Noise) und Kontaktabbrüche gestört. Eine Funkverbindung ist zwingend erforderlich.
2. **WLAN vs. Bluetooth (BLE):** Sowohl der RasPi 5 als auch der Pico W haben WLAN und Bluetooth on-board. Wir wählen WLAN, da es für unsere JSON-Payloads eine deutlich höhere Bandbreite bietet und sich (anders als BLE-Characteristics) nahtlos in herkömmliche IP-basierte Netzwerk-Stacks (wie UDP/TCP) integrieren lässt. 
3. **Netzwerk-Architektur (Autarkie):** Um nicht von der Latenz oder Firewall des Uni-WLANs abhängig zu sein, wird der Raspberry Pi 5 als eigener lokaler Access Point (Hotspot) konfiguriert. Der Pico W verbindet sich direkt mit diesem Netzwerk. Das garantiert ein komplett autarkes System mit minimalen und vorhersagbaren Latenzzeiten.

---

## 3. Recherche: Mögliche Netzwerkprotokolle

| Protokoll | Typ | Vorteile | Nachteile |
| :--- | :--- | :--- | :--- |
| **UDP** | Verbindungslos | Extrem schnell, minimaler Overhead. | Keine Ankunftgarantie (Paketverlust möglich). |
| **TCP Sockets** | Verbindungsorientiert | Zuverlässig, Pakete kommen garantiert an. | Mehr Overhead, Reconnect-Logik bei WLAN-Abbruch nötig. |
| **MQTT** | Pub/Sub | Sehr sauber, Industriestandard für IoT. | Benötigt zusätzlichen Broker (Mosquitto) auf dem RasPi. |
| **HTTP/REST** | Request-Response | Sehr einfach zu testen. | Hoher Overhead durch Header, ungeeignet für Echtzeit auf MCUs. |

---

## 4. Evaluation & Vergleichsmatrix (Software)

* **Geschwindigkeit:** UDP > TCP > MQTT > HTTP
* **Zuverlässigkeit:** TCP = MQTT > HTTP > UDP
* **Ressourceneffizienz (Pico):** UDP > TCP > MQTT > HTTP

---

## 5. Fazit
Wir entscheiden uns für die Kombination aus **autarkem WLAN** und dem **UDP-Protokoll**. Da wir die Flugzeugdaten in kurzen Intervallen senden, ist ein einzelner Paketverlust verschmerzbar, da das nächste Update sofort folgt. Die geringe Latenz von UDP im lokalen RasPi-Hotspot und der minimale Rechenaufwand auf dem Pico W sind für die flüssige Darstellung auf dem rotierenden Globus ideal.

---

## 6. Spezifikation des Datenformats (JSON)

Um eine strukturierte und zukunftssichere Übertragung zu gewährleisten, werden die Daten als kompaktes JSON-Objekt über den UDP-Socket versendet.

### Beispiel-Payload
```json
{
  "hex": "4B1902",
  "flight": "DLH123 ",
  "lat": 51.2345,
  "lon": 6.7890,
  "alt": 35000
}
```

### Feldbeschreibung
* `hex`: Eindeutige ICAO-Kennung des Flugzeugs.
* `flight`: Rufzeichen (Callsign).
* `lat` / `lon`: Geografische Koordinaten (Basis für das Mapping auf die Kugel).
* `alt`: Flughöhe in Fuß (optional für farbliche Codierung).

### Design-Rationale
1. **Interoperabilität:** Da `dump1090` intern mit JSON arbeitet, muss das RasPi-Backend die Daten nur filtern und nicht aufwendig umwandeln.
2. **Erweiterbarkeit:** Neue Parameter (z.B. Kurs oder Geschwindigkeit) können hinzugefügt werden, ohne den Parser auf dem Pico komplett neu schreiben zu müssen.
3. **Debugging:** JSON-Pakete sind menschenlesbar, was die Fehlersuche im WLAN (z.B. via Wireshark) massiv erleichtert.

---
