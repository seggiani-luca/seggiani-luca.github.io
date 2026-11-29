<!-- Rilassamento di Gauss-Seidel. -->

# VLSI come negli anni '80 

{{ page_blurb }}
{{ estimate_time }}

![muxes galore](/pics/switch-sim/screen.png)

Da qualche tempo sto lavorando a un piccolo progetto che mi diverte parecchio: **switch-sim**, un simulatore interattivo di circuiti digitali che funziona interamente nel browser.

Lo si può provare [qui](https://seggiani-luca.github.io/switch-sim/), e c'è una repository [qui](https://github.com/seggiani-luca/switch-sim) (nonché un articolo nella pagina `progetti` di questo sito).

Il progetto nasce anche da una certa insoddisfazione nei confronti degli strumenti che avevo a disposizione.
- Da una parte ci sono simulatori come Logisim, estremamente comodi per lavorare con porte logiche e componenti digitali, ma che nascondono completamente il comportamento elettrico dei circuiti.
- Dall'altra ci sono programmi come LTspice, che permettono di simulare il comportamento dei componenti elettronici con grande precisione, ma introducono una complessità decisamente eccessiva quando si vuole semplicemente costruire un contatore o un registro.

Mi interessava qualcosa che stesse nel mezzo.

**switch-sim** cerca di essere proprio questo.
L'idea è abbastanza semplice: costruire circuiti digitali utilizzando transistor MOSFET, collegarli fra loro e osservare come si propagano i segnali.
Visto che i MOSFET sono (in condizioni ideali e controllate) molto prevedebili, li possiamo approssimare come dei semplici interruttori.
A questo punto il risolutore deve solo esplorare lo spazio delle soluzioni, dove ogni MOSFET può essere interdetto o in conduzione, finché non trova una soluzione plausibile.

Quando un circuito ci piace, lo si può "impacchettare" in un IC (gate AND OR NOT, ecc...), un astrazione vagamente ispirata ai curcuiti integrati reali.
Collegando più IC insieme si ottengono effettivamente delle reti logiche.
La cosa interessante è che da queste reti logiche, in qualsiasi momento, si può tornare indietro fino a singoli transistor MOSFET.

## Come funziona?

Il simulatore utilizza come mattoncini fondamentali i buon vecchi *fili*; i transistor *NMOS* e *PMOS*, le *sorgenti* di tensione e i nodi a *massa*.
In seguito mi sono reso conto che si potevano simulare anche i *resistori* (pull-up e pull-down) e ho aggiunto pure quelli.
Altri componenti (generatori di clock, display a 8 segmenti) sono stati aggiunti, e probabilmente (fat chance) ne aggiungerò altri dopo aver scritto questo articolo.

La simulazione vera e propria è scritta in C e viene compilata in WebAssembly, in modo da poter essere eseguita direttamente dal browser.
Il motore utilizza un algoritmo a *rilassamento* di tipo Gauss-Seidel.
Bei paroloni, vero?
Il tutto si spiega meglio col codice che con le parole:

```C
int simulate(Circuit *circ) {
    // Prima di tutto fissa le sorgenti a 0 o 5 V
    forceValues(circ);
  
    // Aggiorna per la prima volta i gate dei MOS
    updateMosGates(circ, 0);

    for (size_t i = 0; i < MAX_SIM_ITERS; i++) {
        // Propaga i segnali finché non raggiungi lo steady state
        for (size_t j = 0; j < MAX_PROP_STEPS; j++) {
            int changed = 0;

            // Qui propaga i gate dei MOS
            changed |= propagateMosChannels(circ);

            // Qui propaga altri dipoli (resistenze, ecc...)
            changed |= propagateDipoles(circ);

            // Se non è cambiato, sei allo steady state
            if (!changed)
                break;
        }

        // Ricalcola gli stati dei gate dei MOS.
        // Se non cambiano, il circuito è risolto
        if (!updateMosGates(circ, i))
            return 1;
    }

    return 0;
}
```

Ci si aspetta un po' di familiarità con la classica rappresentazione dei circuiti per nodi e componenti che li collegano.
Qui un nodo può avere solo i valori alto o basso.
1. Prima si fissano tutti i nodi sorgenti o massa, rispettivamente ai valori logici alto o basso;
2. Poi si aggiornano, per la prima volta, i gate dei MOS. Cosa significa questo? Semplicemente, un MOSFET campiona il suo gate, e usa il valore campionato per decidere se è interdetto o in conduzione. Questo è in accordo con i MOSFET disegnati direttamente su silicio, sostanzialmente simmetrici;
3. Fissati i gate dei MOS, si propagano i segnali, prima attraverso i gate stessi, e poi attraverso gli altri dipoli (resistenze). A livello naive, propagare significa equalizzzare i segnali a sinistra e destra di un gate. In fase di propagazione, però, si possono applicare regole più complesse, che ad esempio emulano il comportamento non ideale dei PMOS per il trasferimento dei valori bassi, e viceversa per gli NMOS;
4. A questo punto si controlla se il circuito è cambiato. Circuito cambiato, per noi, significa diversi stati dei gate dei MOS. Se tutti i MOS sono rimasti tali, allora un'altra propagazione non cambierà nulla, e il circuito è risolto (rilassato). Altrimenti si torna al passo 2.

Chiara la parte del *rilassamento*. Ma come mai *Gauss-Seidel*?
La risposta è che tutti gli aggiornamenti vengono fatti in-place, ovvero appena si rileva che un valore è stato propagato lo si scrive direttamente nel circuito, senza bufferizzazione.
Se avessi usato un buffer parallelo (probabilmente più stabile) si sarebbe chiamato *Jacobi*.

In ogni caso la cosa interessante, come ho detto, è che non si disegna direttamente una porta NAND: si costruisce il circuito CMOS che la realizza.
Questo permette di osservare alcuni comportamenti che normalmente vengono nascosti dai simulatori digitali tradizionali.
Per esempio, un transistor NMOS riesce a trasmettere uno zero logico senza problemi, ma non altrettanto bene un uno: a causa della tensione di soglia, il segnale in uscita risulta degradato.
Per un PMOS succede esattamente il contrario.

## Rispolveriamo gli articoli degli anni '80

Il primo prototipo simulava un multiplexer senza esplodere.
Ero felice.
Poi qualcosa di oscuro in me mi ha spinto a provare ad introdurre il supporto ai circuiti sequenziali.

In un simulatore puramente logico, un flip-flop è semplicemente un componente con una tabella di transizione ben definita.
Qui, invece, mi interessava provare a costruirlo partendo dai transistor.

Innanzitutto bisogna introdurre un meccanismo (piuttosto rudimentale) di mantenimento della carica.
Prima, ad ogni ciclo di simulazione, i valori logici venivano presi da zero e l'intero circuito veniva simulato dal nulla.
Adesso, vogliamo che il circuito venga simulato a partire dai suoi valori logici (conservati come *cariche*) dall'iterazione precedente.

Mi è venuto in aiuto [questo](https://ai.eecs.umich.edu/people/conway/VLSI/EDA/EarlyTools/MOSSIM/MOSSIM.L1Q80.pdf) articolo del 1980 (si capisce che è il 1980 dai baffi dell'autore, a pagina 53).
L'articolo è *estremamente* interessante, anche per diverse ottimizzazioni che vengono fatte (loro non propagano ~stupidamente~ iterativamente come me, ma usano algoritmi sui grafi; inoltre ottimizzano reti note come gli AND, OR, NOT riconducendole a implementazioni funzionali).
La cosa che interessava a me, però, era la gestione dei segnali.
Un segnale, secondo il modello dell'articolo, è determinato da:
- Il **valore logico**, che può essere zero, uno oppure indeterminato;
- La **forza elettrica** del segnale, che descrive quanto efficacemente un nodo riesce a imporre il proprio valore sugli altri. La forza elettrica viene usata in fase di propagazione: se due segnali con valori logici diversi si incontrano, vince quello con forza elettrica maggiore.

La cosa interessante è che questa «forza elettrica» (che detta così sembra quasi un concetto inventato) corrisponde, in un certo senso, alla **capacità** associata a un filo: maggiore è la capacità, maggiore è la quantità di carica che il filo può accumulare.

Quando due fili vengono collegati, dopo il transiente il valore logico del nodo risultante dipende quindi da quale dei due aveva accumulato più carica, ossia da quale aveva la capacità maggiore. La carica immagazzinata, inoltre, tende a decadere con il passare del tempo.

È un principio che richiama il funzionamento delle memorie [SRAM](https://en.wikipedia.org/wiki/Static_random-access_memory) e [DRAM](https://en.wikipedia.org/wiki/Dynamic_random-access_memory). Nel simulatore, però, le capacità sono considerate ideali: il decadimento della carica avviene in un solo ciclo di simulazione, mentre per il resto non viene modellata alcuna perdita.

Un effetto curioso è che un nodo portato a livello alto da una sorgente e poi scollegato rimane alto: si comporta come una capacità ideale, in grado di conservare indefinitamente la carica accumulata.

```C
// valore logico
typedef enum {
	VALUE_L, // basso 
	VALUE_H, // alto
	VALUE_X	 // indeterminato 
} NodeValue;

// forza elettrica
typedef enum {
	STRENGTH_DRIVEN = 4, // pilotato da sorgente, corrisponde a capacità infinita 
	STRENGTH_NORMAL = 3, // carica normale 
	STRENGTH_PULLED = 2, // "spinto" da una resistanza, serve a simulare pull-up / pull-down 
	STRENGTH_CHARGE = 1	 // carica memorizzata 
} NodeStrength;

// nodo col suo valore e la sua forza 
typedef struct {
	NodeValue val;
	NodeStrength str;

	char *name;
} Node;
```

La seconda proprietà è probabilmente la parte più interessante del modello.
Non tutti gli uno e gli zeri sono uguali: un segnale proveniente direttamente da un'alimentazione è diverso da uno mantenuto da una resistenza, che a sua volta è diverso da una carica residua su un nodo flottante.

Questa distinzione permette di simulare anche situazioni come la contesa fra due segnali, la degradazione della tensione e il mantenimento temporaneo di uno stato attraverso la capacità dei nodi.

Ad esempio, tornando alla memoria, i segnali attivi vengono progressivamente declassati a cariche residue (riducendo la forza elettrica).
Queste possono essere sovrascritte da segnali più forti, ma possono anche mantenere lo stato di un circuito quando non ci sono nuovi ingressi.

Nei circuiti retroazionati, come i latch CMOS, la retroazione permette di rigenerare continuamente i segnali necessari a mantenere lo stato.

In questo modo è possibile costruire latch SR, latch D, flip-flop edge-triggered, registri, contatori e persino piccole memorie.

Non è una simulazione SPICE in miniatura, naturalmente: è un modello discreto, con parecchie semplificazioni.
Ma è abbastanza interessante da permettere di osservare alcuni fenomeni che altrimenti rimarrebbero completamente invisibili.

## L'interfaccia

![switch-sim](/pics/switch-sim/screen.png)

Per l'interfaccia ho scelto di utilizzare le tecnologie Web e l'SVG, principalmente perché era facile e mi permetteva di lavorare con elementi vettoriali senza dover implementare un sistema di rendering particolarmente complicato.

Il risultato è un editor schematico interattivo, con una griglia, componenti trascinabili e collegamenti che possono essere modificati direttamente sul canvas.

È possibile:
- Disegnare collegamenti fra i terminali dei componenti;
- Spostare e cancellare elementi;
- Dividere automaticamente i fili quando vengono attraversati;
- Distinguere i segnali attraverso colori diversi;
- Interagire con gli ingressi per modificare lo stato del circuito;
- Esportare e importare schematiche in formato JSON.

Ho cercato di mantenere l'interfaccia il più possibile immediata: si seleziona un componente, lo si posiziona, si collegano i terminali e si osserva cosa succede.

I colori dei collegamenti, in particolare, permettono di capire rapidamente cosa sta succedendo.e
Gli zeri sono rappresentati in rosso, gli uno in verde e i segnali indeterminati in grigio.
Le tonalità più scure indicano invece segnali deboli, mantenuti da cariche residue o degradati dal passaggio attraverso un transistor.

Ricordando l'architettura, tutta la parte grafica e l'interazione con l'utente sono gestite da JavaScript, mentre il lavoro vero e proprio di simulazione viene delegato a un piccolo motore scritto in C e compilato in WebAssembly.

Quando si modifica uno schema, JavaScript si occupa di tradurre i componenti e i collegamenti disegnati nell'editor in una rappresentazione interna del circuito (netlist).
Questa viene poi passata al simulatore attraverso l'interfaccia esposta da WebAssembly
Il motore esegue la simulazione e restituisce lo stato aggiornato dei nodi, che JavaScript legge e utilizza per aggiornare i colori dei collegamenti sul canvas.

## Gerarchie di IC 

Una funzionalità a cui tenevo particolarmente era la possibilità di riutilizzare i circuiti già costruiti.
Qualcuno si ricorderà il mio vecchio simulatore, [logic-sim](https://seggiani-luca.github.io/logic-sim/#): questo non supportava descrizioni strutturali, e ne risultava una grande limitazione.

Qui, qualsiasi schema dotato di ingressi e uscite nominati può essere trasformato in un componente, un piccolo circuito integrato (IC), da utilizzare all'interno di altri schemi.

I componenti possono essere annidati ricorsivamente: si può quindi costruire una porta logica, utilizzarla per realizzare un multiplexer, utilizzare quest'ultimo per costruire un registro e così via.

È anche possibile entrare all'interno di un componente durante la simulazione e ispezionarne direttamente la struttura.

Ho preparato una piccola libreria di componenti già pronti, che comprende:
- Porte logiche CMOS: NOT, NAND, NOR, AND e OR;
- Multiplexer e demultiplexer realizzati con transistor di passaggio;
- Latch SR e D;
- Flip-flop D, JK e T;
- Half adder e full adder;
- Sommatori a più bit;
- Encoder e decoder.

In totale ci sono più di trenta componenti, tutti costruiti utilizzando lo stesso sistema di sottocircuiti.

## Qualche dettaglio tecnico

Per chi fosse interessato alla struttura del progetto, ho cercato di mantenere separate le varie responsabilità.

Il motore di simulazione è scritto in C e si occupa esclusivamente della rappresentazione del circuito e della propagazione dei segnali.
Il resto dell'applicazione è scritto in JavaScript e gestisce l'editor, il rendering e la comunicazione con WebAssembly.

La struttura è grosso modo questa:

- `src/`: implementazione del motore di simulazione in C;
- `static/js/model/`: rappresentazione dei circuiti e serializzazione;
- `static/js/interface/`: editor e rendering SVG;
- `static/js/simulation/`: compilazione delle schematiche in netlist e interfaccia con WebAssembly;
- `static/lib/`: libreria dei componenti predefiniti;
- `static/wasm/`: motore compilato e relativo codice di supporto.

Le schematiche vengono salvate in JSON, un formato abbastanza semplice da poter essere modificato anche manualmente.
Ogni circuito contiene una lista di componenti, collegamenti, porte di ingresso e uscita ed eventuali sottocircuiti.

Non c'è molto altro da installare per provarlo: basta avere Emscripten e Python per compilare il progetto e avviare un piccolo server HTTP locale.

## Conclusioni

Questo strumento è nato più dall'esigenza che dalla curiosità (perché veramente non trovavo qualcosa di semplice da usare che fosse più sofisticato di Logisim ma più leggero per grandi circuiti di LTSPICE o [Falstad](https://www.falstad.com/circuit/)).
Mio malgrado, alle tante piccole vittorie si sono accompagnati anche parecchi mal di testa, soprattutto nella gestione dei circuiti sequenziali: il modello di esecuzione asincrono, poco adatto a questo tipo di circuiti, li rende ancora oggi piuttosto instabili.

Ciononostante, sono riuscito ad implementare diversi circuiti interessanti.
Oltre ai circuiti di libreria, sono disponibili ad oggi [qui](https://seggiani-luca.github.io/switch-sim/) un paio di esempi (un contatore a decade e una coppia trasmettitore-ricevitore seriale UART), che possono essere esplorati direttamente nell'app (con allegate documentazioni!).:w
