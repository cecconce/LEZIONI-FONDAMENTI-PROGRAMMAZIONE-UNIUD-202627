# 14 LEZ UNIVERSITA' – Prima prova parziale e laboratori, scanf e Invio, l'insidia di 4/3, niente input/output nelle funzioni, controllo della validità di una data (data_corretta, giorni_del_mese, bisestile), return di una condizione, puntatori e passaggio by reference (leggi_data, swap)

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 27/10/2026, videolezione ore 14:40 (3 h 11 min, compresa una pausa di circa 25 minuti)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Comunicazioni: prima prova parziale (17/11) e calendario dei laboratori
2. Come si comporta la `scanf` con l'Invio
3. Perché `4 / 3 * 3.14` sbaglia, e i modificatori di formato (`%.2lf`, `%12lf`)
4. Un errore grave: input/output dentro una funzione di calcolo
5. Progettare un programma modulare: sottoproblemi, interfacce, dati
6. Controllo della validità di una data: la struttura e la funzione `data_corretta`
7. Corrispondenza degli argomenti per posizione
8. Controlli su anno, mese e giorno, con return anticipati
9. La funzione `giorni_del_mese` con lo switch e la gestione degli errori
10. La funzione `bisestile` e il `return` di una condizione
11. Prove e un controesempio non modulare; funzioni corte
12. Puntatori: una funzione `leggi_data` che "restituisce" tre valori
13. Lo scambio di due variabili (`swap`) e il passaggio by reference

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 27/10)
- Programmi di esempio (`4terzi.c`, la sezione "Come funziona" con "Passaggio parametri") e scheda del prossimo laboratorio sono su Moodle, non riprodotti qui

---

## 1. Comunicazioni

- **Prima prova parziale: 17 novembre**, in orario di lezione (14:30). Argomenti: codifiche, programmazione strutturata, diagrammi di flusso, algoritmi di base, linguaggio C, fino ai vettori. Iscrizione obbligatoria entro una scadenza nella settimana precedente: chi non si iscrive in tempo non potrà partecipare. Serve sia per accedere alle prove successive sia per autovalutarsi.
- **Laboratori:** giovedì 29/10 (con il primo caricamento del lavoro su un sistema di cui si parlerà nella lezione successiva; trascrizione: "WPL"), martedì 3/11 e giovedì 5/11, in due turni a rotazione per cognome. Il prof insiste: vanno sfruttati per chiedere e verificare, non bisogna studiare solo da soli.
- Le discussioni sul forum di Moodle, anche su esercizi di altri, **fanno parte del materiale didattico**: vanno lette, così come le notifiche del corso.
- Il prof invita chi non viene a lezione a tornare: è qui che si impara.

---

## 2. La `scanf` e l'Invio

- Finché non si preme **Invio**, ciò che si scrive resta nel buffer della tastiera e il programma è fermo. Con l'Invio il blocco di codici ASCII passa al programma.
- A ogni `%d` (che siano più `%d` nella stessa `scanf` o più `scanf` in un ciclo) la `scanf` avanza al **prossimo intero**: se è già nel buffer lo usa, altrimenti si ferma ad aspettare un nuovo Invio.
- Il `%d` **salta i separatori**, e l'a capo `'\n'` per lui è un separatore: "numero Invio numero Invio numero Invio" sono tre interi separati.
- Lo stesso meccanismo varrà per i file (per il C la tastiera è un file). Consiglio: rifare l'esercizio del laboratorio 1 dando i numeri tutti su una riga o uno per riga, e tracciare cosa succede.

---

## 3. L'insidia di `4 / 3 * 3.14`

Un programmino (`4terzi.c`) calcola con raggio 1 sia `4 / 3 * 3.14 * r * r * r` sia `4.0 / 3.0 * 3.14 * r * r * r`: il primo stampa **3.14**, il secondo **4.18667**.

- Il risultato finale è un `double`, ma **durante il calcolo** si seguono le precedenze dell'aritmetica: moltiplicazioni e divisioni **nell'ordine in cui compaiono**. Prima si fa `4 / 3` fra interi (vale 1, troncamento), e solo dopo il risultato viene promosso a reale per moltiplicarlo per 3.14: troppo tardi.
- È un errore subdolo: i numeri sembrano plausibili e il programma non si pianta. Mettere 3.14 per primo funzionerebbe, ma è giocare col rischio: meglio scrivere esplicitamente le costanti reali.
- **Modificatori di formato:** `%.2lf` stampa due cifre decimali, `%12lf` usa più spazio/cifre. I dettagli si imparano dal manuale.
- A una domanda "da nerd" sul numero di argomenti: dipende dall'implementazione; se capita, conviene riorganizzare i dati o scomporre di più. Più avanti: un vettore gigantesco non si può passare per copia perché non ci sta nello **stack**.

