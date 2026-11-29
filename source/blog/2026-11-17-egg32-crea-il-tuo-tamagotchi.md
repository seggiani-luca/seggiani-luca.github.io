<!-- Ho imparato il CAD! -->
<!-- 3 tasti che fanno click clack. -->

# egg32: crea il tuo Tamagotchi 
{{ page_blurb }}
{{ estimate_time }}

Nell'ultimo mese ho speso una quantita considerevole di tempo a lavorare a questo progetto, **egg32**.
C'è una repo [qui](https://github.com/seggiani-luca/egg32/), con un README (in inglese).
Oggi ne voglio parlare un po' perché è stato divertente, mi ha messo alla prova e mi ha permesso di esercitare (e in verità apprendere) diverse abilità.

## Che cos'è?

Presente il [Tamagotchi](https://en.wikipedia.org/wiki/Tamagotchi)?

![Tamagotchi](https://upload.wikimedia.org/wikipedia/commons/f/f2/Tamagotchi_0124_ubt.jpeg)

Uovo + Orologio?

È un marchio di videogiochi tascabili di proprietà della Bandai (oggi Bandai Namco).
Secondo la Bandai, il nome è la combinazione delle parole *tamago* (たまご), che significa "uovo", e *uotchi* (ウオッチ), che significa "orologio" (presumo da polso).
Per capirsi, sono questi cosini plasticosi con un display a cristalli liquidi e una MCU (probabilmente qualcosa di simile a un [6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) o uno [Z80](https://en.wikipedia.org/wiki/Zilog_Z80)? Non so, se qualcuno sa qualcosa scrivetemi).

Insomma, con l'anniversario di fidanzamento con la mia ragazza alle porte, un caro amico mi ha dato un'idea fantastica: realizzare un clone del Tamagotchi, usando una MCU moderna, per poi regalarlo.
Senza aver nemmeno mai preso in mano un saldatore, mi sono voluto lanciare in questa avventura.
Ciò che segue è la descrizione (o forse è meglio dire l'*autopsia*) di ciò che sono riuscito a costruire.

![full_device](/pics/blog/egg32/full.jpg)

egg32 e il suo manuale

## BOM

Prima di tutto ho pensato a quali componenti usare, e quindi a compilare una rudimentale *Bill Of Materials* da farmi spedire dalla madrepatria cinese.

| Componente | Prezzo | Quantità | Descrizione | Note |
|---|---|---|---|---|
| **ESP32-C3 SuperMini** | €10, 2 pz. | 1 | Piccola scheda di sviluppo ESP32 basata su RISC-V, con USB-C. Non è un prodotto standard Espressif, vedi [qui](https://github.com/sidharthmohannair/Tutorial-ESP32-C3-Super-Mini) | Montata sul **retro** (`B.Cu`) del PCB |
| **Display OLED SSD1306 0.96"** | €10, 6 pz. | 1 | Modulo display monocromatico I2C 128×64 (4 pin). Economico, reperibile su Amazon | Montato sul **fronte** (`F.Cu`) del PCB |
| **Pulsanti tattili** | Boh? Ne ho comprati tipo 100 a due euro, anni fa | 3 | Pulsanti momentanei through-hole da 6×6 mm. I classici che si trovano ovunque | Pulsante A (Sinistra), Pulsante B (Centro), Pulsante C (Destra) |
| **Viti / Dadi M2** | Rubati | 4 | Viti M2 (4–6 mm) | Per fissare il PCB all'interno dell'involucro |
| **PCB personalizzato** | €0 fabbricazione, €30 spedizioni (ahi!), 5 pz. | 1 | Scheda a doppia faccia (circa 40 × 44 mm) | File Gerber inclusi in `cad/pcb/fab/` |
| **Involucro** | Gratis, stampato da un amico | 1 | Guscio a forma di uovo stampato in 3D | File CAD e STL in `cad/enclosure/` |
| **Alloggio batterie** | €15, 8 pz. | 1 | Alloggiamento per le batterie AAA, che probabilmente potevo farmi stampare | Nulla da riportare |

Tutti i componenti sono stati scelti per essere estremamente economici (costo totale della BOM intorno a €15 per unità, che è comunque tanto) e facili da assemblare.
Il montaggio potrebbe risultare un po' arrangiato, ma l'obiettivo principale era minimizzare le dimensioni della scheda, tenendo conto dei vincoli imposti (utilizzo di componenti esterni economici, niente saldatura SMD perché non sono capace).
Nemmeno quest'obiettivo, in verità, l'ho raggiunto alla perfezione.
Capirete perché quando arriverò a parlare della batteria.

![everything in the right place](/pics/blog/egg32/disassembled.jpg)

egg32 in mille pezzi

Per il sourcing mi sono affidato ad Amazon perché volevo fare veloce, probabilmente le stesse cose si trovano a meno su marketplace cinesi come Temu o Aliexpress.
Le cose più costose sono state le MCU (che sicuramente si trovano a meno su Temu) e le PCB (se non si vedono, probabilmente vale la pena fare i circuiti su perfboard).

## PCB

La prima cosa che ho voluto provare, in quanto volevo imparare come si fa, è stata disegnare e farmi realizzare una PCB personalizzata.
Per l'EDA ho scelto [KiCad](https://www.kicad.org/) perché 1. è gratis 2. sono un socialista, e devo dire che se non per qualche bug di compatibilità con il mio sistema (i use Arch btw) ha funzionato abbastanza bene.

Del poco che ho capito sul workflow:
- Prima si realizza una schematica del circuito. A quanto pare KiCad ti permette anche di simulare le schematiche con Spice o Qucs, al pari di programmi come LTSPICE;
- Dalla schematica il programma prepara automaticamente una PCB, con tutti i tuoi componenti rappresentati nelle loro dimensioni fisiche. A questo punto si può procedere manualmente con la sbrogliatura di tutte le tracce fra i vari componenti;
- Finita questa operazione, il programma genera 2 tipologie di file: i *Gerber*, che a quanto ho capito sono semplicemente immagini vettoriali che rappresentano i vari livelli della PCB da stampare, e gli *Excellon*, che contengono informazioni su quali buchi trapanare sulla scheda.

Tutti i vari componenti devono essere descritti da una qualche libreria.
KiCad ha una libreria di built-in molto fornita, ma ho dovuto cercare in rete per le definizioni della mia [MCU](https://github.com/mrtnvgr/KiCad_ESP32-C3-SuperMini) e del mio [display SSD1306](https://github.com/V01Ddev/kicad-ssd1306-oled-library).
Dopo aver saldato tutto, queste sono risultate abbastanza precise (forse quella del display ha qualche millimetro di margine di troppo).

Le PCB sono su 2 livelli di rame, decsriti da 7 Gerber:
| File | Descrizione |
|---|---|
| `egg32-B_Cu.gbr` | Tracce in rame sul lato inferiore (*Back Copper*) del PCB |
| `egg32-B_Mask.gbr` | Maschera di saldatura sul lato inferiore (*Back Solder Mask*) |
| `egg32-B_Silkscreen.gbr` | Serigrafia sul lato inferiore (*Back Silkscreen*) |
| `egg32-F_Cu.gbr` | Tracce in rame sul lato superiore (*Front Copper*) del PCB |
| `egg32-F_Mask.gbr` | Maschera di saldatura sul lato superiore (*Front Solder Mask*) |
| `egg32-F_Silkscreen.gbr` | Serigrafia sul lato superiore (*Front Silkscreen*) |
| `egg32-Edge_Cuts.gbr` | Contorno esterno della scheda e profili di taglio (*Edge Cuts*) |

![eda](/pics/blog/kicad_egg.png)

Progetto EDA della scheda di egg32

Me le sono fatte produrre da [PCBWay](https://www.pcbway.com/), direttamente da Shenzhen, perché confrontati a [JLPCB](https://jlcpcb.com/) e altri servizi, anche se si facevano pagare di più le schede vere e proprie, mi costavano meno in spedizioni.
Fra l'altro, qui c'è una storia interessante.
Le spese di fabbricazione non le ho pagate perché ho vinto qualche offerta, per cui le schede le ho avute effettivamente gratis.
Le spedizioni costavano un botto (perché vengono dalla Cina), e io essendo povero ho scelto quelle che costavano di meno.
Tutto bene fin qui, il problema è che qualche giorno prima della presunta data di arrivo mi scrive FedEx chiedendomi praticamente la cifra che avevo pagato di spedizioni, stavolta di tasse doganali.
Controllo, e di tasse erano due spicci, mentre mi chiedevano una quindicina di euro per avermi *anticipato* le tasse doganali.
A questo punto potevano chiamarmi.
Ho pure controllato le clausole dell'opzione di spedizione che ho scelto, e non mi sembrava di dovere nulla a nessuno. Boh.
Ho mandato un po' di mail in giro e nessuno mi è stato di particolare aiuto.
La cosa interessante e che poi le schede sono arrivate comunque e nessuno mi ha chiesto nulla.
Per un po' quelli di FedEx mi hanno mandato della mail, e poi hanno smesso.
Spero che nessuno venga a pignorarmi il letto.

![motherboard](/pics/blog/egg32/circuit.jpg)

la scheda madre di egg32

## Pinout

La MCU che ho usato è descritta [qui](https://github.com/sidharthmohannair/Tutorial-ESP32-C3-Super-Mini).
Sostanzialmente è un core ESP32-C3, su una scheda miniaturizzata ed estremamente minimalista (non sono accessibili nemmeno tutti i pin, non ci sono diodi di protezione, tutto è ridotto all'osso).
Quello che facevo io era molto semplice, per cui è andata bene così.
Il pinout che ho scelto è riportato in tabella.
Si nota che per i 3 pulsanti (come i 3 del Tamagotchi) ho usato i pulldown interni anziché i pullup, semplicemente perché mi andava così e non sapevo usasse fare diversamente.
Il display è governato attraverso il bus I2C, che fortunatamente i tool di Espressif gestiscono nativamente (avrei implementato il mio firmware per l'I2C, ma non ho avuto il tempo fisico).

| Pulsante / Bus | GPIO ESP32-C3 | Logica hardware |
|---|---|---|
| **Pulsante A** (Sinistra) | `GPIO 3` | Attivo HIGH (collegato a 3,3V alla pressione, pulldown interno, risveglio dalla deep sleep abilitato) |
| **Pulsante B** (Centro) | `GPIO 1` | Attivo HIGH (collegato a 3,3V alla pressione, pulldown interno, risveglio dalla deep sleep abilitato) |
| **Pulsante C** (Destra) | `GPIO 0` | Attivo HIGH (collegato a 3,3V alla pressione, pulldown interno, risveglio dalla deep sleep abilitato) |
| **I2C SCL** | `GPIO 5` | Clock del display OLED |
| **I2C SDA** | `GPIO 6` | Dati del display OLED |
| **Alimentazione** | `5V`, `3.3V`, `GND` | Alimentazione tramite USB-C o header J1 (vedere sotto) |

## Batteria

Notti insonni le ho passate pensando a come alimentare quest'affare.
Ora, premetto che io ho studiato (ha!) ingegneria informatica, e quindi di tutte queste cose come i Volt e gli Ampere non ci ho mai capito molto.
La soluzione più logica, senza saper leggere ne scrivere, mi sembrava una cella al litio da 3.7 Volts normalissima.
Il problema è che:
- La cella ha bisogno di una circuiteria di controllo per verificare che 1. non si scarichi troppo, sennò diventa inutilizzabile 2. non si carichi troppo, senno scoppia;
- La cella, da 3.7 Volts, deve essere regolata a 3.3 Volts, con un convertitore step-down (tipo un buck converter, ma stando attenti di restare sopra la soglia nominale per il convertitore).

Questo si traduceva in:
- Realizzare la mia scheda, con queste funzionalità integrate (non sono capace!);
- Usare delle schede già fatte (basate sull'IC [https://www.lcsc.com/product-detail/C440390.html]), e un regolatore esterno. Questo non era ideale per il mio obiettivo originale di mantenere tutto semplice e compatto.

Frugando fra le specifiche delle schede MCU che avevo comprato (senza nemmeno prestarci troppa attenzione) mi sono accorto che l'ESP32-C3 Super Mini ha un pin chiamato 5V, che a quanto pare è collegato ad un convertitore integrato che accetta un range da circa 4 Volts a circa 6 Volts.
3 batterie AAA in serie fanno 4.5 Volts, e dovrebbero avere capacità sufficiente a tirare la scheda anche usando, qualche volta, le funzionalità wireless.
Inoltre non hanno bisogno di convertitori o altri componenti.
Solo 2 fili collegati a 2 pin.

![batteries](/pics/blog/egg32/batteries.jpg)

3 pile bastano e avanzano

## Alloggiamento

Questa era la seconda cosa che volevo "imparare" a fare (da imparare c'è sempre tanto, al massimo mi sono divertito).
Volevo disegnare il mio alloggiamento in 3D utilizzando un CAD parametrico, e stamparlo in 3D.
Per il CAD ho scelto [FreeCAD](https://www.freecad.org/) per gli stessi motivi di cui sopra.
È un po' clunky ma l'esperienza tutto sommato è stata quasi più fluida di quella con KiCad.

Anche qui ho avuto diverse peripezie (dovute principalmente al fatto che non so cosa sto facendo).
L'unica cosa che mi interessava davvero erano le dimensioni.
La base è di circa **40 mm x 50 mm**, che è un fattore forma giusto e confortevole nelle mani.
Il problema, in ogni caso, non è mai stata la base, ma lo spessore.
Sono riuscito ad arrivare ad uno spessore di circa **37 mm**, che è un po' spesso ma non male, considerando che il diametro di una batteria AAA è già 10.5 mm.

Ho dovuto abbandonare presto l'idea dell'ovetto rotondo come il Tamagotchi originale, perché con 3 batterie AAA semplicemente non ce n'era lo spazio.
Ho quindi adottato per un design più simile ad un Game Boy o qualche altra console portatile squadrata.

![case](/pics/blog/egg32_case.png)

L'alloggiamento di egg32

In quello che probabilmente è stato un eccesso di boria da parte mia, ho voluto realizzare il case in 3 componenti:
- Il corpo centrale, con i fori per avvitare la scheda e il pacco batterie. Qui ho dovuto giocare con le tolleranze e gli incastri per diminuire lo spessore del dispositivo;
- Il pannello dell'alloggiamento batterie, che scorre su delle rotaie. All'inizio avevo previsto anche una clip di chiusura, ma alla fine l'attrito stesso delle rotaie è bastato a tenere tutto insieme. Per le tolleranze ho usato un solo valore globale, 0.2 mm, che sembra aver funzionato molto bene;
- Il display è incorniciato da un bezel, che per qualche strano motivo ho voluto fare *a incastro*. Ho passato una settimana a valutare tutti i tipi di [snap fit](https://en.wikipedia.org/wiki/Snap-fit) e alla fine ho optato per un gancio lungo 5.60 mm, spesso 0.9 mm, con un estrusione del gancio di 0.4 mm e probabilmente una deflessione di circa 0.1 - 0.05 mm dall'asse. Questi vengono stampati allineando il piano di stampa al gancio, in modo da avere filamenti continui (più solidi) lungo tutto il corpo del gancio. Questo non lo so perché ho studiato, lo so perché prima li ho stampati nell'altro modo e si sono rotti subito...

![exploded view](/pics/blog/egg32_case_brokenup.png)

Esploso dell'alloggiamento

## Stack tecnologico

Non è stato utilizzato alcun software proprietario per realizzare questo progetto:

- **Progettazione PCB**: [KiCad](https://www.kicad.org/) (schema elettrico, routing, esportazione 3D in STEP).
- **Involucro**: [FreeCAD](https://www.freecad.org/) (modellazione 3D parametrica ed esportazione STL).
- **Pixel art**: [GIMP](https://www.gimp.org/) (progetto multilivello dello sprite sheet in `eims/data/atlas.xcf`).
- **Pipeline degli asset**: script Python con [Pillow](https://python-pillow.org/) per convertire gli sprite sheet bitmap in array di byte packed a 1 bit, con relative maschere alpha.
- **Firmware**: scritto in C con [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/) e FreeRTOS.

Ancora una volta, questa è stata la mia prima esperienza con alcuni di questi strumenti.

L'unica cosa di cui sono sicuro al 60% che sia corretta è il codice C, e anche quello è stato scritto piuttosto in fretta, nel giro di un paio di settimane.
I commenti ci sono, e la complessità del codice è abbastanza bassa da poterci mettere mano direttamente e iniziare a smanettarci per aggiungere funzionalità.
Non ne parlo più di tanto qui perché è abbastanza noioso.
Forse la logica di base del gioco può essere interessante.

## Firmware

Il firmware è probabilmente la parte più semplice da descrivere, almeno a livello architetturale.
È scritto in C, utilizzando ESP-IDF e FreeRTOS, e si occupa principalmente di inizializzare le periferiche, gestire il ciclo di vita del dispositivo e delegare la logica vera e propria del gioco ad funzioni specifiche.

```C
/* time counters */

// total accumulated sleep time in rtc memory across timer wakeups
RTC_DATA_ATTR int64_t rtc_time = 0;

// timestamp of previous frame
int64_t last_frame_time = 0;

// timestamp of last user input activity
int64_t last_alive_time = 0;

// monotonic frame counter
uint64_t frame_idx = 0;

// main application routine
void app_main(void) {
	awake_cause cause = time_awake_cause();

	// initialize gpio pins early as they trigger wakeup
	gpio_init();

	// if woke up via timer, accumulate rtc sleep time and go back to sleep
	if (cause == CAUSE_TIMER) {
		rtc_time += SLEEP_TIME;
		time_deep_sleep();
	}

	// initialize and clear display
	display_init();
	display_clear(0x00);

	signal_msg(AWAKE_MSG);

	// if reset, have the game notice
	game_awake();
	if (cause == CAUSE_NONE)
		game_reset();

	// main application loop
	for (;;) {
		int64_t now = time();

		// maintain constant framerate
		if (now - last_frame_time >= FRAME_PERIOD) {
			last_frame_time = now;

			display_clear(0x00);

			// calculate real-time delta (including sleep duration) in ms
			uint64_t rtc_delta = (FRAME_PERIOD + rtc_time) / 1000LL;
			rtc_time = 0;

			// calculate active in-game delta in ms
			uint64_t igc_delta = FRAME_PERIOD / 1000LL;

			// tick game logic
			int alive = game_update(frame_idx++, rtc_delta, igc_delta);
			if (alive > 0) {
				last_alive_time = now;
			}

			// enter sleep on explicit request or inactivity timeout
			if (alive < 0 || now - last_alive_time > SLEEP_TIMEOUT) {
				game_sleep();
				signal_msg(SLEEP_MSG);
				time_deep_sleep();
			}

			display_flush();
		}

		vTaskDelay(pdMS_TO_TICKS(1));
	}
}
```

La funzione principale è `app_main()`, che viene eseguita all'avvio.
Per prima cosa viene controllata la causa del risveglio: questo perché una particolarità interessante è la gestione del *deep sleep*.
Il dispositivo, dopo un tot. di tempo che è accesso, va in *deep sleep*, una modalità offerta dal core ESP32-C3 che disattiva tutto il sistema tranne l'RTC e qualche altro componente.
Prima di farlo, attiva proprio l'RTC, e lo configura per essere risvegliato dopo 10 secondi.
Quando il dispositivo si risveglia tramite timer, non inizializza nemmeno il display: aggiorna semplicemente un contatore persistente nella memoria RTC (`rtc_time`) e torna immediatamente a dormire.
In questo modo è possibile accumulare il tempo trascorso senza tenere la MCU continuamente accesa.

Al risveglio effettivo viene inizializzato il display, mostrato un breve messaggio di benvenuto e notificato al gioco il risveglio tramite `game_awake()`.
Se il dispositivo è stato riavviato anziché risvegliato da una sorgente di wakeup valida, viene anche notificato un reset tramite `game_reset()`.

A questo punto entra in funzione il ciclo principale:
- La logica viene aggiornata a intervalli regolari, mantenendo un framerate costante;
- Ad ogni aggiornamento vengono calcolati due delta temporali: uno che include il tempo trascorso anche durante la sospensione (`rtc_delta`), e uno che considera solamente il tempo di gioco attivo (`igc_delta`);
- I due valori vengono passati a `game_update()`, che si occupa di aggiornare lo stato del gioco e restituire informazioni sull'attività dell'utente;
- Se viene richiesto esplicitamente dal gioco, oppure se l'utente rimane inattivo per troppo tempo, il dispositivo mostra un messaggio di saluto, notifica al gioco l'ingresso in sospensione e torna in *deep sleep*.

La distinzione fra tempo reale e tempo di gioco attivo è abbastanza importante: permette, ad esempio, di far evolvere le statistiche del personaggio mentre il dispositivo è spento, senza dover simulare tutti i frame che sarebbero stati eseguiti nel frattempo.
Il fatto che rilevo se c'è stato un reset totale, invece, mi consente di fare cose alla [Mr. Resetti](https://en.wikipedia.org/wiki/Mr._Resetti) di Animal Crossing, dove il personaggio del Tamagotchi si *rende conto* se hai tolto le batterie. Divertente!

Ho cercato di mantenere il codice piuttosto semplice, separando la gestione dell'hardware dalla logica del gioco.
Il risultato è che `app_main()` fa essenzialmente da orchestratore, mentre display, GPIO, gestione del tempo e gameplay sono implementati in moduli distinti.

## Logica di gioco

La logica vera e propria è organizzata in una serie di moduli all'interno di `game/`.
Il punto d'ingresso è `core.c`, che si occupa di inizializzare lo stato del gioco, caricare i dati salvati e richiamare ad ogni frame la funzione associata alla schermata corrente.

Il gioco è essenzialmente una piccola macchina a stati: ogni schermata (menu principale, inventario, minigioco, evento narrativo...) è gestita da una funzione dedicata. 
uando si seleziona un'opzione, il controllo passa alla funzione corrispondente; quando questa termina, si ritorna allo stato precedente.
In questo modo le varie funzionalità rimangono abbastanza indipendenti fra loro (dico abbastanza perché in 2 settimane di crunch non sono riuscito a mantenere il tutto particolarmente pulito - mi dispiace!).

## NVS

Per evitare che il personaggio perda la memoria ogni volta che si spegne il dispositivo, ho utilizzato la NVS (*Non-Volatile Storage*) messa a disposizione da ESP-IDF.

Il modulo `serial.c` si occupa di leggere e scrivere i dati relativi alle sessioni di gioco.
Tutto quello che non viene salvato viene dimenticato subito dopo il reset, quindi è fondamentale salvare tutto.
Allo stesso tempo, bisogna far attenzione a non salvare troppo spesso, in quanto la NVS (probabilmente un qualche tipo di EEPROM) è deperibile.

La scrittura avviene principalmente quando il dispositivo entra in deep sleep, mentre alcuni dati — come gli oggetti appena trovati o i nuovi record di gioco — vengono salvati immediatamente.
In questo modo non è necessario riscrivere continuamente tutta la struttura del personaggio nella flash.

Il risultato è che, anche togliendo completamente le batterie, il personaggio conserva il proprio nome, la personalità, le statistiche, gli oggetti e l'arredamento.
In altre parole, è più difficile liberarsene di quanto pensassi.

## Conclusioni

Sono le 2 di notte, ma probabilmente vale la pena spendere qualche parola sull'esperienza tutto sommato.

1. Sicuramente ho imparato molto, e la cosa che mi appare più chiara è che c'è ancora molto, molto da imparare (e questo è sempre positivo!). Come prossimo progetto, ad esempio, vorrei risolvere una volta per tutte questa faccenda delle batterie, a costo di ristudiarmi tutti i circuiti buck-boost converter e flyback da capo, in modo da poter la prossima volta usare una semplicissima (e compatta) cella al litio.
2. Ho speso tanti soldi. Proabilmente più di quanti fossero necessari. Questo però non ditelo alla mia ragazza!
3. Ho potuto confrontarmi con un progetto più "serio" di "ingegneria", cosa che si porta dietro mille problemi da risolvere e mille omini arrabbiati che ti trattano male sui forum quando cerchi aiuto, che è sempre positivo.
4. Profit?

![two_devices](/pics/blog/egg32/pair.jpg)

Due egg32 nel loro habitat naturale (la mia scrivania)
