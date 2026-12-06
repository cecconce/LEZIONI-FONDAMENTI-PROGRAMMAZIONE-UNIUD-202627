# 17 LEZ UNIVERSITA' – Differenza fra date completata (confronta_date, scambia_date, libreria utility), introduzione ai vettori: indici da 0, vettori e puntatori, passare un vettore a una funzione, leggi_vettore e stampa_vettore, cosa succede uscendo dai limiti

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 04/11/2026, due videolezioni: ore 10:36 (46 min) e ore 11:30 (59 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Comunicazioni: non restare indietro, recuperare le lezioni perse
2. `confronta_date` con i return anticipati
3. Mettere in ordine le date: `scambia_date` e la libreria `utility`
4. `differenza_fra_date` completata e provata
5. I vettori: perché servono e cosa sono
6. Dichiarazione, indici, inizializzazione
7. Gli indici sono responsabilità del programmatore
8. In C i vettori sono puntatori: `v[i]` è `*(v + i)`
9. `#define` e `const`
10. Passare un vettore a una funzione: `leggi_vettore` e `stampa_vettore`
11. Uscire dai limiti del vettore: un esempio che sporca altre variabili

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 04/11)
- Slide sui vettori e video sui puntatori sono su Moodle, non riprodotti qui

---

## 1. Comunicazioni

- Al laboratorio del giorno prima c'erano pochi studenti. Nella prova parziale non si scrive codice, ma dalle domande si capisce benissimo se lo si sa scrivere: bisogna essere in pari con la programmazione in C.
- Il corso costruisce ogni tassello sul precedente: una lezione persa va **recuperata subito** con le videoregistrazioni (difficoltà sui puntatori nate da una lezione saltata).
- Con i vettori iniziano gli algoritmi "seri": su `'\n'`, while e for non devono restare dubbi.
- Guardare il video sui puntatori. La partecipazione ai forum e alle attività interattive sarà considerata nella valutazione finale.
- **Martedì 10 e mercoledì 11 novembre niente lezione** (si studia); la prova parziale è il 17/11.

---

## 2. `confronta_date`

Restituisce $0$ se le date sono uguali, $-1$ se la prima è precedente, $1$ se è successiva. (Basterebbero "negativo" e "positivo", come quando il valore viene da una differenza; scrivendolo noi, $\pm 1$ è più comodo. È la stessa convenzione del confronto fra stringhe.)

Si confronta prima l'anno, poi il mese, poi il giorno, uscendo appena si ha la risposta:

```c
int confronta_date(int g1, int m1, int a1, int g2, int m2, int a2)
{
   if (a1 < a2)
      return -1;
   else if (a1 > a2)
      return 1;
   else
   {
      if (m1 < m2)
         return -1;
      else if (m1 > m2)
         return 1;
      else
      {
         if (g1 < g2)
            return -1;
         else if (g1 > g2)
            return 1;
      }
   }
   return 0;   /* nessun return eseguito: date uguali */
}
```

- È una delle poche forme con **uscite intermedie** invece di un unico return in fondo: va bene per funzioni che cercano una risposta che può arrivare subito (lo si rivedrà nella ricerca lineare). È più leggibile che usare flag.
- **Domanda:** conviene controllare subito se le date sono uguali? Si può, ma servono tre confronti in and che poi in parte vanno ripetuti per capire quale data viene prima: nessun vantaggio sostanziale.

---

## 3. Mettere in ordine le date: `scambia_date` e `utility`

Il programmatore del parcheggio potrebbe passare prima la data di uscita e poi quella d'ingresso: l'algoritmo partirebbe dalla data sbagliata. Quindi:

```c
if (confronta_date(g1, m1, a1, g2, m2, a2) > 0)
   scambia_date(&g1, &m1, &a1, &g2, &m2, &a2);
```

- Non "tre volte la `swap`" nel codice: lo scambio di due date è un **sottoproblema**, quindi una funzione scritta una volta per tutte. Con le **struct** diventerà molto diverso da tre swap.
- `scambia_date` riceve **sei puntatori** e chiama tre volte la swap passando **direttamente i puntatori** (contengono già gli indirizzi: niente `&`), come `leggi_data_con_controllo` con `leggi_data`:

```c
void scambia_date(int *p_g1, int *p_m1, int *p_a1, int *p_g2, int *p_m2, int *p_a2)
{
   swap(p_g1, p_g2);
   swap(p_m1, p_m2);
   swap(p_a1, p_a2);
   return;
}
```

- La `swap` non va nella libreria delle date (servirà anche altrove, per esempio negli algoritmi sui vettori): si crea una libreria **`utility.h` / `utility.c`** di funzioni di uso generale, e `datelib.c` include `utility.h`.

---

## 4. `differenza_fra_date` completata

