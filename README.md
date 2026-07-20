# Inki – E-Paper Wetter- & Bus-Display

Ein stromsparendes 4.2″-E-Paper-Display auf Basis eines **ESP32-C3** und **ESPHome**.
Es zeigt das aktuelle Wetter, Regenwahrscheinlichkeit, Wind, die nächsten
Busabfahrten und eine 4-Tage-Vorhersage – und schläft die meiste Zeit, damit der
Akku lange hält (min. 2 Monate) . Aufgeweckt wird es stündlich, per Bewegungsmelder oder per Taster.

> ⚠️ **Wichtigste Voraussetzung:** Inki holt **alle** Daten aus **Home Assistant**.
> Ohne eine laufende HA-Instanz mit den passenden Sensoren bleibt das Display leer.
> Das Wetter kommt von der **SRF Meteo API** (kostenloser Schlüssel nötig, Schweiz),
> die Busse von `transport.opendata.ch`. Einrichtung: **[home-assistant.md](home-assistant.md)**.

![Foto des fertigen Geräts](bilder/inki-fertig.jpg)
<!-- TODO: echtes Foto des gedruckten & zusammengebauten Geräts einfügen.
     MakerWorld verlangt seit Feb 2026 mindestens ein echtes Foto in der Galerie. -->

---

## Funktionen

- Aktuelles Wetter mit grossem Symbol, Temperatur, Tages-Hoch/Tief
- Regenwahrscheinlichkeit und Windgeschwindigkeit
- Vorschau in +4 h und +8 h (Symbol, Temperatur, Regen-Balken)
- 4-Tage-Vorhersage mit Wochentag, Symbol, Hoch/Tief
- Nächste 3 Busabfahrten
- Deep Sleep: Aufwachen stündlich, per PIR-Bewegung oder Taster
- „Wartungsmodus" per Home-Assistant-Schalter (hält das Gerät wach, z. B. zum Debuggen)

---

## Stückliste (BOM)

| # | Bauteil | Menge | Hinweis |
|---|---------|-------|---------|
| 1 | ESP32-C3 Board (z. B. DevKitM-1 oder Super Mini) | 1 | In der Firmware als `esp32-c3-devkitm-1` gesetzt |
| 2 | E-Paper-Display 4.2″, 400×300, SPI | 1 | Modell **GDEY042T81** (Good Display / Waveshare 4.2) |
| 3 | PIR-Bewegungssensor (3.3 V-tauglich) | 1 | Weckt das Display bei Bewegung |
| 4 | Taster (Momentary) | 1 | „Refresh"-Taste |
| 5 | Stromversorgung | 1 | *[Bitte ergänzen: z. B. LiPo/Li-Ion + Lademodul, oder dauerhaft USB-C]* |
| 6 | Dünner Schaltdraht / Dupont-Kabel | – | zum Verbinden |
| 7 | Gedrucktes Gehäuse (siehe 3D-Dateien) | 1 | Front + Rückteil |
| 8 | Schrauben / Magnete fürs Gehäuse | – | *[Bitte ergänzen: Grösse/Anzahl]* |

> Externe Widerstände sind nicht nötig: der Taster nutzt den internen Pull-up des ESP.

---

## Verdrahtung

Alle Pins beziehen sich auf den ESP32-C3. Verbinde zusätzlich **VCC → 3V3** und
**GND → GND** für Display und PIR.

| Signal | Bauteil-Pin | ESP32-C3 |
|--------|-------------|----------|
| E-Paper **CLK / SCK** | CLK | GPIO4 |
| E-Paper **DIN / MOSI** | DIN | GPIO5 |
| E-Paper **CS** | CS | GPIO8 |
| E-Paper **DC** | DC | GPIO9 |
| E-Paper **RST** | RST | GPIO10 |
| E-Paper **BUSY** | BUSY | GPIO3 |
| PIR **OUT** | OUT | GPIO1 |
| Taster | ein Bein | GPIO2 |
| Taster | anderes Bein | GND |

> Der Taster schaltet gegen **GND** (aktiv LOW, interner Pull-up). Beim PIR unbedingt
> ein 3.3-V-taugliches Modell verwenden – die Datenleitung geht direkt an GPIO1.

---

## Software & Flashen

Voraussetzung: **ESPHome** (z. B. als Home-Assistant-Add-on oder als CLI).

1. Repo herunterladen. In den Ordner gehören **neben** `inki-display.yaml`:
   - der Ordner `weather_icons/` (die Wetter-Symbole, `1.png` … `30.png` und `-1.png` … `-30.png`)
   - die Schriften `Roboto-Bold.ttf`, `roboto.ttf`, `materialdesignicons-webfont.ttf`
2. `secrets.yaml.example` nach `secrets.yaml` kopieren und ausfüllen
   (WLAN + **neu erzeugte** Keys/Passwörter – siehe Kommentare in der Datei).
3. In `inki-display.yaml` die `entity_id:`-Werte an deine eigenen HA-Sensoren
   anpassen (oder deine HA-Entities genau so benennen). Siehe **[home-assistant.md](home-assistant.md)**.
4. Erstes Flashen **per USB-Kabel**:
   ```
   esphome run inki-display.yaml
   ```
   Danach laufen Updates drahtlos (OTA).
5. Das Gerät in Home Assistant übernehmen (wird als ESPHome-Gerät erkannt) und
   den API-Key bestätigen.

---

## 3D-Druck & Zusammenbau

**Druckeinstellungen** *[Bitte ergänzen]*
- Material: *[z. B. PLA / PETG]*
- Schichthöhe: *[z. B. 0.2 mm]*
- Infill / Supports: *[…]*
- Teile: Front, Rückteil *[Namen/Anzahl ergänzen]*

**Zusammenbau (Kurzfassung)**
1. Display in die Front einsetzen.
2. ESP32-C3 und PIR platzieren, Taster einsetzen.
3. Verkabeln (siehe Tabelle oben).
4. Stromversorgung anschliessen.
5. Rückteil verschrauben / mit Magneten schliessen.

*[Hier gehören ein paar Fotos der einzelnen Schritte rein – die sind für Nachbauer Gold wert.]*

---

## Anpassen

- **Wetter-Symbole:** Der Wettercode ist eine Ganzzahl. Positiv = Tag, negativ = Nacht;
  der Betrag (1–30) wählt die Datei `weather_icons/<code>.png`. Eigene Symbole? Einfach
  die PNGs ersetzen (gleiche Nummerierung beibehalten).
- **Buszeiten:** Drei Sensoren mit der Abfahrtszeit als `HH:MM`. Quelle und Haltestelle
  richtest du in Home Assistant ein (siehe home-assistant.md).
- **Schlafverhalten:** Im Abschnitt `script: go_to_sleep` der YAML. Standard: schlafen
  bis zur nächsten vollen Stunde; nach PIR-Auslösung 15 Minuten Ruhe.

---

## Lizenz

*[Bitte wählen, z. B. eine Creative-Commons-Variante wie CC BY-NC-SA 4.0.]*
Bitte beachte, dass die Schriften (Roboto, Material Design Icons) und die
Wetter-Symbole eigene Lizenzen haben – vor der Weitergabe kurz prüfen.

## Credits

Firmware, Elektronik und Gehäuse: **[Dein Name / MakerWorld-Handle]**
Basiert auf [ESPHome](https://esphome.io).
