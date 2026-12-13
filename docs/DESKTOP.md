# Nuvio Bridge per Mac e Windows

## Installa una sola copia

1. Scarica il pacchetto del tuo sistema dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest).
2. **Mac (13.5 o successivo, Apple silicon e Intel).** Apri il DMG, trascina **Nuvio Bridge** in **Applicazioni** ed espelli il disco. Apri la copia in **Applicazioni**. L’app non è firmata da Apple: al primo avvio macOS la blocca. Apri **Impostazioni di Sistema → Privacy e sicurezza**, scorri fino al messaggio su Nuvio Bridge e scegli **Apri comunque**, poi conferma.
3. **Windows (10 o 11 a 64 bit).** Esegui l’installer. L’installer non è firmato: se SmartScreen lo blocca, scegli **Ulteriori informazioni → Esegui comunque**. Se manca WebView2, segui il collegamento mostrato dall’app.
4. Nella finestra di **Nuvio Bridge**, attiva i plugin che vuoi usare. Premi **Installa in Stremio**, oppure copia il link e aggiungilo nella sezione **Addon** di Stremio. Per riunire più plugin usa **Preferisci un solo addon?**.

Sul computer che esegue il Bridge puoi usare Stremio direttamente. L’app si avvia quando accedi e resta attiva anche dopo che chiudi la finestra: lo vedi dall’icona nella barra dei menu (Mac) o nell’area di notifica in basso a destra (Windows; se non la trovi, apri la freccia **^**). Dall’icona controlli lo stato, riapri la finestra con **Apri Nuvio Bridge** o fermi tutto con **Esci da Nuvio Bridge** fino al prossimo accesso. Lascia il computer acceso durante la riproduzione. Per uscire da **Impostazioni app** usa **Torna agli addon** in alto.

## Usa Stremio dal telefono o dalla TV

In cima alla pagina degli addon scegli dove userai Stremio: **Rete di casa** o **Tailscale**.

### Rete di casa

1. Apri **Impostazioni app → Rete di casa** e attiva l’accesso. Torna agli addon e lascia selezionata **Rete di casa**. Questa scelta comprende anche il computer che ospita il Bridge.
2. Scegli un plugin e premi **Installa in Stremio**, poi conferma in Stremio. Su telefono o TV apri Stremio con lo stesso account, mentre sei sulla rete di casa.
3. Se la riproduzione non parte, controlla che il computer che ospita il Bridge sia acceso e che i dispositivi siano sulla stessa rete.

Attiva **Rete di casa** solo su una rete fidata. Puoi usare gli addon sul computer che ospita il Bridge anche con questa opzione disattivata.

### Tailscale, anche fuori casa

Collega il computer e il dispositivo Stremio alla stessa rete Tailscale. Nel Bridge premi **Configura Tailscale** in cima agli addon, oppure apri **Impostazioni app → Accesso con Tailscale**. Quando risulta **Collegato**, torna agli addon, scegli **Tailscale** e installa. In Stremio questi addon hanno **(Tailscale)** nel nome, così li distingui da quelli della rete di casa. Usa lo stesso account Stremio sugli altri dispositivi. Il video passa dalla connessione del computer che ospita il Bridge.

## Il Corsaro Viola e debrid

Se usi TorBox, Real-Debrid o AllDebrid, apri **Riproduzione diretta (debrid)** sotto **Il Corsaro Viola** e verifica la tua chiave. Scegli poi una fonte in Stremio. Se il file è in preparazione, riprova dopo. Senza una chiave, l’addon mostra risultati BitTorrent.

## Scarica per la visione offline

Nella pagina degli addon attiva **Download HLS** e aggiorna le fonti nell’addon diretto di Stremio. Sui client compatibili puoi guardare il video o salvarlo in MP4 dalla stessa voce. Se avevi già attivato i download, li ritrovi accesi.

Il riconoscimento si basa sulle richieste osservate su iPhone, iPad e Mac. Resta da verificare su Stremio per Windows.

Su Stremio 5 per Mac, se una vecchia voce risulta completata ma contiene solo un file `.m3u8` di pochi KB, riapri le fonti e avvia un nuovo download. La playlist già salvata rimane tale anche dopo l’aggiornamento del Bridge.

Il Bridge prepara fino a due MP4 per volta. Altri due possono aspettare il primo posto libero. Sotto l’interruttore puoi vedere lo stato dei file. Lascia il download attivo anche se l’app resta allo 0% durante l’attesa. Tieni acceso il computer.

Il video si salva sul dispositivo che scarica. Per consentire la ripresa, il Bridge può usare spazio temporaneo sul computer che lo ospita. Se manca spazio, il Bridge invia l’MP4 mentre lo compone. Torrent e file debrid non usano questa cache. Vedi [spazio, ripresa e compatibilità](SELF-HOST.md#scarica-un-video-da-una-fonte-hls).

## Aggiorna o rimuovi l’app

La barra in alto mostra la versione installata e lo stato del canale. **Aggiornata** è verde. **Disponibile** è rosso e mostra la versione da installare. **Cerca aggiornamenti** controlla subito. **Aggiorna ora** apre il flusso di installazione con conferma.

Su Mac il controllo automatico parte quando si avvia il processo dell’app e si ripete di norma ogni 24 ore. Su Windows WinSparkle controlla quando scade l’intervallo dall’ultima verifica, di norma 24 ore. Per aggiornare a mano, scarica il pacchetto dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest).

- **Mac.** Per aggiornare a mano esci da Nuvio Bridge, sostituisci la copia in **Applicazioni** ed espelli il DMG. Per rimuoverla usa **Impostazioni app → Disinstalla** e sposta l’app nel Cestino. I dati si trovano in `~/Library/Application Support/Nuvio Bridge`.
- **Windows.** Per aggiornare a mano esegui il nuovo installer. Per rimuovere l’app usa **Impostazioni → App → Nuvio Bridge → Disinstalla**. Puoi scegliere se conservare impostazioni e cache.

Gli addon già installati in Stremio continuano a funzionare dopo l’aggiornamento. Se un video non parte subito dopo, scegli di nuovo la fonte: i link creati prima del riavvio non valgono più.

## Usa il Bridge in AIOStreams

Attiva **Compatibilità AIOStreams**, premi **Copia link** per il plugin o per l’addon unico e incollalo in **Custom addon**. Se lo hai già aggiunto in AIOStreams, sostituisci lì il link del Bridge. Scegli una destinazione che il server AIOStreams può raggiungere. Spegni l’interruttore quando vuoi copiare un link per Stremio diretto.

Un’istanza pubblica di AIOStreams gira su un server esterno alla tua rete: non raggiunge i link **Rete di casa** e **Tailscale** del Bridge, quindi in AIOStreams non compaiono fonti. In questo caso installa il Bridge direttamente in Stremio, con Tailscale attivo sul dispositivo da cui guardi. Per tenerlo dentro AIOStreams serve un’istanza AIOStreams self-hosted collegata alla stessa rete Tailscale; anche così, il dispositivo da cui guardi deve stare nella rete Tailscale, perché il video arriva dal Bridge.