```c
int differenza_fra_date(int g1, int m1, int a1, int g2, int m2, int a2)
{
   int contatore_giorni = 0;

   if (confronta_date(g1, m1, a1, g2, m2, a2) > 0)
      scambia_date(&g1, &m1, &a1, &g2, &m2, &a2);
   while (confronta_date(g1, m1, a1, g2, m2, a2) < 0)
   {
      contatore_giorni++;
      giorno_successivo(g1, m1, a1, &g1, &m1, &a1);
   }
   return contatore_giorni;
}
```

- `giorno_successivo` riceve una **copia dei valori** di `g1, m1, a1` (per sapere quale è "oggi") e i loro **indirizzi** (per scriverci "domani"). Il prof lo ridisegna: nei puntatori ci sono gli indirizzi delle variabili (tipo 0F3A, 0F3C, 0F3F), e la funzione ci scrive la nuova data. Il passaggio by reference servirà per i vettori: non si può andare avanti senza averlo capito.
- Una volta scritto l'algoritmo la traduzione è banale.
- I prototipi nuovi vanno in `datelib.h`; il programma ha solo il main. Si compila con tutti e tre i sorgenti: `differenza_fra_date.c`, `datelib.c`, `utility.c`. (Correggendo i soliti errori: una parentesi, un punto e virgola, un commento dimenticato.)

**Prove:** 4/11/2026 e 5/11/2026 → 1; al contrario → 1 (lo scambio funziona); stessa data → 0. Con i bisestili si è fiduciosi: li gestisce `giorni_del_mese`, già collaudata, come `giorno_successivo`. Uno studente nato nel 2006 ha scoperto di avere **7359 giorni**: un risultato che a mano sarebbe faticoso.

---

## 5. I vettori: perché e cosa sono

Finora le sequenze andavano elaborate un dato alla volta, man mano che arrivavano, perché una variabile contiene un solo valore. Ma spesso bisogna **memorizzare** una sequenza: l'esempio più immediato sono i testi (le stringhe costanti sono già codici ASCII in memoria uno dietro l'altro, terminati da `'\0'`, che occupa un byte in più).

Un **vettore** è:

