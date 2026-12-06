# 16 LEZ UNIVERSITA' – Comunicazioni (turni di laboratorio, iscrizione al parziale), errori che emergono solo nel correttore automatico, commenti agli esercizi (getchar, contatori, for), librerie .h e .c, #if 0, la ricorsione: fattoriale, record di attivazione, torre di Hanoi

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 02/11/2026, due videolezioni: ore 10:35 (1 h) e ore 11:51 (35 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Comunicazioni: video sul passaggio dei parametri, rispetto dei turni, iscrizione al parziale
2. Programma che funziona sul proprio computer ma non nel correttore automatico
3. Commenti all'esercizio delle figure: input separato dall'elaborazione, contatori, for
4. Come lavorano insieme `getchar` e la conversione di una cifra
5. Somma di $n$ giorni con $n$ positivo o negativo: una o due funzioni
6. Organizzare le funzioni in librerie: file `.h` e `.c`
7. Escludere codice dalla compilazione: `#if 0` e `#ifdef`
8. La ricorsione: il fattoriale ricorsivo
9. Come funziona: la memoria del programma, lo stack e i record di attivazione
10. La torre di Hanoi
11. Quando usare la ricorsione

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 02/11)
- Video sul passaggio dei parametri, strumenti per lo studio (Python Tutor) e programmi di esempio (fattoriale ricorsivo, torre di Hanoi) sono su Moodle, non riprodotti qui

---

## 1. Comunicazioni

- Il **video sul passaggio dei parametri** preparato dal prof aveva solo 28 visualizzazioni: è materiale didattico, va guardato (insieme a forum e risposte).
- Al laboratorio di giovedì diversi studenti si sono presentati nel turno sbagliato, togliendo il posto a chi ne aveva diritto. Il prof ha chiesto i log degli accessi; chi era "clandestino" deve lasciare il posto nel turno successivo. Chi resta senza posto deve segnalarlo subito ai docenti.
- **Prima prova parziale (17/11):** iscrizione obbligatoria su S3 entro **giovedì 12 novembre alle 24:00**. Compiti **personalizzati** (copiare rischia di dare "la risposta giusta alla domanda sbagliata"). Prova su carta, con risposte a scelta (da segnare a puntini per la correzione automatica), anche fra varianti di codice.
- Il laboratorio del giorno dopo serve a chiudere **tutti** gli esercizi sulle funzioni (MCM, MCD, Newton, fattoriale…) e caricarli nel correttore: dopo si passa ai **vettori**, e chi resta indietro avrà grosse difficoltà al parziale.

---

## 2. Funziona sul mio computer ma non nel correttore

Una `somma_n_a_data` prendeva 90/100 nel correttore automatico (trascrizione: "WPL") per l'errore *Program Output Too Large* al test 10.

- Significa quasi sempre un **ciclo infinito** che continua a stampare.
- Può succedere solo nel correttore perché lì la **disposizione delle variabili in memoria** è diversa: un puntatore sbagliato o una **variabile non inizializzata** (valore casuale, che per caso può essere "giusto") possono mascherare l'errore sul proprio computer, e i casi di test possono essere diversi.
- Un programma corretto deve comportarsi allo stesso modo ovunque. Per avere aiuto, postare il **sorgente come allegato** sul forum (incollato nel testo diventa illeggibile): i commenti servono a tutti.

---

## 3. Commenti all'esercizio delle figure

**Input separato dall'elaborazione.** Invece di mettere le `getchar` dentro i casi dello switch, leggere prima i dati e poi entrare nello switch:

```c
figura_corrente = getchar();
dim = getchar() - '0';
switch (figura_corrente)
...
```

Anche dentro un'unica funzione conviene separare input/output ed elaborazione.

**Contatori invece di decrementare il dato.** Una funzione `disegna_linea` faceva un ciclo decrementando `lato`. Funziona, ma:

- è meno leggibile ed è più difficile capire se è giusto (`lato > 0` o `lato >= 0`?);
- si perde il valore originale di `lato`, che potrebbe servire dopo.

Forma standard: **contatore da 0, `while (contatore < lato)`, `contatore++`**. Una variabile in più non costa nulla e il programma non è meno efficiente: oggi gli ottimizzatori lavorano meglio sul codice scritto in modo semplice.

**Triangolo.** Invece di "giocare" con `lato` (copiarlo nel contatore e rimetterlo a 1), usare una variabile `lunghezza_linea_corrente` che va da 1 a `lato` **compreso** (un triangolo da 5 deve avere anche la riga da 5 asterischi):

