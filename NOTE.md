# NOTE — Maramau (Marauder per Freenove/Freemove FNK0104B)

## Stato attuale

Aggiornato al 2026-12-21.

- Sorgente: fork `chinderdelis/ESP32Marauder`, branch `port/freenove-fnk01044b`, head `8bd8469`,
  rebasato su upstream `develop` `67f2a31` (**v1.22.0**). Include la correzione delle impostazioni
  di `osokolowski` (PR #1 sul fork, unita il 2026-12-21): tabella partizioni propria con SPIFFS
  (`installer/partitions/freenove_fnk0104b.csv`).
- PR upstream #1712: aperta e mergeable, **nessuna review dei maintainer**. Ultimo commento
  (nostro, 2026-12-21) sull'aggiunta di batteria e LED.
- CI della #1712 su `8bd8469`: 23 passati, 7 falliti, 3 saltati. FNK0104B passa. I 7 falliti sono altre schede,
  le stesse 7 falliscono nella nightly di upstream `master` (`BlerpCheck.cpp` della 1.22).
- Scheda: caricata con la build locale v1.22.0 con batteria e LED, funzionante.
- Release Maramau `maramau-fnk0104b-v1.22.0`: fork `port/fnk0104b-battery-led`, commit `8bd8469`
  (batteria su GPIO9 e LED RGB su GPIO42, aggiunti alla #1712 il 2026-12-21, con descrizione aggiornata e commento). App compilata in locale con
  `~/.cache/fnk-build/build.sh` (stesse versioni della CI), provata sulla scheda.

## Obiettivo

Pubblicare build aggiornate per la scheda Freenove/Freemove ESP32-S3 Display FNK01044B/FNK0104B
2.8" (MCU ESP32-S3, display ILI9341 240x320, touch FT6336U, microSD su bus SDMMC = interfaccia
Secure Digital MultiMediaCard a 1 bit, PSRAM OPI = Octal PSRAM Interface, 8 MB), mantenendo il
supporto scheda allineato alla linea ufficiale ESP32Marauder e proposto al maintainer upstream
per renderlo ufficiale. I due repo si aggiornano **di pari passo** a ogni release.

## Ramo e cartella di lavoro

- Questo repo (release/docs/firmware): `/home/anto/progetti/freemoove/maramau`, branch `main`,
  remote `origin` = `https://github.com/chinderdelis/Maramau-marauder-for-freemove-s3.git`.
- Fork ufficiale (sorgente attivo): `/home/anto/progetti/freemoove/ESP32Marauder`, branch
  `port/freenove-fnk01044b`, remote `origin` = fork personale, remote `upstream` =
  `https://github.com/justcallmekoko/ESP32Marauder.git`.
- Backup dei file locali unici rimossi da `maramau`:
  `/home/anto/progetti/freemoove/maramau-unique-backup-20261212/` (contiene solo la PNG `marauder`).
- Backup firmware originale della scheda (solo locale, mai in git):
  `/home/anto/progetti/freemoove/maramau/backups/freemove_fnk01044b_stock_first4MB.bin`.

## Cosa è stato fatto

Fatto e verificato (sessione 2026-12-12):

- Clone locale del fork in `/home/anto/progetti/freemoove/ESP32Marauder`, remote `upstream`
  aggiunto, branch `port/freenove-fnk01044b` rebasato su `upstream/develop` (`22385e7`, v1.21.1)
  senza conflitti e pushato con `--force-with-lease` (nuovo head `124a110`, diff invariato:
  13 file, +381/-4).
- Descrizione (About) del fork aggiornata in senso board-specifico e topics aggiunti
  (`fnk0104b`, `fnk01044b`); nome del fork invariato: `ESP32Marauder`.
- Commento di aggiornamento pubblicato sulla PR upstream #1712.
- `maramau` ripulito: rimossi dal working tree gli untracked identici all'upstream, gli artefatti
  `.bin/.map` sciolti in root, la cartella `.pio` e le copie intere dell'upstream; rimossi dal
  repo (history conservata al tag `v0.1.0-beta`) il vecchio sorgente standalone
  `esp32_marauder/**` e i `User_Setup*.h` in root. Restano tracciati: `README.md`,
  `DEVELOPMENT.md`, `LICENSE`, `.gitignore`, `NOTE.md`, `docs/images/`,
  `firmware/fnk01044b_s3_2.8/`.
- Release GitHub Maramau `0.9` eliminata (con tag); resta solo `v0.1.0-beta`.
- Rimossi i duplicati locali `/home/anto/progetti/freemoove/ESP32Marauder-master/` (353 MB) e
  `/home/anto/progetti/freemoove/marauder.tar` (193 MB).

## Cosa è stato verificato (e come)

2026-12-21:

- Test del fork: `python3 -m unittest discover -s tools -p 'test_*.py'`, 110 passati.
- Scheda, dopo cancellazione completa e flash della build CI `installer-freenove_fnk0104b`
  (hash SHA-256 verificati): versione 1.22.0; `ChanHop` resta attivo dopo il riavvio; microSD
  30 GB in lettura e scrittura (`sniffbeacon` ha salvato un pcap); scansione su più canali;
  display e touch ok (controllo a vista).

## Cosa NON è verificato

- GPS: abilitato in configurazione ma senza modulo.
- CSI motion: omesso di proposito (vedi issue upstream #1711).
- Build con batteria e LED: compilata solo in locale, non dalla CI.
- Copia completa dei 16 MB di flash: la lettura via USB si è interrotta due volte a circa il 18%.

## Prossimi passi

1. Aspettare la review della #1712 e la correzione upstream delle 7 schede (vedi PR upstream
   #1738, da verificare che le risolva tutte).
2. Se i maintainer preferiscono batteria e LED in una PR separata, toglierli dalla #1712.
3. Per ogni nuova versione: `git fetch upstream`, rebase su `upstream/develop` (mai `master` da
   solo: upstream ha anche un tag con quel nome, issue #1726), test, push
   `--force-with-lease` sul solo branch del port, controllo CI.
4. Chiudere l'issue upstream #1711 solo dopo il merge della PR.

## Regole di sicurezza specifiche

- Non leggere né stampare `.env`, `auth.json` o file con token/chiavi; `gh` risulta già
  autenticato come `chinderdelis` (non committare mai token).
- Non cancellare file, non fare push e non usare `--force` senza consenso esplicito, fuori dalle
  operazioni già autorizzate in questa sessione (rebase+force-with-lease sul solo branch fork,
  pulizia dei duplicati elencati sopra).
- `backups/` in `maramau` è ignorato da git di proposito: lo stock firmware resta solo locale.
- L'unico `--force-with-lease` ammesso è sul branch personale `port/freenove-fnk01044b` del fork;
  mai su `main`/`develop`/`master`.
