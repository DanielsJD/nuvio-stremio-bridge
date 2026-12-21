# Nuvio Bridge per Mac e Windows

## Installa una sola copia

1. Scarica il pacchetto del tuo sistema dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest) e verificalo con `SHA256SUMS.txt`.
2. **Mac (13.5 o successivo, Apple silicon e Intel).** Dal DMG trascina **Nuvio Bridge** in **Applicazioni** e apri quella copia. Se macOS blocca il pacchetto verificato perché privo di firma Apple, usa **Impostazioni di Sistema → Privacy e sicurezza → Apri comunque**.
3. **Windows (10 o 11 a 64 bit).** Esegui l’installer. Se SmartScreen blocca il pacchetto verificato perché privo di firma, usa **Ulteriori informazioni → Esegui comunque**. Se manca WebView2, segui il collegamento mostrato dall’app.
4. Attiva i plugin e premi **Installa in Stremio**. Puoi anche usare **Copia link** e incollarlo in **Addon** su Stremio. Per riunire più plugin usa **Preferisci un solo addon?**.

Il Bridge si avvia all’accesso e continua a funzionare a finestra chiusa. Puoi riaprirlo o fermarlo dall’icona nella barra dei menu del Mac o nell’area di notifica di Windows.

## Usa Stremio dal telefono o dalla TV

Tieni acceso il computer che ospita il Bridge e usa lo stesso account Stremio sui dispositivi.

### Rete di casa

1. Apri **Impostazioni app → Rete di casa** e abilita l’accesso solo su una rete fidata.
2. Torna agli addon, seleziona **Rete di casa** e installa l’addon. Collega il telefono o la TV alla stessa rete.

Puoi usare il Bridge sul computer che lo ospita anche con l’accesso dalla rete di casa disattivato.

### Tailscale, anche fuori casa

Collega il computer e il dispositivo Stremio alla stessa rete Tailscale. Nel Bridge apri **Configura Tailscale**. Quando risulta **Collegato**, torna agli addon, scegli **Tailscale** e installa. In Stremio la voce ha **(Tailscale)** nel nome.

## Usa Stremio Web

1. Premi **Apri in Stremio Web** accanto all’addon. Il pulsante è disponibile per l’uso su questo computer e con **Tailscale**, non con **Rete di casa**.
2. Quando il browser chiede l’accesso alla rete locale, premi **Consenti** e installa l’addon.

Se compare «Failed to fetch», apri le impostazioni del sito a sinistra dell’indirizzo, consenti l’accesso alla rete locale e ricarica la pagina. Il permesso serve in ogni browser in cui usi l’addon.

Safari blocca i link di questo computer e di **Rete di casa**: usa il link **Tailscale**, un altro browser o l’app Stremio.

## Il Corsaro Viola e debrid

Se usi TorBox, Real-Debrid o AllDebrid, apri **Riproduzione diretta (debrid)** sotto **Il Corsaro Viola** e verifica la tua chiave. Scegli poi una fonte in Stremio. Se il file è in preparazione, riprova dopo. Senza una chiave, l’addon mostra risultati BitTorrent.

## Scarica per la visione offline

Per salvare un video e guardarlo offline, attiva **Download HLS** nel configuratore. [Guida ai download HLS](SELF-HOST.md#scarica-un-video-da-una-fonte-hls).

## Aggiorna o rimuovi l’app

La finestra indica la versione installata. Usa **Cerca aggiornamenti** o **Aggiorna ora** quando disponibile. Per l’aggiornamento manuale, scarica il pacchetto dall’[ultima release](https://github.com/DanielsJD/nuvio-stremio-bridge/releases/latest).

- **Mac.** Per aggiornare, esci dal Bridge e sostituisci l’app in **Applicazioni**. Per rimuoverla usa **Impostazioni app → Disinstalla** e sposta l’app nel Cestino. I dati si trovano in `~/Library/Application Support/Nuvio Bridge`.
- **Windows.** Per aggiornare, esegui il nuovo installer. Per rimuovere l’app usa **Impostazioni → App → Nuvio Bridge → Disinstalla**. Puoi scegliere se conservare impostazioni e cache.

Dopo l’aggiornamento gli addon restano installati. Se un video non parte dopo il riavvio del Bridge, apri di nuovo le fonti in Stremio.

## Usa il Bridge in AIOStreams

Attiva **Compatibilità AIOStreams**, copia il link e incollalo in **Custom addon**. Se il Bridge è già in AIOStreams, sostituisci lì il link. Per copiare un link per Stremio diretto, disattiva la compatibilità.

AIOStreams e il dispositivo di riproduzione devono poter raggiungere l’indirizzo del Bridge. Un’istanza pubblica di AIOStreams non raggiunge **Rete di casa** o **Tailscale**. Usa Stremio diretto oppure esegui AIOStreams nella stessa rete privata.
