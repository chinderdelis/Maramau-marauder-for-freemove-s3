# NOTE — Maramau (Marauder per Freenove/Freemove FNK0104B)

## Stato attuale

Dal 2026-12-12 il lavoro è su **due repo sincronizzati a ogni release**: questo repo
(`chinderdelis/Maramau-marauder-for-freemove-s3`) è il canale release/documentazione per la
scheda Freenove/Freemove FNK0104B 2.8"; il sorgente attivo sta nel fork
`chinderdelis/ESP32Marauder`, branch `port/freenove-fnk01044b` (head `124a110`, rebasato su
upstream `develop` `22385e7` = v1.21.1), con PR (pull request = proposta di modifica su GitHub)
upstream #1712 aperta e CI (controlli automatici) verde. La riduzione di questo repo a
release/docs/firmware è pubblicata su `main` (commit `5175208`, follow-up docs `cc38e20`).
Controllo upstream del 2026-12-12: PR #1712 aperta e mergiable, CI verde, **nessuna risposta
dei maintainer** (0 review/commenti loro; unico commento è il nostro rebase), issue #1711 aperta
senza commenti; ultima release stabile upstream **v1.21.1** e `develop` fermo a `22385e7`:
il branch è già allineato (7 avanti / 0 indietro), nessun rebase necessario finché `develop`
non avanza.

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

- CI della PR #1712 sul nuovo head: `gh pr checks 1712 --repo justcallmekoko/ESP32Marauder`
  → **30 pass, 3 skipping, 0 fail**, incluso il job `installer Freenove FNK0104B 2.8-inch`.
- Integrità binari release: `sha256sum firmware/fnk01044b_s3_2.8/*.bin` in `maramau` coincide
  con i digest SHA-256 degli asset della release `v0.1.0-beta` (FULL, app, bootloader, partitions).
- Untracked di `maramau` confrontati con diff ricorsivo contro la copia upstream: tutti identici
  tranne la PNG `marauder`, salvata nel backup indicato sopra.
- Rebase: `git rev-list --left-right --count HEAD...upstream/develop` = `7 0` prima del push.
- Stato upstream verificato il 2026-12-12 via `gh`: PR #1712 `OPEN`/`MERGEABLE`, head
  `124a110`, 0 review e nessun commento dei maintainer (solo il nostro commento di rebase);
  issue #1711 aperta con 0 commenti; release stabile più recente v1.21.1 (2026-12-03);
  `develop` = `22385e7` (invariato dal 2026-12-01); confronto API `develop...fork` =
  ahead 7 / behind 0. Nessuna nuova release a cui riallinearsi.

## Cosa NON è verificato

- Build locale con arduino-cli nel clone fork: **non eseguita** in questa sessione (la CI GitHub
  ha compilato il target Freenove; la toolchain locale non è stata lanciata).
- Flash su hardware reale dei binari attuali: non rieseguito il 2026-12-12 (validazioni hardware
  pregresse restano documentate in `README.md` e nella PR #1712).
- GPS: abilitato in configurazione ma senza modulo; CSI motion: omesso di proposito (vedi issue
  upstream #1711).

## Prossimi passi

Checklist release sincronizzata (ripetere per ogni nuova release):

1. Fork: `git -C /home/anto/progetti/freemoove/ESP32Marauder fetch upstream`, checkout
   `port/freenove-fnk01044b`, `git rebase upstream/develop`, push
   `--force-with-lease origin port/freenove-fnk01044b`; controllare
   `gh pr checks 1712 --repo justcallmekoko/ESP32Marauder`.
2. Build dal commit esatto del fork e verifica hash SHA-256 degli output.
3. Maramau: copiare i binari in `firmware/fnk01044b_s3_2.8/`, creare la Release GitHub con nome
   personalizzato (es. `maramau-fnk0104b-vX.Y.Z`) allegando FULL/app/bootloader/partitions,
   note con base upstream + commit fork + link PR #1712; aggiornare questo file e `README.md`.
4. Commento breve sulla PR #1712 con link alla nuova Release Maramau.
5. Chiudere l'issue upstream #1711 solo dopo il merge della PR.
6. Monitorare PR #1712: se dopo circa una settimana dal commento di rebase (2026-12-12) non
   arriva risposta, un unico follow-up educato (CI verde + validazione hardware); riallineare
   il branch solo quando `upstream/develop` avanza oltre `22385e7`.

## Regole di sicurezza specifiche

- Non leggere né stampare `.env`, `auth.json` o file con token/chiavi; `gh` risulta già
  autenticato come `chinderdelis` (non committare mai token).
- Non cancellare file, non fare push e non usare `--force` senza consenso esplicito, fuori dalle
  operazioni già autorizzate in questa sessione (rebase+force-with-lease sul solo branch fork,
  pulizia dei duplicati elencati sopra).
- `backups/` in `maramau` è ignorato da git di proposito: lo stock firmware resta solo locale.
- L'unico `--force-with-lease` ammesso è sul branch personale `port/freenove-fnk01044b` del fork;
  mai su `main`/`develop`/`master`.
