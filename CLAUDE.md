# Pixel Tuning Garage

2D-Pixelart-Tuningspiel im Browser. Man steht mit seinem Auto in einer Werkstatt, tunt alles vom Motor bis zur Karosserie und fährt anschließend auf der Rennstrecke.
Ziel: kostenlose, öffentliche Web-App, die auch auf dem Handy (im Querformat) gut spielbar ist.

Dieses Projekt wird von **zwei Leuten** entwickelt, jeweils mit eigenem Claude. Diese Datei ist der gemeinsame Stand. Wer etwas Grundlegendes ändert, trägt es hier ein.

## Technik

- **Eine einzige Datei:** `index.html` mit HTML, CSS und JavaScript (Vanilla JS, `'use strict'`). Kein Framework, kein Build-Schritt.
- **Rendering:** Canvas `#c` mit 480 × 270 interner Auflösung, hochskaliert mit `image-rendering: pixelated`. Bodenlinie `GY = 226`.
- **Grafik wird per Code gezeichnet**, ohne Sprite-Dateien. Dafür gibt es Pixel-Helfer (`pcirc`, `pxEllipse`, `pline`, `crisp` für harte Kanten und Outline) und eine eigene 3×5-Pixelschrift (`FONT`, `ptext`).
- **Schriften:** „Press Start 2P“ und „VT323“, lokal im Ordner `fonts/` (woff2, SIL Open Font License). Keine externen Anfragen, keine CDNs.
- **Steuerung:** Touch-Buttons (Gas, Bremse, Start/Stop, Schaltung, NOS) und Tastatur (Leertaste Gas · S Bremse · Pfeile schalten · E Motor · N Lachgas · T Werkzeugkasten · R Rennstrecke).

## Aufbau des Codes (in `index.html`)

| Bereich | Inhalt |
|---|---|
| Farb- und Pixel-Helfer | `hex2rgb`, `shade`, `mix`, Zeichenfunktionen |
| `MODELS` | Basisautos: `pikko` (Kleinwagen '93), `varo` (Limousine '01), `kombi`. Umriss, Scheiben, Türen, Lichter usw. als Koordinaten |
| `ENGINES`, `AUFL`, `SOFT`, `EXH`, `NITRO`, … | Werte der Tuningteile |
| `CATS` | Menüstruktur von Inventar und Teilestore (Auto, Motor, Auspuff, Getriebe, Fahrwerk, Felgen, Karosserie, Optik) mit Teilen und Preisen |
| `defaults()` / `S` | Aktueller Tuningzustand des Autos |
| `calc()` | Berechnet PS, Gewicht, Vmax, 0–100, Handling, Style, Rechnung und Titel |
| Editor (`#ed`) | Mehrstufiger Editor für eigene Autos (Foto-Import, läuft nur lokal im Browser) |

Weitere Dateien: `impressum.html`, `datenschutz.html` (teilen sich `legal.css`), verlinkt unten im Startbildschirm.

### Installierbare App (PWA)

- `manifest.webmanifest` (Name, Querformat, Icons) und `icons/` (192, 512, maskable, Apple-Touch-Icon) machen das Spiel am Handy über „Zum Startbildschirm“ installierbar.
- `sw.js` ist der Service Worker: **Netz zuerst**, Cache nur offline. Updates kommen also ohne Versionssprung an.
- **Neue Datei, die offline gebraucht wird** (z. B. eine weitere `.html` oder Schrift): in `FILES` in `sw.js` eintragen und `CACHE` hochzählen (`ptg-v1` → `ptg-v2`).

### Teilestore und Inventar (in `index.html`, Abschnitt „TEILESTORE & INVENTAR“)

**Alles kostet Geld.** Bezahlt wird vom gemeinsamen Konto (`WS.geld`, gespeichert in `ptg-werkstatt-v1`). Geld verdient man im Werkstatt-Modus und bei Drift-Rennen.

