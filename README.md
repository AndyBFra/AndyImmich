# Immich — Self-hosted Foto-/Video-Backup

Persönliches Foto- und Video-Backup auf Andyserver (Mac mini M4). Offizielles Immich-Deployment
per Docker Compose, Docker-Runtime ist Colima (Immich unterstützt nur Docker, kein natives macOS).
Übergreifendes zum Server (andere Dienste, Boot-Ablauf, NAS-Backup): [`../andyserver.md`](../andyserver.md).

---

## 1. Auf einen Blick

| | |
|---|---|
| **Adresse** | **http://andyserver.fritz.box:2283** — nur im LAN, kein HTTPS (öffentlicher Zugang: [geplant](oeffentlicher-zugang.md)) |
| **Version** | `grep IMMICH_VERSION .env` (Stand 2026-12-20: v4.0.0, Postgres 19) |
| **Autostart** | ja, beim Boot ohne Login (LaunchDaemons, siehe [7.](#7-wie-das-setup-gebaut-ist)); nach Neustart 1–2 Min bis erreichbar |
| **Fotos/Videos** | externe SSD `/Volumes/ServerData/pictures` |
| **Datenbank** | Docker-Volume `immich_pgdata` in der Colima-VM (interne SSD) |
| **Backup** | nächtlich aufs NAS (DB + Originale), siehe [5.](#5-backup-und-wiederherstellung) |

```
Mac mini (macOS)
 ├─ interne SSD
 │   ├─ ~/Servers/Immich/          docker-compose.yml, .env, Startskripte, cache/
 │   └─ ~/.colima/  ── Colima-VM (Linux, 6 CPU / 8 GB)
 │                      └─ Docker Compose "immich"
 │                          ├─ immich-server            API + Web-UI, Port 2283
 │                          ├─ immich-machine-learning  Gesichter, Inhaltssuche, OCR
 │                          ├─ postgres (PG 19)         Daten im Volume immich_pgdata
 │                          └─ redis (valkey)           Cache/Queue
 └─ externe SSD /Volumes/ServerData  (per virtiofs in die VM gemountet)
     └─ pictures/                  Originale, Thumbnails, Videos, DB-Dumps
```

---

## 2. Täglicher Betrieb

Alle Befehle in `~/Servers/Immich`. Wichtig: **`docker-compose`** mit Bindestrich —
`docker compose` als Subcommand ist hier nicht installiert.

| Aktion | Befehl |
|---|---|
| Starten | `docker-compose up -d` |
| Stoppen | `docker-compose down` |
| Status | `docker ps` |
| Logs | `docker logs immich_server -f` (analog `immich_machine_learning`, `immich_postgres`, `immich_redis`) |
| Version | `curl -s localhost:2283/api/server/version` |
| Colima hängt | `bash start-colima.sh`, danach `bash start-immich.sh` (siehe [6.](#6-störungen-und-fallstricke)) |

---

## 3. Immich aktualisieren

1. **Release-Notes lesen**, vor allem *Breaking Changes*: https://github.com/immich-app/immich/releases
2. **DB-Dump ziehen** (auf die interne Platte):
   ```sh
   docker exec immich_postgres pg_dump -U postgres -Fc immich > db-backups/immich-$(date +%Y%m%d-%H%M).dump
   ```
3. **`docker-compose.yml` neu laden** und die lokale Abweichung wieder einbauen (Checkliste unten):
   ```sh
   curl -fsSL -o docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
   ```
4. In `.env` **`IMMICH_VERSION` auf die exakte Version** setzen (z.B. `v4.0.1`, nicht `v4`).
5. **Starten:** `docker-compose pull && docker-compose up -d` — DB-Migrationen laufen automatisch,
   mitlesen mit `docker logs immich_server -f`.
6. `docker-compose.yml` + README **committen**.
7. **Alte Images aufräumen** und den Platz an macOS zurückgeben:
   ```sh
   docker image prune -a        # löscht alle ungenutzten Images (auch immich-cli/alpine — jederzeit neu ladbar)
   colima ssh -- sudo fstrim -av
   ```

**Rollback:** `.env` auf die alte Version zurück + `docker-compose up -d`. Nach DB-Migrationen
klappt das oft nicht mehr → dann den Dump aus Schritt 2 zurückspielen ([5.](#5-backup-und-wiederherstellung)).

### Checkliste: lokale Abweichung in der `docker-compose.yml`

Die DB-Einbindung ist die **einzige Abweichung** von Upstream — an **zwei Stellen**
(Hintergrund: [4. → Datenbank](#datenbank-docker-volume-in-der-colima-vm)):

1. Im `database`-Service die Upstream-Zeile
   ```yaml
         - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
   ```
   ersetzen durch (auch das Ziel ändert sich — ohne `/data`; PGDATA ist `/var/lib/postgresql/19/docker`):
   ```yaml
         - pgdata:/var/lib/postgresql
   ```
2. Ganz unten im `volumes:`-Block das Volume deklarieren (sonst Fehler „undefined volume"):
   ```yaml
   volumes:
     model-cache:
     pgdata:
   ```
3. Prüfen, vor dem `up -d`:
   ```sh
   docker-compose config | grep -A1 "source: pgdata"   # muss "target: /var/lib/postgresql" zeigen
   ```

Vergessen ist nicht gefährlich: Postgres verweigert dann mit `PGDATA is on 'fuseblk'` den Start —
kein Datenverlust, einfach nachtragen.

### Sonderfall: neue Postgres-Hauptversion

Immich bietet dafür ein `-upgrade`-Image (Image tauschen, Upgrade läuft beim Start). Am 2026-12-20
scheiterte das am alten Bind-Mount; auf dem Volume müsste es gehen, ist aber **ungetestet**.
Bewährt hat sich Dump + Restore in ein neues Volume (so von PG 14 auf 19):

1. `docker-compose stop immich-server immich-machine-learning` (keine Schreibzugriffe mehr)
2. Dump wie in Schritt 2 oben
3. `docker-compose stop database`, neues Image eintragen und ein **neues** Volume (z.B. `pgdata20`)
   statt `pgdata` verwenden → das alte bleibt als Fallback; `docker-compose up -d database`
4. Dump einspielen (Befehl in [5. → Restore aus lokalem Dump](#restore-aus-lokalem-dump-pg_dump--fc),
   ohne das `docker volume rm`)
5. Gegenprüfen (z.B. `select count(*) from asset;` alt/neu), dann `docker-compose up -d`

---

## 4. Daten und Speicherorte

| Was | Wo | Größe (12/2026) | Bei Verlust |
|---|---|---|---|
| **Originale** | `/Volumes/ServerData/pictures/library/<user>/JAHR/JAHR-MM-TT/` | ~520 GB | ❗ nur aus Backup |
| Thumbnails + Vorschauen | `…/pictures/thumbs/` | ~70 GB | neu erzeugbar (Job) |
| Umgewandelte Videos | `…/pictures/encoded-video/` | ~50 GB | neu erzeugbar (Job) |
| Upload-Zwischenspeicher | `…/pictures/upload/` | klein | — |
| Immich-DB-Dumps (nächtlich 02:00, 14 Stück) | `…/pictures/backups/` | ~14 GB | — |
| **Datenbank** | Docker-Volume `immich_pgdata` (Colima-VM) | ~2,4 GB | ❗ Alben, Namen etc. nur aus Backup |
| Manuelle DB-Dumps | `~/Servers/Immich/db-backups/` | je ~0,9 GB | — |
| Server-Cache (neu in v4, z.B. Geodaten) | `~/Servers/Immich/cache/` | klein | neu erzeugbar |
| ML-Modelle | Docker-Volume `immich_model-cache` | ~4,3 GB | lädt neu herunter |
| Alte PG-14-DB (Fallback) | `~/Servers/Immich/postgres/` | 4,5 GB | ungenutzt seit 2026-12-20, löschbar |

`<user>` ist das Speicher-Label (`admin`) bzw. die User-UUID. Größen prüfen:
`du -sh /Volumes/ServerData/pictures/*` und `docker system df -v`.

**Platzbedarf:** Originale werden nie verändert. Thumbnails und umgewandelte Videos kommen
hinzu — insgesamt ca. **+23 %**, nicht das Doppelte. Videos werden nur umgewandelt, wenn der
Browser sie nicht direkt abspielen kann.

### Was in der Datenbank steckt

Keine Bilder, nur das Wissen *über* die Bilder:

- **Unersetzlich:** Alben, Personen-Namen, eigene Tags, Favoriten, Beschreibungen,
  Datums-Korrekturen, Benutzer, geteilte Links
- **Neu berechenbar** (Stunden bis Tage): Gesichter und Inhaltssuche (Vektoren, Erweiterungen
  VectorChord/pgvector), OCR-Text, EXIF (wird aus den Dateien gelesen), Ortsdaten

### Externe SSD

| | |
|---|---|
| Platte | Crucial X9 2 TB (USB 3.2 Gen 2 SSD), APFS case-insensitive, Volume **`ServerData`**, Mountpoint `/Volumes/ServerData` |
| Seit | 2026-08-31 (vorher lag die Library intern) |
| Sentinel | `/Volumes/ServerData/pictures/.disk-present` — fehlt die Datei, ist die Platte nicht da |
| Schlafmodus | `sudo pmset -a disksleep 0` (Platte darf nicht einschlafen) |

**Start-Absicherung:** Würde Immich ohne gemountete Platte starten, schriebe es in ein leeres
Verzeichnis → scheinbarer Totalverlust. Deshalb:
- `start-colima.sh` wartet bis ~90 s auf den Sentinel, startet Colima danach trotzdem
  (damit Paperless nicht blockiert wird)
- `start-immich.sh` startet Immich **nicht**, solange der Sentinel am Mac fehlt; ist er am Mac da,
  aber nicht in der VM (Colima startete zu früh), macht es einmal `colima restart`

<details>
<summary><b>Anleitung: Library auf eine (neue) externe Platte umziehen</b></summary>

1. Platte als APFS formatieren: `diskutil eraseDisk APFS ServerData GPT /dev/diskN`, dann `sudo pmset -a disksleep 0`
2. `mkdir -p /Volumes/ServerData/pictures`
3. `cd ~/Servers/Immich && docker-compose down`
4. `rsync -aH <alter Ort>/ /Volumes/ServerData/pictures/`
5. Sentinel anlegen: `date > /Volumes/ServerData/pictures/.disk-present`
6. `.env`: `UPLOAD_LOCATION=/Volumes/ServerData/pictures`
7. `colima.yaml`: **beide** Mounts eintragen ([siehe 6.](#colima-mounts-ersetzt-den-home-default)), dann `colima restart`
8. Prüfen: `colima ssh -- ls /Users/andy/Servers/Immich /Volumes/ServerData/pictures`
9. `docker-compose up -d`, in der DB `select count(*) from asset;` gegenprüfen
10. Alten Ort löschen

</details>

### Datenbank: Docker-Volume in der Colima-VM

Seit 2026-12-20 liegt Postgres nicht mehr im Bind-Mount `~/Servers/Immich/postgres`, sondern im
Volume **`immich_pgdata`** im Linux-Dateisystem der VM (die VM-Disk ist eine Datei unter
`~/.colima/_lima/_disks/colima/datadisk`, also weiterhin intern).

- **Warum:** Ab PG 19 verweigert das Immich-Postgres-Image den Start auf VM-Shared-Folders wie
  Colimas virtiofs (`PGDATA is on 'fuseblk'`) — zu Recht, das Risiko bestand auch vorher schon.
- **Warum nicht auf die externe SSD:** Trennt sich die USB-Platte im Betrieb oder schläft ein,
  korrumpiert die laufende Datenbank. Postgres braucht außerdem schnelle `fsync`-Writes.
- ⚠️ **`colima delete` löscht die Datenbank!** `colima stop`/`restart` sind unkritisch.
- Im Finder nicht sichtbar (auch keine Docker-Images — alles steckt in der VM-Disk-Datei).
  Gibt die VM Platz nicht an macOS zurück: `colima ssh -- sudo fstrim -av`.

---

## 5. Backup und Wiederherstellung

| Backup | Wann | Wohin | Inhalt |
|---|---|---|---|
| **NAS-Backup** (`com.andy.backup`) | täglich 05:00 | NAS `bormankserver:/mnt/md1/ServerBackup/` | DB-Dump (`pg_dumpall`, 7 täglich + 4 wöchentlich) **und** Spiegel von `library/ upload/ profile/ backups/` |
| Immich-eigene DB-Dumps | täglich 02:00 | `/Volumes/ServerData/pictures/backups/` | DB, letzte 14 Tage |
| Manuelle Dumps | vor Updates | `~/Servers/Immich/db-backups/` | DB (`pg_dump -Fc`) |

Das NAS-Backup ist zentral für alle Dienste dokumentiert: `~/Servers/claude/backup/README.md`,
Restore dort in **`RESTORE.md`**. Status auch im Dashboard (Backup-Kachel).

**Grenze:** Die Originale auf dem NAS sind ein Spiegel ohne Verlauf — was in Immich gelöscht
wird, verschwindet nach dem nächsten Lauf auch dort.

### Restore aus lokalem Dump (`pg_dump -Fc`)

Ersetzt die laufende DB durch den Stand des Dumps. Der `sed` setzt den `search_path`, sonst fehlen
beim Einspielen die Funktionen von earthdistance/cube.

```sh
docker-compose down
docker volume rm immich_pgdata              # löscht die aktuelle DB!
docker-compose up -d database && sleep 15   # frische, leere DB
docker exec -i immich_postgres pg_restore -f - < db-backups/<dump>.dump \
  | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" \
  | docker exec -i immich_postgres psql -U postgres -d immich -q
docker-compose up -d
```

Restore aus dem NAS-Dump (`.sql.zst`): siehe `~/Servers/claude/backup/RESTORE.md`
(am 2026-12-20 mit PG 19 getestet). Danach ggf. in Immich *Administration → Jobs* „Fehlende"
für Thumbnails und Video-Transcoding laufen lassen.

---

## 6. Störungen und Fallstricke

### Colima startet nach dem Boot nicht

- **Symptom:** Immich (und Paperless) nach einem Neustart nicht erreichbar; `colima start`
  scheitert mit `error starting vm: exit status 1`.
- **Ursache:** Unsauberer Shutdown (erzwungener Reboot durch macOS-Update, Stromausfall)
  hinterlässt veraltete `*.pid`/`*.sock` unter `~/.colima/_lima/colima/`. Zuerst passiert am 2026-08-28.
- **Lösung:** passiert automatisch — `start-colima.sh` macht vorher `colima stop --force`.
  Manuell: `bash start-colima.sh`, dann `bash start-immich.sh`.

### Immich zeigt keine Bilder / „0 Assets"

- **Ursache A:** Externe SSD nicht gemountet → Immich sollte dann gar nicht starten (Sentinel).
  Prüfen: `ls /Volumes/ServerData/pictures/.disk-present` und `colima ssh -- ls /Volumes/ServerData/pictures`.
- **Ursache B:** Ein Mount fehlt in der VM (nächster Punkt).

### Colima `mounts:` ersetzt den `$HOME`-Default

Sobald in `~/.colima/default/colima.yaml` ein `mounts:`-Block steht, mountet Colima `$HOME`
**nicht mehr automatisch**. Steht dort nur die externe Platte, fehlt `/Users/andy` in der VM →
Bind-Mounts aus `~/Servers/Immich` (z.B. `cache/`) zeigen ins Leere. (Beim Umzug am 2026-08-31
passiert — damals lag noch die DB dort, Immich zeigte eine leere Datenbank.)
**Beide** Pfade müssen drinstehen, danach `colima restart`:

```yaml
mountType: virtiofs
mounts:
  - location: /Users/andy
    writable: true
  - location: /Volumes/ServerData
    writable: true
```

### `PGDATA is on 'fuseblk', which is not safe`

Postgres soll auf einem Colima-Shared-Folder starten — meist wurde nach einem Compose-Update die
lokale Abweichung vergessen → [Checkliste](#checkliste-lokale-abweichung-in-der-docker-composeyml).

### Warnung `duplicate key … plugin_name_uq` im Server-Log

Seit v4.0.0 beim Start: Immich will das Core-Plugin neu importieren, ein Eintrag mit gleichem
Namen existiert schon. Kein Zusammenhang mit der DB-Umstellung, betrifft nur das Workflow-Plugin.
Beobachten, ob ein Patch-Release es behebt.

### Speicheranzeige viel zu groß (behoben)

Bis v3.3.0 zeigte Immich „57,1 TiB" statt der echten Plattengröße (virtiofs meldet
`f_bsize = 1 MiB`, Faktor 256). Reine Anzeige, seit v3.3.0 korrekt. Paperless hat dasselbe Phänomen.

---

## 7. Wie das Setup gebaut ist

Referenz für einen Neuaufbau.

### Colima

- Installiert mit `brew install colima docker docker-compose` (Docker CLI + `docker-compose`
  als eigenes Binary).
- Ressourcen: **6 CPU / 8 GB RAM / 100 GB Disk** (Obergrenzen, festgelegt in `start-colima.sh`;
  der M4 mini hat 10 Kerne / 16 GB). Für Massen-Importe vorübergehend 8 / 12.
- Mounts und virtiofs: siehe [6.](#colima-mounts-ersetzt-den-home-default).

### Autostart per LaunchDaemons

| LaunchDaemon | startet | Aufgabe |
|---|---|---|
| `local.colima` | `start-colima.sh` | wartet auf die SSD, räumt veralteten Zustand weg, startet Colima |
| `local.immich` | `start-immich.sh` | wartet ~60 s auf Docker (sonst `start-colima.sh` als Fallback, Reihenfolge damit egal), prüft den Sentinel, dann `docker-compose up -d` |

- **LaunchDaemons statt LaunchAgents** (beide mit `UserName: andy`): laufen ohne GUI-Login.
  Auf dem headless Server kann die Konsolen-Session enden (z.B. nach Bildschirmfreigabe), dann
  sterben LaunchAgents.
- Aktiv unter `/Library/LaunchDaemons/`, Referenzkopien im Repo. Nach Änderung neu laden:
  ```sh
  sudo launchctl bootout system/local.colima
  sudo cp ~/Servers/Immich/local.colima.plist /Library/LaunchDaemons/
  sudo launchctl bootstrap system /Library/LaunchDaemons/local.colima.plist
  ```
  (analog `local.immich`)

### Dateien im Repo

| Datei | Zweck |
|---|---|
| `docker-compose.yml` | von Immich vorgegeben, eine lokale Abweichung ([Checkliste](#checkliste-lokale-abweichung-in-der-docker-composeyml)) |
| `.env` | Konfiguration + DB-Passwort — **nicht committen** (`.gitignore`) |
| `start-colima.sh`, `start-immich.sh` | Startskripte der LaunchDaemons |
| `local.colima.plist`, `local.immich.plist` | Referenzkopien der LaunchDaemons |
| `import-notes.md` | Bestands-Import 2026 (immich-go, Google Takeout), Vorlage für künftige Importe |
| `oeffentlicher-zugang.md` | Plan für den Zugriff von unterwegs |

### Anpassungen in `.env` gegenüber `example.env`

- `UPLOAD_LOCATION=/Volumes/ServerData/pictures` (absolut statt relativ)
- `DB_DATA_LOCATION=/Users/andy/Servers/Immich/postgres` — seit 2026-12-20 ungenutzt
  (DB im Volume), bleibt für den Fallback
- `TZ=Europe/Berlin`
- `DB_PASSWORD`: zufällig generiert (Default war `postgres`)

### Sicherheit

- `.env` enthält das DB-Passwort im Klartext → nie committen
- Ohne HTTPS nur im vertrauenswürdigen LAN nutzen; Härtung für den öffentlichen Zugang:
  [oeffentlicher-zugang.md](oeffentlicher-zugang.md#phase-5--härtung-pflicht-sobald-öffentlich)
- API-Keys für CLI-Importe (*Profilbild → Konto-Einstellungen → API-Schlüssel*) nach Gebrauch löschen

---

## 8. Datenportabilität

Anspruch: Alle Fotos und Videos müssen sich auch in Jahren **verlustfrei und mit Metadaten** aus
Immich herauslösen lassen.

- **Originale werden nie verändert** — EXIF (Datum, Kamera, GPS) bleibt in der Datei.
- **Storage Template aktiv** (*Administration → Einstellungen → Speicher-Template*):
  `{{y}}/{{y}}-{{MM}}-{{dd}}/{{filename}}` → z.B. `pictures/library/admin/2002/2002-10-14/peteraufBär.jpg`.
  `pictures/library/` ist damit auch **ohne Immich** ein nach Datum sortierter Baum der Originale
  mit echten Dateinamen (Tag-Ebene → praktisch keine Namenskollisionen). Der Bestand wurde per
  *Jobs → Speicher-Template-Migration* nachgezogen.
- **Immich-eigene Ordnung liegt nur in der Datenbank** (Alben, Personen-Namen, Tags, Favoriten).
- **XMP-Sidecars** schreibt Immich nur, wenn man in Immich Metadaten ändert (Datum, GPS,
  Beschreibung) — und dann nur diese Änderung. Kein Export der ganzen DB.

| Was | kommt beim Kopieren von `library/` mit? |
|---|---|
| Fotos + Original-EXIF | ✅ |
| Datums-/GPS-Korrekturen aus Immich | ✅ als `.xmp` neben der Datei |
| Alben, Personen-Namen, Tags, Favoriten | ❌ nur in der DB |

**Export-Wege:**

| Weg | Ergebnis |
|---|---|
| `pictures/library/` kopieren | Datumsbaum der Originale (+ `.xmp`) |
| Web-UI: auswählen → *Download* | ZIP mit Original-Dateinamen, nach Alben gruppierbar |
| [`immich-go`](https://github.com/simulot/immich-go) | Massen-Export inkl. Alben als Ordner |
| `immich-cli` / API | skriptbarer Bulk-Download |
| DB-Dump | alle Metadaten als SQL, für programmatische Übernahme von Alben/Gesichtern |

**Fazit:** Fotos + EXIF: Ordner kopieren, fertig. Für Alben, Gesichter, Tags zusätzlich DB-Dump
oder `immich-go`. Immich ist Betrachter und Organisierer, kein Datensilo.

---

## 9. Offene Punkte

- [ ] **Import-Keys widerrufen** + `import-api-keys.local.md` leeren
- [ ] **Öffentlicher Zugang** (von unterwegs ohne WireGuard, z.B. Mobile-Auto-Backup) —
  nginx + Let's Encrypt + FRITZ!Box-Portfreigabe + DynDNS: [oeffentlicher-zugang.md](oeffentlicher-zugang.md)
- [ ] **Alte PG-14-DB löschen**, wenn PG 19 ein paar Wochen stabil läuft:
  `rm -rf ~/Servers/Immich/postgres` und `docker image rm bcf63357191b`
- [ ] **Plugin-Warnung** `plugin_name_uq` nach dem nächsten Patch-Release prüfen

---

## 10. Chronik

Details in der Git-Historie.

| Datum | Ereignis |
|---|---|
| 2026-08-26 | Aufbau: Colima + Docker Compose, Autostart |
| 2026-08-28 | macOS-Update → Colima kam nicht hoch; seitdem räumt `start-colima.sh` veralteten Zustand weg |
| 2026-08-31 | Library auf externe SSD umgezogen (Sentinel, Start-Absicherung) |
| 2026-08-31/09-01 | Bestands-Import abgeschlossen: NAS-Altbestand + Google Takeout, drei Konten ([import-notes.md](import-notes.md)) |
| 2026-09-01 | Colima nach den Importen wieder auf 6 CPU / 8 GB |
| 2026-09-05 | NAS-Backup läuft als LaunchDaemon (`~/Servers/claude/backup/`) |
| 2026-10-09 | v3.3.0 behebt die falsche Speicheranzeige |
| 2026-12-20 | v4.0.0; Postgres 14 → 19, DB vom Bind-Mount ins Docker-Volume `immich_pgdata` (Dump + Restore, 88 Tabellen verifiziert); 23 alte Images gelöscht (~21 GB) |