---

## 4. Niente input/output nelle funzioni di calcolo

Una funzione `volume_cilindro` postata sul forum chiedeva raggio e altezza con `printf`/`scanf`, controllava e restituiva il volume: **sbagliatissima**.

Le funzioni devono lavorare sui dati ricevuti come **argomenti** (i *parametri formali*) e restituire risultati. Così si possono usare qualunque sia la provenienza dei dati: per esempio un elenco di dimensioni letto da un file per calcolare il materiale di una stampa 3D, senza digitare nulla a mano. Ci saranno funzioni dedicate **solo** all'input/output, quando sarà complicato, ma le funzioni di calcolo non ne fanno.

---

## 5. Progettare un programma modulare

Tre attività, che si fanno un po' insieme:

1. **definire i sottoproblemi**, quindi le funzioni;
2. **definire le interfacce**: quali dati riceve ogni funzione e quali risultati restituisce;
3. **definire i dati**: in che forma rappresentare le informazioni.

Poi si sviluppano gli algoritmi. E sempre: **mai partire dal C**, ma dall'algoritmo; con problemi complessi partire dal C significa annaspare.

---

## 6. Controllo di una data: struttura e `data_corretta`

Problema classico (prenotazioni online: "31 febbraio" → data non valida). Programma `checkdate.c`.

**Primo livello:** separa input, elaborazione e output.

```
leggi la data
if (la data è corretta)
   stampa che è corretta
else
   stampa che non è corretta
```

**Dati:** la data si rappresenta con **tre interi** (giorno, mese, anno). Mai il mese come testo ("gennaio"): dipende dalla lingua e soprattutto non si può manipolare come un numero.

**Interfaccia:** "la data è corretta" è un sottoproblema, quindi una funzione. Conviene fissare subito la chiamata in C:

```c
printf("inserisci la data (giorno mese anno): ");
scanf("%d %d %d", &giorno, &mese, &anno);
if (data_corretta(giorno, mese, anno))
   printf("data corretta\n");
else
   printf("data non valida\n");
```

- `data_corretta` restituisce **vero** (diverso da 0) se la data è valida, **falso** (0) altrimenti: si legge quasi in italiano. Il tipo è `int` (nelle versioni recenti del C esiste `bool`, ma `int` è più portabile).
- La definizione comincia con `int data_corretta(int g, int m, int a)`: nomi diversi apposta, per ricordare che sono variabili "di cognome data_corretta", diverse da quelle del main (sarebbero diverse anche con gli stessi nomi).
- A fine lavoro va aggiunto il **prototipo** in testa al file.

---

## 7. Corrispondenza per posizione

Il primo argomento della chiamata inizializza il primo parametro formale, il secondo il secondo, e così via: `giorno` → `g`, `mese` → `m`, `anno` → `a`. Se nella funzione si scrivesse `int a, int m, int g` il programma sarebbe sbagliato e il compilatore non se ne accorgerebbe: i nomi non gli interessano. Il programma "non capisce" che `g` è il giorno: siamo noi a doverlo trattare come tale. Con le **struct** si avrà un modo più sicuro di rappresentare le date.

---

## 8. Controlli su anno, mese e giorno

**Anno.** Più facile da controllare del giorno. Non basta "maggiore di 0": il calendario attuale è il **gregoriano**, introdotto per correggere lo slittamento dovuto alla durata dell'anno (che non è esattamente 365 giorni), con gli anni bisestili. Prima del **1582** queste date non hanno senso: l'anno deve essere $\ge 1582$.

**Return anticipato.** In funzioni che validano o cercano qualcosa, appena si ha la risposta si può terminare subito con il risultato: è efficiente (non si esegue altro) ed elegante (niente catene di `else`). Se l'anno non va, inutile guardare il resto:

```c
if (a < 1582)
   return 0;            /* falso: data non valida */
if (m < 1 || m > 12)
   return 0;
if (g < 1 || g > giorni_del_mese(m, a))
   return 0;
return 1;               /* superati tutti i controlli */
```