```c
for (lunghezza_linea_corrente = 1; lunghezza_linea_corrente <= lato; lunghezza_linea_corrente++)
   stampa_linea(lunghezza_linea_corrente);
```

**Quando usare il `for`:** quando il ciclo ha già la forma inizializzazione / condizione / aggiornamento. Ragionando sempre così, si può anche scrivere direttamente il for.

**Dichiarare la variabile dentro il `for`** (`for (int i = …`): introdotto più di recente, non tutti i compilatori vecchi lo supportano. È buona norma dichiarare le variabili **tutte all'inizio della funzione** (non c'è più alcun vantaggio di velocità a dichiararle altrove, e con funzioni di poche righe la dichiarazione è sempre sotto gli occhi).

---

## 4. `getchar` e la conversione di una cifra

Input `Q3T5` + Invio:

- la prima `getchar` restituisce il codice ASCII di `Q` e lo **toglie** dal buffer;
- la seconda restituisce il codice di `'3'`; sottraendo `'0'` si ottiene il numero 3, perché le cifre hanno **codici ASCII consecutivi** in ordine crescente;
- al giro successivo si leggono `T` e `5`.

La `scanf` è di livello più alto: chiama più volte `getchar` per trovare inizio e fine del numero, lo converte con moltiplicazioni e somme successive e lo scrive nella variabile tramite il puntatore. Se trova già dati compatibili nel buffer va avanti, altrimenti aspetta. Nell'esercizio delle figure la dimensione è di una sola cifra per specifica.

---

## 5. Sommare $n$ giorni con $n$ positivo o negativo

Due modi corretti:

1. un'unica `somma_n_a_data` con un `if` su $n$: un ciclo con `giorno_successivo` se $n$ è positivo, uno con `giorno_precedente` se è negativo;
2. un po' più modulare: controllare $n$ prima e chiamare `somma_n_a_data` oppure una funzione `sottrai_n_a_data`.

Due funzioni è un po' meglio, ma qui va bene anche una.

---

## 6. Librerie: file `.h` e `.c`

Il problema: `checkdate` e `somma_n_a_data` hanno molte funzioni in comune, finora ricopiate in ogni file. (Per il correttore automatico serve comunque un **unico file `.c`** completo.)

**Organizzazione con una libreria:**

