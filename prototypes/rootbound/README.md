# ROOTBOUND — Das Echo der Erde

Ein unabhängiger, mobilfähiger Survival-Prototyp (Three.js 0.180.0): [Spiel starten](./index.html).

## Spielbarer Loop

1. Mit WASD/Mobile-Stick erkunden; mit Maus/Touch umschauen.
2. An Bäumen und Felsen **E / SAMMELN** verwenden, bis 3 Holz + 2 Stein vorhanden sind.
3. Unter **BAUPLÄNE** das Lagerfeuer wählen und mit **B / BAUEN** platzieren.
4. **R / ECHO** aktiviert einen Resonanzimpuls und markiert eine verborgene Ader.
5. In der Nähe der Ader mit **Q / GRABEN** die erste Kristallressource bergen.
6. **F / AUF** schüttet mit gesammelter Erde den Boden auf; Böden und Wände entstehen aus Holz.

## Tasten

- PC: WASD, Maus, E sammeln, Q graben, F aufschütten, R Echo, B bauen, Space springen, Shift sprinten, 1–3 Bauart wechseln, Esc Pause.
- Android: linker Joystick, rechts ziehen für Blick; sechs Aktionsbuttons; ☰ Menü. Hochformat unterstützt.

## Technik und Grenzen

- 192 × 192 Meter großes deterministisches Höhenfeld, 128×128 Zellen, Änderung per weichem Pinsel und lokale Speicherung.
- Instanced Wald (128 Bäume), Felsen (88) und Bodengrün (700). Kein Asset-Download; statische GitHub-Pages-Auslieferung.
- Noch **kein** planetenweites Streaming, **keine** Tunnel oder Überhänge, **keine** starre Objektphysik, keine NPCs, kein Multiplayer. Abbau ist eine einzelne Kontextaktion.
- Grafik- und FPS-Anzeige sind eingebaut, **60 FPS auf Android sind noch nicht gemessen**.
- Three.js ist in 0.180.0 über jsDelivr gepinnt; für den Start wird Internet benötigt.

## Validierung

- 2026-12-02: `node --check` auf extrahiertem Modul bestanden; keine doppelten DOM-IDs, Three.js-Version gepinnt.
- Physischer Android-Test und WebGL-Interaktion im echten Browser sind noch offen.

Isoliert von Engine und anderen Prototypen; keine Änderungen an shared `src/`, `games/` oder `play/`.