- un insieme di valori **omogenei** (tutti `int`, tutti `double`, tutti `char`…);
- **ordinato**;
- con accesso a ogni elemento tramite il suo **indice** (numero d'ordine).

**L'indice parte sempre da 0.** È il motivo profondo per cui nei cicli si usa un contatore che parte da 0 e resta strettamente minore del numero di elementi: oltre a contare "le volte che ho già fatto qualcosa", coincide con gli indici del vettore.

---

## 6. Dichiarazione, indici, inizializzazione

```c
int v[10];
```

- Fra parentesi quadre una **costante**: la dimensione. Le versioni recenti del C accettano anche una variabile già calcolata, ma è un'allocazione dinamica mascherata: meglio farla esplicitamente con le apposite funzioni, più avanti.
- Gli elementi sono `v[0]`, `v[1]`, …, `v[9]`. L'indice può essere costante, ma il bello è quando è una **variabile** `i` che scorre il vettore.
- **Inizializzazione** contestuale: `int v[3] = {10, 11, 12};`. Ma non si può scrivere `int v[3];` e poi `v = {10, 11, 12};`: per scrivere nel vettore si usano gli indici, elemento per elemento.

---

## 7. Gli indici sono responsabilità del programmatore

Il compilatore usa la dimensione **solo per riservare lo spazio** (10 volte la dimensione di un `int`), poi **se ne dimentica**. Garantire che gli indici stiano fra $0$ e $\text{DIM}-1$ è compito del programma, cioè del programmatore.

- Con un vettore di 10 elementi, `v[i]` con `i` uguale a 34 viene compilato senza errori né warning.
- Se si è fortunati il programma si pianta con una **violazione di accesso alla memoria**; se si è sfortunati continua a girare e **sporca altri dati** che il programma può scrivere, ma che dovrebbero cambiare per altre istruzioni.
- Il compilatore non può saperlo: l'indice si calcola **a tempo di esecuzione** (*runtime*), non di compilazione. (Un vettore più grande della memoria disponibile, invece, viene segnalato; con vettori enormi possono esserci problemi anche col sistema operativo, ma per dimensioni normali no.)

Esempio di lettura sicura di una sequenza terminata da $-1$: oltre a `dato_letto != -1` si controlla anche `n_dati < N_MAX` prima di scrivere `v[n_dati] = dato_letto;`.

---

## 8. In C i vettori sono puntatori

"In C i vettori non esistono": sono una forma sintattica per un'operazione sui puntatori.

- Per `int v[10]` il compilatore riserva lo spazio e tiene solo **l'indirizzo di inizio**: `v` è (di fatto) un puntatore al primo elemento.
- `v[i]` significa: prendi l'indirizzo `v`, sommagli `i`, e usa ciò che c'è lì:

$$v[i] \equiv *(v + i)$$

- Per questo il primo elemento ha indice **0**: `v + 0` è proprio l'inizio.
- Gli indirizzi sono in byte, ma un `int` occupa 4 byte: in realtà si somma `i` moltiplicato per la dimensione del tipo. Lo fa il compilatore in automatico (**aritmetica dei puntatori**).
- Si scrive comunque `v[i]`, che è molto più comodo; capire il meccanismo serve per la conseguenza più importante: come si passano i vettori alle funzioni.

---

## 9. `#define` e `const`

- La dimensione si definisce con `#define DIM 10`: è un **simbolo** sostituito dal preprocessore, non una variabile globale.
- `const int dim` non avrebbe vantaggi qui: serve una vera costante. Lo scopo vero di **`const`** è un altro: nei parametri di una funzione, garantire che un argomento passato by reference (come un vettore) **non venga modificato**. Lo si troverà nelle funzioni di libreria sulle stringhe.

---

## 10. Passare un vettore a una funzione

Programma di prova "leggi e scrivi sequenza", con una libreria **`vetlib.h` / `vetlib.c`**:

```c
#define DIM 10
...
int v[DIM];
int n_dati;

n_dati = leggi_vettore(v, DIM);
stampa_vettore(v, n_dati);
```

- Si passa `v`, cioè l'**indirizzo di inizio**: il vettore è passato **by reference** e la funzione può scriverci dentro.
- Si passa anche la **dimensione massima**, perché la funzione sappia fin dove può scrivere (il compilatore non lo controlla). La funzione sta in un altro file dove `DIM` non è conosciuto: riceve il valore, e può essere chiamata con dimensioni diverse.
- `leggi_vettore` restituisce **quanti dati ha inserito davvero**: un vettore può essere riempito solo in parte (come i 21 voti possibili in S3, riempiti man mano che si danno esami).
- Un vettore si porta sempre dietro due informazioni: **dove comincia** e **quanti dati contiene**. Per stamparlo serve `n_dati`, non `DIM`: gli elementi non scritti non hanno senso.

**Il parametro vettore** si può dichiarare `int *v` (è un indirizzo), ma per leggibilità il C permette `int v[]`, che dice chiaramente "questo è un vettore". Le parentesi quadre vuote vanno bene **solo nei parametri**: nella dichiarazione di un vettore la dimensione costante è obbligatoria. (Esiste il caso dell'inizializzazione senza dimensione, che il compilatore calcola dal numero di valori, ma rende il programma illeggibile: da evitare.)

```c
int leggi_vettore(int v[], int max_dim)
{
   int n_dati, i;

   printf("inserisci il numero di elementi del vettore: ");
   scanf("%d", &n_dati);              /* da sostituire con la lettura con controllo */
   for (i = 0; i < n_dati; i++)
   {
      printf("v[%d] = ", i);
      scanf("%d", &v[i]);
   }
   return n_dati;
}

void stampa_vettore(int v[], int n_dati)
{
   int i;

   for (i = 0; i < n_dati; i++)
      printf("v[%d] = %d\n", i, v[i]);
   return;
}
```

- `v[i]` è un intero come un altro: alla `scanf` si passa `&v[i]`, come si passerebbe `&pippo`.
- Il numero di elementi andrebbe letto con la funzione di **lettura con controllo** (spostata in `utility.c`), con estremi 0 e `max_dim`: lasciato come esercizio. In alternativa si potrebbe semplicemente non accettare più di `max_dim` elementi.
- Il ciclo sul vettore con `for (i = 0; i < n_dati; i++)` è la struttura classica.

**Prova:** 5 elementi (10, 23, 44, 0, 6), indici da 0 a 4, ristampati nello stesso ordine.

---

## 11. Uscire dai limiti

Senza il controllo, chiedendo 50 elementi il programma continua a chiedere `v[10]`, `v[11]`…: il codice è generato senza problemi e si scrive in memoria non riservata. In una prima prova "è andata bene" (memoria non usata da nessuno), ma il programma è vulnerabile.

**Esperimento:** si aggiungono `int a = 100;` e `int b = 200;` e li si stampa dopo la lettura di 20 elementi (tutti 9). Risultato: `a` e `b` valgono **9**, pur senza averli mai modificati. Il compilatore aveva sistemato `a`, `b` e `n_dati` subito dopo `v[9]`: con `i` uguale a 10, `*(v + 10)` è finito proprio su `a`. Il programma non si è piantato: ha sporcato la memoria. Errore estremamente subdolo, perché non controlliamo dove il compilatore mette le variabili: l'unica difesa è **restare sempre nei limiti**.

---

## Esercizi proposti dal prof (da fare)

- Completare la libreria delle date con `confronta_date`, `scambia_date` (in `utility` la `swap`) e `differenza_fra_date`, e provarle.
- In `leggi_vettore`, leggere il numero di elementi con la funzione di lettura con controllo (da mettere in `utility.c` / `utility.h`), con estremi 0 e la dimensione massima.
- Riguardare bene il meccanismo vettori/puntatori e il passaggio dei vettori alle funzioni: servirà dalla lezione successiva.
- Guardare il video sui puntatori su Moodle.
