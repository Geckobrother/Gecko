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
- Update: Session-Neustart (Fenster schließen/öffnen) hat die REA-MCP-Registrierung bei
  Claude Code **nicht** aktiviert (lief weiter als derselbe Prozess). Lösung: REA hat neben
  dem MCP-Modus auch einen direkten CLI-Modus (`npx rea-agents <command> ...`), der ganz
  ohne MCP-Registrierung funktioniert — darüber lief die weitere Analyse.
- `inspect-firmware-regions` (nutzt binwalk) hat ein hartes, nicht überschreibbares
  Datei-Größenlimit von ~8 MB pro Aufruf — keine unserer XVD-Dateien (kleinste: `extfw.xvd`,
  ~11 MB) passt darunter. Direkter `binwalk`-Aufruf (Paket via `apt-get install binwalk`
  installiert) auf `extfw.xvd` lieferte nur hunderte falsch-positive "Zlib/LZMA compressed
  data"-Treffer — typisches Rauschen bei hoher Byte-Entropie, keine echten Treffer.
- `inspect-byte-entropy` (REA, ohne Größenlimit) kartierte `host.xvd` (68.087.808 Bytes)
  vollständig in Blöcke:
  - 0x0000–0x1000: niedrige Entropie (Signatur/Header, siehe oben)
  - 0x4000–0x65000 (~387 KB): hohe Entropie (vermutlich Hashtree/Merkle-Baum über die
    Nutzdaten-Blöcke)
  - 0x65000–0x85000 (128 KB): niedrige Entropie → **komplett Null-Padding** (Alignment),
    keine versteckten Klartextdaten
  - 0x85000 bis Dateiende (~64,4 MB): durchgehend hohe Entropie → verschlüsselter
    Nutzdatenbereich
- Einordnung: Das deckt sich exakt mit dem erwarteten, öffentlich dokumentierten XVD-Aufbau
  (Signatur → Header → Hashtree → Padding → verschlüsselte Nutzdaten). Ohne die passenden
  Gerät-/Release-Schlüssel ist an dieser Stelle static nichts weiter rauszuholen — das ist
  die erwartete Verschlüsselungsgrenze, kein Werkzeug-Problem.
- Empfehlung für den nächsten Schritt: Aufwand nicht weiter in dieses verschlüsselte Blob
  stecken, sondern in die zwei Dinge, die tatsächlich über diese Grenze hinaushelfen würden:
  (a) öffentlich bekannte Xbox-One-Hypervisor-/Kernel-Exploits (siehe "Offene Fragen" oben),
  (b) dokumentierte AMD-Custom-APU-Architektur der Xbox One (öffentlich, unabhängig von
  Verschlüsselung).

<!-- Neue Einträge oben anfügen, z. B.:
### 2026-xx-xx
- Quelle: <Link>
- Erkenntnis: ...
-->
