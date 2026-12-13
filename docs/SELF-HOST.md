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

5. Configura l’accesso HTTPS seguendo una delle opzioni qui sotto. Apri `/configure` da quell’indirizzo, accedi e scegli i plugin. Premi **Installa in Stremio** oppure copia il link e aggiungilo nella sezione **Addon** di Stremio.

### Senza registry

Se il server non può scaricare da `ghcr.io`, scarica dalla [release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest) il pacchetto Docker per il tuo server (Intel/AMD o ARM). Estrailo, copia `.env.example` in `.env`, scegli la password in `BRIDGE_ADMIN_PASSWORD`, poi esegui:

```sh
docker load -i nuvio-bridge-image.tar.gz
docker compose up -d
```

## Configura l’accesso per Stremio

Docker espone il Bridge sulla porta `7001` del computer che lo ospita, accessibile dal computer stesso. Usa una delle opzioni qui sotto per ottenere un indirizzo HTTPS raggiungibile dai dispositivi su cui usi Stremio. Puoi mantenerlo nella tua rete privata con Tailscale Serve.

| Se usi… | Configurazione |
| --- | --- |
| Un reverse proxy o un tunnel | Inoltra il tuo indirizzo HTTPS a `http://127.0.0.1:7001` se il proxy gira sullo stesso host. Se gira sulla stessa rete Docker del bridge, usa `http://bridge:7001`. |
| Una rete privata, per esempio Tailscale | Configura un indirizzo HTTPS nella rete privata e collegaci anche i dispositivi su cui usi Stremio. Con Tailscale Serve sullo stesso host, la destinazione è `http://127.0.0.1:7001`. |

Mantieni l’header `Host` originale nel proxy: il bridge lo usa per creare i link Stremio. Apri `/configure` dal dispositivo che userai con Stremio. Se usi un proxy, evita di registrare o mettere in cache le richieste ai percorsi `/a/…`: contengono la chiave d’installazione.

Per **Download HLS**, configura il proxy affinché inoltri `User-Agent`, `Accept`, `Range` e `If-Range` come li ha inviati il client. Mantieni i reindirizzamenti sullo stesso host.

## Gestione

Attiva **Compatibilità AIOStreams**, premi **Copia link** e aggiungi il manifest in **Custom addon**. Il server AIOStreams deve poter raggiungere l’indirizzo del Bridge.

- **Aggiorna:** dalla cartella del Bridge esegui `docker compose pull` e poi `docker compose up -d`. Con il pacchetto senza registry, scarica il nuovo pacchetto, carica la sua immagine con `docker load -i nuvio-bridge-image.tar.gz` e rilancia `docker compose up -d`. Conserva il file `.env` e il volume Docker.
- **Ferma:** `docker compose down`. Le selezioni rimangono salvate nel volume Docker.
- **Cambia password:** modifica `BRIDGE_ADMIN_PASSWORD` in `.env` ed esegui `docker compose up -d --force-recreate bridge`. Se cambi indirizzo HTTPS, reinstalla gli addon con i nuovi link.

Tieni privati il file `.env` e i link d’installazione. Il bridge salva la chiave dei link nel volume Docker: conserva il volume durante gli aggiornamenti.

## Scarica un video da una fonte HLS

Attiva **Download HLS** nel configuratore. In Stremio aggiorna le fonti dell’addon diretto e premi **Scarica** sulla stessa voce che usi per guardare il video.

Se Stremio mostra 0% all’inizio, controlla l’avanzamento sotto **Download HLS** nel configuratore. Lascia acceso il Bridge fino alla fine.

L’MP4 si salva sul dispositivo da cui scarichi. Il Bridge può usare spazio temporaneo sul computer che lo ospita durante la preparazione.

## Aggiornamenti dei plugin

Il bridge controlla i plugin attivi all’avvio e ogni 30 minuti. Scarica il codice dai tre progetti elencati nel README e applica gli aggiornamenti senza cambiare i link Stremio. Se il download fallisce o uno script non è valido, continua a usare l’ultima copia disponibile.

Gli aggiornamenti automatici si basano sulla fiducia negli autori dei plugin. Per usare solo le versioni fissate nel bridge, aggiungi `BRIDGE_PLUGIN_UPDATES=pin` a `.env` e ricrea il container.

## Audio doppiato fuori sincrono

Alcuni plugin uniscono il video di un server con l’audio italiano di un altro, e le due tracce possono essere sfasate. Il bridge corregge i tempi dell’audio prima di inviarlo a Stremio. Usa lo sfasamento indicato dal plugin o dal servizio di misura e, dove non basta, lo misura da sé confrontando brevi campioni delle due tracce. La prima volta che apri un episodio la riproduzione può partire qualche secondo dopo; la misura resta salvata nel volume Docker. Per disattivare solo la misura del bridge aggiungi `BRIDGE_AUDIO_MEASURE=0` a `.env`; per disattivare tutta la correzione `BRIDGE_AUDIO_ALIGN=0`. Ricrea poi il container.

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
