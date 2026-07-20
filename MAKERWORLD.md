# MakerWorld-Listing „Inki"

Unten steht ein fertiger **Beschreibungstext** (einfach in die MakerWorld-Beschreibung
kopieren) und darunter eine **Checkliste** für alles, was MakerWorld sonst noch braucht.

---

## ✂️ Beschreibungstext (kopieren)

### Inki – E-Paper Wetter- & Bus-Display

Ein selbstgebautes 4.2″-E-Paper-Display, das dir auf einen Blick zeigt, was zählt:
aktuelles Wetter, Regenwahrscheinlichkeit, Wind, die nächsten Busabfahrten und eine
4-Tage-Vorhersage. Dank E-Paper und Deep Sleep braucht es kaum Strom – das Bild bleibt
stehen, auch wenn der Chip schläft. Aufgeweckt wird es stündlich, per Bewegungsmelder
oder per Taster.

**Das kann Inki**
- Aktuelles Wetter mit grossem Symbol, Temperatur und Tages-Hoch/Tief
- Regenwahrscheinlichkeit und Wind
- Vorschau in +4 h und +8 h (Symbol, Temperatur, Regen-Balken)
- 4-Tage-Vorhersage
- Die nächsten 3 Busabfahrten
- Sehr stromsparend dank E-Paper + Deep Sleep

**⚠️ Wichtig vor dem Nachbauen**
Inki ist kein eigenständiges Wettergerät – es zeigt Daten aus **Home Assistant** an.
Du brauchst also eine laufende Home-Assistant-Instanz mit ein paar Sensoren. Das Wetter
kommt von der **SRF Meteo API** (kostenloser API-Schlüssel nötig – aktuell nur sinnvoll
in der **Schweiz**), die Busabfahrten von `transport.opendata.ch`. Wie du alles
einrichtest, steht ausführlich in der Anleitung. Ohne Home Assistant bleibt das Display leer.

**Das brauchst du**
- ESP32-C3 Board
- E-Paper-Display 4.2″ (400×300, Modell GDEY042T81)
- PIR-Bewegungssensor + Taster
- Stromversorgung *(siehe Anleitung)*
- das gedruckte Gehäuse (Dateien hier)

**So läuft der Nachbau**
1. Gehäuse drucken
2. Elektronik verkabeln (Pin-Tabelle in der Anleitung)
3. Firmware mit ESPHome flashen
4. Home-Assistant-Sensoren einrichten
5. Zusammenbauen – fertig

📦 **Firmware, Verdrahtung & komplette Anleitung:** [GitHub-Link hier einfügen]

Viel Spass beim Nachbauen! Über Fotos eurer Ergebnisse und ein „Boost" freue ich mich. 🙂

*Lizenz: [z. B. CC BY-NC-SA 4.0 – bitte wählen]*

---

## ✅ MakerWorld-Checkliste (nicht mit hochladen)

**Dateien**
- [ ] Gehäuse als `.3mf` (bevorzugt, mit Druckprofil) oder `.stl`
- [ ] Print-tested: mindestens einmal selbst gedruckt
- [ ] Firmware/Code **nicht** hier, sondern als GitHub-Repo verlinken
      (MakerWorld ist für 3D-Modelle, nicht für Code gedacht)

**Bilder**
- [ ] **Mindestens ein echtes Foto** des gedruckten/gebauten Geräts als Titelbild
      (Pflicht seit Feb 2026 – reine Renders schränken die Sichtbarkeit ein)
- [ ] Ein paar Aufbau-/Detailfotos

**Beim Upload ausfüllen**
- [ ] Upload-Typ **„Original"** wählen (es ist dein eigenes Design)
- [ ] **BOM (Stückliste)** ausfüllen – Elektronik ist erlaubt und kann verlinkt werden
- [ ] Druckprofil/Einstellungen angeben (Material, Schichthöhe, Supports)
- [ ] **Lizenz** wählen (z. B. eine Creative-Commons-Variante)
- [ ] Passende Tags: `esphome`, `esp32`, `eink`, `weather`, `homeassistant`, `smart home`

**Lizenz-Kleingedrucktes**
- [ ] Schriften (Roboto, Material Design Icons) und Wetter-Symbole: deren Lizenzen
      erlauben Weitergabe? Kurz prüfen, bevor du sie ins Repo legst.

**Vor dem Absenden**
- [ ] `secrets.yaml` ist **nicht** im Repo (nur `secrets.yaml.example`)
- [ ] In der Firmware stehen keine echten Keys/Passwörter mehr
- [ ] In der **HA-Config** steht kein echtes SRF-Credential mehr
      (das `Basic …` = dein API-Key+Secret → gehört in HAs `secrets.yaml`)
- [ ] Für dein eigenes Gerät neue Keys erzeugt (die alten waren kurz „draussen")
