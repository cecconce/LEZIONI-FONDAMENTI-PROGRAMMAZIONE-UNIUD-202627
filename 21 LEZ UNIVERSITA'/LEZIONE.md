# 21 LEZ UNIVERSITA' – Insertion sort, ordinare nello stesso vettore, selection sort in C, contare le operazioni con la compilazione condizionale, bubble sort con do-while, ricerca lineare

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 17/11/2026, videolezione ore 16:55 (1 h 21 min), dopo la prima prova intermedia
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dopo la prova intermedia
2. Insertion sort (il metodo delle carte)
3. Perché si ordina nello stesso vettore
4. Selection sort in C e minimo in sottovettore
5. Misurare le operazioni: `#ifdef`, `-D` e una variabile globale
6. Bubble sort con il do-while
7. Selection sort o bubble sort? Il contesto conta
8. Strumenti per visualizzare gli algoritmi
9. Ricerca lineare: tre possibili specifiche e l'implementazione

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 17/11)
- Il servizio di visualizzazione animata degli algoritmi è linkato su Moodle ("Strumenti utili per lo studio degli algoritmi")

---

## 1. Dopo la prova intermedia

La maggior parte ha finito prima del tempo. I risultati sono attesi la settimana successiva (al più tardi quella dopo). Il prof ricorda perché si studiano gli algoritmi della letteratura: per scegliere il più adatto e **non delegare ad altri** le scelte strategiche del software.

---

## 2. Insertion sort

**L'idea:** è il modo in cui si ordina un mazzo di carte: si prende una carta alla volta e la si **inserisce nella posizione giusta** fra quelle già ordinate.

**Con i numeri:** 1, 5, 3, 9, 7, 4.

- 1 e 5 vanno bene; il 3 va fra 1 e 5: il 5 si sposta avanti → 1, 3, 5.
- Il 9 resta; il 7 richiede di spostare il 9 → 1, 3, 5, 7, 9.
- Il 4 va dopo il 3: tutto il blocco 5, 7, 9 avanza di una posizione.

Non è una semplice `swap`: per **fare posto** bisogna spostare in media metà del vettore ($\approx n/2$ operazioni) per ciascun elemento → di nuovo $O(n^2)$, con codice più complicato di selection e bubble sort.

---

## 3. Ordinare nello stesso vettore

Un'idea alternativa: trovare il minimo e copiarlo in un **secondo vettore**, poi il secondo minimo, ecc. Funziona, ma:

- la funzione non sa quanto grande fare il secondo vettore (servirebbe l'**allocazione dinamica**, che si vedrà più avanti);
- alla fine bisognerebbe ricopiarlo nel vettore del chiamante.

Per questo, salvo tecniche particolari che usano vettori d'appoggio perché conviene, si ordina **nello stesso vettore** con la `swap`, usando solo una variabile scalare d'appoggio.

---

## 4. Selection sort in C

Tradurre un algoritmo descritto in modo formale in una funzione C è un'abilità da allenare.

```c
void selection_sort(int v[], int dim)
{
   int indice_elemento_corrente, indice_minimo;

   indice_elemento_corrente = 0;
   while (indice_elemento_corrente < dim - 1)   /* sottovettore di almeno 2 elementi */
   {
      indice_minimo = minimo_in_sottovettore(v, indice_elemento_corrente, dim - 1);
      swap(&v[indice_minimo], &v[indice_elemento_corrente]);
      indice_elemento_corrente++;
   }
   return;
}
```

- I sottovettori considerati partono via via più avanti e arrivano sempre all'ultimo indice valido `dim - 1`.
- `minimo_in_sottovettore` si ottiene da `massimo_in_sottovettore` **invertendo la disuguaglianza** (`<` invece di `>`) e rinominando le variabili (al compilatore i nomi non importano, ma una variabile `indice_max` in una funzione che cerca il minimo è illeggibile).
- Prototipi in `vetlib.h`; nel main si chiama `selection_sort(v, n_dati)` con la dimensione effettiva restituita da `leggi_vettore`, poi `stampa_vettore`.
- Prova: 3, 5, 2, 3, 7, 1 → ordinato.

---

## 5. Misurare le operazioni

Per vedere **nel concreto** come cresce il lavoro si contano le operazioni elementari. Non è codice da produzione, quindi lo si attiva solo quando serve con la **compilazione condizionale**:

```c
#ifdef CALCOLA_PRESTAZIONI
int contatore_confronti = 0, contatore_scritture = 0;   /* variabili globali */
#endif
```

- Il codice fra `#ifdef SIMBOLO` e `#endif` viene compilato **solo se il simbolo è definito**, per esempio da riga di comando: `gcc -D CALCOLA_PRESTAZIONI ...` (spazio dopo `-D` opzionale). Senza `-D` il programma è identico a prima.
- **Variabile globale:** visibile da tutte le funzioni, così anche `minimo_in_sottovettore` può aggiornare il conteggio **senza cambiare interfaccia**. È uno dei rari casi in cui ha senso: uso circoscritto a uno studio, e nella versione normale la variabile non esiste nemmeno.
- Conviene distinguere le operazioni, che hanno costi diversi: **confronti** (in `minimo_in_sottovettore`) e **scritture in memoria** (`+= 2` per ogni `swap`, che scrive due celle del vettore; la variabile temporanea, probabilmente in un registro, si trascura).
- A fine ordinamento: `printf("numero di confronti = %d, numero di scritture = %d\n", ...)`.

**Con i numeri (selection sort):**

| $n$ | confronti | scritture |
|---|---|---|
| 5 | 10 | 8 |
| 10 | 45 | 18 |
| 15 | 105 | 28 |

Raddoppiando $n$ i confronti crescono più di 4 volte: andamento quadratico. (I confronti sono esattamente $n(n-1)/2$.)

---

## 6. Bubble sort con il do-while

Si scorre il vettore scambiando gli elementi **adiacenti** non in ordine e si ripete finché nella passata c'è stato almeno uno scambio. Almeno una passata va sempre fatta → struttura naturale da **do-while**.

```
do
{
   azzera il contatore degli scambi
   scandisci il vettore: scambia gli elementi adiacenti non in ordine e conta gli scambi
} while (è stato effettuato almeno uno scambio)
```

```c
void bubble_sort(int v[], int dim)
{
   int i, contatore_scambi;

   do
   {
      contatore_scambi = 0;
      for (i = 0; i < dim - 1; i++)
         if (v[i] > v[i + 1])          /* crescente; con < diventa decrescente */
         {
            swap(&v[i], &v[i + 1]);
            contatore_scambi++;
         }
   } while (contatore_scambi > 0);
   return;
}
```

- Il for si ferma a `i < dim - 1`: l'ultimo confronto è fra `v[dim-2]` e `v[dim-1]` (in alternativa si parte da 1 e si confronta con `i - 1`).
- Una versione con il ciclo esterno ripetuto sempre `n_dati - 1` volte ha la stessa complessità $O(n^2)$, ma spreca lavoro quando il vettore è già ordinato: le occasioni di ridurre l'elaborazione non vanno sprecate.

**Con i numeri (bubble sort):** con 5, 10, 15 elementi a caso, 8 / 81 / 126 confronti e 2 / 28 / 64 scritture: andamento non lineare. Con un vettore **già ordinato** di 10 elementi: 9 confronti e 0 scritture (una sola passata).

---

## 7. Quale ordinamento scegliere

- Il bubble sort è ottimo se il vettore è (quasi) ordinato, ma con un vettore molto disordinato può essere **peggio** del selection sort: il selection sort mette subito ogni elemento nella posizione definitiva, il bubble sort lo sposta **di un passo alla volta** (caso sfortunato: un elemento che deve risalire tutto il vettore richiede una passata completa per ogni posizione).
- Esistono altri algoritmi, come il **quicksort** (ricorsivo), che nel corso non si vedranno.
- Non c'è un algoritmo migliore in assoluto: bisogna studiare il **contesto**. Nel mondo reale i dati arrivano di continuo: se tra un ordinamento e l'altro arriva **un solo dato**, conviene inserirlo al posto giusto in un vettore già ordinato (insertion), con costo **lineare** (in media $n/2$ spostamenti).

---

## 8. Strumenti

- Si consiglia di aggiungere chiamate a `stampa_vettore` nei punti intermedi per vedere come procedono gli algoritmi.
- Su Moodle, nella sezione "Strumenti utili per lo studio degli algoritmi", c'è un servizio web con **animazioni** degli algoritmi (es. bubble sort), oltre al Python Tutor già usato per il passaggio by reference.

---

## 9. Ricerca lineare

Spesso su un vettore si vuole sapere **se** un dato c'è. Il metodo più semplice è scorrerlo: **ricerca lineare**. Prima si decide l'interfaccia.

**Tre possibili specifiche:** se c'è, dov'è, quante volte c'è.

- **Se c'è / dov'è (prima occorrenza):** si restituisce l'**indice** se c'è e un indice **non valido** (−1) se non c'è. Un valore vero/falso direbbe molto meno.
  `int ricerca_lineare(int v[], int dim, int valore_cercato);`
- **Quante volte e dove (ricerca multipla):** si restituisce il numero di occorrenze e si riempie by reference un vettore con gli indici trovati (grande quanto `v`, perché nel caso estremo tutti gli elementi sono uguali al cercato).
  `int ricerca_lineare_multipla(int v[], int dim, int valore_cercato, int v_indici_trovato[]);`
  Esempio: cercando 7 in un vettore di 6 elementi con il 7 agli indici 1 e 4 → nel vettore degli indici vanno 1 e 4, il valore di ritorno è 2 (che è anche la dimensione utilizzata del vettore restituito).

**Algoritmo (prima occorrenza):**

```
inizia dal primo elemento
while (ci sono ancora elementi)
{
   if (l'elemento è quello cercato) return indice corrente
   passa all'elemento successivo
}
return non trovato (-1)
```

- È uno dei casi di **uscita non strutturata**: come con la vecchia guida del telefono, una volta trovato ci si ferma e si fa `return` direttamente dall'if (nella versione multipla invece si deve arrivare in fondo).
- **Errore classico e devastante:** mettere `else return -1;` dentro il ciclo, che farebbe uscire al primo elemento diverso. Il "non trovato" si può dire solo **dopo** aver scandito tutto il vettore.
- Con un for è lo stesso (il `return` interrompe comunque il ciclo); il while è più vicino alla descrizione a parole.

**Complessità:** caso migliore 1 confronto (è il primo); caso peggiore $n$ (è l'ultimo o non c'è) → $O(n)$, da cui il nome "lineare".

Prossima lezione: se i dati sono **ordinati** (come nella guida del telefono) si può cercare meglio, con la **ricerca dicotomica**.

---

## Esercizi proposti dal prof (da fare)

- Completare lo scheletro della ricerca lineare.
- Scrivere anche la **ricerca lineare multipla** (numero di occorrenze e vettore degli indici).
- Stampare il vettore nei passaggi intermedi di selection sort e bubble sort per capire come lavorano; esplorare il servizio di animazione degli algoritmi su Moodle.
