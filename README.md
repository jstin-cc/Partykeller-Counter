# Getränke-Counter Partykeller 🍺

Gäste zählen ihre Biere und Shots über das Handy, ein Fernseher zeigt die
dauerhafte All-Time-Rangliste. Läuft komplett im lokalen WLAN auf einem
Laptop oder Raspberry Pi — keine Internet-Abhängigkeit.

Es gibt **zwei Bereiche** mit gleichen Funktionen und komplett getrennten
Daten: **Partykeller** (`/partykeller`, dunkelgrün) und **Youngstars**
(`/youngstars`, Navy mit Orange und eigenem Neon-Logo, ohne Baum-Footer).
Die Startseite `/` fragt zuerst, wo gezählt wird. Jeder Bereich hat eigene
Nutzer, Rangliste, Fun-Facts, Archiv, TV-Einstellungen und einen eigenen
Admin-Zugang (Youngstars: `YOUNGSTARS_ADMIN_PASSWORD`).

**Status:** Funktional komplett (M0–M8) — Login, Nutzer-Dashboard,
TV-Scoreboard mit QR-Code und Admin-Bereich laufen live über WebSocket.
Offene Restpunkte in [PROGRESS.md](PROGRESS.md).

## Voraussetzungen

- **Node.js 20 LTS oder neuer** (aktuelles LTS empfohlen). `better-sqlite3`
  bringt dafür fertige Binaries mit — es muss nichts kompiliert werden, keine
  Visual-Studio-Build-Tools nötig.
