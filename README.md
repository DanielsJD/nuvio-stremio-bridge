# Nuvio Stremio Bridge

Usa i plugin di Nuvio in Stremio. Installa il Bridge sul dispositivo che eseguirà le ricerche e scegli se aggiungere i plugin singolarmente o come addon unico.

## Scarica

Dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest):

| Sistema | File |
| --- | --- |
| Mac, macOS 13.5 o successivo (Apple silicon e Intel) | `Nuvio-Bridge-<versione>-mac.dmg` |
| Windows 10 e 11, 64 bit | `Nuvio-Bridge-<versione>-windows-setup.exe` |
| Android 11 o successivo | `Nuvio-Bridge-<versione>-android.apk` |

Puoi verificare il file scaricato con `SHA256SUMS.txt` nella release.

## Mac e Windows

Apri Nuvio Bridge, attiva i plugin e premi **Installa in Stremio**. Per usarlo anche da telefono o TV, in casa o tramite Tailscale, segui la [guida Mac e Windows](docs/DESKTOP.md).

## Download HLS

Guarda o salva in MP4 dalla stessa voce di Stremio. [Guida ai download HLS](docs/SELF-HOST.md#scarica-un-video-da-una-fonte-hls).

## Android

Installa gli addon tramite **Stremio Web** con lo stesso account dell’app Stremio. [Guida Android](android/README.md).

## Aggiorna l’app

Premi **Cerca aggiornamenti** nel Bridge. Per l’aggiornamento manuale o la rimozione, segui la guida per [Mac e Windows](docs/DESKTOP.md#aggiorna-o-rimuovi-lapp) o [Android](android/README.md#aggiorna-o-rimuovi-lapp).

## Docker self-host

Esegui il Bridge su Intel/AMD o ARM con l’immagine `ghcr.io/danielsjd/nuvio-stremio-bridge:latest`. [Guida self-host](docs/SELF-HOST.md).

## Plugin e licenza

- [PriSynx](https://github.com/qwertyuiop8899/PriSynx) e [Il Corsaro Viola](https://github.com/qwertyuiop8899/PriSynx/tree/main/corsaroviola) sono di qwertyuiop8899.
- [EasyStreams](https://easystreams.realbestia.com/nuvio/manifest.json) è di realbestia.

Il Bridge è un progetto indipendente con [licenza MIT](LICENSE). I plugin rimandano ai manifest dei rispettivi autori: script, marchi e icone appartengono ai rispettivi titolari. I pacchetti desktop includono le licenze dei runtime distribuiti.
