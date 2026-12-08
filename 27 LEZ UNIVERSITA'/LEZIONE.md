# 27 LEZ UNIVERSITA' – Usare le struct: accesso ai campi, assegnazione e passaggio alle funzioni, date con le struct (leggi, stampa, swap), libreria degli angoli, dizionario multilingua

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 26/11/2026, videolezione ore 14:36 (circa 1 h 43 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Perché le struct: rappresentare il mondo reale
2. Accesso ai campi con il punto, inizializzazione
3. Assegnare le struct e passarle alle funzioni (by value e by reference)
4. Struct dentro struct: il rettangolo
5. Le date con le struct: `leggi_data`, `stampa_data`, `swap_date`
6. Come cambia la libreria delle date (le struct non si confrontano)
7. Esercizi sulle struct: forma canonica, vettori di struct, ricettario
8. Libreria degli angoli: lettura, stampa, normalizzazione
9. Anteprima: il dizionario multilingua

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 26/11)
- Esercizi sulle struct e programma del dizionario multilingua: su Moodle

---

## 1. Perché le struct

**L'idea.** Dopo aver imparato a scrivere algoritmi e a scomporre in sottoproblemi, il passo successivo è **progettare bene le strutture dati**: rappresentare le informazioni nel modo più vicino possibile al mondo reale. Le struct "ci accompagneranno per sempre" e semplificano molte cose già viste: interfacce delle funzioni più corte e più leggibili.

