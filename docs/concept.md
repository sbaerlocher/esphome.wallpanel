# Home-Panel: Konzept

Eigene, schlanke Oberfläche für ESP32-Touchpanels auf Basis von ESPHome und LVGL. Erstes Gerät ist das Panel im Korridor (Guition JC4880P443, 4,3", 480×800, ESP32-P4 mit ESP32-C6 für WLAN), heute mit EspControl.

## Ziel

- Die Firmware ist eine neutrale Grundlage und kennt keine Anwendungsfälle.
- Helligkeit, Wecken, Seite und Inhalte bietet sie Home Assistant als Schnittstellen an. Das Verhalten (gedimmt, wenn niemand da ist; morgens den Bus zuerst) legen HA-Automationen fest.
- Ein neuer Anwendungsfall ist eine neue dünne Gerätedatei, das Grundpaket bleibt gleich.
- Änderungen gehen per WLAN (OTA). Ein neuer Build pro Layoutänderung ist in Ordnung.

**Nicht-Ziele:** Layout-Editor im Browser, Layout zur Laufzeit, Add-on in HA.

**Anti-Ziele:** eigene C++-Komponente, Logik oder Zeitpläne im Panel, ein Framework, das man wie EspControl oder Tessera mitpflegen muss.

## Wie die bestehenden Lösungen funktionieren

### EspControl (heute installiert)

```
Browser-Editor ──Konfig──▶ Panel-Firmware (C++, ~5 MB Code)
                            │  baut Karten zur Laufzeit
                            ▼
                      Home Assistant (API)
```

Fertiges Produkt. Layout im Browser, ohne Build. Das Aussehen steckt im C++-Code (`button_grid_*.h`), ändern geht nur mit einem Fork.

### Tessera

```
HA-Add-on (Editor) ──Layout per API-Aktion──▶ Panel-Firmware
                                               (YAML + C++-Kern,
                                                baut Kacheln zur Laufzeit)
```

Wie EspControl, nur sitzt der Editor als Add-on in HA. Ebenfalls ein Framework mit eigenem Kern.

### ryanewen/esphome-lvgl

```
common.yaml ─┐
board.yaml  ─┼──▶ ESPHome-Build ──OTA──▶ Panel
ui/layout   ─┤      (fertige Seiten: Wetter, Agenda,
rooms.yaml  ─┘       Kameras, Bildschirmschoner)
```

Reines YAML mit fertig gestalteten Seiten. Die Räume schreibt man selbst. Einzelne Farben und Hilfsfunktionen liegen in `ui.h`.

### agillis/esphome-modular-lvgl-buttons

```
hardware/<board>.yaml ─┐
infrastruktur         ─┼──▶ Build ──OTA──▶ Panel
!include ui/<typ>/... ─┘   (pro Kachel ein include:
                            local, remote, detail)
```

Baukasten: Ein Panel ist eine Liste von `!include`-Kacheln. Am nächsten an unserer Idee, bringt aber viele Kacheltypen mit.

### Vergleich

| | Layout steht in | Logik in | Änderung am Layout | Eigener Code |
|---|---|---|---|---|
| EspControl | Browser, im Panel gespeichert | Panel | ohne Build | gross (C++) |
| Tessera | HA-Add-on | Add-on und Panel | ohne Build | gross (C++) |
| ryanewen | YAML | Panel und HA | Build + OTA | mittel (YAML, etwas C++) |
| agillis | YAML (`!include`) | Panel und HA | Build + OTA | mittel (YAML) |
| **Unser Aufbau** | dünne Gerätedatei | **HA** | Build + OTA | klein (YAML) |

### Warum kein eigener C++-Kern

ESPHome übersetzt YAML ohnehin in C++. Ein LVGL-Button in YAML läuft also gleich schnell wie einer in C++. Ein eigener C++-Kern lohnt sich nur für Layouts zur Laufzeit (EspControl, Tessera) oder für aufwendige Widgets wie Cover-Art und Medienkarten. Beides brauchen wir nicht. Er kostet aber laufend Pflege, weil eigene Komponenten interne ESPHome-APIs nutzen, die sich zwischen Versionen ändern. Wo YAML nicht reicht, etwa bei einer Liste mit variabel vielen Busabfahrten, genügt ein kurzes `lambda` im Baustein, wie es ryanewen mit `ui.h` macht.

## Unser Aufbau

Grundpaket plus dünne Gerätedatei (Variante B).

```
┌──────────── Grundpaket (generisch) ────────────┐
│ board/      Hardware (Display, Touch, WLAN)    │
│ theme       Farben, Schrift, Rundungen         │
│ widgets/    Bedienung + Anzeige (9 Bausteine)│
│ interfaces  Schnittstellen zu HA               │
└───────────────────────┬────────────────────────┘
                        │ packages
┌───────────────────────▼────────────────────────┐
│ devices/korridor.yaml   welche Bausteine wo    │
└───────────────────────┬────────────────────────┘
                        │ Build + OTA
                        ▼
                     Panel ◀──────▶ Home Assistant
```

### Zusammenspiel mit Home Assistant

```
 Home Assistant                         Panel
 ───────────────                        ─────
 Automationen ── light (Helligkeit) ──▶ Hintergrundlicht
              ── select (Seite)     ──▶ aktive Seite
              ── Aktion (wecken)    ──▶ Bildschirm an
 Sensoren     ── Zustand            ──▶ info / tile lesen mit
                                        (homeassistant-Plattform)
 Entitäten    ── Zustand live       ──▶ toggle / dimmer / cover / media
              ◀── Aktion            ──── (toggle, turn_on, stop, play …)
 Skripte      ◀── Aktion auslösen  ──── action
 Automationen ◀── event (Touch)    ──── Berührung, Seitenwechsel
```

Bedienbausteine binden eine Entität, nicht ein Skript. Sie lösen generische HA-Aktionen aus (`homeassistant.toggle`, `light.turn_on`, `cover.*`, `media_player.*`) und zeigen den Zustand live über die `homeassistant`-Plattform von ESPHome (Muster «Remote light button» im LVGL-Cookbook). Keine Logik pro Gerät.

Das Panel zeigt an und meldet. Entschieden wird in HA. Alles läuft lokal über die native ESPHome-API, ohne Internet. Schriften und Icons liegen im Repo statt per `gfonts` oder URL, damit auch der Build nichts aus dem Netz nachlädt ausser der Toolchain.

### Schnittstellen

| Richtung | Schnittstelle | Zweck |
|---|---|---|
| HA → Panel | `light` Hintergrundlicht | Helligkeit, dimmen, aus |
| HA → Panel | `select` Seite | Seite umschalten, z. B. morgens den Bus |
| HA → Panel | Aktion `wake` / `sleep` | Bildschirm wecken oder schlafen legen |
| HA → Panel | Entitäten lesen | Inhalte für `info` und `tile` |
| Panel → HA | Aktion (Skript) | Buttons, z. B. «Alle Lichter aus» |
| Panel → HA | `event` Touch | Präsenz am Gerät, Rückmeldung für Automationen |

Damit Buttons Aktionen in HA auslösen dürfen, muss in der ESPHome-Integration «Allow the device to perform Home Assistant actions» aktiv sein.

### Bausteine

| Baustein | Parameter | Beispiel |
|---|---|---|
| `action` | Label, Icon, Skript oder Szene; ohne Zustand | «Alle Lichter aus» → `script.…` |
| `toggle` | Label, Icon, Entität mit an/aus; `homeassistant.toggle`, Zustand live | Schalter, `input_boolean`, Ventilator |
| `dimmer` | Label, Icon, Licht; Tippen schaltet, lang drücken öffnet Slider; aus = Slider 0 (kein Sprung auf 100 %) | `light.wohnzimmer_wohnzimmer` |
| `cover` | Label, Rollladen; auf · stopp · ab, Position live | Rollläden, `cover.simons_schreibtisch` |
| `media` | Player; Titel, Play/Pause, weiter, Lautstärke live | `media_player.wohnzimmer_wohnzimmer` |
| `info` | Icon, Entität (Text) | nächster Bus aus `sensor.swiss_transport_…` |
| `tile` | Icon, Entität, Einheit | Temperatur, CO2 |
| `clock` | Format | Uhrzeit, Datum |
| `page` | Titel, Liste von Bausteinen | Hauptseite, Ruheansicht |

Jeder Baustein ist eine YAML-Datei, die per `!include` mit `vars` eingebunden wird, wie bei agillis und ryanewen.

### Design

Drei Ebenen, jede mit eigenem Ort. Bausteine enthalten keine Farbwerte, nur Verweise auf Stile.

```
 1 Tokens     substitutions         Farben, Radius, Abstände, Schriftgrössen
      │                             (pro Panel überschreibbar)
      ▼
 2 Stile      style_definitions     card, card_active, title, value, muted …
              + theme: pro Widget   (aus Tokens gebaut)
      │
      ▼
 3 Bausteine  widgets/*.yaml        Aufbau einer Kachel; nur `styles: card`
```

| Ebene | Datei | Anpassen für |
|---|---|---|
| Tokens | `core/theme.yaml`, Override in der Gerätedatei | andere Farben, Rundungen, Grössen pro Panel |
| Stile | `core/theme.yaml` (`style_definitions`, `theme:`) | anderes Aussehen aller Kacheln, z. B. Rahmen statt Fläche |
| Themes | `themes/<name>.yaml` als Alternative zu `core/theme.yaml` | komplett anderer Look, z. B. nach eigener CI |
| Bausteine | `core/widgets/*.yaml` | nur, wenn eine Kachel anders aufgebaut sein soll |

- Hell/Dunkel und Akzentfarbe zur Laufzeit: ESPHome-Aktion `lvgl.style.update` ändert eine Stildefinition ohne Build. Das Panel bietet dafür HA eine Schnittstelle (`select` Theme-Modus), HA entscheidet wann (z. B. nach Sonnenstand).
- Schriften: eine Schriftfamilie als lokale TTF in drei bis vier Grössen, eine zentrale Glyphen-Liste mit Umlauten. Icons: Material Design Icons, nur die verwendeten Glyphen.
- Kontrolle: jede Design-Änderung zuerst in der SDL-Vorschau.

### Ordner

```
esphome.wallpanel/
├── core/
│   ├── board/jc4880p443-v3.yaml
│   ├── board/sdl-480x800.yaml      Vorschau auf dem Rechner
│   ├── theme.yaml                  Tokens + Stile (Standard)
│   ├── fonts/                      lokale TTF, Glyphen-Liste
│   ├── interfaces.yaml
│   └── widgets/  action toggle dimmer cover media · info tile clock page
├── themes/                         optionale Alternativen zu core/theme.yaml
├── extras/                         optional, pro Panel einbinden
│   ├── audio.yaml                  Lautsprecher (ES8311)
│   ├── microphone.yaml             Mikrofon, Sprachassistent
│   └── camera.yaml                 OV02C10, externe Komponente
└── devices/
    ├── korridor.yaml
    └── korridor-preview.yaml       gleiche Seiten, SDL statt Hardware
```

## Erster Anwendungsfall: Korridor

```
Ruhe (gedimmt)          Jemand davor
┌──────────────┐        ┌──────────────┐
│    07:42     │        │ 07:42  ☁ 4°  │
│              │   →    │ 🚌 20 in 3'  │
│ 🚌 20 in 3'  │        │ [Lichter aus]│
│  ☁ 4°        │        │ [Wohnz][Schl]│
└──────────────┘        └──────────────┘
```

Vorhandene HA-Entitäten:

- Präsenz am Display: `binary_sensor.korridor_prasenzsensor_display`
- Raumhelligkeit: `sensor.korridor_prasenzsensor_helligkeit`
- Bus: `sensor.swiss_transport_bern_tiefenau_4a92`, `sensor.tiefenau_connections`
- Wetter: `weather.forecast_home`
- Lichtgruppe: `light.alle_raume`, dazu Szenen pro Raum

Das Verhalten (dimmen, wecken, Seite je nach Tageszeit) entsteht als HA-Automationen, nicht in der Firmware.

## Entscheide

- Hardware: Revision `guition-esp32-p4-jc4880p443-v3` (laut Simon).
- Audio (ES8311) und Mikrofon sind optionale Zusatzpakete wie die Kamera, nicht Teil des Kerns. Ein Panel bindet sie nur ein, wenn es sie braucht.
- Kamera: Das Board trägt eine OV02C10 an MIPI-CSI (Tessera-Doku `docs/JC4880P443.md`). ESPHome hat seit PR #19480 (gemergt 26.11.2026) die Komponente `mipi_csi`, die OV02C10 steht aber nicht in ihrer Sensorliste (`sensors.py`, Stand `dev`). Kamera daher nur über eine externe Komponente (z. B. `sullb/esphome-p4-csi-camera`), als optionales Paket ausserhalb des Kerns, bis ESPHome den Sensor nativ kann.
- Bus: Das Panel liest das Attribut `departures` von `sensor.swiss_transport_bern_tiefenau_4a92` direkt; keine Anpassung in HA nötig, solange das Parsen im Baustein mit einem kurzen `lambda` klappt.

- SDL-Vorschau von Anfang an: `core/board/sdl-480x800.yaml` ersetzt die Hardware, `devices/korridor-preview.yaml` bindet dieselbe Gerätedatei ein. Layout, Farben und Umlaute werden zuerst im Fenster auf dem Rechner geprüft, danach Build und OTA aufs Panel.
- Verbindungs-Screen: Vollbild auf dem LVGL-`top_layer` (`core/status.yaml`) statt eigener Seite, damit er nicht im Select «Seite» erscheint und beim Start wie bei späterem Verlust von WLAN oder HA-API dieselbe Logik greift. Ohne WLAN nur Status-Text, kein Hotspot.
- Design: Standard ist ein neutrales Theme (`core/theme.yaml`, zurückhaltende Grautöne, eine Akzentfarbe). Zusätzlich ein optionales Theme `themes/sbaerlocher.yaml` nach der sbaerlocher-CI (Rot #9c0001, Space Grotesk); Werte aus `projekte/sbaerlocher/ci/`, nicht neu erfinden.

Marktrecherche: `2026-12-marktrecherche.md` (liegt nicht im Repo).

## Offen

1. Ablage: neues Repo, Start unter sbaerlocher; wächst es, lässt es sich per GitHub-Transfer in eine eigene Org verschieben (alte URLs leiten weiter). Sichtbarkeit offen.
5. Lovelace-Dashboard als Quelle: entschieden «erst von Hand, Generator später». Bausteine nach Lovelace-Kartentypen benennen, damit ein Build-Generator (`tools/`) später ohne Umbau dazukommt. PoC: `tools/generate.py`, siehe README.
2. Genaue Farbwerte und Schrift des neutralen Themes, in der SDL-Vorschau festlegen.
3. Board-Konfiguration für den JC4880P443 aus ryanewen oder agillis übernehmen. Ob sie mit der aktuellen ESPHome-Version baut, ist ungeprüft.
4. Erster Wechsel von EspControl per USB-C (web.esphome.io), danach Updates per OTA.
