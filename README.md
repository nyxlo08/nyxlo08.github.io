# Gentoo KDE Plasma (`systemd`) — 2026 Beta ISO

Eine eigenständig gebaute, moderne **Gentoo Linux Live- & Installations-ISO** mit **KDE Plasma 6**, **Linux Kernel 6.18.65**, **`systemd`** und dem grafischen **Calamares-Installer** — inklusive Projekt-Webseite unter **[nyxlo08.github.io](https://github.io)**.

---

> **⏸️ Status / Kurze Entwicklungspause:** Das Projekt befindet sich aktuell in einer kurzen Pause (Testphase). Der Fix für echte Laptop-/Hybrid-Hardware ist bereits lokal gebaut und wird **ab Freitag / Sonntag** weitergetestet und hochgeladen.


## Highlights & Ausstattung

- **Basis:** Gentoo Linux 2.18 (`systemd`, `x86_64`)
- **Desktop:** KDE Plasma 6.7.6 (Wayland & XWayland) + SDDM
- **Kernel:** `6.18.65-gentoo-dist-bin` mit eigenem Live-Initramfs (`OverlayFS` + `SquashFS`)
- **Installer:** Grafischer **Calamares-Installer** direkt auf dem Desktop & im Startmenü
- **Komprimierung:** `zstd` (kompaktes ~4,5 GB Live-Image)

---

## Download & Installation

1. Lade alle **3 Teile** (`gentoo-kde-systemd-2026.iso.part00`, `part01`, `part02`) aus dem **[Release v2026.1](https://github.com)** herunter.
2. Füge die Dateien im Terminal wieder zu einer einzelnen ISO zusammen:
   ```bash
   cat gentoo-kde-systemd-2026.iso.part* > gentoo-kde-systemd-2026.iso
   ```
3. Optional — SHA256-Prüfsumme verifizieren:
   ```bash
   sha256sum gentoo-kde-systemd-2026.iso
   ```
   **Erwartete SHA256:**
   `a6ecde97dc9f7567d44e5aab0a8813ca1a9b687113078127f74a1f29433e071c`
4. Schreibe die ISO auf einen USB-Stick (mind. 8 GB, z. B. mit `dd`, Ventoy oder Rufus) und boote davon.

---

## Live-System Zugangsdaten

- **Benutzername:** `liveuser`
- **Passwort (`liveuser` & `root`):** `gentoo`
- **Installation starten:** Desktop-Icon **„Gentoo installieren“** anklicken oder im Startmenü nach **`Installer`** / **`Calamares`** suchen.

---


## 📱 Gentoo Mobile Edition (Geplant / ARM64)

- **Architektur:** `aarch64` (ARM64) mit **KDE Plasma Mobile** & Mainline-Linux-Kernel
- **Ziel-Hardware:** Unterstützte Mainline-Smartphones wie das **Samsung Galaxy S10 (`SM-G973F` / `beyond1lte`)** sowie universal per Termux/proot

---

## Hinweise (Beta)

- Die Installationsdauer hängt von der verwendeten Hardware ab (ca. **5–20 Minuten** je nach NVMe-SSD, SATA-SSD oder USB-Stick-Geschwindigkeit).
- Nach der Installation empfiehlt sich im installierten System einmal `emerge --sync`, um den aktuellen Portage-Baum abzurufen.

---

Erstellt von **[nyxlo08](https://github.com)** · Webseite: **[https://github.io](https://github.io)**
