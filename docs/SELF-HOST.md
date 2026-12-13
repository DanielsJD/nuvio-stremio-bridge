# Guida self-host

## Avvia il Bridge

L’immagine `ghcr.io/danielsjd/nuvio-stremio-bridge:latest` funziona su server Intel/AMD e ARM.

1. Crea una cartella per il Bridge e aprila in un terminale.
2. Crea il file `compose.yaml`:

   ```yaml
   services:
     bridge:
       image: ghcr.io/danielsjd/nuvio-stremio-bridge:latest
       restart: unless-stopped
       init: true
       read_only: true
       cap_drop: [ALL]
       security_opt: [no-new-privileges:true]
       pids_limit: 96
       mem_limit: 1g
       env_file: [.env]
       volumes:
         - ./config.json:/config/config.json:ro
         - bridge-cache:/data
       tmpfs: [/tmp]
       ports:
         - "127.0.0.1:${BRIDGE_HTTP_PORT:-7001}:7001"
   volumes:
     bridge-cache:
   ```

3. Crea il file `.env` con la password del configuratore e il file `config.json`:

   ```sh
   echo "BRIDGE_ADMIN_PASSWORD='scegli-una-password'" > .env
   echo '{ "repositories": [] }' > config.json
   ```

4. Avvia il Bridge:

   ```sh
   docker compose up -d
   ```

5. [Configura HTTPS](#configura-laccesso-per-stremio). Apri `/configure`, accedi e scegli i plugin. Premi **Installa in Stremio** o copia il link in **Addon** su Stremio.

### Senza registry

Se il server non può scaricare da `ghcr.io`, scarica dalla [release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest) il pacchetto Docker per il tuo server (Intel/AMD o ARM). Estrailo, copia `.env.example` in `.env`, scegli la password in `BRIDGE_ADMIN_PASSWORD`, poi esegui:

```sh
docker load -i nuvio-bridge-image.tar.gz
docker compose up -d
```

## Configura l’accesso per Stremio

Configura un indirizzo HTTPS raggiungibile dai dispositivi che usano Stremio. Docker espone il Bridge solo sul computer che lo ospita.

| Se usi… | Configurazione |
| --- | --- |
| Un reverse proxy o un tunnel | Inoltra il tuo indirizzo HTTPS a `http://127.0.0.1:7001` se il proxy gira sullo stesso host. Se gira sulla stessa rete Docker del bridge, usa `http://bridge:7001`. |
| Una rete privata, per esempio Tailscale | Configura un indirizzo HTTPS nella rete privata e collegaci anche i dispositivi su cui usi Stremio. Con Tailscale Serve sullo stesso host, la destinazione è `http://127.0.0.1:7001`. |

Mantieni l’header `Host` originale. Evita log e cache dei percorsi `/a/…`, che contengono la chiave d’installazione.

Per **Download HLS**, inoltra `User-Agent`, `Accept`, `Range` e `If-Range` come li invia il client. Mantieni i reindirizzamenti sullo stesso host.

## Gestione

Attiva **Compatibilità AIOStreams**, premi **Copia link** e aggiungi il manifest in **Custom addon**. Il server AIOStreams deve poter raggiungere l’indirizzo del Bridge.

- **Aggiorna.** Esegui `docker compose pull` e `docker compose up -d`. Se usi lo ZIP, ripeti i passaggi in [Senza registry](#senza-registry). Conserva `.env` e il volume Docker.
- **Ferma:** `docker compose down`. Le selezioni rimangono salvate nel volume Docker.
- **Cambia password:** modifica `BRIDGE_ADMIN_PASSWORD` in `.env` ed esegui `docker compose up -d --force-recreate bridge`. Se cambi indirizzo HTTPS, reinstalla gli addon con i nuovi link.

Tieni privati `.env` e i link d’installazione. Il volume Docker conserva le impostazioni e la chiave dei link.

## Scarica un video da una fonte HLS

Attiva **Download HLS** nel configuratore e riapri le fonti nell’addon diretto di Stremio. Su un client compatibile, premi **Scarica** sulla stessa voce che usi per guardare il video.

Se Stremio mostra 0% all’inizio, lascia il download attivo e controlla l’avanzamento sotto **Download HLS**. Se avevi salvato una playlist `.m3u8`, avvia un nuovo download.

L’MP4 si salva sul dispositivo da cui scarichi. Il Bridge può usare spazio temporaneo sul computer che lo ospita.

## Aggiornamenti dei plugin

Il Bridge controlla gli aggiornamenti dei plugin attivi all’avvio e ogni 30 minuti. I link Stremio restano validi. Per usare le versioni fissate nel Bridge, imposta `BRIDGE_PLUGIN_UPDATES=pin` in `.env` e ricrea il container.

## Audio doppiato fuori sincrono

Il Bridge può riallineare l’audio al video. Alla prima riproduzione, la misurazione può richiedere qualche secondo. Per disattivare la misurazione imposta `BRIDGE_AUDIO_MEASURE=0`. Per disattivare il riallineamento imposta `BRIDGE_AUDIO_ALIGN=0`. Ricrea il container.

## Istanze già configurate

Puoi aggiornare senza cambiare `.env`: il bridge continua a usare l’indirizzo e la chiave già impostati.

## Problemi comuni

| Sintomo | Cosa controllare |
| --- | --- |
| Il container si riavvia subito | Controlla che la password in `.env` sia compilata. |
| Configuratore irraggiungibile | Controlla che Docker sia in esecuzione e che l’indirizzo HTTPS sia raggiungibile dal dispositivo. |
| Login respinto | Usa la password del configuratore e apri il configuratore dal tuo indirizzo HTTPS. |
| Manifest 404 | Verifica che il plugin sia attivo e copia di nuovo il link dal configuratore. |
| Plugin non attivabile | Controlla che il bridge possa raggiungere Internet. Se la fonte non è disponibile, riprova più tardi. In modalità `pin`, gli script cambiati richiedono un nuovo catalogo. |
| Nessuna fonte | La ricerca parte dal server che ospita il bridge. I risultati possono variare a seconda della rete. |
| AIOStreams non trova fonti con un link Tailscale | Un’istanza pubblica di AIOStreams non raggiunge la tua rete Tailscale. Installa il Bridge direttamente in Stremio, con Tailscale attivo sul dispositivo da cui guardi, oppure usa un’istanza AIOStreams self-hosted collegata alla stessa rete Tailscale. |
| Un torrent non parte | Servono un client Stremio compatibile con i torrent e peer disponibili. |

Per leggere i log: `docker compose logs --tail=100 bridge`.
