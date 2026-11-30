# Änderungen

Neueste Version oben. Diese Liste zeigt auch `sudo system-setup --update` vor
einem Update an. Änderungen, die nur bei einer **Neuinstallation** wirken (z.B.
Installer, Partitionierung), sind entsprechend gekennzeichnet.
English version: [CHANGELOG.md](CHANGELOG.md)

## v1.3.2

- `system-backup` → **5** (zum Download bereitlegen) legt jetzt **ein Archiv**
  an: die gewählte AdGuard-Version **plus Systemeinstellungen**
  (`AdGuard-Backup_<hostname>_<datum>.tar.gz`). Entpackt ergibt es den Ordner
  `AdGuard-Backup/` – so auf einen USB-Stick kopiert, findet ihn eine
  Neuinstallation direkt.
- Neuer Menüpunkt **6**: löscht die bereitgelegten Dateien im Home-Ordner
  wieder (statt `rm …`). Er erscheint nur, solange dort welche liegen, auch
  einzelne `AdGuardHome-*.yaml` von früheren Versionen.

## v1.3.1

- Update-Hinweis (Setup-Schritt 6) prüft jetzt auch **AdGuard Home**: Gibt es
  eine neue Version, zeigen `status` und die Begrüßung unter der AdGuard-Zeile
  „Update verfügbar: v…“. Quelle ist dieselbe wie für den Hinweis im
  AdGuard-Webinterface; aktualisiert wird AdGuard weiterhin dort. Wer den
  Update-Hinweis schon eingeschaltet hat, muss nichts tun.

## v1.3.0

- Neu: Update-Hinweis (Setup-Schritt 6, Vorauswahl nein). Sucht einmal am Tag
  auf GitHub nach einer neuen Version dieses Projekts. Gibt es eine, zeigen
  `status` und die Begrüßung unter der installierten Version „Update verfügbar:
  v1.x.x“. Installiert wird nichts, das Update startet man weiterhin selbst mit
  `sudo system-setup --update`. Die Einstellung wird mitgesichert. Nach dem
  Update weist die Begrüßung auf die neue Frage im Setup hin.

## v1.2.3

- Setup-Schritt Passwort: Der Benutzer wird aus einer nummerierten Liste
  gewählt (der angemeldete ist vorausgewählt), statt den Namen einzutippen. Das
  alte Passwort wird dabei nicht abgefragt (das Setup läuft mit Admin-Rechten).

## v1.2.2

- Setup-Schritt Administrator: Nach dem Wechsel weg von `adguard` bietet das
  Setup jetzt „unverändert lassen“ (Vorauswahl), „weiteren Administrator
  anlegen“ und „anderen Administrator löschen“ an. So lässt sich der Name auch
  später noch ändern. Der gerade angemeldete Benutzer wird nie gelöscht.

## v1.2.1

- Fehler behoben: Mit fester IP zeigte der Login-Banner am Monitor nach dem
  Start `127.0.1.1` statt der IP (die Adresse ist dann schon gesetzt, bevor
  das Kabel verbunden ist, und der Banner wurde nicht neu gezeichnet). Der
  Banner nennt jetzt die Netzwerkkarte ausdrücklich.
- Netzwerk-Schritt im Setup: Bei mehreren Kabel-Netzwerkkarten fragt das Setup,
  welche mit dem Heimnetz verbunden ist (mit IP und Verbindungsstatus). Die Wahl
  wird nur lokal gespeichert, nicht im Backup – auf anderer Hardware heißen die
  Karten anders. Bei einer Karte gibt es keine Frage.

## v1.2.0

- **Neue Befehlsnamen:** `adguard-setup` heißt jetzt **`system-setup`**,
  `adguard-backup` heißt **`system-backup`** (die alten Namen klangen nach
  AdGuard Home selbst). Die alten Befehle gibt es nach dem Update nicht mehr.
- Das Update stellt alles automatisch um: Einstellungen, Region, Backups,
  Neustart-Plan, Dienste und Pfade (`/etc/system-setup.conf`,
  `/var/backups/system-backup` …). Der Ordner `AdGuard-Backup/` auf dem
  USB-Stick bleibt; alte Sticks werden weiter erkannt.
- Neu im Setup: **eigener Administrator** statt des öffentlich bekannten
  Benutzers `adguard` (optional, Vorauswahl nein). Beim nächsten Setup als
  neuer Benutzer lässt sich `adguard` löschen.
- Neu: `sudo system-setup --update VERSION` aktualisiert auf eine bestimmte
  Version. Releases können eine Mindestversion verlangen (`MIN_UPDATE_FROM`);
  zu alte Geräte werden dann abgelehnt, bevor etwas geändert wird.
- Nach dem Update weist die Begrüßung darauf hin, `sudo system-setup`
  auszuführen (neue Frage zum Administrator).