- **Git**.
- Unter **Windows** muss PowerShell einmalig Skripte erlauben, sonst
  verweigert es `npm` — siehe
  [Windows: `npm` wird von PowerShell blockiert](#windows-npm-wird-von-powershell-blockiert).

## Erste Einrichtung

**macOS/Linux (bash):**

```bash
git clone https://github.com/jstin-cc/Partykeller-Counter.git
cd Partykeller-Counter
npm install
cp .env.example .env          # ADMIN_PASSWORD und TOKEN_SECRET setzen
npm run seed                  # optional: Testnutzer (PIN 1111)
npm start                     # http://localhost:3000
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/jstin-cc/Partykeller-Counter.git
cd Partykeller-Counter
npm install
Copy-Item .env.example .env   # ADMIN_PASSWORD und TOKEN_SECRET setzen
npm run seed                  # optional: Testnutzer (PIN 1111)
npm start                     # http://localhost:3000
```

> Die `.env` muss `ADMIN_PASSWORD`, `YOUNGSTARS_ADMIN_PASSWORD` und
> `TOKEN_SECRET` enthalten (Vorlage: `.env.example`), sonst startet der Server
> bewusst nicht. Ein sicheres `TOKEN_SECRET` erzeugst du z. B. mit
> `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.

### Windows: `npm` wird von PowerShell blockiert

PowerShell verbietet standardmäßig jedes Skript (`Restricted`) — auch das
`npm.ps1`, das hinter dem `npm`-Befehl steckt. Der Fehler sieht so aus:

```
npm : Die Datei "C:\Program Files\nodejs\npm.ps1" kann nicht geladen werden,
da die Ausführung von Skripts auf diesem System deaktiviert ist.
```

Einmalig für den eigenen Benutzer freischalten — **kein Admin nötig**, gilt
dauerhaft für alle künftigen Fenster:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Wenn du nichts dauerhaft ändern willst, reicht das hier — gilt aber nur für
das gerade offene Fenster und muss nach jedem Neustart der Konsole wieder
gesetzt werden:

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

Aktuellen Stand prüfen mit `Get-ExecutionPolicy -List`. Steht bei
`CurrentUser` schon `RemoteSigned`, ist alles erledigt und der Befehl wird
nicht noch einmal gebraucht.

`RemoteSigned` erlaubt lokal erstellte Skripte und verlangt bei aus dem
Internet heruntergeladenen eine gültige Signatur — für eine Entwicklungs-
maschine die übliche Einstellung. In der **Eingabeaufforderung (cmd)** oder im
**Git Bash** tritt das Problem gar nicht auf, dort läuft `npm.cmd` statt
`npm.ps1`.

### Fehler „was compiled against a different Node.js version“

Nach einem Node-Update (z. B. von Node 22 auf 24) bricht `npm start` so ab:

```
Error: The module '...\better_sqlite3.node'
was compiled against a different Node.js version using
NODE_MODULE_VERSION 127. This version of Node.js requires
NODE_MODULE_VERSION 137.
```

`better-sqlite3` enthält ein fertiges Binary, das genau zu einer
Node-Version passt. Es liegt noch das alte im `node_modules`-Ordner, und ein
erneutes `npm install` tauscht es nicht aus, weil sich am Paket selbst
nichts geändert hat. Abhilfe — **die Daten in `data/` bleiben erhalten**:

```powershell
npm rebuild better-sqlite3
npm start
```

Hilft das nicht, `node_modules` ganz löschen und neu installieren (siehe
[Auf neue Version aktualisieren](#auf-neue-version-aktualisieren--neustart)).
Für den Download des passenden Binarys braucht dieser eine Schritt
Internet; danach läuft die App wieder offline.

Die Zeile `npm warn allow-scripts … better-sqlite3` bei `npm install`
(ab npm 11.16) ist nur ein Hinweis: npm will wissen, ob das Paket beim
Installieren ein Skript ausführen darf. Die Freigabe steht in der
`package.json` (`allowScripts`, D-085), mit aktuellem Stand verschwindet
die Warnung.

## Auf neue Version aktualisieren / Neustart

Laufenden Server im Terminal stoppen (**Strg + C**), dann ins Projektverzeichnis
wechseln und aktualisieren.

**Windows (PowerShell):**

```powershell
cd <dein-Projektordner>       # z. B. D:\claude-projects\Partykeller\Partykeller-Counter
git checkout main
git pull
Remove-Item -Recurse -Force node_modules   # nach Dependency-Updates wichtig
npm install
npm start
```

**macOS/Linux (bash):**

```bash
cd <dein-Projektordner>
git checkout main
git pull
rm -rf node_modules           # nach Dependency-Updates wichtig
npm install
npm start
```

Deine Daten (`data/*.db`) und die `.env` sind gitignored und bleiben
beim Update erhalten. Meldet `git pull` „local changes" und du hast am Code
nichts geändert, hilft `git reset --hard origin/main` — das lässt `data/` und
`.env` unangetastet.

Beschwert sich PowerShell hier über `npm`, siehe
[Windows: `npm` wird von PowerShell blockiert](#windows-npm-wird-von-powershell-blockiert).

> **Update auf die Youngstars-Version (D-019):** Einmalig
> `YOUNGSTARS_ADMIN_PASSWORD=<eigenes Passwort>` in die `.env` eintragen —
> ohne diese Zeile startet der Server nicht (die Fehlermeldung sagt es dir).
> Alles andere läuft weiter wie bisher; alte Links/QR-Codes leiten automatisch
> in den Partykeller-Bereich.

## Screens

Jede Route gibt es einmal pro Bereich — unter `/partykeller/…` und
`/youngstars/…`. Alte Links ohne Präfix (z. B. `/tv`) leiten in den
Partykeller-Bereich.

| Route | Screen |
|---|---|
| `/` | Auswahlseite: beide Bereiche als Glas-Tafel mit dem Stand von heute („23 Getränke · 7 dabei“ bzw. „heute noch ruhig“) und Links zum TV. Ist das Handy schon angemeldet, begrüßt sie mit Namenskreis („Servus, Basti!“) und „Weiter zählen ›“ direkt ins Dashboard; bei beiden Bereichen gibt es je einen Knopf |
| `/<bereich>/` | Nutzer-Login (Name wählen/anlegen; PIN optional, rate-limitiert). Das Konto, mit dem sich dieses Handy zuletzt angemeldet hat, steht oben. Beim Anmelden gleiten Namenskreis und Name in den Dashboard-Kopf (View Transitions; ältere Browser wechseln hart) |
| `/<bereich>/onboarding` | Drei Willkommens-Seiten nach dem Anlegen eines Kontos (Getränke tracken, Rangliste auf dem Fernseher, Profil-Tab) mit Punkten, „Weiter“ und „Überspringen“; danach das Dashboard. Nur für neue Konten, beim Anmelden kommt sie nicht |
| `/<bereich>/dashboard` | Nutzer-Dashboard (im Kopf ab dem ersten Abendsieg — gezählt erst, wenn der Abend um 06:00 vorbei ist — ein Lorbeer um den Namenskreis und „n× Tagessieger“) mit zwei Tabs — **Zählen** (oben „Getränke heute“, rechts daneben ▲/▼ mit dem Abstand zum eigenen Schnitt der früheren Abende bis zur gleichen Uhrzeit; darunter drei ganzflächige Knöpfe in der Getränkefarbe — antippen zählt +1, mit Heute & Gesamt direkt auf der Fläche) und **Profil** (eine Ranglisten-Karte, oben umschaltbar zwischen heute und all-time, inkl. wer direkt vor/hinter einem liegt und **„Ganze Rangliste ansehen"** als Blatt von unten mit markierter eigener Zeile, Abende, bester Abend, Ø pro Abend, Verteilung, Anteil am Haus, Abzeichen mit Zähler — u. a. 👑 Tagessieger (erst nach Ende des Abends) und das 🎖 Treue-Abzeichen ab 10 Abenden). Youngstars: Bier steht zuunterst |
| `/<bereich>/tv` | TV-Scoreboard: umschaltbar All-Time / Heute / Archiv-Abend (animiert, benannte Abende stehen mit ihrem Namen im Titel; „Heute" zeigt nur, wer heute geloggt hat), Podest Top 3, QR-Code zum Beitritt, ab Platz 4 durchscrollende Liste (Tempo im Admin einstellbar), Live-Fun-Facts inkl. eigener Meldungen und Statistik-Facts (Rekorde, Tages-Bestleistungen, Comeback nach langer Pause, runde Marken, Führungswechsel), Rekordkurs-Anzeige 🔥 wenn der Abend seit seinem ersten Getränk schneller läuft als der beste bisherige Abend in derselben Zeit. Skaliert als 1080p-Design-Bühne — sieht auf jeder Auflösung identisch aus |
| `/<bereich>/admin` | Admin: Konten & Zähler (Bier/Shots/Mischen) verwalten — Suche und Filter (Alle / Heute dabei / Ausgeblendet), Zahl direkt eintippbar, Umbenennen/PIN/Ausblenden/Löschen/„Im Protokoll ansehen“ im ⋯-Menü —, **Getränke-Protokoll** (jedes Getränk eines Abends einzeln: Konto, Sorte und Uhrzeit ändern, löschen mit Rückgängig, nachtragen; die Zähler ziehen mit; daneben Zahlen des Abends und mögliche Doppeltipps), in der Gesamtansicht und in der Anmeldeliste ein-/ausblenden, TV-Ansicht (inkl. Archiv-Abend) & Rotationstempo einstellen, eigene Fun-Facts pflegen und bearbeiten, **alle rotierenden Fun-Facts ansehen** (welcher gerade auf dem TV läuft, vor/zurück, Sprung per Klick), QR-Adresse setzen, Saison-Akzente und Schnitt-Vergleich im Dashboard ein-/ausschalten, **Backup herunterladen und einspielen**, Komplett-Reset (mit Lösch-Passwort, löscht nur den eigenen Bereich). Am Rechner zwei Spalten (Konten links, mitlaufende Seitenleiste rechts), über der Hauptspalte *Konten / Protokoll*; auf Handy und Tablet ein Umschalter *Konten / Protokoll / TV / Mehr*; Einspielen und Reset stehen gesammelt in der **Danger Zone** |
| `/<bereich>/abende` | Abend-Archiv: jeder Party-Tag als Karte mit Sieger 👑, Teilnehmerzahl, Gesamtmengen und dem **Verlauf des Abends** (Getränke pro Stunde, alle zusammen, Spitzenstunde hervorgehoben). Mit Admin-Login zusätzlich: **CSV-Download** je Abend und über alle Abende, „Protokoll“ (öffnet das Getränke-Protokoll im Admin für diesen Abend, dort werden Getränke einzeln korrigiert), **Abend benennen** (ein Tipp auf den Namen unter dem Datum bzw. auf „Namen geben“; der Name steht auf der Karte und im TV-Titel) und „Auf den TV". Jede Karte hat „⬇ Story": lädt den Abend als Bild 1080 × 1920 fürs Handy herunter (Datum, Sieger und Plätze 2/3, Bilanz, Verlauf) — für alle, ohne Login. Gezeichnet wird in Blöcken von zwölf, ältere Abende kommen auf Knopfdruck dazu |

### Übergabedatei (CSV) aus dem Abend-Archiv

Auf `/<bereich>/abende` liefert **„⬇ CSV"** die Teilnehmerliste eines einzelnen
Abends, **„⬇ Alle Abende als CSV"** oben rechts alle Abende in einer Datei.
Beide Knöpfe erscheinen **nur mit Admin-Login** — genauso wie das Benennen, „Protokoll“ und
„Auf den TV"; ohne gültiges Admin-Token antworten die Endpunkte mit 403
(D-027). Die Karten mit Sieger, Teilnehmerzahl und Tagessummen bleiben für alle
sichtbar.

Format: eine Zeile **je Abend und Person** (Langformat, direkt als Pivot
auswertbar), Spalten
`Tag;Datum;Wochentag;Name;Bier;Shots;Mischen;Gesamt`. Trennzeichen ist das
Semikolon, die Datei hat ein UTF-8-BOM — deutsches Excel und LibreOffice
öffnen sie per Doppelklick korrekt inklusive Umlauten. `Tag` ist zusätzlich in
ISO-Form (`2026-08-22`) dabei, damit sich die Datei auch maschinell sortieren
lässt. Personen ohne Getränke an dem Abend stehen nicht drin; eine Summenzeile
gibt es bewusst nicht.

Die Dateien heißen `partykeller-abend-2026-08-22.csv` bzw.
`partykeller-abende-gesamt.csv` (Youngstars entsprechend), die Endpunkte
dahinter sind `GET /<bereich>/api/export/archive[/<tag>]` mit dem Admin-Token
im `Authorization`-Header.

### Sicherung: alles herunterladen und im Notfall wiederherstellen

Im Admin-Bereich unter **Einrichtung → Sicherung** (auf dem Handy im Reiter *Mehr*); das Einspielen steht bewusst getrennt in der **Danger Zone**:

- **⬇ Backup herunterladen** speichert den kompletten Bereich als eine
  JSON-Datei (`partykeller-backup-2026-09-01.json`): alle Nutzer mit ID,
  PIN-Hash, Zählern und Sichtbarkeit, das gesamte Getränke-Log, die
  Einstellungen (TV-Ansicht, Abend-Namen, QR-Adresse, Tempi) und die eigenen
  Fun-Facts. Am besten nach jedem Abend einmal auf einen USB-Stick oder in die
  Cloud legen.
- **⬆ Backup einspielen** stellt daraus alles wieder her — z. B. auf einem
  neuen Laptop oder nach einer kaputten SD-Karte. Das **ersetzt** den
  kompletten Bestand des Bereichs, deshalb ist wie beim Komplett-Reset das
  **Lösch-Passwort** nötig. Geht beim Einspielen etwas schief (kaputte Datei,
  Sicherung des anderen Bereichs), bleibt der alte Stand unangetastet.

Jeder Bereich hat seine eigene Sicherung: eine Partykeller-Datei lässt sich
nicht in den Youngstars-Bereich einspielen (und umgekehrt).

Wichtig: Die **`.env` ist nicht Teil der Sicherung** — sie muss getrennt
aufgehoben werden. Nur mit demselben `TOKEN_SECRET` bleiben nach der
Wiederherstellung auch die Logins auf den Handys gültig; mit einem neuen
Secret müssen sich alle einmal neu anmelden (die PINs stimmen weiterhin).

Die Endpunkte dahinter sind `GET /<bereich>/api/export/backup` und
`POST /<bereich>/api/import/backup`, beide nur mit Admin-Token im
`Authorization`-Header (D-034).

### Saison-Akzente

Zu ein paar Anlässen im Jahr schaltet sich von selbst eine kleine Deko ein —
am Handy im Dashboard (steht still, am Rand) und auf dem TV (darf sich leise
bewegen, dazu ein kurzer Moment im Fun-Fact-Band). Ein Abend zählt dabei bis
6 Uhr früh.

| Anlass | Zeitraum | Handy & TV | Moment auf dem TV |
|---|---|---|---|
| Oktoberfest | Wiesn (Samstag nach dem 15.09. bis 1. Oktober-Sonntag, mind. 03.10.) | blau-weiße Wimpelkette oben | „O’zapft is!“ beim ersten Bier des Abends, Bläschen |
| Halloween | 31.10. | Kürbis-Laternen zwischen den Bäumen | Fledermaus bei Führungswechsel |
| Winter | 01.12. bis 06.01. | Schneekappen auf den Bäumen, auf dem TV leiser Schneefall | – |
| Silvester | 31.12. ab 18 Uhr bis 01.01. 6 Uhr | wie Winter, dazu Countdown in der letzten Stunde | Feuerwerk um 0 Uhr, danach alle paar Minuten ein paar Raketen |
| Fasching | Weiberfastnacht bis Faschingsdienstag | Luftschlangen | Konfetti bei Führungswechsel |

Bei den Youngstars (ohne Bäume) stehen Kürbisse und Schnee an der Unterkante.
Führungswechsel lösen höchstens alle zwei Minuten einen Moment aus. Mit
„Bewegung reduzieren“ am Gerät bleibt nur die stehende Deko.

Abschalten lässt sich alles im Admin unter **Einrichtung → Saison-Akzente**.
Zum Ausprobieren stellt `?jetzt=…` die Uhr einer Seite, z. B.
`/partykeller/tv?jetzt=2026-12-31T23:59:30` (Silvester-Countdown) oder
`/partykeller/dashboard?jetzt=2026-10-31T21:00` (Halloween).

Die App ist als **PWA installierbar**: Seite am Handy öffnen → „Zum
Startbildschirm hinzufügen" — dann liegt der Counter als App-Icon auf dem
Home-Screen (funktioniert komplett offline im WLAN, es wird nichts gecacht).
Partykeller und Youngstars haben eigene Manifeste und Icons und können als
zwei getrennte Apps nebeneinander installiert werden.

## Stack

Node.js · Express · ws (WebSockets) · SQLite (better-sqlite3) ·
statisches Frontend ohne Build-Step. Ein Prozess serviert alles.

## Projekt-Dokumente

- [PLAN.md](PLAN.md) — Architektur, Datenmodell, API-/WS-Contract, Meilensteine
- [PROGRESS.md](PROGRESS.md) — Meilensteine mit Status (wird laufend abgehakt)
- [DECISIONS.md](DECISIONS.md) — Entscheidungen mit Begründung
- [CLAUDE.md](CLAUDE.md) — Projektregeln und Konventionen
- [Prompt.md](Prompt.md) — ursprüngliche Aufgabenstellung
- [ideen.md](ideen.md) — Ideensammlung; [docs/BIERPONG.md](docs/BIERPONG.md) — zwei Entwürfe für einen Bierpong-Counter mit Mockups (nicht umgesetzt)

## Betrieb auf dem Raspberry Pi

Der Betrieb funktioniert genauso auf einem Laptop (`npm start`, TV-Browser im
Vollbild auf `/tv` — F11 in Chrome); die Pi-Anleitung bleibt für den Fall der
Fälle erhalten.

Anleitung in [deploy/PI-SETUP.md](deploy/PI-SETUP.md): systemd-Service
([deploy/partykeller.service](deploy/partykeller.service)), mDNS-Name
`partykeller.local`, TV im Chromium-Kiosk-Modus auf `/tv`, Backup der
`data/partykeller.db`. Konfiguration über `.env` (siehe `.env.example`).
