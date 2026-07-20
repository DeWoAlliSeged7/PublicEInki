# Home Assistant – Wetter- & Bus-Daten einrichten

Inki zeigt selbst **keine** Daten an – es spiegelt nur, was Home Assistant liefert.
Die fertige Konfiguration liegt in **[home-assistant/inki-weather-bus.yaml](home-assistant/inki-weather-bus.yaml)**.
Diese Seite erklärt, was sie tut und was du für deinen Standort anpassen musst.

**Datenquellen**
- **Wetter:** SRF Meteo API v2 (SRG SSR) – liefert Stunden- und Tagesprognosen für Schweizer Standorte
- **Bus:** `transport.opendata.ch` (offizieller Schweizer Fahrplan) – keine Anmeldung nötig

> 🇨🇭 **Beides ist Schweiz-spezifisch.** Ausserhalb der Schweiz brauchst du andere
> Quellen (siehe Abschnitt „Nicht in der Schweiz?" unten).

---

## 1. SRF-Meteo-Zugang holen (nötig fürs Wetter)

Die SRF-API braucht einen eigenen Schlüssel:

1. Auf **https://developer.srgssr.ch** registrieren bzw. einloggen.
2. Unter **Apps → „ADD APP"** eine App anlegen (Name egal, z. B. „Inki").
3. Als **Product** ein **SRF-Meteo-Produkt** wählen, z. B. `SRF-MeteoProductFreemium`.
4. In der App unter **Credentials** den **Consumer Key** und das **Consumer Secret** kopieren.
5. Daraus den Basic-Auth-Wert bilden: `Consumer Key` + `:` + `Consumer Secret`
   zusammensetzen und **Base64**-codieren. Das Ergebnis ist dein `Basic …`-Wert.

   Unter Linux/macOS z. B.:
   ```
   echo -n 'CONSUMER_KEY:CONSUMER_SECRET' | base64
   ```

> ⚠️ **Freemium ist limitiert:** nur **ein Standort** und **begrenzte Abrufe pro Tag**.
> Die mitgelieferte Automation erneuert den Token alle 30 min (≈ 48 Abrufe/Tag).
> Prüfe das aktuelle Limit auf dem Portal – falls du anstösst, stell die Automation
> in `inki-weather-bus.yaml` seltener (z. B. stündlich) oder nimm ein grösseres Paket.

---

## 2. Wie das Wetter technisch läuft

SRF-Tokens laufen ab, deshalb dieser Ablauf (steckt fertig in der Config):

1. Der REST-Wettersensor hat `scan_interval` ~1 Jahr – ruft also **nie** von selbst ab.
2. Eine Automation (`SRF Wetter & Token Update`) läuft alle 30 min + beim HA-Start:
   holt per `srf_meteo_login` einen frischen Token, legt ihn in
   `input_text.srf_meteo_token` ab, wartet 3 s und stösst dann den Wetter-Abruf an
   (`homeassistant.update_entity`).
3. Der Wettersensor liest den Token aus dem `input_text` und ruft die API mit
   `Bearer <token>` ab. Alle Wetter-Werte hängen an **einem** Abruf – ein
   `update_entity` auf irgendeinen davon aktualisiert den ganzen Block.

Zum Testen gibt es die optionale Automation **„SRF API Debugger"**: manuell
auslösen, sie zeigt Login-Status und die API-Antwort als Benachrichtigung.

---

## 3. Einbauen

1. In `configuration.yaml` Packages aktivieren (falls noch nicht):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. `inki-weather-bus.yaml` als **`packages/inki.yaml`** ablegen.
3. In HAs **eigener** `secrets.yaml` (nicht die der Firmware!) ergänzen:
   ```yaml
   srf_meteo_basic_auth: "Basic DEIN_BASE64_WERT_AUS_SCHRITT_1"
   ```
4. Home Assistant neu starten.

---

## 4. Was du für deinen Standort anpasst