## v1.1.0

- Neu: **mehrsprachig**. Im Bootmenü werden Sprache und Land gewählt
  (Englisch, Deutsch für Deutschland/Österreich/Schweiz); Englisch ist
  vorausgewählt (nur bei Neuinstallation).
- Alle Texte (Menüs, Meldungen, Login-Banner, `status`) kommen aus
  Sprachdateien (`lang/`); Datums- und Zahlenformat sowie Zeitserver aus der
  Region (`region/`). Weitere Sprachen und Länder lassen sich ohne
  Programmänderung ergänzen.
- Bestehende Geräte bleiben nach dem Update deutsch (Region wird aus der
  System-Locale erkannt).
- Neustart-Schritt im Setup zeigt die Uhrzeit und Zeitzone des Geräts.
- Fehler behoben: Die Tastatur am Gerät hatte immer US-Layout (das Paket
  `console-setup` fehlte). Neue Installationen übernehmen das Layout aus dem
  Bootmenü; bestehende Geräte ohne Tastatureinstellung bekommen beim Update das
  Layout der Region (Deutsch: `de`).
- Die README ist jetzt Englisch, die deutsche Fassung steht in `README.de.md`.

## v1.0.1

- Login-Banner und `status` zeigen die AdGuard-Adresse mit dem im
  Einrichtungsassistenten gewählten Port (bei Port 80 wie bisher ohne).
- `status` weist darauf hin, wenn dieser Port in der Firewall nicht offen ist,
  und nennt den Befehl zum Öffnen.

## v1.0.0

- Erste stabile Version (Deutsch). Inhaltlich gleich wie v0.9.2, auf dem
  Dell Wyse 3040 vollständig getestet: Installation, Grundeinrichtung, Backup
  und Wiederherstellung (auch per USB-Stick), Neustart-Plan, Projekt-Update.

## v0.9.2

- Fehler behoben: `adguard-setup --update` meldete am Ende „tmp ist nicht
  gesetzt“ und ließ den Download-Ordner in `/tmp` liegen. Die Meldung kommt
  beim Update auf diese Version noch ein letztes Mal.
- Begrüßung: Der Hinweis „Das Setup hat neue Einstellungen“ steht jetzt
  auffälliger ganz unten, direkt über der Eingabezeile, mit rotem „[!] NEU“.

## v0.9.1

- Neu: `sudo adguard-setup --version` zeigt die installierte Projektversion.

## v0.9.0

- Neu: **Projekt-Update** mit `sudo adguard-setup --update`. Es prüft das neueste
  Release auf GitHub, zeigt die Änderungen, legt ein Backup an und spielt die
  neue Version ein. AdGuard Home selbst wird dabei nicht verändert.
- Port 3000 (AdGuard-Einrichtungsassistent) wird nur noch geöffnet, solange
  AdGuard nicht eingerichtet ist. Ein geschlossener Port bleibt so auch nach
  einem Update geschlossen.
- `adguard-setup.conf` enthält jetzt eine Formatversion (`CONF_VERSION`).
- Kommt nach einem Update eine neue Frage ins Setup, weist die Begrüßung darauf
  hin, `sudo adguard-setup` erneut auszuführen.
- Fehler behoben: Beim erneuten Ausführen von `adguard-setup` schlug der
  Neustart-Schritt immer „wöchentlich, Sonntag“ vor statt des eingerichteten
  Plans. Jetzt übernimmt Enter den bisherigen Plan.

## v0.8.4

- USB-Stick: keine Meldungen mehr in offenen Terminals; die Info steht im
  Anmeldebildschirm, in `status` und im Protokoll (`journalctl -t adguard-usb`).

## v0.8.3

- Backup-Menü: Versionen werden erst im Auswahlschritt nummeriert, mit
  „0) zurück“; gleiches Schema bei der Auswahl des USB-Sticks.
- Anmeldebildschirm: USB-Stick-Zeile im Kasten.
- Erster Start wartet auf Internet und zeigt „Warte auf Internet“ statt
  „fehlgeschlagen“ (nur bei Neuinstallation).

## v0.8.2

- Anzeige eingesteckter USB-Sticks im Anmeldebildschirm und in `status`
  (frei/belegt, Anzahl Backups).

## v0.8.1

- „Jetzt sichern“ bietet auch ohne Änderungen eine Sicherung an.

## v0.8

- Standardpasswort vereinfacht: `adguard` (nur bei Neuinstallation).
- Installation immer per Netzwerkkabel, nie per WLAN (nur bei Neuinstallation).

## v0.1 – v0.7

- Testphase: automatische Installation, Grundeinrichtung, Backups mit USB-Stick,
  Login-Banner, Systemübersicht, Watchdog, Zeitsynchronisation.
