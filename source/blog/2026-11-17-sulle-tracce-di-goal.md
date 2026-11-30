<!-- Woah! -->
<!-- Mai giocato a Crash Bandicoot? -->

# Sulle tracce di GOAL 
{{ page_blurb }}
{{ estimate_time }}

Se qualcuno sta leggendo questo blog, sa che c'è un filo conduttore fra alcuni dei miei ultimi articoli.
- Il [28 Giugno](/blog/2026-06-28-esperimenti-3d.html) ho iniziato a documentare qualche mio esperimento con il rendering 3D, con la vaga idea di arrivare a realizzare un motore per videogiochi;
- Il [30 Giugno](/blog/2026-06-30-fare-3d-con-opengl.html) ho portato tutto in OpenGL, e scritto una rudimentale applicazione di rendering. Quello che non mi soddisfaceva, al tempo, era il modello per gli oggetti, che trovavo poco estensibile e macchinoso da estendere. Notare bene che gli articoli li ho scritti mesi dopo che ho effettivamente scritto il codice (verso Maggio, credo?). Al tempo, non avevo spazio da dedicare al progetto (esami) per cui ho messo l'idea da parte.
- Un'idea che mi è venuta subito, però, l'ho poi descritta il [4 Luglio](/blog/2026-07-04-sull-allocazione-degli-oggetti.html): oggetti polimorfi, in C, formati da liste di campi con i loro accessori (immagazinati in vtable). Se suona confuso, leggere l'articolo aiuta.
- Poi sono sparito per mesi, e qualche giorno fa ho pubblicato [questo](/blog/2026-09-23-introduzione-a-render2.html) articolo, dove presentavo il motore [render2](https://github.com/seggiani-luca/render2), che ho sviluppato a partire da tutte le idee precedenti.

Ora, alla fine dello scorso episodio eravamo arrivati con un motore di rendering funzionante, descritto più o meno nel dettaglio (della serializzazione ne parlerò quando ho tempo, e comunque è abbastanza palloso).

Il prossimo passo mi sembrava, in maniera abbastanza ovvia, predisporre un ambiente di scripting.
Se voglio usare questo motore per scrivere videogiochi, ho pensato, la logica di gioco non posso di certo scriverla in C!
Ogni volta dovrei andare a modificare il codice, ricompilare, il motore andrebbe "piegato" subito a qualsiasi gioco mi venisse in mente di sviluppare, e insomma sarebbe un paradigma piuttosto brutto.
Usando un linguaggio di scripting a parte, invece, con i suoi hook al motore vero e proprio, posso fare le cose comodamente da un linguaggio di alto livello, mentre il motore scritto in C fa il lavoro sporco.

Questa semplice decisione mi ha portato in una *rabbit hole* gigantesca da cui forse sto uscendo solo adesso.

## In principio 

Prima idea: uso il [Lua](https://www.lua.org/).
Se va bene per Roblox, di certo andrà bene anche per me, no?

Scherzi a parte, il Lua è scritto per essere incluso in applicazioni C, è facile, veloce, semplice ed estendibile.
È basato su una macchina a registri che si porta dietro il suo stato in un oggetto compatto (perfetto per gestire più entità con i loro script, come nel mio motore), ed è stato sviluppato da un simpatico gruppo di ricerca (il *Tecgraf*) all'[università pontificia di Rio de Janeiro](https://en.wikipedia.org/wiki/Pontifical_Catholic_University_of_Rio_de_Janeiro#Research).
Quindi è pure approvato da Gesù Cristo.

Quali problemi ha questa idea?
Nessuno, oggettivamente era la scelta migliore per facilità sia di sviluppo da parte mia, che di onboarding da parte di eventuali (hah!) utenti esterni.
Era la scelta più compatibile, e anche la più moralmente valida in quanto non stavo a sporcare lo spazio già saturo di opzioni con una mia (inevitabilmente peggiore) implementazione.

La filosofia di render2, però, non è di fare le cose in modo morale.
È di fare tutto da soli.
E quindi mi sono messo a scrivere la mia DSL customizzata, pensata solo per il mio motore.
Il problema è che la cosa era effettivamente abbastanza complicata.
Mi serviva un linguaggio su cui basarmi, semplicissimo da interpretare ed eseguire, in modo da poterne scrivere un semplice interprete.

## Entra in gioco il Lisp 

Probabilmente a questo punto dell'articolo vi conviene chiudere questa scheda, aprire [questa](https://en.wikipedia.org/wiki/Lisp_(programming_language)), e farvi tutto il pippone sul Lisp che vi porterà a leggervi tutto il [SICP](https://web.mit.edu/6.001/6.037/sicp.pdf).
Se invece volete la mia (grossolana ma veloce) descrizione di ciò di cui stiamo parlando, tenetevi forte.

### Guida sintetica al Lisp

Lisp è una famiglia di linguaggi di programmazione nata alla fine degli anni '50, ideata da [John McCarthy](https://en.wikipedia.org/wiki/John_McCarthy_(computer_scientist)) per la manipolazione di espressioni simboliche. Il nome deriva da *LISt Processing*: le liste sono infatti una delle strutture fondamentali su cui si basa il linguaggio.

La prima cosa che salta all'occhio è la sintassi. In Lisp, le espressioni vengono scritte usando la notazione prefissa (a volte detta *notazione polacca*. cercalo, è vero!): l'operatore precede i suoi argomenti.

Per esempio, la classica operazione:

```c
2 + 3 * 4
```

diventa:

```lisp
(+ 2 (* 3 4))
```

Le parentesi indicano esplicitamente come raggruppare le operazioni. La parola d'ordine è *niente ambiguità*: l'interprete deve soltanto leggere una lista e applicare l'operatore ai suoi argomenti.

Ma la vera particolarità di Lisp non è la notazione. È il fatto che **il codice e i dati condividono la stessa rappresentazione**.

Una lista può contenere numeri:

```lisp
(1 2 3)
```

simboli:

```lisp
(x y z)
```

oppure altre espressioni:

```lisp
(+ 1 (* 2 3))
```

Quest'ultima è una lista che rappresenta un'operazione. Quando viene valutata, restituisce `7`. Ma possiamo anche impedirne la valutazione usando `quote`:

```lisp
(quote (+ 1 (* 2 3)))
```

oppure, in forma abbreviata:

```lisp
'(+ 1 (* 2 3))
```

In questo caso otteniamo proprio la lista che descrive l'espressione, non il risultato della sua esecuzione.

La distinzione è fondamentale: possiamo costruire un programma come se fosse una normale struttura dati, manipolarlo e, quando siamo pronti, passarlo a `eval` per eseguirlo.

Per capire come sono fatte queste liste bastano tre operazioni:

- `cons` costruisce una coppia a partire da due elementi;
- `car` restituisce il primo elemento della coppia;
- `cdr` restituisce il secondo.

Per esempio:

```lisp
(cons 1 (cons 2 (cons 3 nil)))
```

costruisce la lista:

```lisp
(1 2 3)
```

Mentre:

```lisp
(car '(1 2 3))
```

restituisce `1`, e:

```lisp
(cdr '(1 2 3))
```

restituisce `(2 3)`.

Naturalmente Lisp offre molte altre funzionalità, ma per quello che ci interessa possiamo fermarci qui. Abbiamo già gli strumenti per costruire espressioni, modificarle e valutarle.
Ed è proprio questa possibilità che rende Lisp interessante per il nostro caso: possiamo scrivere codice che genera altro codice.

È questa la parte interessante: **il codice è fatto della stessa struttura dei dati**.
Gli informatici hanno una parola complicata per questo concetto.
In soldoni possiamo dirla così:

1. Una lista che rappresenta un'espressione può essere manipolata esattamente come qualsiasi altra lista. Possiamo costruirla, modificarla, passarla a una funzione e, se necessario, chiedere all'interprete di eseguirla.
2. Il codice Lisp non è altro che una sequenza di espressioni.
3. Quindi, il codice Lisp stesso è una grande sequenza di liste (una lista di liste).

Quando abbiamo in mano un oggetto Lisp, questo può essere qualsiasi cosa, da un semplice numero a un intero altro programma, scritto in Lisp.
Non c'è assolutamente nessuna differenza.
Questo rende la programmazione dinamica una caratteristica fondamentale del linguaggio.

## Colpo di scena

A questo punto potrei anche mettermi a raccontarvi come ho implementato il mio interprete, ma c'è una deviazione interessante da fare prima.

Noi eravamo partiti con l'idea di implementare un linguaggio di scripting per i giochini.
Quelli dove salti sulle tartarughe, spari ai nazisti, ecc...
E adesso stiamo parlando di *liste come sequenze di espressioni* e quant'altro.

Innanzitutto, ho già detto che la scelta è ricaduta proprio sul Lisp perché è semplice da interpretare.
"Sarà semplice da interpretare, difficile da scrivere, tanto vale imparare." ho pensato, per cui la decisione mi sembrava di per sé abbastanza valida.

Ma è qui che questa storia incontra un bivio.
Perché non sono stato il primo ad usare il Lisp a questo scopo.

### Andy Gavin

[Questa](https://en.wikipedia.org/wiki/Andy_Gavin) è la pagina Wikipedia di Andy Gavin, dottore di ricerca al MIT, uno dei centri in cui il Lisp ha mosso i primi passi, una trentina d'anni prima.

Consiglio di dare un'occhiata alla storia di questi personaggi: oltre ad aver contribuito in modo importante alla storia dell'informatica, appartengono a quella generazione di programmatori che negli anni '80 si scrivevano sistemi operativi da zero in Assembly, e altre acrobazie simili.
Roba che oggi fa venire la bava alla bocca agli studenti di informatica.

La cosa interessante è che Gavin è anche il cofondatore di [Naughty Dog](https://en.wikipedia.org/wiki/Naughty_Dog).
Proprio quelli di *Crash Bandicoot*, *Jak and Daxter* e *Uncharted*.

Per i giochi dello studio ha sviluppato una serie di linguaggi basati su Lisp, pensati appositamente per gestire la logica di gioco.
Non si è quindi limitato a incorporare un linguaggio esistente nel motore: ha preferito costruirsene uno su misura.

Ho scoperto tutto questo anche grazie al suo [blog](https://all-things-andy-gavin.com), che è un po' egoriferito, ma decisamente interessante.
Ha persino un'intera sezione dedicata al cibo.
C'è un [articolo](https://all-things-andy-gavin.com/2011/07/28/eating-cinque-terre-gianni-franzi/) in cui racconta di aver mangiato le trofie al pesto a Vernazza. Cose mistiche.

Mi sono distratto.
L'articolo che ci interessa è [questo](https://all-things-andy-gavin.com/2011/10/25/lispings-ala-john-mccarthy/), scritto in occasione della morte di John McCarthy (RIP!), in cui Gavin racconta le proprie esperienze con Lisp nello sviluppo di videogiochi.

La cronologia che sono riuscito a ricostruire è più o meno questa:

- *Way of the Warrior* (1994): un linguaggio basato su Mac Common Lisp;
- *Crash Bandicoot 1, 2 e 3* (1996–1998): **GOOL**, basato su Allegro Common Lisp e utilizzato per lo scripting degli oggetti di gioco. È quello che vedremo in questo articolo;
- *Jak and Daxter 1, 2 e 3* (2001–2005): **GOAL**, un linguaggio nuovo e molto più sofisticato, utilizzato per gran parte della logica di gioco. Una scelta piuttosto impressionante, a pensarci.

Su *Way of the Warrior* e *Jak and Daxter* ho trovato poco materiale, ma per GOOL, il linguaggio usato in *Crash Bandicoot*, c'è un [articolo](https://all-things-andy-gavin.com/2011/03/12/making-crash-bandicoot-gool-part-9/) piuttosto dettagliato.

## Quindi?

A questo punto tutti i convenevoli dovrebbero essere finiti.
Io mi sono sviluppato il mio (estremamente rudimentale) linguaggio basato sul Lisp (che ho deciso di chiamare *Scene*, un gioco di parole sul dialetto [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) che riprendo, e le *Scene* che render2 gestisce).
Il signor Gavin ha fatto la stessa cosa (ma molto, *molto* più in grande) con il GOOL.

In questo articolo cerco di ripercorrere il mio codice e il suo codice, per capire meglio quali possono essere i vantaggi dietro questa scelta. 

## GOOL vs. Scene 

### GOOL

Gavin parte da un'osservazione piuttosto semplice.
La maggior parte del codice che controlla il comportamento degli oggetti in un videogioco non ha particolari requisiti di prestazioni.
Le parti più critiche, quelle che vengono eseguite continuamente e che devono sfruttare ogni singolo ciclo della CPU, possono essere scritte direttamente in Assembly (forse quando ha scritto l'articolo, vorrei vedere oggi...).
Il resto, invece, beneficia molto di più di un ambiente che permetta di sperimentare, modificare e riscrivere rapidamente il comportamento degli oggetti.

È proprio questo il problema che GOOL cerca di risolvere.

In un videogioco, gli oggetti non sono semplicemente strutture dati sulle quali vengono invocate alcune funzioni.
Sono entità autonome, ciascuna con il proprio stato, il proprio flusso di esecuzione e, spesso, più attività da portare avanti contemporaneamente.

Si pensi, per esempio, a un personaggio che deve ruotare di 180 gradi, ingrandirsi fino al 150% e contemporaneamente avvicinarsi al giocatore.
Sono tre operazioni indipendenti, che possono richiedere tempi diversi e che devono poter essere attivate, interrotte e sostituite dinamicamente.

Rappresentare tutto questo attraverso il normale flusso di controllo di C non è particolarmente naturale.
Si finisce per costruire macchine a stati, gestire manualmente contatori di programma, mantenere strutture dati per ogni oggetto e implementare una quantità considerevole di infrastruttura.

GOOL cerca invece di rendere queste operazioni primitive del linguaggio.

Il risultato è un dialetto Lisp compilato, dotato di macro, gestione automatica dello stato degli oggetti, blocchi di esecuzione, thread leggeri ed eventi.
Il compilatore si occupa di tradurre queste astrazioni in codice macchina, lasciando al programmatore una rappresentazione molto più vicina al comportamento che vuole ottenere.

### Scene

*Scene* non fa tutte queste cose, anche perchè, sviluppandolo, sono partito di base con l'idea di *farlo funzionare*, ed era già tanto.
Ad alcune cose, però, ci sono arrivato pure io.

Intanto, l'idea di avere codice manipolabile direttamente nel linguaggio è estremamente comodo.
Io, da umile "programmatore C", avevo accettato che scrivere un personaggio di gioco significa scrivere una grande macchina a stati.
In C ti metti lì, e *scrivi* la macchina a stati.
In *Scene* questo è resto molto più semplice.

Solitamente nei motori per videogiochi esista una certa funzione `update`, che viene chiamata una volta per frame per aggiornare un determinato oggetto.
Cambiare stato, in *Scene*, può semplicemente significare *ridefinire* la funzione `update`.
A tempo di esecuzione.

Anche gli eventi possono risultare molto più semplici da gestire.
Spesso un oggetto di gioco deve reagire, autonomamente, a determinati eventi che accadono durante il gioco (sei stato colpito, è esplosa una bomba, ecc...).
In *Scheme*, si può definire, al pari di qualsiasi altra funzione, un *gestore* per un determinato evento.
Quando l'evento effettivamente si verifica, il gestore viene chiamato (dal motore), e l'oggetto reagisce.

A questo punto possiamo combinare le due cose.
Lo stato dell'oggetto cambia? Ridefinisci il gestore.

In questo modo, si possono creare oggetti veramente dinamici (con chiara convenienza per quanto riguardo lo sviluppo dell'AI dei personaggi non giocabili).

Mi piace riportare questo argomento, perché compare, praticamente identico, nell'articolo su GOOL.

## Esempio 1: generare funzioni a tempo di esecuzione

Partiamo da un esempio che mi è effettivamente servito durante lo sviluppo di render2: la gestione dei vettori.

In un motore grafico, operazioni come la somma e la sottrazione fra vettori sono praticamente onnipresenti.
All'inizio, pensavo di fare tutta la mia manipolazione vettoriale direttamente in *Scene*.
In seguito, ho optato per usere hook alle funzioni algebriche già presenti nel motore.
Gli esempi che ne ho ricavato, però, restano didattici.

Per semplicità, immaginiamo di voler rappresentare un vettore come una normale lista Lisp, e di voler implementare una funzione che costruisca una lista a partire da un numero prefissato di argomenti.

Potremmo semplicemente utilizzare la funzione `list`, ma qui voglio mostrare qualcosa di leggermente più interessante: **una funzione che genera un'altra funzione**.

Per esempio, chiamando:

```scheme
(make-vec 3)
```

ci aspettiamo di ottenere una funzione equivalente a:

```scheme
(lambda (x y z) (cons x (cons y (cons z nil))))
```

Questa funzione prende tre argomenti e restituisce una lista che li contiene.
Il punto interessante è che non stiamo restituendo il risultato di un calcolo, ma stiamo costruendo un'espressione Lisp e chiedendo all'interprete di valutarla per ottenere una nuova funzione.

Vediamo come.

### Costruire l'espressione

Per prima cosa, ci serve una piccola collezione di simboli da utilizzare come nomi degli argomenti.
Per ora Scene non permette di generarne di nuovi a tempo di esecuzione, quindi ci concediamo questa piccola limitazione.

```scheme
#include "dat/script/includes/includes.scm"

; Questa dimostrazione vuole mostrare come attraverso il linguaggio Scene si
; possono costruire espressioni eseguibili (funzioni) a tempo di esecuzione,
; interpretarle a tempo di esecuzione, e giustamente, eseguirle.
; 
; Si vuole implementare una funzione make-vec, che generi un'altra funzione. La
; funzione generata prenderà n argomenti, e ci costruisce una lista (di
; dimensione prefissata, per cui ci concediamo di chiamarlo vettore).
;
; Per capirsi, alla chiamata:
;
;   (make-vec 3)
;
; Ci aspettiamo di vedere tornare indietro la funzione che sarebbe stata
; definita da:
;
; (lambda (x y z) (cons x (cons y (cons z nil))))
;
; È chiaro che sarebbe stato più facile usare la forma speciale "list". Qui,
; per scopo educativo, "list" non si è proprio voluta usare, per dimostrare
; come il linguaggio si può estendere a piacimento a partire da alcune forme
; speciali fondamentali ("quote", "if", "cons", "car", "cdr" e "eval"). "eval",
; in qualche modo, è il motore di funzionalità che ci permette di non usare
; costrutti avanzati come le macro.
;
; In ogni caso, una prima versione di Scene il costrutto "list" non lo
; prevedeva proprio, per cui questo codice non è così lontano dalla realtà.

; Anche nil va definito! La lista vuota, equivalente a NULL in C
(define nil ())

; Una lista di simboli, va definita a priori in quanto, per ora, in Scene non
; c'è possibilità di generarne a tempo di esecuzione.
(define sym-pool (quote (x y z w)))

; Questa è una funzione che genera la prima parte della nostra espressione: la
; lista di argomenti
(define (make-args n sym-pool)
  (if (= n 0)
    nil
    (cons
      (car sym-pool)
      (make-args
        (- n 1)
        (cdr sym-pool)))))

; Questa è una funzione che genera la seconda parte della nostra espressione:
; la struttura di (cons a (cons b ...)) necessaria a costruire la lista vera e
; propria.
(define (make-body n sym-pool)
  (if (= n 0)
    (quote nil)
    (cons
      (quote cons)
      (cons
        (car sym-pool)
        (cons
          (make-body
            (- n 1)
            (cdr sym-pool))
          nil)))))

; Questo è il culmine: questa funzione genera un'altra funzione. La funzione
; generata prende n argomenti, e ci costruisce una lista.
(define (make-vec n)
  (eval
    (cons
      (quote lambda)
      (cons
        (make-args n sym-pool)
        (cons
          (make-body n sym-pool)
          nil)))))

; Proviamola! (make-vec 3), come abbiamo visto, crea una funzione che accetta 3
; argomenti (x y z) e ci crea una lista. Quindi assegniamo agli argomenti
; (x y z) i parametri (1 2 3), e vediamo cosa succede. Ci aspettiamo di vedere
; una lista, (1 2 3)!
(define (start)
  (log ((make-vec 3) 1 2 3)))

; >> Risultato: (1.000000 2.000000 3.000000)
```

Il punto centrale è la costruzione del corpo della funzione. `make-args` genera la lista degli argomenti della futura `lambda`, mentre `make-body` costruisce ricorsivamente la catena di `cons` che dovrà essere eseguita.

Notare che durante questa fase non stiamo ancora costruendo una lista contenente i valori `x`, `y` e `z`: stiamo costruendo una lista che contiene le *espressioni* necessarie a costruirla. La distinzione è proprio quella fra codice e dati di cui parlavamo prima.

Infine, `make-vec` assembla le due parti in un'espressione `lambda` completa e la passa a `eval`. L'interprete restituisce così una funzione vera e propria, che possiamo invocare immediatamente.

### Generare funzioni specializzate

Possiamo spingerci un po' oltre.
Immaginiamo di voler sommare due vettori.
- Una prima implementazione potrebbe essere una funzione ricorsiva che percorre le due liste e somma gli elementi corrispondenti.
- A questo punto possiamo ripetere la cosa di prima: invece di passare il numero di componenti, ogni volta, come argomento, possiamo creare altre funzioni, che restituiscono funzioni che sommano vettori di dimensione prefissata.

```scheme
#include "dat/script/includes/includes.scm"

; Una seconda dimostrazione. Stavolta vogliamo stupidamente dimostrare la
; funzione che somma due vettore. Visto che siamo in Scene, possiamo fare di
; più: definiamo una funzione, che restituisce una funzione. Questa seconda
; funzione permette di sommare vettori di dimensione n, dove n è passato come
; argomento alla prima funzione.

; Questa funzione effettua il calcolo vero e proprio. È una funzione ricorsiva,
; in quanto per ora in Scene non se ne possono avere di diverse. Semplicemente,
; si scorre il vettore (una lista di dimensione predeterminata) sommando membro
; a membro.
(define (add-vec-recurse a b n)
  (if (= n 0)
    nil
    (cons
      (+ (car a) (car b))
      (add-vec-recurse (cdr a) (cdr b) (- n 1)))))

; La funzione "add-vec-recurse" potrebbe essere usata così com'è, ricordandosi
; ogni volta di chiamarla con la dimensione dei vettori come ultimo argomento.
; Un buon esercizio può essere scrivere una funzione "add-vec", che prende come
; argomento la sola dimensione dei vettori, e restituisce una funzione capace
; di sommare vettori di tale dimensione.
;
; Per capirsi, alla chiamata:
;
; (add-vec 3)
;
; Ci aspettiamo di vedere tornare indietro la funzione che sarebbe stata
; definita da:
;
; (lambda (a b) (add-vec-recurse a b 3))

; Questo funzione è quella descritta sopra: genera un'altra funzione, dove la
; funzione generata prende due vettori di dimensione n, e li somma.
(define (add-vec n)
  (eval
    (list
      (quote lambda)
      (list (quote a) (quote b))
      (list
        (quote add-vec-recurse)
        (quote a)
        (quote b)
        n))))

; Proviamola! (add-vec 3) crea la funzione per sommare i vettori
; tridimensionali. Quindi la usiamo per sommare i vettori (1 2 3) e (4 5 6). I
; vettori vengono creati con le funzioni dello scorso esempio.
(define (start)
  (log ((add-vec 3) ((make-vec 3) 1 2 3) ((make-vec 3) 4 5 6))))

; >> Risultato: (5.000000 7.000000 9.000000)
```

In questo secondo caso, la funzione generata non deve nemmeno costruire direttamente il risultato: si limita a invocare `add-vec-recurse`, passando anche la dimensione che abbiamo deciso al momento della generazione.

È un esempio di specializzazione: una funzione generica viene trasformata in una funzione che incorpora un parametro noto. In questo caso il vantaggio pratico è modesto, ma il meccanismo è lo stesso che permette di generare procedure più complesse a partire da informazioni disponibili durante l'esecuzione.

---

## Esempio 2: estendere il linguaggio

Uno degli strumenti più interessanti del Lisp (che GOOL eredita) è il sistema di macro, che permette di **estendere la sintassi del linguaggio costruendo nuove forme a partire da quelle già disponibili**.
Abbiamo fatto qualcosa di simile in *Scene*, ma lì non esistevano le macro: sfruttavamo il meccanismo (quasi) equivalente della forma speciale `eval`, che permette di valutare un'espressione a tempo di esecuzione, come fosse codice. 

Passiamo adesso al codice di Gavin.
Questo è un esempio che fa nel suo articolo.
L'ho spudoratamente copiato per mostrare come il Lisp può *estendersi* da solo, senza dover rendere l'interprete stesso più complicato.

L'argomento è l'implementazione di `cond`, una struttura di controllo presente in diversi dialetti Lisp.
Invece di limitarci a scrivere una sequenza di `if`, vorremmo poter esprimere qualcosa del genere:

```lisp
(cond
  ((= temp 2)
    (print 'two))
  ((numberp temp)
    (print 'other number))
  (t
    (print 'other type)))
```

Il comportamento è quello che ci aspetteremmo: vengono valutate le condizioni in ordine e viene eseguito il corpo della prima clausola corrispondente.
L'ultima clausola, identificata da `t`, rappresenta il caso di default (`t` significa `true`).

Ma come si implementa una cosa del genere senza introdurre un nuovo costrutto nell'interprete?

La risposta è una macro.

### Macro e quasiquotazione

In Common Lisp, una macro riceve le espressioni che compongono i propri argomenti senza valutarle, e restituisce una nuova espressione che verrà successivamente valutata dall'interprete.

Per costruire queste espressioni, Lisp mette a disposizione una sintassi particolarmente comoda: la *quasiquotazione* (backquote).

La differenza rispetto a `quote` è che, mentre quest'ultima restituisce un'espressione senza modificarla, la quasiquotazione permette di inserire al suo interno parti che devono essere valutate.

I due operatori fondamentali sono:

- `,` (*unquote*): valuta l'espressione successiva e ne inserisce il risultato nella struttura;
- `,@` (*unquote-splicing*): valuta l'espressione successiva e inserisce gli elementi della lista risultante direttamente nella struttura contenitrice.

Per esempio:

```lisp
`(a ,(+ 1 2) b)
```

produce:

```lisp
(a 3 b)
```

Mentre:

```lisp
`(a ,@(list 1 2 3) b)
```

produce:

```lisp
(a 1 2 3 b)
```

La differenza è importante: nel primo caso inseriamo un singolo elemento, nel secondo espandiamo una lista all'interno di un'altra lista.

È proprio quest'ultima possibilità che rende particolarmente comoda la costruzione di macro.

### Implementare `cond`

Vediamo il codice di Gavin:

```lisp
(defmacro cond (&rest clauses)
	"Implement the standard cond macro out of nested
	'if's and 'when's. t must be used to specify the
	default case, and it must be used last. This macro
	uses backquote's ,@ syntax which splices a list
	into the list below it. Note also the use of progn.
	progn is a form which groups multiple forms and has
	as it's value, the value of the last form. cond
	clauses contain what is called an implicit progn,
	they are grouped together and the value of the
	last one is returned as the value of the cond."
	(if (eq (length clauses) 1)
	    (if (eq (caar clauses) t)
	        `(progn ,@(cdar clauses))
	      `(when ,(caar clauses)
	          ,@(cdar clauses)))
	  `(if ,(caar clauses)
	       (progn ,@(cdar clauses))
	     (cond ,@(cdr clauses)))))
```

La prima cosa da notare è la dichiarazione della macro. `&rest` raccoglie tutte le clausole in un'unica lista, che possiamo quindi manipolare liberamente.

Il codice procede ricorsivamente. Se abbiamo una sola clausola, dobbiamo distinguere due casi: se la condizione è `t`, abbiamo raggiunto il caso di default e restituiamo un `progn` contenente tutte le espressioni del corpo. Altrimenti, restituiamo un `when`, che esegue il corpo soltanto se la condizione è vera.

Se invece abbiamo più clausole, generiamo un `if`: se la prima condizione è vera, eseguiamo il suo corpo; altrimenti, generiamo ricorsivamente un nuovo `cond` contenente tutte le clausole rimanenti.

La parte interessante è proprio la costruzione delle espressioni attraverso la quasiquotazione. In particolare, `,(caar clauses)` inserisce la prima condizione, `,@(cdar clauses)` inserisce tutte le espressioni del corpo della prima clausola e `,@(cdr clauses)` inserisce tutte le clausole successive nella chiamata ricorsiva.

Non stiamo eseguendo queste espressioni: stiamo costruendo una nuova lista che le contiene.

### Il risultato dell'espansione

Per esempio, prendiamo questa espressione:

```lisp
(cond
  ((= temp 2)
    (print 'two))
  ((numberp temp)
    (print 'other number))
  (t
    (print 'other type)))
```

La prima espansione produce qualcosa di equivalente a quanto segue:

```lisp
(if (= temp 2)
    (progn (print 'two))
  (cond
    ((numberp temp)
      (print 'other number))
    (t
      (print 'other type))))
```

La macro non ha ancora terminato il proprio lavoro: la chiamata `cond` rimasta nel ramo alternativo verrà espansa ricorsivamente, fino a ottenere una struttura composta soltanto da forme già conosciute dal linguaggio.

Il risultato finale è equivalente a:

```lisp
(if (= temp 2)
    (progn (print 'two))
  (if (numberp temp)
      (progn (print 'other number))
    (progn (print 'other type))))
```

A questo punto l'interprete non deve sapere assolutamente nulla di `cond`. Gli basta conoscere `if` e `progn`.

È questo il vantaggio fondamentale delle macro: possiamo introdurre nuove forme sintattiche senza dover modificare il motore di valutazione del linguaggio.

Vale la pena distinguere questo meccanismo dall'esempio precedente. Con `eval` costruivamo un'espressione e la eseguivamo a tempo di esecuzione. Con le macro, invece, trasformiamo un'espressione in un'altra prima che venga valutata. Il risultato è un programma riscritto, non semplicemente una funzione generata durante l'esecuzione.

È una distinzione sottile, ma estremamente importante.

Ed è anche uno dei motivi per cui Lisp è stato utilizzato in progetti come GOOL: permette di costruire astrazioni molto vicine al dominio applicativo, senza dover necessariamente introdurre ogni volta nuove funzionalità nel linguaggio sottostante.

Nel nostro caso, per esempio, potremmo immaginare di costruire forme sintattiche specifiche per la gestione degli oggetti di gioco, degli eventi e delle transizioni di stato. Il linguaggio diventerebbe così uno strumento modellato direttamente sul problema che vogliamo risolvere.

## Sviluppi futuri

Allora, questo articolo è lungo e c'è molto da sviscerare.

L'implementazione stessa dell'interprete *Scheme*, innanzitutto, non è niente di che.
Potete leggere il codice nella [repo](https://github.com/seggiani-luca/render2/tree/main/src/script) ma è abbastanza standard.

Come *Scheme* interagisce col motore, invece, può essere approfondito (e spero di farlo a breve).
Non ho approfondito molto in questo articolo, in quanto c'era molta teoria da introdurre, e a dirla tutta le funzionalità di cui parlo (ad esempio gli eventi) non sono ancora implementate del tutto nel motore.

Spero che questa possa essere stata un introduzione valida a questo linguaggio, oggi ritenuto dimenticato, e che in verità può essere piuttosto interessante (e utile!).
Detto questo, non farò finta di non accorgermi delle limitazioni.
A volte, ingoiare il rospo e scriversi la macchina a stati in C (o comunque, in qualche linguaggio più "standard") è effettivamente la soluzione migliore.
Non perché è elegante, ma perché in quanto programmatori siamo abituati ai linguaggi che conosciamo, e con essi sappiamo essere più produttivi.

La stessa Naughty Dog, alla fine, sembra essersi distanziata dal GOAL, a favore di qualcosa di più umano:
> In all honesty, the biggest reason we're not using GOAL for next-gen development is because we're now part of Sony. I can only imagine Sony's shock when they purchased Naughty Dog a few years back, hoping to be able to leverage some of our technology across other Sony studios, and then realized that there was no way anyone else would be able to use any of our codebase. Sony wants us to be able to share code with other studios, and this works both ways - both other studios using our code and vice versa. Add this to the difficulty curve of learning a new language for new hires, lack of support from external development tools (we had our own compiler, linker, and debugger, and pretty much had to use Emacs as our IDE), etc, means that there are clearly a lot of other factors involved. Note, however, that these issues aren't really technical problems, they're social ones.
> 
> — Scott Shumaker (Lead Programer a Naughty Dog dal 2003 al 2006)

Probabilmente fare le cose "standard" è la soluzione migliore.
Lua esiste, funziona, è documentato e ha una comunità enorme alle spalle. Non c'è una ragione particolarmente valida per reinventarsi tutto.

Ma render2 non è un prodotto commerciale, e io non sono Naughty Dog.
Nel mio piccolo mondo finto posso permettermi di prendere una strada più complicata, anche soltanto per vedere dove porta.
Per ora ha portato alle S-espressioni.