Ripasso: `struct nome { tipo campo; tipo campo; ... };` definisce un nuovo tipo, usabile come `int` per dichiarare variabili. Si potrebbe dare un altro nome con `typedef`, ma per ora (e per un bel po') non lo si fa.

**Regola ferma:** la data si rappresenta **sempre** con `struct data { int giorno; int mese; int anno; };`, con gli stessi nomi usati nella propria `datelib`. Uno studente avrà `char nome[32]`, `char cognome[32]` e un campo `struct data data_di_nascita`, mai tre interi separati.

---

## 2. Accedere ai campi

**I simboli del prof.** Un campo si indica con *nome della variabile* `.` *nome del campo*: sono variabili con un nome composto (per questo si parla di **tipi composti**).

```c
struct punto { int x; int y; };
struct punto p1, p2, origine;

origine.x = 0;
origine.y = 0;
```

- **Inizializzazione:** come per i vettori, si possono dare i valori fra graffe, ma **solo nella definizione** della variabile (`struct punto p = {0, 0};`). Più avanti nel codice non si può scrivere `p = {...}`: bisogna assegnare i campi uno per uno.

---

## 3. Assegnare e passare le struct

- Le struct **si possono assegnare**: una variabile struct si copia in blocco in un'altra **dello stesso tipo** (un punto in un punto, non un punto in uno studente).
- Passate a una funzione vanno **by value**: tutto il blocco viene copiato nella variabile locale (`x` in `x`, `y` in `y`). Una funzione `stampa_punto(struct punto p)` riceve la copia e usa `p.x`, `p.y`.
- Se serve solo una coordinata si passa `origine.x`, che è un `int`, e la funzione si aspetta un `int`.
- Se ne può prendere l'**indirizzo** e passarle **by reference** (come per la swap).
- Funzioni che ricevono o restituiscono struct si scrivono noi: la libreria standard non può conoscere le nostre struct e lavora solo con i tipi base.

**Vantaggio rispetto ai campi separati.** Passando giorno, mese, anno separati è facile invertirli (la funzione li aspetta come anno, mese, giorno e il giorno finisce nell'anno). Con una struct si accede ai dati **per nome, non per posizione**: `giorno` resta sempre `giorno`.

---

## 4. Struct dentro struct: il rettangolo

Un rettangolo con i lati paralleli agli assi si descrive con due punti: **basso a sinistra** e **alto a destra**. È una struct con due campi di tipo `struct punto`.

Una funzione che calcola l'area riceve `r` e scende nella gerarchia con un punto per livello: `r.basso_sinistra.x`, `r.alto_destra.y`, ecc. Il prof consiglia di pensare sempre a un disegno ad albero: ogni `.` scende di un livello.

---

## 5. Le date con le struct

**Leggere.** Proposta in aula: invece di `scanf` nel main, una funzione (`leggi_data`) — è un sottoproblema ripetuto due volte. Grazie al fatto che le struct si possono **restituire con `return`**, non servono più i puntatori:

```c
struct data leggi_data(void)
{
   struct data d;

   printf("Inserisci giorno, mese e anno: ");
   scanf("%d %d %d", &d.giorno, &d.mese, &d.anno);
   return d;
}

/* nel main */
d1 = leggi_data();
d2 = leggi_data();
```

- Passare `d1` come argomento non servirebbe: by value la funzione modificherebbe solo la sua copia. Passarlo by reference funziona, ma obbliga a usare i puntatori nella funzione: con il `return` è più semplice, leggibile e manutenibile.
- È la stessa forma della prima funzione di input usata nel corso, `c = getchar();`: una funzione che legge e restituisce il dato, solo che ora il dato è strutturato.
- Nella `scanf` serve `&` davanti a `d.giorno` ecc. perché ogni campo è un `int`.

**Stampare.** `void stampa_data(struct data d)` fa solo una `printf` di `d.giorno`, `d.mese`, `d.anno`.

**Scambiare.** Stesso algoritmo della `swap` sugli interi, con il tipo `struct data`:

```c
void swap_date(struct data *p_data1, struct data *p_data2)
{
   struct data temp;

   temp = *p_data1;
   *p_data1 = *p_data2;
   *p_data2 = temp;
   return;
}

/* chiamata */
swap_date(&d1, &d2);
```

Prova in aula: 26/11/2026 e 25/12/2026 → dopo la swap la prima data è il 25/12. Sulle struct si possono fare le stesse operazioni dei tipi base: prendere l'indirizzo, il puntato, assegnare. I prototipi vanno scritti **dopo** la definizione della struct, perché la usano.

---

## 6. La libreria delle date con le struct

- In `datelib.h` la definizione della `struct data` va **in testa**, prima dei prototipi: così tutti i programmi che la includono la usano in modo coerente.
- Le funzioni che devono produrre una data la **restituiscono con `return`** invece che by reference. Esempi:
  - `struct data somma_n_a_data(struct data d, int n)` → `domani = somma_n_a_data(oggi, 1);` (prima servivano sette argomenti)
  - `struct data giorno_successivo(struct data d)` → `domani = giorno_successivo(oggi);`
  - `int differenza_fra_date(struct data d1, struct data d2)`
  - `data_corretta` riceve una data; `giorni_del_mese` e `bisestile` non cambiano.
- **Le struct si assegnano ma non si confrontano**: `d1 > d2` non esiste, perché maggiore e minore sono definiti per l'aritmetica, non per strutture inventate da noi. In `confronta_date` si confrontano i singoli campi (`d1.anno` con `d2.anno`, ecc.).
- Le **strutture ricorsive** (struct che si riferiscono a sé stesse) servono per le strutture dati della seconda parte del corso: per ora restano da parte.

---

## 7. Esercizi sulle struct (panoramica)

- **Forma canonica.** Quando la stessa grandezza si può scrivere in più modi (rettangolo con angoli basso-sinistra/alto-destra o viceversa; punto in coordinate cartesiane o polari), si sceglie per convenzione **una** rappresentazione, così che a grandezze uguali corrispondano numeri uguali e il confronto abbia senso.
- **Vettori di struct.** Per trovare i rettangoli uguali bisogna confrontare ognuno con tutti gli altri, quindi tenerli in un vettore: le struct sono tipi, e si può fare un vettore di struct come di `int`.
- **Ordinare struct.** Il bubble sort si basa sulla swap, che sappiamo fare sulle struct: cambia solo il confronto (`confronta_rettangoli`, `confronta_date`, `confronta_angoli`, ad esempio per area) e la swap corrispondente.
- **Ricettario di Natale** (approfondimento, complesso): un vettore di ingredienti (nome, unità di misura) e un vettore di ricette, ognuna con l'elenco degli ingredienti (quantità e **indice** nel vettore degli ingredienti). Scelto il menù, si calcola la lista della spesa sommando le quantità.

---

## 8. La libreria degli angoli

**L'idea.** Un'applicazione simile alle date: angoli in forma **sessagesimale** (gradi, primi, secondi). File `angolilib.h` e `angolilib.c` più un main di prova.

```c
struct angolo
{
   int gradi;
   int primi;
   double secondi;    /* possono esserci frazioni di secondo */
};
```

- `struct angolo leggi_angolo(void)` come `leggi_data` (con `%lf` per i secondi); `void stampa_angolo(struct angolo alfa)` con una `printf`.

**Normalizzare.** Niente impedisce di inserire 10 gradi e 200 primi, ma primi e secondi devono restare **sotto 60**. La funzione riceve un angolo e restituisce quello normalizzato:

```c
struct angolo normalizza_angolo(struct angolo alfa)
{
   struct angolo beta;

   beta = alfa;
   while (beta.secondi >= 60)      /* while, non if: i secondi possono essere molti */
   {
      beta.secondi -= 60;
      beta.primi++;
   }
   beta.gradi += beta.primi / 60;  /* divisione intera */
   beta.primi = beta.primi % 60;
   return beta;
}

/* nel main */
alfa = normalizza_angolo(alfa);
```

- Per i secondi niente `%`: sono `double`, e il resto è definito solo per la divisione intera.
- `beta` serve solo per chiarezza: si potrebbe modificare direttamente `alfa`, che è comunque una copia locale.

**Con i numeri.** 1° 70' 80,4" → i secondi diventano 20,4 e i primi 71; 71 primi diventano 11 con un grado in più → **2° 11' 20,4"**.

**Perché non by reference?** Si potrebbe, ma restituire il valore è più flessibile: il chiamante può tenere l'originale e mettere il risultato altrove (es. stampare "l'angolo X normalizzato è Y").

---

## 9. Anteprima: il dizionario multilingua

Si riprende il dizionario ordinato con il vettore di indici e lo si estende a **più lingue** (come quello alla base dei traduttori automatici).

- Con lo swap delle stringhe il dizionario potrebbe avere un solo ordine; con gli indici si può avere **un vettore di indici per lingua**: stampa in ordine alfabetico per ciascuna lingua e ricerca dicotomica nella lingua di partenza (con miliardi di traduzioni al giorno, un sistema inefficiente costerebbe molta energia).
- Le parole diventano un vettore di matrici (tre dimensioni: lingua, parola, carattere); servono anche il numero di lingue, il numero di parole, i nomi delle lingue e un vettore di indici per lingua. Tutto insieme in **una struct dizionario**, senza scrivere i nomi delle lingue nei nomi dei campi (più flessibile).
- Il dizionario si carica con la redirezione dell'input: prima riga il numero di lingue (4), poi i nomi (italiano, inglese, francese, spagnolo), poi le parole a gruppi di 4 (`while` fino a EOF). Si chiama l'ordinamento una volta per lingua e si stampa ordinato secondo ciascuna, senza spostare nulla.
- Le lettere accentate (ASCII esteso) hanno codici più alti e finiscono in fondo all'ordinamento.

Il programma sarà messo su Moodle e approfondito nelle lezioni successive.

---

## Esercizi proposti dal prof (da fare)

- Aggiornare la libreria delle date (`datelib.h`/`datelib.c`) passando e restituendo `struct data` (esercizio su Moodle); scrivere `confronta_date` confrontando i campi.
- Completare la libreria degli angoli: somma di due angoli (con normalizzazione), differenza, prodotto e divisione di un angolo per un numero reale.
- Esercizio dei rettangoli: leggere n rettangoli in un vettore di struct, trovare il numero massimo di uguaglianze, ordinarli (es. per area) con il bubble sort.
- Approfondimento: il ricettario di Natale (ingredienti e ricette).
- Studiare il programma del dizionario multilingua (su Moodle).