- Mese valido: fra 1 e 12. (Scrivere 09 o 9 non conta: con `%d` il dato è già un intero.)
- Giorno: almeno 1 e non più dei giorni **di quel mese**, che è un altro sottoproblema.
- Se nessun return è stato eseguito, tutte le condizioni erano false: la data è valida.
- Lo switch qui non va bene: vuole valori esatti, non condizioni come `m < 1`.

---

## 9. `giorni_del_mese`

**Interfaccia:** cosa serve per sapere quanti giorni ha un mese? Il **mese** e anche l'**anno** (per febbraio nei bisestili). Restituisce un `int`.

**Algoritmo:** non c'è una formula: si implementa la **filastrocca** ("trenta giorni ha novembre…"). Più mesi danno lo stesso risultato: è il caso tipico dello **switch**.

```c
int giorni_del_mese(int mese, int anno)
{
   switch (mese)
   {
      case 11: case 4: case 6: case 9:
         return 30;
      case 2:
         if (bisestile(anno))
            return 29;
         else
            return 28;
      case 1: case 3: case 5: case 7: case 8: case 10: case 12:
         return 31;
      default:
         printf("numero del mese non valido: %d\n", mese);
         exit(EXIT_FAILURE);
   }
}
```

- Niente `break`: il `return` termina tutta la funzione, quindi un break non verrebbe mai eseguito. Con un break senza return si arriverebbe alla fine della funzione restituendo un valore casuale.
- Si elencano tutti i mesi (invece di usare il default per i 31 giorni) per **paranoia**: la funzione deve funzionare sempre, anche riusata altrove senza il controllo del mese (chiamata magari con il mese 64).
- **Gestione degli errori:** dipende dal progetto (funzioni dedicate, codici di ritorno speciali come −1, oppure terminare). Qui si stampa l'errore e si termina con **`exit`**, passando un codice al sistema operativo: `EXIT_FAILURE`, il contrario di `EXIT_SUCCESS` (di `stdlib.h`). Nel nostro programma non succede, perché il mese è già controllato.

---

## 10. `bisestile` e il return di una condizione

**Proposte per febbraio:** un `if` con dentro il calcolo del bisestile? No: sapere se un anno è bisestile è un **sottoproblema** riutilizzabile, quindi una funzione `bisestile(anno)` che restituisce **vero o falso**.

Una funzione `bisestile` che restituisca 28 o 29? **No** (sondaggio: prevalenza di no): "bisestile" ha un significato logico. A chi chiede quanti giorni ha l'anno servirebbe 365/366, non 28/29. Su eBay vende chi offre la versione più generale e semanticamente coerente.

**Regola:** un anno è bisestile se è divisibile per 4 ma non per 100, **oppure** divisibile per 400.

```c
int bisestile(int anno)
{
   return (anno % 4 == 0 && anno % 100 != 0) || anno % 400 == 0;
}
```

- La versione con `if (condizione) return 1; else return 0;` è corretta, ma equivale a restituire **il valore logico della condizione**: `return condizione;`.
- Se la condizione è falsa il valore è 0 per definizione; se è vera è "qualcosa di diverso da 0" (non necessariamente 1).
- Il `return` restituisce un'**espressione**, calcolata sul momento, non necessariamente una variabile.
- Ovviamente niente `printf` dentro `bisestile`.

---

## 11. Prove e funzioni corte

**Prove:** 27/10/2026 corretta; 32/10/2026 non valida; 31/11/2026 non valida, 30/11/2026 valida; 29/02/2000 corretta (divisibile per 400); 29/02/2004 corretta; 29/02/2100 non valida. Andrebbe provato ancora mese per mese.