In `inki-weather-bus.yaml`:

| Was | Wo | Beispiel → dein Wert |
|-----|----|--------------------|
| **Koordinaten** (Wetter) | im `rest`-Wettersensor **und** im Test-Command | `47.4106,9.3322` → deine Lat,Lon |
| **Haltestelle** (Bus) | in der Bus-`resource`-URL, URL-codiert | `St.%20Gallen,%20Hinterberg` → deine Station |

Die Haltestelle kannst du vorher im Browser testen, z. B.
`http://transport.opendata.ch/v1/stationboard?station=Bern&limit=3`.

---

## 5. Der Wetter-„Code" (warum die Icons ohne Umbauen passen)

Das Display wählt Symbole über eine Ganzzahl aus `symbol_code` der SRF-API.
**Genau daher stammt deine Icon-Nummerierung** – positiv = Tag, negativ = Nacht,
Betrag 1–30 → `weather_icons/<code>.png`. Solange du SRF Meteo nutzt, musst du
**nichts umrechnen**: Der Code kommt direkt aus der API und passt zu den PNGs.
Unbekannt/kein Wert → Fallback auf Code `1`.

---

## 6. Die Entities, die die Firmware erwartet

Die Config erzeugt genau diese Entity-IDs (die Firmware referenziert sie so):

| Bereich | Entity-IDs |
|---------|-----------|
| Aktuell | `sensor.wetter_aktuell_temperatur`, `…_windgeschwindigkeit`, `…_regenwahrscheinlichkeit`, `…_code` |
| Heute | `sensor.wetter_vorhersage_tag_0_temp_max` / `…_min` |
| +4h / +8h | `sensor.wetter_vorhersage_4h_temp` / `…_code` / `…_regenwahrscheinlichkeit` (analog `8h`) |
| Tag 1–4 | `sensor.wetter_vorhersage_tag_1_temp_max` / `…_min` / `…_code` (analog Tag 2–4) |
| Bus | `sensor.bus_1_minuten`, `sensor.bus_2_minuten`, `sensor.bus_3_minuten` |
| Steuerung | `input_boolean.eink_wartungsmodus` (Wartungsmodus – hält das Display wach) |

> **Bus-Wert:** Trotz Name „…_minuten" ist der Zustand die **Abfahrtszeit als `HH:MM`**
> (z. B. `14:37`), nicht die Restminuten. Das Display zeigt sie so an.
>
> **Achtung Namensgleichheit:** Ein frisches HA-Setup erzeugt `sensor.bus_1_minuten`
> **ohne** Zusatz. Falls bei dir schon Bus-Sensoren existierten, hängt HA `_2` an
> (`sensor.bus_1_minuten_2`). Prüfe unter *Entwicklerwerkzeuge → Zustände* deinen
> echten Namen und passe ihn ggf. in der Firmware an.

Den Wartungsmodus-Schalter anlegen (unter *Einstellungen → Geräte & Dienste →
Hilfsmittel*, oder in der Config):
```yaml
input_boolean:
  eink_wartungsmodus:
    name: Inki Wartungsmodus
    icon: mdi:wrench
```

Die Uhrzeit kommt automatisch über die ESPHome-`homeassistant`-Zeitquelle.

---

## Nicht in der Schweiz?

Dann brauchst du Ersatz für beide Quellen:
- **Wetter:** eine andere Integration (z. B. Open-Meteo, das WMO-Codes liefert).
  Weil deren Codes **nicht** dem SRF-Schema entsprechen, musst du entweder die
  Icon-Dateien passend umbenennen oder ein Template bauen, das den fremden Code auf
  deine 1–30/Negativ-Nummerierung mappt.
- **Bus/ÖV:** eine lokale Fahrplan-Quelle; wichtig ist nur, dass am Ende drei
  Sensoren mit der Abfahrtszeit als kurze Zeichenkette herauskommen.
