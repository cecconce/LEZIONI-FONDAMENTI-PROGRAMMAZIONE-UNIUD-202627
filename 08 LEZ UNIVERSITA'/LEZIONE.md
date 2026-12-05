# 08 LEZ UNIVERSITA' – Prima l'algoritmo poi il C, correzione degli esercizi (divisione per sottrazioni successive), ciclo di sviluppo e test, primo programma C, printf e scanf, traccia della computazione nel programma, tipi di dato

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 12/10/2026, videolezioni ore 10:37 (56 min) e ore 11:45 (39 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: inizio del C e prima esercitazione di laboratorio
2. Prima l'algoritmo, poi il linguaggio; il C e l'intelligenza artificiale
3. Correzione degli esercizi: else vuoti, nomi delle variabili, indentazione
4. Divisione intera per sottrazioni successive
5. Il ciclo di sviluppo: implementazione, test, debug
6. Strumenti: editor, GCC, riga di comando
7. Struttura di un programma C: Hello World
8. Compilare ed eseguire
9. La potenza in C: dichiarazioni, `scanf`, `printf`, assegnazione
10. Traccia della computazione stampata dal programma
11. Identificatori e tipi di dato (interi e virgola mobile)

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 12/10)
- Slide sul linguaggio C e scheda di laboratorio (uso della riga di comando, comandi di compilazione) sono su Moodle, non riprodotte qui

---

## 1. Avvisi

- Questa settimana si inizia il **linguaggio C** (gli algoritmi restano la base di tutto) e si vedrà come installare e usare il compilatore.
- **Martedì 20 ottobre: prima esercitazione di laboratorio**, divisi in **due turni** (il laboratorio non contiene tutti): obiettivo saper scrivere e far girare i programmi in autonomia.
- Prima ci vuole "una settimana di pena": lessico e sintassi di un linguaggio vanno imparati, come in una lingua. Con il compilatore un C "traballante" non passa: nella migliore delle ipotesi non traduce, nella peggiore il programma è sbagliato ma gira con i dati di prova e si pianta con quelli di qualcun altro.
- Il prof guarda le soluzioni postate su Moodle e la partecipazione rientra nella valutazione complessiva. Invita anche a commentare le soluzioni dei compagni.

---

## 2. Prima l'algoritmo, poi il C

- È **strategicamente sbagliato** scrivere un algoritmo direttamente in C: legandosi subito ai dettagli del linguaggio si perde di vista il progetto e vengono programmi scadenti. Prima l'algoritmo in forma testuale, poi la traduzione. Non è solo un metodo didattico: è il modo di lavorare professionale (esistono anche strumenti di ingegneria del software che non usano il linguaggio finale per definire l'algoritmo).
- Saper scomporre un problema complesso in problemi più semplici, tenendo conto delle capacità dell'esecutore, servirà per sempre, anche fuori dalla programmazione.
- **IA:** proprio perché l'IA genera codice, bisogna conoscere il linguaggio per **controllarlo**. Esempio: una risposta in inglese scritta dall'IA che dice di essere disponibili a lavorare "for free"… cioè gratis. Spesso controllare e correggere richiede più tempo che scrivere il programma da soli.

---

## 3. Correzione degli esercizi

- **Else vuoto:** non è superfluo, è **sbagliato**: rende il codice illeggibile (cosa mancava? una riga cancellata?). Se il ramo falso non fa nulla si scrive solo `if (condizione) { ... }`.
- **Stesso nome per flag e valore:** una variabile ("un cassetto") contiene una sola cosa di un tipo. Servono due nomi, es. `piu_vicino_inizializzato` e `valore_piu_vicino`.
- **Indentazione assente:** non esiste. Il compilatore la ignora, quindi un programma non indentato può girare, ma professionalmente non va bene.
- Tutti questi algoritmi andranno tradotti in C e provati con **casi di test** scelti (sequenze crescenti, decrescenti, oscillanti, negativi, zeri), anche in automatico, e con la traccia della computazione generata dal programma.

---

## 4. Divisione intera per sottrazioni successive

**L'idea.** Finché il dividendo è **maggiore o uguale** al divisore, tolgo il divisore e conto una sottrazione. Quello che resta alla fine è il resto. Non serve una variabile "resto" da inizializzare, né una condizione sul resto: va scritto come si ragiona a mano.

```
quoziente <- 0;           /* elemento neutro della somma */
while (dividendo >= divisore)
{
   dividendo <- dividendo - divisore;
   quoziente <- quoziente + 1;
}
/* in quoziente c'è il quoziente, in dividendo il resto */
```

(Se non si vuole modificare il dividendo, se ne fa prima una copia in una variabile temporanea.)