**Controesempio dal forum:** una `data_corretta` con dentro tutto il calcolo del bisestile e una catena di `if … else if` per i giorni massimi. Tanta fatica sprecata: **non è modulare**. Infatti il laboratorio successivo chiede il **numero di giorni dall'inizio dell'anno** (come sui biglietti dell'autostrada, che riportano il numero del giorno a partire dal 1° gennaio): si risolve sommando `giorni_del_mese` dei mesi precedenti più i giorni del mese corrente, cioè riusando le funzioni già scritte. Con la versione monolitica bisognerebbe riscrivere tutto.

**Parametro di qualità:** il numero di righe di ogni funzione. Normalmente **una manciata (5–10)**; fanno eccezione funzioni che interpretano formati complicati. Funzioni lunghe sono un campanello d'allarme: la scomposizione è sbagliata.

**Altri esercizi da trasformare in funzioni:** seno di $x$, lettura di un numero esadecimale, MCD e mcm, radice quadrata con Newton, fattoriale, Fibonacci (la versione ricorsiva più avanti). Nell'esercizio dei solidi attenzione ai `'\n'` letti al posto del codice del solido.

---

## 12. Puntatori: `leggi_data`

**Il problema.** Si vorrebbe una funzione che legge una data, per non riscrivere ogni volta `scanf("%d %d %d", …)`. Ma deve restituire **tre valori** e il `return` ne restituisce uno solo.

**Puntatori.** Un puntatore è un modo esplicito di esprimere un **indirizzo di memoria**. L'indirizzo della variabile `x` si scrive `&x`: è ciò che si fa con la `scanf`, che ha lo stesso problema (deve scrivere nelle variabili del chiamante).

- Una variabile puntatore si dichiara con l'asterisco: `int *p_giorno;` è un "cassetto" che contiene l'indirizzo di un intero.
- La variabile **puntata** si indica con `*p_giorno`.

```c
void leggi_data(int *p_giorno, int *p_mese, int *p_anno)
{
   int giorno, mese, anno;

   printf("inserisci la data (giorno mese anno): ");
   scanf("%d %d %d", &giorno, &mese, &anno);
   *p_giorno = giorno;
   *p_mese = mese;
   *p_anno = anno;
   return;
}
```

Chiamata: `leggi_data(&giorno, &mese, &anno);`, proprio come la `scanf`.

- La funzione è `void`: non restituisce un'espressione, ma **scrive direttamente** nelle variabili del main, di cui conosce l'indirizzo ("so dove abita: le porto i pasticcini a casa").
- Con una funzione `scrivi_data(giorno, mese, anno)` (una `printf` dei tre valori) si verifica che le variabili del main sono davvero cambiate: inserendo 27 10 2026 viene stampata quella data.
- Della `scanf` vediamo solo il lato della chiamata; con `leggi_data` si vedono entrambi i lati.

---

## 13. Lo scambio di due variabili: `swap`

**Versione che non funziona:**

```c
void swap(int a, int b)
{
   int temp;

   temp = a;
   a = b;
   b = temp;
   return;
}
```

Lo scambio usa una variabile d'appoggio (il "gioco dei bussolotti"). Dentro la funzione funziona (10 e 25 diventano 25 e 10), ma nel main `a` e `b` restano 10 e 25: si sono scambiate le **copie locali**.

**Versione corretta:** si passano gli indirizzi, `swap(&a, &b);`

```c
void swap(int *pa, int *pb)
{
   int temp;

   temp = *pa;
   *pa = *pb;
   *pb = temp;
   return;
}
```

Ora lo scambio avviene sulle variabili del chiamante.

- Il passaggio degli argomenti in C è sempre **by value**; con i puntatori lo si rende esplicitamente **by reference**: si passa l'indirizzo perché la funzione possa modificare la variabile.
- Serve ogni volta che una funzione deve restituire dati che non stanno in un solo `return`; con i vettori avrà implicazioni ancora maggiori.
- Nel programma "Passaggio parametri" (sezione "Come funziona" su Moodle) si vedono gli indirizzi stampati in esadecimale: dopo `ip = &x;` il puntatore contiene lo stesso numero dell'indirizzo di `x`, e `*ip = 0;` azzera `x` senza nominarla. Prima dell'assegnazione il puntatore contiene un valore casuale.

---

## Esercizi proposti dal prof (da fare)

- Ripassare puntatori e passaggio by reference per la lezione successiva.
- Rifare l'esperimento sulla `scanf` del laboratorio 1 (numeri tutti su una riga o uno per riga) tracciando cosa succede.
- Testare il controllo della data con tutti i mesi.
- Trasformare in funzioni gli algoritmi già fatti: seno di $x$, lettura di un numero esadecimale, MCD e mcm, radice quadrata con il metodo di Newton.
- Laboratorio successivo: numero di giorni dall'inizio dell'anno, riusando `giorni_del_mese`.
- Scaricare e provare i programmi della sezione "Come funziona" su Moodle, in particolare "Passaggio parametri".