- **`datelib.h`**: i **prototipi**. Nel main si scrive `#include "datelib.h"`, con le **virgolette** (libreria nostra), non le parentesi angolari delle librerie standard. L'`#include` copia il contenuto del file al posto della riga: per il compilatore non cambia nulla.
- **`datelib.c`**: le **definizioni** delle funzioni, con i suoi `#include` (`stdio.h` perché fa input/output, e `datelib.h`, perché una funzione può usarne un'altra definita più avanti).
- Il programma principale contiene solo gli include e il `main`.

**Compilazione:**

```
gcc -Wall -o checkdate2.exe checkdate2.c datelib.c
```

Il file `.h` non va indicato (arriva con l'include). Il compilatore compila separatamente i due `.c`, ottiene due file oggetto e il **linker** li unisce. Il programma funziona esattamente come prima (2/11/2026 → data corretta).

- Senza `datelib.c` il linker segnala **riferimenti non definiti** (*undefined reference*) a `leggi_data_con_controllo`, `scrivi_data`, `data_corretta`.
- Per semplicità i file della libreria stanno nella **stessa cartella** del main. Si potrebbe usare una cartella comune indicandola a gcc con `-I`, o variabili d'ambiente.
- Nei progetti veri si usano i **makefile**, che descrivono file e dipendenze e ricompilano solo ciò che è cambiato (approfondimento facoltativo).
- **Vantaggio:** i sottoproblemi sono risolti **una volta per tutte**. Si aggiungono via via le nuove funzioni (`somma_n_a_data`, `giorno_successivo`) a `datelib.c` e `datelib.h`, e tutti i programmi sulle date le usano. Più avanti ci saranno librerie per altri tipi di dati.

---

## 7. Escludere codice dalla compilazione

- **`#if 0` … `#endif`**: il compilatore ignora il codice in mezzo. Usato per escludere la parte con $n$ negativo, che chiama `giorno_precedente` non ancora scritta. È meglio di un commento, perché i commenti non si possono annidare.
- **`#ifdef SIMBOLO` … `#else` … `#endif`**: compila una parte o l'altra a seconda che il simbolo sia definito, anche dalla linea di comando con `-D` (per esempio `-DNOTRACE`). Usato per avere una versione del fattoriale con e senza `printf` di traccia.

---

## 8. La ricorsione: il fattoriale

Di solito una funzione ne chiama altre per risolvere sottoproblemi; in casi particolari può chiamare **se stessa**. Succede quando la definizione stessa è ricorsiva. Per un matematico:

$$n! = \begin{cases} 1 & \text{se } n = 0 \\ n \cdot (n-1)! & \text{altrimenti} \end{cases}$$

Il problema si riduce a uno più piccolo ($(n-1)!$) e c'è un **caso di uscita** ($n = 0$) a cui prima o poi si arriva; da lì il calcolo si sviluppa a ritroso.

```c
int fattoriale(int n)
{
   if (n <= 0)
      return 1;
   else
      return n * fattoriale(n - 1);
}
```

Si usa `n <= 0` invece di `n == 0` per non piantare il programma se l'utente scrive un numero negativo.

---

## 9. Come funziona: stack e record di attivazione

**Memoria del programma** (dagli indirizzi bassi agli alti):

- il **codice eseguibile** generato dal compilatore;
- le eventuali **variabili globali**;
- in fondo, la memoria per l'**allocazione dinamica** (servirà per le strutture dati dinamiche);
- in mezzo lo **stack** (pila).

**Record di attivazione:** a ogni chiamata di funzione viene creato sullo stack un record con le **variabili locali** (compresi i parametri, inizializzati con gli argomenti) e il valore di ritorno. Esiste finché la funzione è attiva e viene eliminato al `return`.

Con la ricorsione ogni chiamata ha il **suo** record, quindi la sua copia di `n`. Con la versione "con traccia" e $n = 5$:

- chiamate con $n = 5, 4, 3, 2, 1, 0$, ognuna in sospeso in attesa della successiva;
- con $n = 0$ si restituisce 1; poi si sbloccano a ritroso: 1, 2, 6, 24, **120**.

Lo stesso si vede passo passo con **Python Tutor** (fra gli strumenti per lo studio su Moodle): compaiono e scompaiono i record di attivazione delle varie chiamate di `fattoriale`.

---

## 10. La torre di Hanoi

Rompicapo con tre pioli e dischi di diametro diverso: si sposta **un disco alla volta** e non si può mettere un disco più grande su uno più piccolo. Secondo la leggenda il mondo finirà quando i monaci avranno spostato una torre di molti dischi (forse 64): mosse semplicissime, ma un numero enorme di passi.

**Idea ricorsiva:**

- con un solo disco: lo si sposta direttamente;
- altrimenti: spostare la torre degli $n-1$ dischi superiori sul piolo di **appoggio**, spostare il disco più grande sulla **destinazione**, poi riportare la torre di $n-1$ dischi dall'appoggio alla destinazione.

```
hanoi(n, from, to, store):
   if (n == 1)
      move(from, to)
   else
   {
      hanoi(n - 1, from, store, to)
      move(from, to)
      hanoi(n - 1, store, to, from)
   }
```

A ogni livello i **ruoli dei pioli si scambiano** (partenza, arrivo, appoggio). Il programma dimostrativo disegna i pioli con le linee di asterischi: con 2 o 3 dischi i passaggi si seguono facilmente, con 6 o 10 il numero di mosse cresce enormemente.

---

## 11. Quando usare la ricorsione

- Non è indispensabile: gli stessi algoritmi si possono scrivere con i cicli, ma a volte è molto più complicato.
- Alcune **strutture dati** sono definite in modo ricorsivo e i loro algoritmi vengono naturali in forma ricorsiva (se ne parlerà più avanti).
- In generale usa **più memoria e più tempo** di una versione iterativa: è un compromesso fra semplicità del codice ed efficienza.
- Bisogna conoscerla e sapere per quali problemi si usa, ma **non** va usata per i programmi normali (niente primo e secondo massimo ricorsivo).

---

## Esercizi proposti dal prof (da fare)

- Guardare il video sul passaggio dei parametri.
- Iscriversi su S3 alla prima prova parziale entro giovedì 12 novembre alle 24:00.
- Finire tutti gli esercizi sulle funzioni (MCM, MCD, radice con Newton, fattoriale, esercitazioni di laboratorio) e caricarli nel correttore automatico entro il laboratorio del giorno dopo.
- Spostare le funzioni sulle date in una libreria `datelib.h` / `datelib.c` e compilare i programmi con la libreria.
- Completare `giorno_precedente` (per togliere il `#if 0` da `somma_n_a_data`).
- Fare qualche esperimento con la ricorsione, per esempio seguire il fattoriale ricorsivo in Python Tutor.