**Con i numeri** ($5 : 2$): $5 \ge 2$ → dividendo 3, quoziente 1; $3 \ge 2$ → dividendo 1, quoziente 2; $1 \ge 2$ falso → quoziente **2**, resto **1**.

**Attenzione al C:** dopo la condizione del while **non** va il punto e virgola: sarebbe un'istruzione vuota e il ciclo girerebbe all'infinito senza fare nulla.

---

## 5. Il ciclo di sviluppo

1. Specifiche → analisi → **algoritmo**, collaudato a mano.
2. **Implementazione:** traduzione in C, che deve essere meccanica ("mentre si guarda la serie preferita").
3. Compilazione → eseguibile → esecuzione con i **dati di test**.
4. All'inizio il programma non funziona (è fisiologico): **debug** (punti e virgola mancanti o di troppo, nomi sbagliati), correzione del sorgente, ricompilazione, nuova prova.

**Regole del prof.**

- I risultati vanno confrontati con quelli **attesi**, calcolati prima su dati scelti. "Non si è piantato" non vuol dire "funziona".
- Il debug riporta al **sorgente**, non all'algoritmo. Se l'errore è nell'algoritmo è grave: va corretto l'algoritmo e il programma reimplementato, anche buttando via il codice. Mettere toppe in C a un algoritmo sbagliato porta a "una schifezza" e a tempi infiniti.
- Dopo una correzione si riprova **con gli stessi dati** che avevano dato errore, e anche con quelli che prima funzionavano: correggendo un bug se ne può introdurre un altro. Nei grandi progetti ci sono strumenti che rieseguono automaticamente tutti i test a ogni revisione.
- Niente debugger grafici: si stampa la traccia della computazione dal programma. I debugger cambiano l'organizzazione della memoria e possono **mascherare** proprio gli errori di accesso alla memoria, frequenti in C.

---

## 6. Strumenti

