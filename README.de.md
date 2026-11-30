# AdGuard Home auf Dell Wyse 3040

[English](README.md) · **Deutsch**

Ein ausgedienter Dell Wyse 3040 Thin Client wird zum stromsparenden, **headless**
laufenden DNS-Werbeblocker für das ganze Heimnetz, mit
[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) auf Debian 13.

Die Installation läuft **vollautomatisch von einem USB-Stick**: Stick einstecken,
Eintrag im Bootmenü wählen, warten. Danach wird AdGuard bequem im Browser
eingerichtet. Linux-Kenntnisse sind dafür nicht nötig.

Gebaut für den Wyse 3040, funktioniert aber auch auf
[anderer Hardware](#andere-hardware) (praktisch jeder 64-Bit-PC mit UEFI).
Sprache und Land werden im Bootmenü gewählt (Deutsch, Englisch, weitere lassen
sich [ergänzen](#sprachen-und-regionen)).

---

## Inhalt

- [Schnellstart](#schnellstart)
- [Sicherheit](#sicherheit)
- [Was eingerichtet wird](#was-eingerichtet-wird)
- [So funktioniert die Installation](#so-funktioniert-die-installation)
- [Repository-Aufbau](#repository-aufbau)
- [USB-Stick (ISO) bauen](#usb-stick-iso-bauen)
- [Alternative: Debian selbst installieren](#alternative-debian-selbst-installieren)
- [Grundeinrichtung: `system-setup`](#grundeinrichtung-system-setup)
- [Projekt aktualisieren](#projekt-aktualisieren)
- [Konfiguration ändern](#konfiguration-ändern)
- [Neues Gerät aus Backup aufsetzen](#neues-gerät-aus-backup-aufsetzen)
- [Wartung & Troubleshooting](#wartung--troubleshooting)
- [Tipps für den Betrieb](#tipps-für-den-betrieb)
- [Hardware & BIOS](#hardware--bios)
- [Andere Hardware](#andere-hardware)
- [Sprachen und Regionen](#sprachen-und-regionen)
- [Lizenz & Rechtliches](#lizenz--rechtliches)

---

## Schnellstart

**Du brauchst:** Dell Wyse 3040 mit Netzwerkkabel (Internet nötig), USB-Stick
(≥ 1 GB), Tastatur und Monitor nur für die Installation.

1. **ISO herunterladen** – die neueste ISO (z.B. `adguard-wyse3040-v1.1.0-debian-13.x.iso`) unter
   [**Releases**](../../releases/latest) (oder [selbst bauen](#usb-stick-iso-bauen)) –
   und auf einen USB-Stick bringen:
   - **[Ventoy](https://www.ventoy.net):** ISO einfach auf den Stick kopieren.
   - **[Rufus](https://rufus.ie):** ISO auswählen, bei Nachfrage **DD-Modus** wählen.
   - **[balenaEtcher](https://etcher.balena.io):** ISO auswählen, schreiben.
2. **Vom Stick starten:** Stick in den Wyse stecken, einschalten und dabei
   **F12** drücken → USB-Stick auswählen. Bei Ventoy im Menü die ISO wählen,
   dann *Boot in normal mode*.
3. **Im Bootmenü** `AdGuard Home: install / installieren` und danach die
   **Sprache** wählen, z.B.
   `Deutsch | Tastatur: Deutsch (de) | Zeitzone: Europe/Berlin`
   (für Österreich bzw. die Schweiz gibt es eigene Einträge).
   ⚠️ **Die interne eMMC/Festplatte wird dabei ohne weitere Rückfrage gelöscht.**
4. **Warten** (ca. 15–30 Minuten). Am Ende **schaltet sich der Wyse von selbst aus**.
5. **USB-Stick abziehen** und den Wyse wieder einschalten. Beim ersten Start
   werden AdGuard Home und alle Einstellungen installiert (ca. 5 Minuten). Der
   Fortschritt steht am Bildschirm.
6. **Anmelden** (am Gerät oder per SSH: `ssh adguard@<IP>`; die IP steht auf dem
   Bildschirm). Benutzer `adguard`, Passwort `adguard`. Danach geht es
   automatisch weiter:
   - Ein **neues Passwort** muss gesetzt werden (siehe [Sicherheit](#sicherheit)).
   - Die **Grundeinrichtung** startet: Hostname, optional ein **eigener
     Administrator** statt `adguard`, **regelmäßiger Neustart**, optional die
     Web-Verwaltung Cockpit, **DHCP oder feste IP**
     (siehe [`system-setup`](#grundeinrichtung-system-setup)).
7. Im Browser **`http://<IP>:3000`** öffnen und den AdGuard-Einrichtungsassistenten
   durchklicken (Admin-Benutzer mit **sicherem Passwort** anlegen, Webinterface auf
   Port 80, DNS auf Port 53). Einen anderen Port fürs Webinterface zeigen Banner
   und `status` an; die Firewall muss dafür von Hand geöffnet werden, `status`
   nennt dann den Befehl.
8. Im **Router** die IP des Wyse als DNS-Server eintragen. Fertig. 🎉

## Sicherheit

> [!IMPORTANT]
> Das Standardpasswort `adguard` steht öffentlich in dieser Anleitung.
> **Es muss aus Sicherheitsgründen unbedingt geändert werden.** Das System
> erzwingt das beim ersten Login. Bis dahin zeigt der Login-Bildschirm am Gerät
> eine rote Warnung mit den Zugangsdaten, denn AdGuard lässt sich auch ohne
> Linux-Login im Browser einrichten, und man könnte das Passwort sonst vergessen.

- Der Benutzer `adguard` ist der Administrator (über `sudo`). Ein direkter
  **root-Login ist deaktiviert**, es gibt also kein separates root-Passwort.
- Passwort später ändern: `passwd` (eigenes) oder `sudo system-setup`.
- Empfohlen: In `sudo system-setup` einen **eigenen Administrator** anlegen und
  `adguard` danach löschen – auch der Name `adguard` steht hier öffentlich.
- Für den **AdGuard-Admin** im Webinterface ebenfalls ein eigenes, sicheres
  Passwort wählen. Es ist unabhängig vom Linux-Passwort.
- **Niemals** im Router Ports (53, 80, 443, 22, 9090) aus dem Internet auf den
  Wyse weiterleiten. Der DNS-Server ist nur für das eigene Heimnetz gedacht.
- SSH ist mit fail2ban gegen Passwort-Raten geschützt.

## Was eingerichtet wird

| Bereich | Beschreibung | Datei(en) |
|---------|--------------|-----------|
| Basis | Debian 13 „Trixie“ minimal, ohne Desktop, mit SSH-Server. Benutzer `adguard` mit sudo-Rechten, kein root-Login. | `installer/preseed.cfg` |
| Partitionierung | erste interne Platte (eMMC, NVMe oder SATA; USB wird übersprungen): EFI + eine ext4-Partition (`noatime`), **keine Swap-Partition** | `installer/preseed.cfg` |
| AdGuard Home | aktuelle Version nach `/opt/AdGuardHome`, systemd-Dienst `AdGuardHome` | `scripts/bootstrap.sh` |
| Login-Banner (vor Login) | farbiges Banner mit Hostname, IP, AdGuard-Adresse, ggf. Einrichtungsassistent, Web-Konsole und eingesteckte USB-Sticks; **rote Warnung, solange das Standardpasswort aktiv ist**; zeigt während der Ersteinrichtung den Fortschritt | `scripts/system-banner.sh`, `rootfs/etc/systemd/system/system-banner.*` |
| Begrüßung (nach Login, erneut mit `status`) | AdGuard-Logo, Gerät, installierte Version, Systemstatus mit RAM-/Speicher-Balken, Temperatur, AdGuard-Status, Web-Konsole, Auto-Update (aktiv + letzter Lauf), Auto-Neustart, letztes Backup, USB-Stick (frei/belegt, Backups), wichtigste Befehle | `rootfs/etc/update-motd.d/99-custom-motd` |
| Logs begrenzen | systemd-Journal max. 200 MB / 1 Monat, Älteres wird automatisch gelöscht | `rootfs/etc/systemd/journald.conf.d/system-setup.conf` |
| Automatische Updates | `unattended-upgrades` (Debian + Security), entfernt alte Kernel, **Neustart zur eingestellten Uhrzeit** (Standard 04:00) falls nötig | `rootfs/etc/apt/apt.conf.d/20auto-upgrades`, `52unattended-upgrades-local` |
| Regelmäßiger Neustart | täglich oder wöchentlich zur gleichen Uhrzeit (empfohlen), wird in `system-setup` abgefragt | `scripts/system-setup.sh` |
| Watchdog | startet das Gerät automatisch neu, falls sich das System komplett aufhängt (sofern ein Watchdog-Chip vorhanden ist, beim Wyse 3040 ja) | `rootfs/etc/systemd/system.conf.d/watchdog.conf` |
| Paket-Cache | wird alle 7 Tage aufgeräumt | `rootfs/etc/apt/apt.conf.d/70autoclean` |
| Sprache & Region | Texte, Datums-/Zahlenformat und Zeitserver passend zum Eintrag im Bootmenü; Tastatur und Zeitzone setzt der Installer | `lang/`, `region/`, `scripts/set-region.sh` |
| Uhrzeit | automatisch per NTP vom Pool der Region, z.B. `de.pool.ntp.org` (Rückfall: Debian-Pool); die Begrüßung warnt, falls nicht synchronisiert | `scripts/set-region.sh` → `/etc/systemd/timesyncd.conf.d/system-setup.conf` |
| AdGuard-Backup | täglich 03:30 bei Änderungen, letzte 7 Versionen, plus Systemeinstellungen aus `system-setup`; Verwaltung, Wiederherstellung und USB-Stick mit `sudo system-backup`; bei Neuinstallation automatisch angeboten | `scripts/system-backup.sh`, `rootfs/etc/systemd/system/system-backup.*` |
| USB-Stick-Info | Anzeige im Anmeldebildschirm (aktualisiert sich beim Einstecken/Abziehen) und in `status` (frei/belegt, Anzahl Backups) | `scripts/system-usb.sh`, `rootfs/etc/udev/rules.d/90-system-usb.rules` |
| Firewall (ufw) | offen: 22/tcp (SSH), 53 (DNS), 80/tcp, 443, 3000/tcp (Setup-Assistent) | `scripts/install.sh` |
| fail2ban | SSH: 5 Fehlversuche in 10 Min. → 15 Min. Sperre, Wiederholungstäter länger (bis 1 Woche) | `rootfs/etc/fail2ban/jail.local` |
| zram-Swap | komprimierter Swap im RAM (50 %), schont die eMMC | `rootfs/etc/default/zramswap` |
| Power-Taste | kurzer Druck fährt sauber herunter | `rootfs/etc/systemd/logind.conf.d/system-setup.conf` |
| Wyse-Fix (**nur Wyse 3040**) | DMA-Treiber `dw_dmac` gesperrt: Ohne den Fix hängt der Wyse 3040 beim Herunterfahren/Neustarten und schaltet sich nicht aus. Wird nur eingespielt, wenn das Gerät erkannt wird. | `hardware/wyse3040/etc/modprobe.d/wyse-fix.conf` |
| Grundeinrichtung | Backup übernehmen (bei Neuinstallation), Hostname, eigener Administrator, Passwort, Neustart-Plan, optional Cockpit, DHCP/feste IP, optional Update-Hinweis; startet automatisch beim ersten Login | `scripts/system-setup.sh` → `sudo system-setup`, `rootfs/etc/profile.d/system-setup.sh` |

Unter `rootfs/` liegen nur **eigene Dateien bzw. Drop-ins** (`*.conf.d/`,
`*-local`), nie komplette Kopien von Paketdateien. So bleiben Debian-Updates
konfliktfrei, und es ist sofort sichtbar, was angepasst wurde.

## So funktioniert die Installation

```
 USB-Stick (Debian-Netinstall + Repo)
 │
 ├─ Bootmenü: Sprache/Region wählen (locale, keymap, time/zone)
 ├─ Debian-Installer liest installer/preseed.cfg
 │    → Netzwerk (DHCP), Benutzer, interne Platte partitionieren,
 │      Minimalsystem
 │    → late_command: Repo nach /opt/system-setup kopieren, Region merken,
 │                    Wyse-Fix aktivieren (nur Wyse 3040),
 │                    Ersteinrichtungs-Dienst einschalten
 │    → Gerät schaltet sich aus
 │
 └─ Erster Start von der internen Platte
      system-firstboot.service → scripts/bootstrap.sh
        → Region festlegen (scripts/set-region.sh: Sprache, NTP)
        → Pakete installieren (ufw, fail2ban, unattended-upgrades, zram,
          Microcode passend zu Intel/AMD …)
        → AdGuard Home herunterladen und als Dienst einrichten
        → scripts/install.sh: rootfs/ einspielen, Gerät erkennen und
          ggf. hardware/<gerät>/ einspielen, Firewall, Dienste
        → /var/lib/system-setup/bootstrap.done (Dienst läuft danach nie wieder)
```

Ist noch kein Internet da (z.B. IP noch nicht bezogen oder Kabel nicht
eingesteckt), wartet die Einrichtung darauf; der Anmeldebildschirm zeigt dann
„Warte auf Internet“. Schlägt danach etwas fehl, versucht der Dienst es alle
30 Sekunden erneut; die Login-Anzeige zeigt dann einen Hinweis.

## Repository-Aufbau

```
.
├── .github/workflows/build-iso.yml      # GitHub baut die ISO bei neuem Tag
├── installer/
│   ├── build-iso.sh                     # baut den USB-Stick (ISO)
│   ├── preseed.cfg                      # Antworten für den Debian-Installer
│   ├── grub.cfg                         # Bootmenü des Sticks (Vorlage)
│   └── system-firstboot.service         # startet bootstrap.sh beim 1. Boot
├── lang/                                # Texte je Sprache: en.sh (Referenz), de.sh …
├── region/                              # je Land: de_DE.conf, en_US.conf … (Bootmenü)
├── scripts/
│   ├── bootstrap.sh                     # Pakete + AdGuard + install.sh
│   ├── install.sh                       # spielt rootfs/ ein (auch einzeln nutzbar)
│   ├── set-region.sh                    # Region des Geräts (Sprache, NTP)
│   ├── migrate.sh                       # einmalige Umstellung älterer Installationen
│   ├── i18n.sh                          # lädt die Texte (für alle Scripts)
│   ├── check-lang.sh                    # prüft die Sprachdateien
│   ├── hardware.sh                      # Geräteerkennung
│   ├── system-setup.sh                  # Hostname / Benutzer / Neustart / Cockpit / IP, Update
│   ├── system-banner.sh                 # erzeugt den Login-Banner (/etc/issue)
│   ├── system-backup.sh                 # Backups der AdGuard- und Systemeinstellungen
│   ├── system-usb.sh                    # USB-Stick-Infos für Login-Banner + "status"
│   └── status.sh                        # Befehl "status": Übersicht erneut anzeigen
├── rootfs/                              # Dateien 1:1 wie auf dem System (alle Geräte)
│   └── etc/ ...                         #   z.B. rootfs/etc/fail2ban/jail.local
└── hardware/                            # nur für erkannte Geräte
    └── wyse3040/etc/ ...                #   Wyse-Fix
```

## USB-Stick (ISO) bauen

`installer/build-iso.sh` lädt die **aktuelle offizielle Debian-13-Netinstall-ISO**,
prüft deren Prüfsumme und baut Bootmenü, Antwortdatei und dieses Repo ein. Es
braucht ein Linux mit `xorriso` und `curl`. Unter Windows geht das so:

**Mit WSL** (Windows-Subsystem für Linux, z.B. Debian/Ubuntu):

```bash
sudo apt install xorriso curl
cd /mnt/c/Users/<name>/Documents/git/AdGuard_Wyse3040
./installer/build-iso.sh
```

**Mit Docker Desktop** (PowerShell, im Repo-Ordner):

```powershell
docker run --rm -v "${PWD}:/w" -w /w debian:13 bash -c "apt-get update -qq && apt-get install -y -qq xorriso curl && ./installer/build-iso.sh"
```

Ergebnis: `build/adguard-wyse3040-<version>-debian-13.x.iso` (ca. 800 MB). Die Version stammt aus dem Git-Tag (z.B. `v1.1.0`). Der Ordner
`build/` wird nicht eingecheckt.

> Die ISO nach jeder Änderung am Repo neu bauen. Sie enthält immer den Stand,
> der beim Bauen im Ordner lag.

### Automatisch über GitHub (Release)

GitHub baut die ISO selbst ([`.github/workflows/build-iso.yml`](.github/workflows/build-iso.yml)).
Für eine neue Version einen Tag setzen und pushen:

```bash
git tag v1.1.1
git push origin v1.1.1
```

Vorher `./scripts/check-lang.sh` laufen lassen und für die neue Version einen
Abschnitt `## v…` in `CHANGELOG.md` (Englisch) und `CHANGELOG.de.md` anlegen.
Daraus entstehen der Release-Text und die Anzeige beim Update. Wird ein Block
aus `scripts/migrate.sh` entfernt, die passende Mindestversion in
`MIN_UPDATE_FROM` eintragen.

Nach ca. 5 Minuten liegt die ISO unter **Releases**. Ein Test-Build ohne Release
geht über *Actions → ISO bauen → Run workflow*.

Ein neuer Build lohnt sich nach Änderungen am Repo oder nach einer neuen
Debian-Unterversion (13.x). Die Pakete selbst werden bei der Installation ohnehin
aktuell aus dem Internet geladen.

## Alternative: Debian selbst installieren

Wer Debian 13 lieber selbst installiert (oder ein anderes Gerät nutzt, z.B. einen
Raspberry Pi):

1. Debian 13 minimal installieren: bei der Softwareauswahl nur
   **SSH-Server** und **Standard-Systemwerkzeuge** anhaken.
2. Danach auf dem Gerät:
   ```bash
   sudo apt install git
   git clone <repo-url> && cd AdGuard_Wyse3040
   sudo ./scripts/bootstrap.sh
   ```
   Die Region (Sprache der Texte, Zeitserver) richtet sich dabei nach der
   System-Locale, z.B. `de_DE.UTF-8` → `de_DE`. Andere Region:
   `sudo ./scripts/set-region.sh de_AT` und danach `sudo ./scripts/install.sh`.

## Grundeinrichtung: `system-setup`

Startet **automatisch beim ersten Login** und erinnert bei jedem weiteren Login,
bis es einmal durchgelaufen ist. Jederzeit erneut aufrufbar mit:

```bash
sudo system-setup
```

Jeder Schritt lässt sich überspringen:

| Schritt | Was passiert |
|---------|--------------|
| 0. Backup übernehmen | **nur beim ersten Lauf**, wenn ein USB-Stick mit Backup (Ordner `AdGuard-Backup/`) steckt: Auswahl **1)** AdGuard + Systemeinstellungen, **2)** nur AdGuard, **3)** nichts. Bei 1) sind die folgenden Fragen mit den gesicherten Werten **vorausgefüllt**, man bestätigt sie einfach mit Enter. Siehe [Neues Gerät aus Backup](#neues-gerät-aus-backup-aufsetzen). |
| 1. Hostname | setzt den Hostnamen und passt `/etc/hosts` an (Standard: `adguard`) |
| 1b. Administrator | optional (Vorauswahl: nein): legt einen **eigenen Administrator** mit sudo-Rechten an, statt des öffentlich bekannten `adguard` (SSH-Schlüssel werden mitgenommen). Danach abmelden, als neuer Benutzer anmelden und `sudo system-setup` erneut ausführen: Es bietet an, **`adguard` zu löschen** – nur wenn man als anderer Administrator arbeitet und `adguard` nicht mehr angemeldet ist, so kann man sich nicht aussperren. Danach bietet der Schritt an: **unverändert** (Vorauswahl), **weiteren Administrator anlegen** oder **anderen löschen** – so lässt sich der Name auch später ändern. |
| 2. Passwort | ändert das Passwort eines Linux-Benutzers, Auswahl aus einer Liste (der angemeldete ist vorausgewählt). Das alte Passwort wird nicht abgefragt, weil das Setup mit Admin-Rechten läuft. |
| 3. Neustart | **Uhrzeit** für Neustarts (Standard 04:00, gilt auch für Neustarts nach Updates) und **regelmäßiger Neustart** (empfohlen): täglich oder wöchentlich mit Wochentag (Standard Sonntag). Zur Kontrolle steht die aktuelle Uhrzeit und Zeitzone des Geräts dabei. |
| 4. Cockpit | installiert auf Wunsch die [Web-Verwaltung](#web-verwaltung-cockpit) |
| 5. Netzwerk | Bei mehreren Kabel-Netzwerkkarten zuerst die Frage, welche mit dem Heimnetz verbunden ist (nur lokal gespeichert, nicht im Backup). Dann **DHCP behalten** oder **feste IP** mit Gateway und DNS vergeben. Erkennt `ifupdown` (Debian-Standard), `systemd-networkd` und NetworkManager. Wird nach einem Neustart aktiv. |
| 6. Update-Hinweis | optional (Vorauswahl: nein): sucht einmal am Tag nach neuen Versionen **dieses Projekts** (GitHub) und von **AdGuard Home** (dieselbe Quelle wie der Hinweis im AdGuard-Webinterface). Gibt es eine, zeigen `status` und die Begrüßung unter der jeweiligen Version „Update verfügbar: v…“. Installiert wird nichts: das Projekt mit `sudo system-setup --update`, AdGuard Home im Webinterface. |

Die gewählten Einstellungen merkt sich `system-setup` in `/etc/system-setup.conf`
(Hostname, Neustart-Plan, Cockpit ja/nein, DHCP oder feste IP, Update-Hinweis). Die Datei wird von
[`system-backup`](#tipps-für-den-betrieb) mitgesichert. Das Linux-Passwort wird
bewusst **nicht** gespeichert.

Hinweise zum Netzwerk:

- Ein DNS-Server braucht eine **gleichbleibende Adresse**: entweder hier eine
  feste IP vergeben oder im Router eine feste DHCP-Adresse für den Wyse
  reservieren und DHCP behalten.
- Als DNS für das Gerät **selbst** wird der Router bzw. ein externer Server
  eingetragen, nicht der eigene AdGuard. So funktionieren Updates auch dann, wenn
  AdGuard einmal nicht läuft.
- Bei SSH-Verbindung nach dem Neustart mit der **neuen** IP verbinden.

### Web-Verwaltung (Cockpit)

Optional über `system-setup` installierbar. [Cockpit](https://cockpit-project.org)
ist eine Weboberfläche für das Linux-System unter **`https://<IP>:9090`**
(Login mit dem Linux-Benutzer, also `adguard` oder dem eigenen Administrator):

- Terminal im Browser (SSH-Client überflüssig)
- Updates anzeigen und installieren
- Logs, Dienste, CPU/RAM-Verlauf, Neustart/Herunterfahren

Die Adresse steht nach der Installation auch im Login-Banner und in der
Begrüßung. Die Browser-Warnung zum Zertifikat beim ersten Aufruf ist normal
(selbst signiert).

## Projekt aktualisieren

Neue Versionen dieses Projekts (Skripte, Banner, Einstellungen) lassen sich ohne
Neuinstallation einspielen:

```bash
sudo system-setup --update
```

Das prüft das neueste [Release](../../releases), zeigt die Änderungen aus der
[CHANGELOG.de.md](CHANGELOG.de.md) (auf englischen Geräten aus der
[CHANGELOG.md](CHANGELOG.md)) und fragt nach. Zum Bestätigen muss `ja`
eingegeben werden. Vor dem Einspielen wird automatisch ein Backup angelegt.
Welche Version installiert ist, zeigt `sudo system-setup --version`.

- Das Update läuft **nur auf Befehl**, nie automatisch. Läuft alles, ist es
  nicht nötig. Vorher die Änderungen lesen und entscheiden, ob man sie braucht.
- Wer wissen möchte, wann es eine neue Version gibt: den **Update-Hinweis** in
  `sudo system-setup` einschalten (Schritt 6). `status` zeigt dann „Update verfügbar: v1.x.x“.
- **AdGuard Home** selbst wird dabei **nicht** aktualisiert (das geht im
  AdGuard-Webinterface), die normalen Debian-Updates laufen ohnehin automatisch.
- Eigene Änderungen an Dateien dieses Projekts auf dem Gerät werden überschrieben.
- Ein **Zurück** zur vorherigen Version gibt es nicht, nur über eine
  [Neuinstallation mit Backup](#neues-gerät-aus-backup-aufsetzen).
- Änderungen am Installer (z.B. Partitionierung) wirken nur bei einer
  Neuinstallation; die CHANGELOG kennzeichnet sie.
- Bringt ein Update **neue Fragen ins Setup**, zeigt die Begrüßung
  „Das Setup hat neue Einstellungen“. Dann `sudo system-setup` ausführen; die
  bisherigen Antworten lassen sich mit Enter übernehmen.
- **Bestimmte Version** statt der neuesten: `sudo system-setup --update v1.4.0`.
  Das braucht man, wenn ein Release eine Mindestversion verlangt (Datei
  `MIN_UPDATE_FROM` im Repo): Das Update lehnt ältere Geräte dann ab, *bevor*
  es etwas ändert, und nennt den Zwischenschritt.

> **Seit v1.2 heißen die Befehle `system-setup` und `system-backup`**
> (vorher `adguard-setup`, `adguard-backup`). Das Update von v1.1 stellt alles
> automatisch um, auch Neustart-Plan und Backups; die alten Befehle gibt es
> danach nicht mehr.

## Konfiguration ändern

**Repo → Gerät:** Datei unter `rootfs/` ändern und das Repo auf das Gerät bringen
(`git pull` in einem Klon oder per `scp`), dann:

```bash
sudo ./scripts/install.sh
```

**Gerät → Repo:** Wurde direkt auf dem Gerät etwas geändert, die Datei mit `scp`
holen (Beispiel von Windows aus, im Repo-Ordner):

```powershell
scp <benutzer>@<IP>:/etc/<pfad>/<datei> rootfs/etc/<pfad>/
```

**Welche Dateien wurden auf einem Gerät geändert?**

```bash
# Paket-Konfigdateien, die vom Auslieferungszustand abweichen (unabhängig vom Datum)
sudo dpkg --verify | grep ' c /etc'

# Wann wurde installiert?
ls -ld --time-style=full-iso /var/log/installer

# Alle Dateien in /etc mit Änderungszeit, chronologisch
sudo find /etc -type f -printf '%TY-%Tm-%Td %TH:%TM  %p\n' | sort

# Nur Dateien, die in einem Zeitfenster geändert wurden (Datum + Uhrzeit)
sudo find /etc -type f -newermt '2026-03-01 14:30' ! -newermt '2026-03-01 18:00'
```

## Neues Gerät aus Backup aufsetzen

Gerät defekt oder neu installiert? Mit einem USB-Stick, auf dem
`system-backup` gesichert hat (Ordner `AdGuard-Backup/`), ist alles in wenigen
Minuten wie vorher:

1. Neu installieren wie im [Schnellstart](#schnellstart) (Schritte 1–5).
2. Den **AdGuard-Einrichtungsassistenten nicht durchklicken**.
3. USB-Stick mit dem Backup einstecken und anmelden. Nach der Passwortänderung
   erscheint:
   ```
   Gefunden: Stand 19.10.2026 03:30 + Systemeinstellungen, USB-Stick HP_TOOLS (vfat, 959M)
     1) AdGuard + Systemeinstellungen übernehmen (empfohlen)
     2) nur AdGuard übernehmen
     3) nichts übernehmen, neu einrichten
   ```
   Enthält das Backup keine Systemeinstellungen (z.B. von einer älteren
   Version), gibt es nur „AdGuard übernehmen“ und „nichts übernehmen“.
4. **1** wählen: AdGuard ist sofort wiederhergestellt (Filter, Regeln, Clients,
   Admin-Zugang). Die folgenden Fragen (Hostname, Neustart-Plan, Cockpit, IP)
   sind mit den alten Werten vorausgefüllt, einfach mit Enter bestätigen.

> **Feste IP:** Läuft das alte Gerät noch, darf es nicht dieselbe IP haben.
> Vorher ausschalten oder bei der Frage eine andere Adresse eintragen.

Später lässt sich ein Backup jederzeit mit `sudo system-backup` → **4** vom
Stick zurückspielen (nur AdGuard).

## Wartung & Troubleshooting

| Aufgabe | Befehl |
|---------|--------|
| **Übersicht anzeigen** (wie nach dem Login) | `status` |
| Ersteinrichtung verfolgen | `journalctl -fu system-firstboot` |
| Status AdGuard | `systemctl status AdGuardHome` |
| AdGuard neu starten | `sudo systemctl restart AdGuardHome` |
| AdGuard-Update | Webinterface oder `sudo /opt/AdGuardHome/AdGuardHome --update` |
| Firewall-Regeln | `sudo ufw status verbose` |
| Port 3000 schließen (nach Ersteinrichtung) | `sudo ufw delete allow 3000/tcp` |
| fail2ban-Status / IP entsperren | `sudo fail2ban-client status sshd` · `sudo fail2ban-client set sshd unbanip <IP>` |
| Speicherplatz | `df -h /` · `sudo du -xh / --max-depth=2 \| sort -h \| tail` |
| Journal-Größe | `journalctl --disk-usage` |
| Letzte Auto-Updates | `less /var/log/unattended-upgrades/unattended-upgrades.log` |
| Port 53 belegt? | `sudo ss -tulpn \| grep ':53'` |
| Uhrzeit / Zeitsync prüfen | `timedatectl` (erwartet: „System clock synchronized: yes“) |
| Neustart-Plan anzeigen / ändern | `systemctl list-timers system-reboot.timer` · `sudo system-setup` |
| Watchdog aktiv? | `sudo wdctl` |

Hinweis zum nächtlichen Neustart: Währenddessen (ca. 1 Minute) ist DNS im Netz
nicht erreichbar. Uhrzeit und Rhythmus lassen sich mit `sudo system-setup` ändern.

## Tipps für den Betrieb

- **AdGuard Home selbst aktualisieren:** Die automatischen Updates betreffen nur
  Debian, **nicht AdGuard Home**. Ist eine neue Version verfügbar, zeigt das
  AdGuard-Dashboard oben einen Hinweis; das Update ist dann ein Klick. Einfach ab
  und zu ins Dashboard schauen.
- **Abfrageprotokoll begrenzen:** AdGuard speichert standardmäßig alle
  DNS-Anfragen der letzten 90 Tage. Das kann auf Dauer über 1 GB werden, was auf
  der kleinen eMMC knapp wird. Empfehlung: in AdGuard unter
  *Einstellungen → Allgemeine Einstellungen → Protokoll* die Aufbewahrung auf
  **7 Tage** (oder 24 Stunden) stellen.

- **IPv6 beachten:** Viele Router (z.B. FritzBox) verteilen per IPv6 zusätzlich
  sich selbst als DNS-Server. Dann fragen Geräte am AdGuard vorbei. Abhilfe: im
  Router auch für IPv6 den Wyse als DNS eintragen oder die IPv6-DNS-Verteilung
  abschalten. Prüfen: Im AdGuard-Dashboard sollten alle Geräte auftauchen.
- **Backups der AdGuard-Einstellungen** laufen automatisch: Alle Einstellungen
  (Filter, eigene Regeln, Clients, Admin-Zugang) stecken in einer Datei
  (`/opt/AdGuardHome/AdGuardHome.yaml`). Sie wird **täglich um 03:30 gesichert,
  wenn sie sich geändert hat**; die **letzten 7 Versionen** bleiben in
  `/var/backups/system-backup/`. Zusätzlich wird der aktuelle Stand der
  **Systemeinstellungen** aus `system-setup` gesichert (`system-setup.conf`).
  Verwalten mit:
  ```bash
  sudo system-backup
  ```
  Das zeigt alle Versionen und bietet an:
  1. **jetzt sichern**
  2. **Version wiederherstellen**: Der aktuelle Stand wird vorher gesichert;
     startet AdGuard mit der alten Version nicht, wird automatisch zurückgerollt.
  3. **auf USB-Stick kopieren**: eine Version oder alle (Enter), in den Ordner
     `AdGuard-Backup/` auf dem Stick
  4. **von USB-Stick wiederherstellen**
  5. **Sicherung zum Download bereitlegen** (für WinSCP/`scp`): eine Version
     plus Systemeinstellungen als **ein Archiv** im Home-Ordner
     (`AdGuard-Backup_<hostname>_<datum>.tar.gz`)
  6. **bereitgelegte Dateien löschen**: erscheint nur, solange solche Dateien im
     Home-Ordner liegen (nach dem Herunterladen)

  USB-Sticks mit FAT32, exFAT, NTFS oder ext4 werden erkannt. Bei mehreren
  Sticks wird gefragt. Der Stick ist nur während des Kopierens eingehängt (schützt
  vor Datenverlust bei Stromausfall); er kann danach stecken bleiben oder
  abgezogen werden.

  Welcher Stick steckt, zeigt der **Anmeldebildschirm** (aktualisiert sich beim
  Einstecken/Abziehen) und `status`, dort zusätzlich frei/belegt und die Anzahl
  der Backups darauf (dafür wird der Stick kurz nur lesend eingehängt).
  Protokoll aller Ein-/Aussteckvorgänge: `sudo journalctl -t system-usb`

  **Stick dauerhaft stecken lassen:** Gibt es auf einem eingesteckten Stick den
  Ordner `AdGuard-Backup/` (entsteht beim ersten Kopieren mit Menüpunkt **3**), kopiert die tägliche
  Sicherung jede neue Version automatisch mit darauf. Auf dem Stick bleiben die
  letzten 30 Versionen.

  **Zusätzlich ab und zu eine Kopie außerhalb des Geräts aufbewahren.** Die
  automatischen Sicherungen liegen auf derselben eMMC und helfen nicht, wenn sie
  kaputtgeht. Am einfachsten: USB-Stick einstecken, `sudo system-backup` →
  **3** → **Enter** für alle. Alternativ per „Download bereitlegen“ und
  [WinSCP](https://winscp.net) (grafisch, Anmeldung wie bei SSH) oder PowerShell:
  ```powershell
  scp "<benutzer>@<IP>:AdGuard-Backup_*.tar.gz" .
  ```
  Entpackt (Windows 11: Rechtsklick → *Alle extrahieren*, sonst z.B. 7-Zip)
  ergibt das den Ordner `AdGuard-Backup/`. So auf einen USB-Stick kopiert, wird
  er bei einer Neuinstallation gefunden wie ein mit Menüpunkt **3** erstellter.

  **Nach einer Neuinstallation wiederherstellen:** siehe
  [Neues Gerät aus Backup aufsetzen](#neues-gerät-aus-backup-aufsetzen).

  Die Datei enthält den (verschlüsselten) Admin-Zugang, also sicher aufbewahren.
- **Gerätenamen statt IP-Adressen im Dashboard:** In AdGuard unter
  *Einstellungen → DNS-Einstellungen → Private Reverse-DNS-Server* die IP des
  Routers eintragen (z.B. `192.168.178.1` bei einer FritzBox) und „Private
  Reverse-DNS-Server verwenden“ aktivieren. Dann zeigt AdGuard „Laptop“ oder
  „Handy“ statt `192.168.178.23`. Ohne diese Einstellung steht im Protokoll die
  harmlose Meldung `private rdns resolution failed`.
- **Port 3000** wird nach dem Einrichtungsassistenten nicht mehr gebraucht:
  `sudo ufw delete allow 3000/tcp`.

## Hardware & BIOS

| Komponente | Dell Wyse 3040 |
|------------|----------------|
| CPU        | Intel Atom x5-Z8350, 4 Kerne, 1,44 GHz |
| RAM        | 2 GB DDR3L (verlötet) |
| Speicher   | 8 GB oder 16 GB eMMC (verlötet) |
| Netzwerk   | 1 GbE |
| Verbrauch  | ca. 3–5 W |
| Boot       | nur UEFI |

- **F2** beim Start: BIOS-Setup · **F12**: Bootmenü
- Standard-BIOS-Passwort: `Fireport`
- Empfohlen für Dauerbetrieb: *Power Management → AC Recovery = **Power On***,
  damit der Wyse nach einem Stromausfall von selbst wieder startet.
- Startet der Stick nicht: im BIOS *Secure Boot* deaktivieren und
  *USB Boot* aktivieren.

## Andere Hardware

Das Projekt ist nicht an den Wyse 3040 gebunden. Die USB-Installation läuft auf
praktisch jedem **64-Bit-PC (x86-64) mit UEFI**, z.B. andere Thin Clients
(Fujitsu Futro, HP t-Serie), Mini-PCs oder alte Laptops.

**Mindestens:** 1 GB RAM, 8 GB Speicher, Netzwerkkabel.

Was sich je nach Hardware anpasst:

| Was | Verhalten |
|-----|-----------|
| Zielfestplatte | erste interne Platte: eMMC → NVMe → SATA. USB-Laufwerke, Wechseldatenträger und SD-Karten werden übersprungen. ⚠️ Bei mehreren internen Platten wird die **erste** gelöscht. |
| Wyse-Fix | wird nur auf einem erkannten Wyse 3040 eingespielt ([`hardware/`](hardware/)) |
| Microcode | Intel oder AMD, je nach Prozessor |
| Watchdog | nutzt den vorhandenen Watchdog-Chip; ohne Chip passiert nichts |

**Nicht unterstützt** von der USB-Installation:

- **Alte PCs ohne UEFI** (nur Legacy-BIOS): Der Stick startet dort zwar, zeigt
  aber nur das normale Debian-Menü. Dann Debian manuell installieren und
  `bootstrap.sh` nutzen ([Alternative](#alternative-debian-selbst-installieren)).
- **Raspberry Pi / ARM:** Es gibt keine passende ISO. Debian oder Raspberry Pi
  OS installieren und `bootstrap.sh` nutzen. Das Script lädt automatisch die
  ARM-Version von AdGuard (ungetestet).

## Sprachen und Regionen

Ein USB-Stick für alle Sprachen: Im Bootmenü steht unter
`AdGuard Home: install / installieren` je Land ein Eintrag, der Sprache,
Tastatur und Zeitzone ausdrücklich nennt:

```
English | Keyboard: English US (us) | Time zone: UTC
English | Keyboard: English UK (gb) | Time zone: Europe/London
Deutsch | Tastatur: Deutsch (de) | Zeitzone: Europe/Berlin
Deutsch | Tastatur: Deutsch (de) | Zeitzone: Europe/Vienna
Deutsch | Tastatur: Schweizerdeutsch (ch) | Zeitzone: Europe/Zurich
```

Englisch (USA, Zeitzone UTC) ist vorausgewählt. Die Wahl legt fest:

| Was | Woher |
|-----|-------|
| Texte aller Menüs, Meldungen, Login-Banner, `status` | `lang/<sprache>.sh` – fehlt eine Übersetzung, erscheint der englische Text |
| Tastatur, Zeitzone, System-Locale | vom Debian-Installer gesetzt |
| Datums- und Zahlenformat, Zeitserver (NTP) | `region/<land>.conf`, auf dem Gerät `/etc/system-region.conf` |

AdGuard Home und Cockpit richten sich nach der Sprache des Browsers.
**Backups** speichern keine Texte, nur Werte; sie lassen sich zwischen Geräten
mit unterschiedlicher Sprache übertragen.

**Nachträglich ändern** (Sprache und Region werden bewusst nicht im Setup
abgefragt):

```bash
sudo dpkg-reconfigure keyboard-configuration   # Tastatur
sudo timedatectl set-timezone Europe/Berlin    # Zeitzone (Liste: timedatectl list-timezones)
sudo /opt/system-setup/scripts/set-region.sh de_DE && sudo /opt/system-setup/scripts/install.sh
                                               # Texte, Datumsformat, Zeitserver
```

> Neustart (Standard 04:00) und Backup (03:30) laufen in der Zeitzone des
> Geräts. Bei UTC kann das tagsüber sein – dann Zeitzone setzen oder in
> `sudo system-setup` eine andere Uhrzeit wählen.

**Weitere Sprache oder weiteres Land ergänzen** (ohne Programmänderung, gerne
als Pull Request):

- **Land:** `region/<locale>.conf` anlegen (Vorlage: eine vorhandene Datei),
  z.B. `region/fr_FR.conf`. Das Bootmenü bekommt beim Bauen automatisch einen
  Eintrag; `ORDER=` bestimmt die Reihenfolge.
- **Sprache:** `lang/en.sh` als `lang/<sprache>.sh` kopieren und übersetzen
  (Regeln stehen oben in der Datei). `./scripts/check-lang.sh` zeigt fehlende
  Texte und falsche Platzhalter.

Ein v1.0-Gerät (nur Deutsch) bleibt nach `sudo system-setup --update` deutsch:
Die Region wird aus der System-Locale `de_DE.UTF-8` erkannt.

## Lizenz & Rechtliches

- Die Scripts und Konfigurationsdateien in diesem Repository stehen unter der
  [MIT-Lizenz](LICENSE).
- Die ISO basiert auf der **unveränderten offiziellen Debian-Netinstall-ISO**;
  hinzugefügt werden nur die Dateien dieses Repos. Debian ist freie Software und
  darf weitergegeben werden. Der Quellcode aller Debian-Pakete ist bei Debian
  verfügbar ([cdimage.debian.org](https://cdimage.debian.org/cdimage/release/),
  [snapshot.debian.org](https://snapshot.debian.org/)).
- **AdGuard Home ist nicht in der ISO enthalten.** Es wird bei der Installation
  direkt von den offiziellen AdGuard-Servern geladen und steht unter der
  [GPL-3.0](https://github.com/AdguardTeam/AdGuardHome/blob/master/LICENSE.txt).
- Dies ist ein privates Hobbyprojekt ohne Verbindung zu AdGuard Software Ltd.,
  Dell Technologies oder dem Debian-Projekt. Alle Marken gehören ihren
  jeweiligen Inhabern. Nutzung auf eigene Gefahr.
