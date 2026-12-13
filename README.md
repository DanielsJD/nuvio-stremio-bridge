# Nuvio Stremio Bridge

Usa i plugin di Nuvio come addon in Stremio. Installa il Bridge sul dispositivo che farà le ricerche, scegli i plugin e aggiungili a Stremio. Puoi usarli uno alla volta o riunirli in un solo addon.

## Scarica

Dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest):

| Sistema | File |
| --- | --- |
| Mac, macOS 13.5 o successivo (Apple silicon e Intel) | `Nuvio-Bridge-<versione>-mac.dmg` |
| Windows 10 e 11, 64 bit | `Nuvio-Bridge-<versione>-windows-setup.exe` |
| Android 11 o successivo | `Nuvio-Bridge-<versione>-android.apk` |

Durante l’installazione o al primo avvio il sistema può chiedere una conferma:

- **Mac:** **Impostazioni di Sistema → Privacy e sicurezza → Apri comunque**.
- **Windows:** nella finestra di SmartScreen, **Ulteriori informazioni → Esegui comunque**.
- **Android:** consenti **Installa app sconosciute** per l’app con cui apri l’APK.

Puoi confrontare i file scaricati con `SHA256SUMS.txt` nella release.

## Mac e Windows

Apri Nuvio Bridge e attiva i plugin che vuoi. Se Stremio è installato sul computer, premi **Installa in Stremio**. L’app si avvia quando accedi al computer e resta attiva anche a finestra chiusa, con un’icona nella barra dei menu (Mac) o nell’area di notifica (Windows) da cui vedi lo stato, riapri la finestra o esci.

Per usare gli addon anche da telefono o TV scegli in cima alla pagina:

- **Rete di casa:** usa gli addon sui dispositivi collegati alla stessa rete del computer.
- **Tailscale:** anche fuori casa, con Tailscale sul computer e sul dispositivo. In Stremio questi addon hanno **(Tailscale)** nel nome.

In entrambi i casi usa lo stesso account Stremio su tutti i dispositivi. Tutti i passaggi sono nella [guida Mac e Windows](docs/DESKTOP.md).

## Download HLS

Se usi il Bridge per Mac, Windows o Docker, puoi attivare **Download HLS** nel configuratore. Sui client compatibili, nell’addon diretto di Stremio trovi una sola voce per guardare il video o salvarlo in MP4. [Come funziona e quali client sono stati provati](docs/SELF-HOST.md#scarica-un-video-da-una-fonte-hls).

## Android

Il Bridge per Android fa le ricerche sul telefono e resta attivo in background mentre usi Stremio. Per installare gli addon apri **Stremio Web** dal Bridge, con lo stesso account dell’app Stremio. [Guida Android](android/README.md).

## Aggiorna l’app

La schermata principale mostra la versione installata e indica quando c’è una nuova build. Puoi usare **Cerca aggiornamenti** per controllare subito.

Per aggiornare o rimuovere l’app, segui la [guida Mac e Windows](docs/DESKTOP.md#aggiorna-o-rimuovi-lapp) o la [guida Android](android/README.md#aggiorna-o-rimuovi-lapp).

## Docker self-host

Usa il Bridge su un NAS, un mini PC o un server con Docker, Intel/AMD o ARM, con l’immagine `ghcr.io/danielsjd/nuvio-stremio-bridge:latest`. Segui la [guida self-host](docs/SELF-HOST.md).

## Plugin e licenza

- [PriSynx](https://github.com/qwertyuiop8899/PriSynx) e [Il Corsaro Viola](https://github.com/qwertyuiop8899/PriSynx/tree/main/corsaroviola) sono di qwertyuiop8899.
- [EasyStreams](https://easystreams.realbestia.com/nuvio/manifest.json) è di realbestia.

Il Bridge è un progetto indipendente con [licenza MIT](LICENSE). I plugin rimandano ai manifest dei rispettivi autori: script, marchi e icone appartengono ai rispettivi titolari. I pacchetti desktop includono le licenze dei runtime distribuiti.
