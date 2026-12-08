# Hafenkampf Discord Bot

Dieser Bot hilft dir, Hafenschlachten in `World of Sea Battle` zu planen.

Funktionen:

- `/schlacht-anlegen` erstellt eine neue Hafenschlacht
- Der Bot postet eine Uebersicht mit allen wichtigen Infos
- Die Schlachterstellung nutzt feste Schiffsauswahlen aus einer lokalen Datenbank
- Die Schiffsdaten sind in `data/ships.json` nach `tree` getrennt
- `/schlacht-anlegen` arbeitet jetzt in 3 Schritten mit Input-Feldern
- Datum, Uhrzeit und Schiffklassen werden ueber Select-Felder statt Freitext gesetzt
- Das Treffpunktdatum ist immer identisch mit dem Schlachtdatum
- Die Treffpunktuhrzeit wird aktuell frei per Feld eingetragen
- Schiffsklassen werden beim Anlegen per Mehrfachauswahl ueber Select-Feld ausgewaehlt
- Mitglieder koennen sich ueber ein Auswahlmenue genau in die vom Ersteller vorgegebenen Klasse-Stufe-Kombinationen eintragen
- Mitglieder koennen ihre Anmeldung wieder entfernen
- Der Bot zeigt aktuelle Anmeldungen im Verhaeltnis zur maximalen Spielerzahl
- Volle Schlachten koennen nicht ueberbucht werden
- Daten werden lokal in `data/battles.json` gespeichert

## Voraussetzungen

- Node.js 22 oder neuer
- Ein Discord Bot mit aktivierten Privileged Gateway Intents ist nicht noetig

## Installation

1. Abhaengigkeiten installieren:

```bash
npm install
```

2. `.env.example` nach `.env` kopieren und ausfuellen:

```env
DISCORD_TOKEN=dein_bot_token
CLIENT_ID=deine_application_id
GUILD_ID=deine_test_server_id
```

`GUILD_ID` ist optional, aber fuer Tests empfohlen, weil Slash-Commands dann sofort sichtbar sind.

3. Bot starten:

```bash
npm start
```

## Raspberry Pi per SSH verwalten

Diese Anleitung geht davon aus, dass Raspberry Pi OS bereits installiert ist
und der Discord-Bot auf dem Pi unter `~/port_battle` liegt.

### Von Windows aus anmelden

1. Stelle sicher, dass der Pi eingeschaltet ist und dein PC im selben Heimnetz ist.
2. Öffne auf dem PC **PowerShell**. Melde dich mit dem Benutzer `marco` und der zuletzt bekannten IP-Adresse des Pi an:

   ```powershell
   ssh marco@192.168.178.113
   ```

3. Vergleiche bei der ersten Verbindung den angezeigten SSH-Fingerabdruck mit dem des Pi. Den Fingerabdruck kannst du direkt am Pi mit `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` anzeigen, wenn SSH einen ED25519-Schlüssel meldet. Bei Übereinstimmung bestätigst du mit `yes`.
4. Gib das Passwort des Pi-Benutzers ein. Bei der Eingabe bleiben die Zeichen unsichtbar.

Mit dem Prompt `marco@dc-bot-pi:~ $` bist du auf dem Pi. Führe die folgenden
Linux-Befehle in dieser SSH-Sitzung aus. Mit `exit` kehrst du zu PowerShell zurück.

### IP-Adresse finden und Verbindungsfehler beheben

Wenn sich die IP-Adresse geändert hat, versuche es über den Hostnamen:

```powershell
ssh marco@dc-bot-pi.local
```

Falls Windows den Namen nicht auflösen kann, suche in der FRITZ!Box unter
**Heimnetz → Netzwerk** nach `dc-bot-pi` und verwende die dort angezeigte
IPv4-Adresse im `ssh`-Befehl. Mit Bildschirm und Tastatur kannst du die
IP-Adresse direkt am Pi mit `hostname -I` anzeigen.

| Meldung | Was du prüfen kannst |
| --- | --- |
| `Could not resolve hostname` | Verwende die IP-Adresse aus der FRITZ!Box. |
| `Connection timed out` | Prüfe Strom, LAN-Kabel, Heimnetz und die aktuelle IP. |
| `Connection refused` | Prüfe am Pi mit `sudo systemctl status ssh`, ob SSH läuft. Falls deaktiviert, aktiviere es mit `sudo raspi-config` unter **Interface Options → SSH**. |
| `Permission denied` | Prüfe den Benutzernamen `marco` und die eingerichtete Anmeldemethode (Passwort oder SSH-Schlüssel). |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Prüfe, ob die IP noch zum Pi gehört. Vergleiche den Fingerabdruck direkt am Pi, etwa nach einer Neuinstallation, bevor du den gespeicherten Schlüssel ersetzt. |

### Bot auf dem Pi verwalten

```bash
cd ~/port_battle
pm2 status
pm2 logs port-battle-bot --lines 30 --nostream
```