- **Teilestore** (`#store`): erreichbar über das Hauptmenü (`#smParts`) und den Knopf STORE im Inventar. Tabs wie im Werkzeugkasten, jedes Teil mit Preis und KAUFEN.
- **Inventar** (früher „Werkzeugkasten“/TUNING, `#menu`): zeigt nur Teile, die man besitzt, plus Serienteile. Hier wird eingebaut.
- Gekaufte Teile passen an **jedes** eigene Auto (einmal kaufen, überall verbauen). Speicherstand: `localStorage` `ptg-inv-v1` (Liste von `schlüssel:wert`, z. B. `motor:v8`).
- Preise: `itemPrice(key, id)`. Normale Teile nehmen den Preis aus `CATS`; Sonderfälle (Autos `CARPRICE`, Felgengrößen `zollPrice`, Lackfarben, Felgenfarben, Neon, Startnummern-Set) stehen dort direkt. Preis 0 = immer im Besitz.
- Alte Spielstände: Beim ersten Start mit Inventar wandert alles, was schon verbaut ist, automatisch ins Inventar (`invLoad()` → `invGrant()`).
- **Neue Tuningteile** brauchen nur ihren Preis in `CATS`, dann tauchen sie automatisch im Store auf.

### Werkstatt-Modus (in `index.html`, Abschnitt „MODUS WERKSTATT“)

Kundenautos reparieren und Geld verdienen. Erreichbar über den Knopf **WERKSTATT** oben rechts (`#btnWs`) und im Hauptmenü (`#smWs`); `MODE === 'ws'`.

- Ablauf: Auftragsbuch (3 Angebote) → Auto fährt auf die Hebebühne → defekte Teile blinken **rot** am Auto und stehen in der Liste → Teil antippen → **REPARIEREN** (Ersatzteil wird bezahlt, dann öffnet sich die Nahansicht und man repariert selbst) → **AUFTRAG ABSCHLIESSEN** (Kunde zahlt Teile + Lohn + Trinkgeld) → Auto fährt raus, nächste Angebote.
- Teile stehen in `WSPARTS` (Name, Teilepreis, Lohn, Satz für die Beschwerde). Wo ein Teil am Auto sitzt, berechnet `wsRect()` aus `GEO` und den Modelldaten (`head`, `tail`, `hood`, `exh`, `mirror`, Radpositionen). Neue Teile: Eintrag in `WSPARTS` **und** ein `case` in `wsRect()`.
- Während der Werkstatt ist `S` das Kundenauto, das eigene Auto liegt in `WS.saved` und kommt beim Verlassen zurück (`wsEnter()` / `wsLeave()` in `setMode`). In dieser Zeit nie `save()`/`changed()` aufrufen.
- **Selbst reparieren** (Abschnitt „WERKSTATT: Reparieren als Mini-Spiel“, Overlay `#rp` mit eigenem Canvas 320 × 180): Jedes Teil hat in `RPLAN` eine Folge von Arbeitsschritten. Schritttypen: `lose`/`fest` (Schrauben mehrmals antippen), `raus` (altes Teil in die Schrottkiste ziehen), `rein` (neues Teil aus dem Karton einsetzen), `moment` (Drehmoment: im grünen Bereich tippen), `fuellen`/`spannen` (gedrückt halten, im grünen Bereich loslassen), `stecker`, `pole_ab`/`pole` (Batterie: erst Minus ab, richtig anklemmen), `ablass`/`warten`/`zu` (Öl). Fehler zählen in `WS.job.fehler` und kürzen das Trinkgeld (je Fehler −25 %). Neues Werkstatt-Teil: zusätzlich Eintrag in `RPLAN` (Zeichnung in `rpPart`, Größe in `RSPR`).
- Eigener Speicherstand: `localStorage` `ptg-werkstatt-v1` (Kontostand, erledigte Aufträge, laufender Auftrag).
- Linke Seitenleiste `#wsPanel`, Steuerung für Fahren (Pedale, Start) ist im Modus ausgeblendet.

### Drift-Modus (`drift.html`)

Eigener Spielmodus in eigener Datei (Ausnahme von „eine Datei“, damit sich beide nicht in `index.html` in die Quere kommen). Erreichbar über den Knopf **DRIFT** oben rechts in der Garage (`#btnDrift`), zurück über „◀ Garage“.

