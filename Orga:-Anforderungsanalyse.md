# Anforderungsanalyse (Requirements)

**Status:** 🟡 In Bearbeitung (Draft)  
**Zuletzt aktualisiert:** [Datum einfügen]  
**Verantwortlich:** [Name einfügen]

---

## 1. Einleitung
Dieses Dokument definiert die funktionalen und nicht-funktionalen Anforderungen für das Projekt "SDR Holo Globe". Die Priorisierung erfolgt nach der MoSCoW-Methode (Must, Should, Could, Won't have).

---

## 2. Funktionale Anforderungen
*Das System muss folgende Funktionen aktiv ausführen können:*

| ID | Titel | Beschreibung | Prio |
| :--- | :--- | :--- | :---: |
| **FA-01** | **Signalempfang** | Das System muss ADS-B Signale von Flugzeugen auf 1090 MHz über den HackRF One empfangen. | Must |
| **FA-02** | **Signaldekodierung** | Die Rohsignale müssen mittels `dump1090` auf dem Raspberry Pi dekodiert und als JSON bereitgestellt werden. | Must |
| **FA-03** | **2D-Visualisierung** | Flugzeuge müssen auf dem angeschlossenen Touchdisplay in einem Frontend (Karte) visualisiert werden. | Must |
| **FA-04** | **Flugzeug-Selektion** | Nutzer müssen über das Touchdisplay ein spezifisches Flugzeug auswählen/extrahieren können. | Must |
| **FA-05** | **Datenübertragung** | Der RasPi muss die Koordinaten des selektierten Flugzeugs (oder aller) drahtlos an den Holo Globe senden. | Must |
| **FA-06** | **Globus-Kalibrierung** | Der Microcontroller muss über den Magnetsensor den Nullpunkt (Start der Rotation) bei jeder Umdrehung erkennen. | Must |
| **FA-07** | **Holo-Visualisierung** | Die LEDs müssen basierend auf den empfangenen GPS-Koordinaten passend zur Rotation aufblitzen (Hologramm-Effekt). | Must |
| **FA-08** | **Weltkarten-Darstellung** | Der Globus soll eine statische Weltkarte über die LEDs zeichnen. | Should |
| **FA-09** | **Zoom-Funktion** | Durch Klick auf das Display soll auf dem Globus in eine Region hineingezoomt werden können (höherer Detailgrad). | Should |
| **FA-10** | **Daten-Erweiterung** | Das System nutzt zusätzlich Daten von flugradar24, um Flugzeuge anzuzeigen, die außerhalb der eigenen SDR-Reichweite liegen. | Could |
| **FA-11** | **Pointer-Funktion** | Darstellung eines Pointers auf dem Globus. | Could |

---

## 3. Nicht-Funktionale Anforderungen
*Wie gut / unter welchen Bedingungen muss das System funktionieren?*

| ID | Titel | Beschreibung | Prio |
| :--- | :--- | :--- | :---: |
| **NFA-01** | **Echtzeitfähigkeit** | Die Latenz zwischen dem Empfang eines ADS-B Signals und der Darstellung auf dem Globus darf maximal [X] Sekunden betragen. | Must |
| **NFA-02** | **Rotations-Stabilität** | Die LED-Berechnung muss schnell genug sein, um bei einer Drehzahl von [X] U/min ein flimmerfreies Bild zu erzeugen. | Must |
| **NFA-03** | **Elektrische Sicherheit** | Die Stromversorgung (Netzteil + Kondensatoren) muss Spannungsspitzen beim gleichzeitigen Aufleuchten vieler LEDs abfangen, ohne dass der Microcontroller neustartet. | Must |
| **NFA-04** | **Usability (Touch)** | Das Touch-Interface muss ohne Vorwissen intuitiv bedienbar sein (Nachweis durch Nutzer-Tests in Woche 5). | Should |

---

## 4. System- und Hardware-Anforderungen
*Vorgegebene Rahmenbedingungen für die Umsetzung:*

* **Hardware-Basis:** Raspberry Pi [Version] und HackRF One.
* **Microcontroller:** ESP32 / Arduino [Typ eintragen] mit WiFi-Fähigkeit.
* **Schnittstellen:** Lokales WLAN zur Kommunikation zwischen RasPi und Globus; I2C/SPI für Hardware-Module.
* **Mechanik:** Der mechanische Aufbau des Globus muss eine dauerhafte, störungsfreie Rotation erlauben (Schleifringe für Stromversorgung).

---

## 5. Rahmenbedingungen (Constraints)
* **Zeitrahmen:** Das Projekt muss innerhalb von exakt 12 Wochen (Ende: [Datum]) funktionsfähig und dokumentiert sein.
* **Budget:** Die Materialkosten (Upgrade-Teile für den Globus) dürfen [X] Euro nicht überschreiten.
* **Team:** Die Arbeitslast ist so aufzuteilen, dass sie für ein 4-köpfiges studentisches Team realistisch umsetzbar ist.