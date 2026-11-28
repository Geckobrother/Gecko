# Recherche-Log

Laufende Notizen zum aktuellen Stand der Xbox-One-Linux-/Homebrew-Szene.
Format: Datum, Quelle/Link, Erkenntnis.

> Hinweis: Dieses Thema ist stark firmware- und modellabhängig und verändert sich
> mit jedem Microsoft-Update. Einträge hier können veralten — immer Datum der
> Konsolen-Firmware mit dem Datum der jeweiligen Quelle abgleichen.

## Offene Fragen

- Welche Firmware-Version läuft aktuell auf der eigenen Konsole? (siehe
  `hardware-checklist.md`)
- Gibt es für genau diese Version einen bekannten, öffentlich dokumentierten
  Hypervisor-/Kernel-Exploit, der einen eigenen Linux-Kernel starten kann?
- Falls nein: Downgrade auf eine verwundbare Firmware möglich/sinnvoll, oder
  stattdessen nur Hardware-Wiederverwendung (SSD/WLAN-Modul etc. in normalem PC)?

## Einträge

### 2026-11-28
- Quelle: `xbox.com/xboxone/osu1` (Legacy-Redirect) → `download.microsoft.com/download/524a2f3b-271e-42a2-befe-913d3cc76c0e/OSU1.zip`
- Erkenntnis: Offizielles Xbox One "Offline System Update"-Paket (OSU1.zip, 6,3 GB) heruntergeladen.
  Enthält 47 Dateien im **XVD-Format** (Xbox Virtual Disk): u. a. `host.xvd`, `system.xvd`,
  `systemaux.xvd`, `hddfw.xvd`, `nvmefw.xvd`, `extfw.xvd`, `ScarlettHost.xvd` (Scarlett =
  Codename Xbox Series X/S — das Paket deckt offenbar mehrere Konsolengenerationen ab),
  plus Sprachpakete.
- Header-Check (erste geprüfte Dateien: `host.xvd`, `hddfw.xvd`, `nvmefw.xvd`, `extfw.xvd`):
  - Byte 0x000–0x1FF: zufällig wirkende Daten (vermutlich RSA-Signaturblock).
  - **Byte 0x200: Magic `msft-xvd`** — bestätigt das von der Xbox-Homebrew-Community bereits
    öffentlich dokumentierte XVD-Containerformat. Danach strukturierte, nicht-zufällige
    Header-Felder (u. a. ein FILETIME-Zeitstempel, Versions-/Größenfelder).
  - Inhalt nach dem Header: verschlüsselt (erwartet, pro Gerät/Release signiert).
- Einordnung: Format ist wie erwartet Standard-XVD, kein Zugang zu Klartext-Inhalten ohne
  passende Schlüssel. Nützlich für Format-/Strukturanalyse (REA), aber kein direkter Weg zu
  "Chip-Architektur verstehen" — dafür eher öffentliche AMD-Custom-APU-Dokumentation der
  Xbox-One-SoC oder ein echter Hardware-Dump nötig.
- Offen: REA (`reverse-engineer-anything`, MCP-Server `rea-agents`) ist bei Claude Code
  registriert, aktiviert sich aber erst nach einem Session-Neustart. Danach: XVD-Header
  vollständig mit REA/öffentlicher XVD-Spec durchgehen, und `host.xvd`/`system.xvd` (größere,
  wichtigere Images) auf dieselbe Art prüfen.

<!-- Neue Einträge oben anfügen, z. B.:
### 2026-xx-xx
- Quelle: <Link>
- Erkenntnis: ...
-->