- Draufsicht statt Seitenansicht, eigene Physik (Driftwinkel, Combo ×5, Wandkuss), Cockpit unten (Gang, Drehzahl, Tacho, Pedale, Schaltwippen), Getriebe: Schalter, Automatik oder **Drift-Gang**.
- **Drift-Gang „D“** (`S.tr === 'drift'`, `car.dg`): Das Auto gibt selbst Gas und hält das Drift-Tempo `DGV()` (235 + 15 je Motorstufe, höchstens 3. Gang intern). Gaspedal und Schaltwippen sind ausgeblendet, das große Bremspedal sitzt an Stelle des Gaspedals (`dashTr()`). Rückwärts erst, wenn man im Stand 0,7 s auf der Bremse bleibt.
- Drei Stationen: **Parkhaus** (4 Ebenen, Freier Modus + Rennen gegen Bots), **Bergstraße** (endlos, Serpentinen, Abgrund, Leitplanken, Steigung), **Stadt** (Ampeln, Verkehr, Freier Modus + **Police Chase**).
- Eigenes Drift-Tuning (Motor, Fahrwerk, Lenkwinkel, Lackierung) und eigener Speicherstand: `localStorage` `querstehen-v1` (Garage nutzt `ptg-build-v1`).
- **Konto ist gemeinsam mit der Garage:** `S.money` in `drift.html` ist ein Getter/Setter auf `geld` in `ptg-werkstatt-v1`. Drift-Gewinne landen also im Teilestore-Konto und Drift-Tuning wird von dort bezahlt. Alte Drift-Guthaben wurden einmalig übertragen (Merker `S.konto`). `index.html` liest das Konto nach der Rückkehr aus dem Browser-Cache neu ein (`pageshow`).
- **Gleicher Look wie die Garage:** Farben (`#120f17`, `#1d1824`, Linien `#3a3148`, Gelb `#ffcc3d`, Türkis `#36e0d0`), Überschriften und Knöpfe in „Press Start 2P“, Fließtext in VT323, eckige Kästen mit harten Schatten. Die Overrides stehen gesammelt am Ende des `<style>` („Pixel-Look wie im Hauptspiel“). Das Cockpit `#dcv` ist ein 280 × 80-Pixel-Canvas mit derselben 3×5-Schrift wie die Garage (`PF`, `ptx`, `pgauge`).
- Schriften lokal aus `fonts/`, keine externen Anfragen. Handy hochkant → Spiel dreht sich selbst ins Querformat.
- Ausführliches Spielkonzept: Claude-Projekt „auto drift spiel“ (`spielkonzept.md`).

## Regeln für die Arbeit

- **Pixel-Look beibehalten:** harte Kanten, keine Unschärfe, keine Anti-Aliasing-Effekte. Neue Grafik wird per Code gezeichnet, im Stil der vorhandenen Helfer.
- **Handy zuerst:** Jede Änderung muss im Querformat auf dem Handy bedienbar sein (Safe Areas, große Buttons).
- **Sprache im Spiel:** Deutsch.
- **Neue Tuningteile** bekommen einen Eintrag in `CATS`. Falls sie Werte beeinflussen, auch in `calc()` (Leistung, Gewicht, Handling, Style, Preis).
- **Kleine, gezielte Änderungen** statt großer Umbauten. Vorher kurz beschreiben, was geändert wird.
- **Kein Build-Tooling**, keine externen Bibliotheken ohne Absprache.

## Zusammenarbeit

- Vor dem Arbeiten immer **pullen**, danach **committen und pushen**.
- Weil alles in einer Datei liegt: Absprechen, wer gerade woran arbeitet, damit es keine Merge-Konflikte gibt.
- Commit-Nachrichten auf Deutsch, kurz und konkret (z. B. „Heckflügel: neuer Typ Entenbürzel“).

### Wer macht gerade was

- Till: …
- Drift-Modus (`drift.html` + Knopf DRIFT in `index.html`): neu dazugekommen
- (Kumpel): …

## Offene Punkte / Ideen

- `noindex` im `<head>` entfernen, sobald das Spiel bei Google auffindbar sein soll (aktuell bewusst gesperrt, solange es in Arbeit ist)
- Impressum/Datenschutz nennen bisher nur Till als Verantwortlichen; ggf. Kumpel ergänzen
- Kommen neue Dienste dazu (Analytics, Online-Speicher, Bestenliste, externe Bibliotheken), muss `datenschutz.html` angepasst werden
- Weitere Basisautos (Vorbilder: alte Autos wie Twingo 1, Passat 3BG)
- Foto-Import weiter verbessern
- Werkstatt: Diagnose-Schritt, Zeitdruck/Bewertungen
- SHOP und OPTIONS im Hauptmenü sind noch Platzhalter
- …
