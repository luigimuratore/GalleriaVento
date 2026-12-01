# Galleria Vento

<img src="media/DASHBOARD.png" alt="Anteprima della dashboard Active Flow Control Bench" width="350">

Galleria del vento con Freenove ESP32-WROOM e dashboard web locale. Il progetto controlla quattro ventole, i filetti fluidi e due valvole per il flusso sull'ala.

**Stato attuale:** sono disponibili sia una build di simulazione sia una build di prova con uscite fisiche abilitate. Verifica l'ambiente scelto prima di caricare il firmware: la build per le prove può comandare i componenti collegati.

## Progetti e documenti

- [Firmware ESP8266](firmware/vento8266/vento8266.ino): Wi-Fi, server web e comandi simulati.
- [Dashboard predefinita](dashboard/index.html): tema PaletteAziendale, apribile nel browser anche senza ESP.
- [PaletteAziendale](dashboard/PaletteAziendale.html): copia nominata del tema attuale.
- [Dashboard v1](dashboard/v1.html): versione precedente, conservata come anteprima indipendente.
- [Preparazione delle prove reali](docs/prove-reali.md): pin proposti, blocchi e verifiche prima dei collegamenti.
- [Prodotti disponibili](docs/prodotti-disponibili.md): riepilogo dei moduli e delle verifiche da fare.
- [Millefori e collegamenti](schemi/millefori-posizione.svg).
- [Circuito con regolazione manuale](schemi/circuito-regolazione-manuale.svg): schema funzionale con MY-9892.
- [Schema generale ESP32](schemi/schema-generale-esp32.svg) e [note sui collegamenti](docs/schema-generale-esp32.md): linee 230 V, 12 V e 5 V.
- [Mappa dei pin](schemi/circuito-pin.svg) e [esempio carico DC](schemi/circuito-dc.svg): bozze, non schemi esecutivi.
- [Circuito spiegato](docs/circuito-chiaro.html), [componenti](docs/circuito-esp8266.md) e [lista per il sopralluogo](docs/sopralluogo.md).
- `firmware/GalleriaVento/`: vecchia bozza ESP32. Non è il firmware installato.

## Freenove ESP32-WROOM

La [mappa pin e guida ESP32](docs/mappa-pin-esp32.md) descrive la build `freenove_esp32_simulazione`, senza uscite reali. L'ambiente `freenove_esp32_sequenza_banco` abilita le uscite per le prove. Le istruzioni immediatamente sotto sono quelle storiche per la precedente D1 mini ESP8266.

## Caricare e accedere: istruzioni storiche ESP8266

### Cosa serve

