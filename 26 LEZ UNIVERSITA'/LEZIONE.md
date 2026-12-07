# 26 LEZ UNIVERSITA' – Commissione paritetica, ordinare all'inserimento o dopo, ricerca dicotomica ricorsiva, ordinare un dizionario (con swap delle stringhe e con un vettore di indici), introduzione alle struct

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27 (all'inizio interviene un rappresentante degli studenti)
- **Data della lezione:** 25/11/2026, videolezioni ore 10:35 (circa 1 h 18 min) e 12:03 (circa 25 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Il questionario della commissione paritetica
2. Ordinare mentre si inserisce o tutto alla fine?
3. Ricerca dicotomica (ricorsiva) e la sua complessità
4. Ordinare il dizionario spostando le stringhe (`swap_stringhe`)
5. Ordinare il dizionario con un vettore di indici
6. I vettori non contengono solo dati
7. Le struct: tipi di dati definiti dall'utente
8. `typedef`: perché il prof lo sconsiglia

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 25/11)
- Il file dell'esempio (dizionario con vettore di indici, tutte le funzioni in un solo file) è su Moodle

---

## 1. La commissione paritetica

Un rappresentante degli studenti (magistrale di Ingegneria Elettronica) ricorda il questionario della **commissione paritetica** del dipartimento, composta in egual numero da docenti e studenti, che monitora l'andamento dei corsi. È anonimo, richiede circa 5 minuti (va compilata solo la parte della triennale) ed è letto dai rappresentanti, che riportano le istanze più frequenti. Il link è arrivato sui gruppi e per mail dalla rappresentanza.

Il prof insiste: partecipare e segnalare le cose **subito**, così che i miglioramenti vadano a beneficio di chi frequenta ora.

---

## 2. Ordinare all'inserimento o tutto alla fine?

Domanda: perché il dizionario si riempie e poi si ordina, invece di tenerlo ordinato mentre lo si riempie?

- Il dizionario potrebbe arrivare **già pieno**.
- Riordinare dopo ogni inserimento con un ordinamento $O(n^2)$ (caso peggiore, "la sfortuna ci vede benissimo") costa $n^2$ per ogni elemento: con un dizionario grande si rischia **$O(n^3)$**. Con l'**insertion** (spostare in media metà del dizionario e inserire) ogni inserimento costa $O(n)$, cioè $O(n^2)$ in totale: non meglio che ordinare una volta alla fine.
- **Dipende dall'uso:** se i dati arrivano tutti in blocco, si riordina il vettore una volta. Se ci sono pochi inserimenti e **molte ricerche** in mezzo, tenere il vettore ordinato conviene (la ricerca lineare si ferma prima, e si può usare la dicotomica).

---

## 3. Ricerca dicotomica

Su un vettore **ordinato**:

- anche la ricerca lineare migliora: appena si supera il valore cercato si sa che non c'è, senza arrivare in fondo;
- ma soprattutto si può guardare l'elemento **a metà**: se è quello cercato, fatto; se il cercato è **minore**, la metà superiore non interessa più e si cerca nella prima metà (e viceversa). Si ripete dimezzando ogni volta, finché si trova l'elemento o il sottovettore diventa **vuoto**.

È naturalmente **ricorsiva**: "prova a metà; se non è lui, rifai la stessa cosa sopra o sotto".

```
ricerca_dicotomica(v, inizio, fine, valore)
   if (fine < inizio) return -1             /* sottovettore vuoto: condizione di uscita */
   mezzo = (inizio + fine) / 2              /* divisione intera */
   if (v[mezzo] > valore) return ricerca_dicotomica(v, inizio, mezzo - 1, valore)
   else if (v[mezzo] < valore) return ricerca_dicotomica(v, mezzo + 1, fine, valore)
   else return mezzo                        /* né maggiore né minore: trovato */
```

- Si usa `mezzo - 1` (o `mezzo + 1`) perché l'elemento di mezzo è già stato scartato. È proprio questo che, se il valore non c'è, porta prima o poi a `fine < inizio`.
- Il `return mezzo` si propaga attraverso tutti i `return` delle chiamate ricorsive.
- Si può scrivere anche in forma **iterativa**, con la stessa complessità.

**Complessità.** Ogni chiamata non ha cicli ($O(1)$); il ciclo è implicito nelle chiamate ricorsive. Un vettore di $n$ elementi si può dimezzare al più $\lceil \log_2 n \rceil$ volte prima di diventare vuoto ($\lceil \cdot \rceil$ = *ceiling*, primo intero superiore): caso peggiore $O(\log_2 n)$.

| | costo per preparare | costo di una ricerca |
|---|---|---|
| vettore non ordinato, ricerca lineare | nessuno | $O(n)$ |
| vettore ordinato, ricerca dicotomica | ordinamento $O(n^2)$ | $O(\log_2 n)$ |

Si paga per ordinare e si guadagna a ogni ricerca: se si cerca poco (rispetto a quanto si modifica il vettore) conviene la lineare, se si cerca molto conviene ordinare. La scelta va **progettata** in base all'uso dei dati.

---

## 4. Ordinare il dizionario spostando le stringhe

Si riprende il **selection sort** cambiando solo ciò che dipende dal tipo di dato (stringhe invece di interi).

**Minimo in un sottodizionario:** identico a `minimo_in_sottovettore`, ma il confronto `v[i] < v[indice_min_corrente]` diventa

```c
if (strcmp(dizionario[i], dizionario[indice_min_corrente]) < 0)
   indice_min_corrente = i;
```

(`strcmp` è negativa se la prima stringa viene prima in ordine alfabetico, come dice la documentazione della libreria standard.) Il parametro è la matrice `char dizionario[MAX_PAROLE][MAX_LUNGHEZZA_PAROLA]`; tutto il resto, controllo del vettore vuoto compreso, resta uguale.

**Scambio di stringhe:** stesso algoritmo della `swap`, con `strcpy` al posto delle assegnazioni e un **vettore** come variabile d'appoggio. È persino più semplice: i nomi dei vettori sono già indirizzi, niente `*` e `&`.

```c
void swap_stringhe(char s[], char t[])
{
   char temp[MAX_LUNGHEZZA_PAROLA];

   strcpy(temp, s);
   strcpy(s, t);
   strcpy(t, temp);
   return;
}
```

Prova: "testo prova ciao" (fine con Ctrl-D) → dizionario ordinato "ciao prova testo".

**Morale:** la struttura dell'algoritmo non va ripensata (lo stesso varrà per ordinare per data con `confronta_date`). Per questo conviene tenere nel codice l'**algoritmo a parole** insieme al C: quando lo si riusa con un altro tipo di dato si sa dove intervenire. Iniziare scrivendo subito in C fa perdere traccia di cosa si sta facendo.

**Il costo nascosto:** ogni scambio copia intere stringhe (un ciclo di `strcpy` per ognuna); con il bubble sort, che sposta di un passo alla volta, si sposterebbero "montagne" di caratteri.

---

## 5. Ordinare con un vettore di indici

**L'idea:** le stringhe restano dove sono; si ordina invece un **vettore di indici** che dice in quale ordine leggerle.

**Con i numeri.** Dizionario (indici 0–5): tavolo, anatra, luce, programmazione, pausa, coperta.

- All'inizio il vettore di indici è 0, 1, 2, 3, 4, 5 (ordine "naturale").
- Dopo l'ordinamento: **1, 5, 2, 4, 3, 0** → anatra, coperta, luce, pausa, programmazione, tavolo.
- La parola in posizione `i` dell'ordine alfabetico è `dizionario[indici[i]]`.

**Perché conviene:**

- si spostano **interi**, non stringhe (e più avanti dati ancora più grandi);
- un nuovo dato si aggiunge sempre **in coda** e si riordinano solo gli indici;
- si possono avere **più vettori di indici** sullo stesso archivio, uno per ogni criterio (per cognome, per nome, per età, per media…), e applicare la ricerca dicotomica secondo ciascuno, senza mai toccare i dati.

**Le modifiche al selection sort:**

```c
for (i = 0; i < n_parole; i++)        /* inizializza: ordine naturale */
   indici[i] = i;
/* ... */
indice_minimo = minimo_in_sottodizionario(dizionario, indici, indice_elemento_corrente, n_parole - 1);
swap(&indici[indice_minimo], &indici[indice_elemento_corrente]);   /* si scambiano interi */
```

- L'algoritmo lavora sul vettore di indici; cambia solo il punto in cui si **guarda il valore**: invece di `dizionario[i]` si confronta `dizionario[indici[i]]`:
  ```c
  if (strcmp(dizionario[indici[i]], dizionario[indici[indice_min_corrente]]) < 0)
     indice_min_corrente = i;
  ```
  Al primo giro `indici[i]` e `i` coincidono; poi gli indici si spostano e le parole si vedono in un altro ordine.
- `swap_stringhe` non serve più: torna la normale `swap` fra interi (ripresa da `utility.c`).
- Stampa ordinata: `for (i = 0; i < n_parole; i++) printf("%s\n", dizionario[indici[i]]);`

**Prova:** con "pausa troppo lunga parziale andato bene male così così" la matrice, dopo l'ordinamento, è **identica** a prima; il vettore di indici è diventato quello dell'ordine alfabetico (l'ultimo indice punta a "troppo", l'ultima parola in ordine alfabetico); la stampa tramite indici dà le parole in ordine. Passo passo: `indici[0]` vale 1 → `dizionario[1]` è "anatra"; `indici[1]` vale 6 → "andato"; `indici[2]` vale 7 → "bene"; e così via. (A lezione il passaggio ha confuso più di qualcuno: il prof ha prima fatto la versione con lo scambio delle stringhe e poi questa.)

Su una domanda: le funzioni di libreria come `printf` sono costruite, all'ultimo livello, su operazioni di base come `getchar`/`putchar` più l'interpretazione dei codici di formato; il sorgente di GCC (compilatore di Linux/Unix) si trova online, anche se non sempre è installato.

---

## 6. I vettori non contengono solo dati

"Sganciatevi dall'idea che un vettore tenga solo la lista dei numeri letti": può contenere **contatori** (istogrammi), **indici** (ordinamenti senza spostare i dati) e servire ad algoritmi sempre più sofisticati.

---

## 7. Le struct

Come rappresentare una persona: nome, cognome, data di nascita, esami con i voti, residenza? Non è un intero, né un double, né un vettore: è un insieme articolato di informazioni di tipi diversi (stringhe, numeri, misti).

Una **struct** è una forma del C che raccoglie in un'**unica entità** più variabili, anche di tipi diversi: un **tipo di dato definito dall'utente**. Permette di rappresentare in memoria le entità del mondo reale (per quanto serve all'elaborazione); praticamente ogni programma non banale le usa.

```c
struct punto
{
   int x;
   int y;
};
```

- `struct` dice al compilatore che si sta creando un nuovo tipo, qui chiamato `struct punto`; fra graffe i **campi** (o **membri**) con i loro tipi; alla fine `;`.
- `x` e `y` non sono due elementi di un vettore: hanno **significati diversi**.

```c
struct data
{
   int giorno;
   int mese;
   int anno;
};

struct studente
{
   char nome[32];
   char cognome[32];
   struct data data_di_nascita;
};
```

- Il nuovo tipo si usa come i tipi standard: come `int n;` si scrive `struct data oggi;`.
- Una struct può contenere campi che sono a loro volta struct: `data_di_nascita` è di tipo `struct data`.
- **Regola ferma:** rappresentare la data di nascita con tre campi separati (`int giorno_di_nascita, mese_di_nascita, anno_di_nascita`) dentro lo studente è "**bocciatura immediata**". Le entità vanno rappresentate nella loro forma naturale: questo permetterà anche di riusare le funzioni già scritte (es. quelle sulle date).

Come si lavora sui campi si vedrà nella lezione successiva.

---

## 8. `typedef`

Si può dare un nome nuovo al tipo, per esempio `typedef struct data data;`, e poi scrivere `data` come si scrive `int`. Il prof lo **sconsiglia** (senza vietarlo) almeno fino al superamento dell'esame: perdendo la traccia esplicita che si tratta di una struct, molti finiscono per scrivere istruzioni illegali, perché sulle struct non si può fare tutto ciò che si fa con un tipo nativo. Si userà sempre la forma `struct nome`.

---

## Esercizi proposti dal prof (da fare)

- Studiare l'esempio del dizionario (con `swap_stringhe` e con il vettore di indici) e poi spostarne le funzioni nella propria libreria.
- Compilare il questionario della commissione paritetica.