- Per grandi progetti esistono strumenti **CASE** (*Computer Aided Software Engineering*); qui basta carta e penna.
- **Editor:** Visual Studio Code (gratuito, multipiattaforma): riconosce il linguaggio dall'estensione `.c` e colora le parole chiave.
- **Compilatore:** **GCC**, il compilatore del mondo Unix/Linux, usato da una finestra di terminale.
- **Riga di comando** (prompt dei comandi in Windows, terminale in Linux): più veloce del mouse. Trucchi: freccia su per richiamare i comandi precedenti, **Tab** per completare i nomi dei file, **Alt+Tab** per passare fra editor e terminale. La scheda di laboratorio su Moodle spiega i comandi principali.
- **Libri:** il prof raccomanda un libro di testo sul C: racconta le cose in modo diverso e sistematico ed è un riferimento affidabile. Online (anche con l'IA) si trovano molte risposte sbagliate: vanno bene solo per domande veloci quando si sa già giudicare la risposta.

---

## 7. Struttura di un programma C: Hello World

Un programma C è fatto di **variabili** (i cassetti) e **funzioni** (blocchi di istruzioni che lavorano sulle variabili).

- `#include <stdio.h>` e `#include <stdlib.h>`: direttive al **preprocessore**, che gira prima del compilatore e sostituisce la riga con il contenuto del file `.h` (*header*), per agganciarsi alle **librerie**. `stdio` = input/output standard.
- Commenti: `/* ... */`, oppure `//` fino a fine riga per i commenti brevi.
- Tutto in C è una funzione; la funzione da cui parte il programma si chiama **`main`**: `int main()`. `int` vuol dire che restituisce un valore a chi l'ha chiamata, cioè al **sistema operativo**, che lancia il programma. Alla fine `return EXIT_SUCCESS;` comunica che è andato tutto bene. (Le parentesi vuote di `main` sono una forma vecchia ma ancora accettata: cosa ci va dentro si vedrà.)
- `printf("Hello world!\n");`: funzione di libreria che stampa. Fra **doppi apici** c'è una sequenza di codici ASCII; `\n` manda a capo.

---

## 8. Compilare ed eseguire

```
gcc -o hello_world.exe hello_world.c
```

- `-o` dà il nome all'eseguibile: in Windows `.exe`, in Linux senza estensione.
- Se il compilatore non dice nulla, non ha trovato errori. Più avanti si aggiungerà `-Wall` per avere anche i **warning** (cose sospette ma non errori).
- Esecuzione: in Windows si scrive il nome del programma; in Linux `./nome`.
- Ogni volta che si modifica il sorgente bisogna **ricompilare**, altrimenti l'eseguibile resta quello vecchio.

---

## 9. La potenza in C

L'algoritmo della potenza (lezioni 04-05) diventa un programma con questi elementi nuovi:

- **Dichiarazioni:** in C le variabili vanno dichiarate prima dell'uso, con il tipo: `int base, esponente, potenza, contatore;`. `int` = intero in complemento a 2, di solito su 32 bit (su compilatori recenti anche 64): circa 4 miliardi di valori, abbastanza per i nostri programmi.
- **`printf("Inserire base: ");`** senza `\n`, così il numero si scrive di fianco alla richiesta.
- **`scanf("%d", &base);`** legge dalla tastiera. Riceve una **stringa di formato** (`%d` = intero decimale) e dove mettere il valore. La `&` davanti al nome è l'**indirizzo di memoria** della variabile: per ora va accettata così. La `scanf` non usa il valore di `base` (che non è inizializzata) ma ci scrive dentro: è lei che la **inizializza**.
- **`printf("potenza = %d\n", potenza);`** al posto di `%d` stampa il valore contenuto in `potenza` (es. 64).
- **Perché il `\n` a fine stampa:** finché la riga non è chiusa il sistema operativo può tenersi la scritta "in pancia"; se il programma si pianta non si vede a che punto era arrivato. Inoltre in Linux, senza a capo finale, il prompt finirebbe attaccato all'ultima scritta.
- **Assegnazione e confronto.** In C l'assegnazione (la freccia) si scrive `=`, il confronto `==`. `contatore = contatore + 1;` **non è un'equazione** (non si "semplifica" in $0 = 1$): vuol dire "calcola il valore a destra e mettilo nella variabile a sinistra". Le variabili sono *lvalue*, cioè possono stare a sinistra di un'assegnazione. L'`=` del C è potente ma va usato con cautela.

Esecuzione: il programma si ferma sulla `scanf` con il cursore che lampeggia; con base 3 ed esponente 5 stampa 243.

---

## 10. Traccia della computazione nel programma

Dentro il ciclo si aggiungono delle `printf` che stampano a ogni giro contatore, base, esponente e potenza (separati da una riga di asterischi). Con base 3 ed esponente 3 si vede: contatore 0, 1, 2 e potenza 1, 3, 9, poi esce con 27.

- Si stampano anche base ed esponente, che non dovrebbero cambiare: in C un errore può "sporcare" la memoria e cambiare una variabile che nessuno scrive.
- Il prof chiede di abituarsi a stampare in grande dettaglio cosa fa il programma, e di **sperimentare** le funzioni di libreria (`printf`, `scanf`…) con piccoli programmi di prova.

---

## 11. Identificatori e tipi di dato

**Identificatori** (nomi di variabili e funzioni): solo lettere, cifre e trattino basso, devono **iniziare con una lettera**, niente lettere accentate (solo ASCII standard). Convenzione quasi universale: **minuscolo** per variabili e funzioni, **MAIUSCOLO** per le costanti.

**Solo due tipi di base:** **interi** e **virgola mobile**. Da questi si costruiscono tipi definiti dall'utente.

- **Domanda da prova intermedia:** dove sono i testi? Non serve un tipo apposta: i codici ASCII sono **numeri interi**.
- **Interi:** `int`, con modificatori `short`, `long`, `long long` (la dimensione dipende dall'architettura); `char` è un intero da **un byte**, comodo per un codice ASCII ma usabile per qualsiasi piccolo intero (es. un flag 0/1). Per noi basta quasi sempre `int`.
- **Dimensione esplicita:** nelle versioni recenti del C ci sono `int16_t`, `int32_t`, `int64_t` e gli `uint...` (*unsigned*, solo binario puro). Servono quando bisogna controllare il numero di bit su qualsiasi architettura (forse con i file multimediali). `unsigned int` toglie il complemento a 2.
- Alcune funzioni di libreria che restituiscono un codice ASCII hanno tipo `int`: oltre ai codici possono restituire $-1$, usato come terminatore di sequenze da tastiera o da file.
- **Virgola mobile:** `float` (singola), `double` (doppia), `long double` (quadrupla). Si usa **sempre `double`**: `float` è piccolo, `long double` serve in casi particolari, e le funzioni di libreria lavorano in doppia precisione.

Dalla lezione successiva: le costanti.

---

## Esercizi proposti dal prof (da fare)

- Studiare le parti formali del C viste (dichiarazioni, `printf`, `scanf`, tipi) anche sul libro di testo.
- Installare (o iniziare a scaricare) Visual Studio Code e guardare la scheda di laboratorio su Moodle sulla riga di comando.
- Quando si avrà il compilatore: tradurre in C gli algoritmi scritti finora, provarli con casi di test scelti e con la traccia della computazione stampata.