- Una D1 mini con ESP8266 e un cavo USB dati.
- [PlatformIO](https://platformio.org/install) e Python 3 sul computer.
- Un telefono con browser e Wi-Fi.

Durante il primo collaudo lascia scollegati relè e carichi. Apri un terminale nella cartella principale del progetto.

### 1. Configura le reti

La prima volta copia il file di esempio:

```sh
cp firmware/vento8266/secrets.example.h firmware/vento8266/secrets.h
```

Apri `firmware/vento8266/secrets.h` e inserisci le reti Wi-Fi da provare. Imposta anche una password privata per la rete `VENTO-SETUP`, lunga almeno 8 caratteri. Su questo computer il file è già configurato: non sovrascriverlo se vuoi mantenere le impostazioni attuali.

`secrets.h` è escluso da Git. Anche il firmware compilato e caricato sulla scheda contiene le credenziali: non condividere il file o il binario. Cambia le password se sospetti che siano state divulgate.

### 2. Incorpora la dashboard

Esegui questo comando dopo ogni modifica a `dashboard/index.html` o a `tools/embed_dashboard.py`:

```sh
python3 tools/embed_dashboard.py
```

La dashboard predefinita usata dal firmware è `dashboard/index.html`. Quando modifichi il tema PaletteAziendale, aggiorna anche `dashboard/PaletteAziendale.html` se vuoi mantenerne la copia nominata sincronizzata.

Il comando genera `firmware/vento8266/dashboard_embedded.h`. Il file è escluso da Git. La dashboard viene caricata insieme al firmware: non serve caricare un filesystem separato.

### 3. Compila e carica via USB

```sh
pio run -e d1_mini_simulazione
pio run -e d1_mini_simulazione -t upload
```

Se PlatformIO non trova la scheda, elenca le porte e specifica quella corretta:

```sh
pio device list
pio run -e d1_mini_simulazione -t upload --upload-port /dev/cu.usbserial-PORTA
```

Sostituisci `/dev/cu.usbserial-PORTA` con la porta trovata. Chiudi eventuali monitor seriali prima dell'upload. Il caricamento sostituisce il firmware presente sulla scheda. Per gli aggiornamenti successivi è disponibile OTA via Wi-Fi, come descritto sotto.

### 4. Apri la dashboard

Apri il monitor seriale:

```sh
pio device monitor -b 115200
```

Se non vedi i messaggi iniziali, premi brevemente il tasto reset della scheda. L'ESP prova in sequenza le reti configurate. Quando si collega, la seriale mostra l'indirizzo da aprire nel browser. Il telefono deve essere sulla stessa rete. Prova anche **http://bench.local/**; se il nome non viene risolto, usa l’indirizzo IP indicato sulla seriale, che può cambiare.

L'ESP crea anche la rete diretta `VENTO-SETUP`. La password è nel file locale `secrets.h`. Collegati a questa rete e apri **http://192.168.4.1/**. Se il telefono segnala che la rete non ha Internet, resta connesso. La rete diretta può cambiare canale quando l'ESP si collega a un'altra rete.

La dashboard e i comandi funzionano senza Internet. I font esterni possono essere sostituiti automaticamente dai font del dispositivo. Non serve un account. Chi raggiunge la dashboard può inviare comandi simulati: usa una rete attendibile.

## Aggiornare l’ESP32 via Wi-Fi (OTA)

L’OTA è disponibile nella build ESP32 in simulazione. La prima installazione della versione con OTA deve avvenire via USB. Su questa scheda è già stata installata. L’OTA usa la porta **3232** e una password privata nel file locale `firmware/vento8266/ota_config.h`, escluso da Git. Non condividere il file né i binari compilati: contengono credenziali.

1. Collega computer ed ESP alla stessa rete Wi-Fi.
2. Nella cartella del progetto esegui:

```sh
python3 tools/embed_dashboard.py
PLATFORMIO_CORE_DIR=/private/tmp/vento-platformio /Users/gigi/.platformio/penv/bin/pio run -e freenove_esp32_simulazione
PLATFORMIO_CORE_DIR=/private/tmp/vento-platformio python3 tools/upload_ota.py
```

Il programma usa `bench.local`. Se il nome non viene risolto, specifica l’indirizzo IP della scheda:

```sh
PLATFORMIO_CORE_DIR=/private/tmp/vento-platformio python3 tools/upload_ota.py --host 192.168.1.105
```

L’indirizzo può cambiare. Sulla rete diretta `VENTO-SETUP` usa `--host 192.168.4.1`. Il firewall del computer deve permettere la connessione di ritorno dal dispositivo. In caso di errore usa USB. I percorsi sopra sono quelli di questo computer; su altri computer sostituisci il percorso PlatformIO e, se necessario, la cartella `PLATFORMIO_CORE_DIR`.

Al momento dell’inizio di un caricamento autorizzato, gli stati simulati sono azzerati e i comandi temporaneamente bloccati. Dopo il riavvio non ripartono da soli. OTA con password non cifra il firmware: usa una rete attendibile. Non è una protezione funzionale per carichi reali.

Per una nuova copia del progetto, copia `firmware/vento8266/ota_config.example.h` in `ota_config.h`, imposta una password privata di **16–64 caratteri** (lettere, numeri, `_` o `-`) e installa via USB. Per cambiare la password usa di nuovo USB. Conserva il file locale: la password deve coincidere con quella della scheda.

## Comandi simulati

1. **Ventole:** accende le quattro ventole simulate.
2. **Filetti fluidi:** avvia pompa e coil simulate. La coil ha un limite di 40 secondi.
3. **Aerodinamica:** abilita neutro, sopra e sotto. È attiva una sola direzione alla volta.
4. Per spegnere, segui l'ordine inverso. I filetti scompaiono subito. Lo spurgo della pompa resta simulato per 3 secondi; durante lo spurgo puoi comandare ARIA, mentre FUMO resta bloccato fino al termine.

Un reset della scheda riporta tutti gli stati simulati a spento. Il timer usa il tempo trascorso dall'accensione; NTP non è usato. L'animazione e gli stati della pagina non dimostrano il funzionamento di dispositivi reali.

## Verifica

Compila con `pio run`. Per verificare la macchina a stati senza una scheda:

```sh
c++ -std=c++11 -Wall -Wextra -pedantic tests/state_test.cpp -o /tmp/vento-state-test
/tmp/vento-state-test
```

Il test copre la sequenza, i comandi fuori ordine, le direzioni, il timer della coil, lo spurgo e il passaggio oltre il limite del contatore del tempo. Non sostituisce il collaudo hardware.

## Prima di collegare i carichi

Servono componenti identificati, un progetto elettrico e pneumatico, driver adatti e protezioni indipendenti dal firmware. Le ventole a 230 V e la coil richiedono particolare attenzione. Il timer di 40 secondi non rileva il funzionamento a secco. Lo schema a 12 V nei documenti è solo un esempio. La sezione a 230 V e le relative protezioni devono essere progettate e verificate da personale qualificato.
