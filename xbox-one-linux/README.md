# Xbox One → Linux (Debian 13 "Trixie")

Ziel: Die alte, ungenutzte Xbox One (kein Wiederverkaufswert) statt Entsorgung als
Linux-Rechner weiterverwenden — idealerweise mit Debian 13 ("Trixie").

Status: **Recherche / Planung** — noch nichts installiert.

## Warum das nicht trivial ist

Die Xbox One ist kein "offenes" x86-System wie ein normaler PC:

- Secure Boot / Hypervisor (Hyper-V-ähnliche Virtualisierung) verhindert das Starten
  fremder Betriebssysteme ohne Exploit.
- Offizieller Weg ("Retail Dev Mode") erlaubt nur signierte UWP-Apps, kein echtes Linux.
- Ein nativer Linux-Start erfordert einen Kernel-/Hypervisor-Exploit, der nur auf
  bestimmten (meist älteren, ungepatchten) Firmware-Versionen funktioniert. Ist die
  Konsole bereits auf eine neuere Firmware aktualisiert, kann der bekannte Exploit-Weg
  bereits unbrauchbar sein.
- Es gibt in der Community dokumentierte Fälle, in denen Linux auf einer Xbox One
  (über einen Hypervisor-Exploit) gestartet wurde — das ist aber ein bewegliches Ziel,
  stark von Konsolenmodell und installierter Firmware-Version abhängig, und nicht mit
  einer einfachen "Linux-USB-Stick"-Installation vergleichbar.
- Alternative, garantiert funktionierende Route: Die Xbox-interne Hardware (SSD/HDD,
  WLAN, ggf. Mainboard) in einem anderen Gehäuse/PC weiterverwenden, statt ein echtes
  Linux-Boot auf der Konsole selbst zu erzwingen.

→ Bevor es weitergeht: [docs/hardware-checklist.md](docs/hardware-checklist.md) ausfüllen,
dann [docs/research.md](docs/research.md) für den aktuellen Stand der Exploit-Lage.

## Geplante Schritte

1. Hardware & Firmware-Stand erfassen (siehe Checkliste).
2. Aktuellen Stand der Xbox-One-Linux-/Homebrew-Szene für genau dieses Modell/diese
   Firmware-Version recherchieren.
3. Entscheidung: natives Linux-Boot auf der Konsole vs. nur Hardware-Wiederverwendung.
4. Falls nativer Boot möglich: Exploit-Chain + Bootloader dokumentieren, dann Debian
   13 minimal (netinst, passende Architektur) vorbereiten.
5. Testen, Probleme/Workarounds in `docs/research.md` protokollieren.

## Struktur

- `docs/hardware-checklist.md` – welche Infos zur Konsole gesammelt werden müssen.
- `docs/research.md` – laufendes Recherche-Log (Links, Erkenntnisse, Sackgassen).
- `scripts/` – Platzhalter für spätere Setup-/Flash-Skripte.

## Hinweis

Dies ist ein privates Hobby-Projekt für eigene Hardware. Vor jedem Schritt, der die
Konsole dauerhaft verändert (Firmware-Downgrade, Flash, Hardware-Mod), unbedingt
Backups/Wiederherstellungswege prüfen — manche Schritte sind nicht umkehrbar.
