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

## Gestione

Attiva **Compatibilità AIOStreams**, premi **Copia link** e aggiungi il manifest in **Custom addon**. Il server AIOStreams deve poter raggiungere l’indirizzo del Bridge.

- **Aggiorna:** dalla cartella del Bridge esegui `docker compose pull` e poi `docker compose up -d`. Con il pacchetto senza registry, scarica il nuovo pacchetto, carica la sua immagine con `docker load -i nuvio-bridge-image.tar.gz` e rilancia `docker compose up -d`. Conserva il file `.env` e il volume Docker.
- **Ferma:** `docker compose down`. Le selezioni rimangono salvate nel volume Docker.
- **Cambia password:** modifica `BRIDGE_ADMIN_PASSWORD` in `.env` ed esegui `docker compose up -d --force-recreate bridge`. Se cambi indirizzo HTTPS, reinstalla gli addon con i nuovi link.

Tieni privati il file `.env` e i link d’installazione. Il bridge salva la chiave dei link nel volume Docker: conserva il volume durante gli aggiornamenti.

## Scarica un video da una fonte HLS

Nel configuratore del Bridge personale attiva **Download HLS**. L’opzione è spenta alla prima installazione. Se avevi già attivato i download, li ritrovi accesi e vedi una sola voce per fonte.

Aggiorna le fonti nell’addon diretto di Stremio. Per guardare il video tocca la fonte, per salvarlo usa il comando di download sulla stessa voce. Non serve reinstallare l’addon. Il profilo AIOStreams resta invariato.

La voce unica riconosce le richieste osservate su iPhone (Stremio build 29) e quelle del gestore download di Stremio 5.1.32 per Mac. Su Mac il gestore non dichiara il nome dell’app. Il Bridge considera la combinazione delle intestazioni ricevute. Un altro client con la stessa richiesta minimale può quindi ricevere il rinvio all’MP4. Il lettore e le richieste non riconosciute conservano HLS. Il riconoscimento del comando di download di Stremio per Windows è ancora da verificare.

Se hai già scaricato un piccolo file `.m3u8`, riapri le fonti nell’addon diretto e avvia un nuovo download. La playlist esistente non si aggiorna. Sul Mac, se il file temporaneo scade durante una pausa, avvia il download da capo. Le dirette e alcune varianti HLS non sono scaricabili. L’MP4 contiene il video e fino a quattro tracce audio. I sottotitoli esterni restano disponibili solo durante lo streaming.

### Attesa e ripresa

Il Bridge prepara fino a due MP4 alla volta. Altri due possono aspettare il primo posto libero. Lascia attivo il download in Stremio anche se mostra il nome della playlist e lo 0%. Nel configuratore sotto **Download HLS** puoi vedere «in attesa», la percentuale dei segmenti elaborati e infine «pronto». Quando il file è pronto il trasferimento al dispositivo può essere ancora in corso.

Quando possibile il Bridge indica la dimensione totale e permette di riprendere il trasferimento dallo stesso link. Il conteggio e la ripresa dipendono anche dall’app. Se leggi «Zero KB» con il nome MP4, verifica la riproduzione offline prima di scaricarlo di nuovo. Se il Bridge è ancora occupato dopo circa sei minuti o ci sono già due file in attesa, riprova appena si libera un posto.

### Spazio per i file grandi

**Torrent, debrid e file diretti** seguono un percorso indipendente. Per un torrent da 50 GB serve spazio sul dispositivo che lo salva. Il Bridge passa a Stremio i riferimenti del torrent, un link o i dati in transito. Non deve conservare una seconda copia da 50 GB. Restano valide le condizioni del servizio e del dispositivo.

**Per le fonti HLS** il Bridge unisce i segmenti video e audio in un MP4. Il file finale si salva sul dispositivo che scarica. Per indicare la dimensione esatta e consentire la ripresa, il Bridge può usare spazio temporaneo sul computer che lo ospita. La cache temporanea cresce con i dati scritti, fino a 64 GiB complessivi, e cerca di lasciare libero almeno un quarto dello spazio disponibile prima della cache, con un minimo di 2 GiB. Può eliminare i file inattivi quando serve spazio, quando scade il link o dopo 15 minuti di inattività. Il limite di lettura per ogni video HLS è di 64 GiB di segmenti, audio incluso, per una durata massima di quattro ore.

Se il computer che ospita il Bridge ha poco spazio, il Bridge invia l’MP4 al dispositivo mentre lo compone. Lo stesso accade se la preparazione supera circa sei minuti dall’inizio della richiesta. In questi casi la dimensione totale può mancare. Se lo spazio finisce durante il trasferimento, il Bridge invia i dati rimanenti direttamente e libera i dati temporanei appena tutti i lettori li hanno ricevuti. Un download interrotto può dover ricominciare da zero.

Lascia acceso il Bridge durante il download. Dopo un riavvio aggiorna le fonti. Se usi un proxy, conserva `User-Agent`, `Accept`, `Range`, `If-Range` e i reindirizzamenti sullo stesso host. Evita di aggiungere `User-Agent` o `Accept` quando il client li omette.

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