`pm2 status` zeigt den Prozessstatus. Im Startprotokoll bestätigt `Bot online als ...`
die Anmeldung bei Discord. Die SSH-Sitzung kannst du schließen, während der Bot
unter PM2 weiterläuft. Mit `systemctl is-enabled pm2-marco` prüfst du, ob der
PM2-Dienst beim Start des Pi aktiviert ist.

Wenn du die Discord-Konfiguration ändern willst, öffne auf dem Pi
`nano ~/port_battle/.env`. Halte den Bot-Token privat. Bei `Missing Access`
prüfe, ob der Bot auf dem gemeldeten Discord-Server eingeladen ist und ob
dessen ID in `GUILD_IDS` noch benötigt wird. `GUILD_IDS` hat Vorrang vor
`GUILD_ID`. Starte den Bot nach Änderungen mit `pm2 restart port-battle-bot` neu.

### Git-Update einspielen

Sobald der Fix auf GitHub in `main` liegt, führe auf dem Pi aus:

```bash
cd ~/port_battle && git pull --ff-only origin main && npm ci && npm run check && pm2 restart port-battle-bot
```

Jeder Schritt läuft erst nach Erfolg des vorherigen. Wenn Git wegen lokaler
Änderungen abbricht, prüfe sie mit `git status` und `git diff`, bevor du sie
zurückstellst oder übernimmst. Prüfe nach dem Update das PM2-Protokoll und
teste einen Slash-Befehl in Discord.

`.env`, `data/battles.json` und `data/settings.json` sind lokale Dateien auf
dem Pi. Sichere sie regelmäßig und überschreibe sie bei Updates nicht mit
Kopien vom PC.

## Bot zu Discord hinzufuegen

Benutzte OAuth2-Scopes:

- `bot`
- `applications.commands`

Minimal noetige Bot-Berechtigungen:

- `Kanaele ansehen`
- `Nachrichten senden`
- `Links einbetten`
- `Nachrichtenverlauf anzeigen`
- `Slash-Befehle verwenden`

Konkreter Invite-Link fuer die aktuelle Application:

```text
https://discord.com/oauth2/authorize?client_id=1518550504299434004&permissions=2147568640&integration_type=0&scope=bot+applications.commands
```

Hinweise:

- Privileged Gateway Intents muessen fuer diesen Bot nicht aktiviert werden.
- Der Bot selbst braucht keine `Administrator`-Berechtigung.
- Im Bot duerfen nur Server-Administratoren die Einrichtungsbefehle ausfuehren.
- Nach dem Einladen zuerst `/schlacht-planer-kanal-zuweisen` verwenden, damit der Zielkanal fuer den Schlacht-Planer gesetzt wird.

## Slash-Command

Der Command `/schlacht-anlegen` erwartet keine direkten Slash-Optionen mehr.

Der Ablauf ist:

1. Allgemeine Angaben
   Name sowie getrennte Gildenfelder
2. Treffpunkt
   Ort, Datum und Uhrzeit
3. Flotte
   Anzahl Personen, Schiffklassen und Schiffstufen

Wichtig:

- Zwischen den Schritten gibt es jeweils einen `Weiter`-Button, weil Discord kein Modal direkt aus einem anderen Modal oeffnen kann.
- Für `Ausrichter`, `Unterstützende` und `Gegner` gibt es eigene Input-Felder.
- Schlacht-Ort wird aktuell per Select-Feld aus der Liste der verfuegbaren Orte gewaehlt.
- Schlachtdatum wird ueber ein Datums-Select gesetzt.
- Schlachtuhrzeit wird ueber zwei Select-Felder gesetzt: Stunde und Minute.
- Treffpunkt-Ort und Treffpunkt-Datum werden ebenfalls ueber Select-Felder gesetzt.
- Schiffsklassen werden ueber ein Mehrfachauswahl-Select gesetzt.
- Spieleranzahl wird ueber ein Select-Feld gesetzt.
- Schiffstufen werden kommagetrennt eingegeben, z. B. `1,2,3`
- Wenn aus Klassen x Stufen mehr als 25 Anmeldeoptionen entstehen, blockiert der Bot die Erstellung, weil Discord-Select-Menues nur 25 Optionen erlauben.

Die Datenbank ist aktuell in diese Trees getrennt:

- `fast`
- `combat`
- `heavy`
- `siege`
- `imperial`

Beim Anlegen einer Schlacht sind `schiff_tree`, `schiff_name` und freie `schiffskategorien` nicht noetig.
Die Anmeldung laeuft ueber die ausgewaehlten Kombinationen aus Schiffsklasse und Schiffsstufe der Schlacht.

Beispiel fuer `schiffskategorien`:

```text
Linienschiff, Fregatte, Support
```

## Naechste sinnvolle Erweiterungen

- Rollenbasierte Rechte fuer Schlachtleiter
- `/schlacht-liste` und `/schlacht-schliessen`
- Automatische Erinnerungen vor Treffpunkt und Kampfbeginn
- Export der Anmeldungen als Text oder CSV
