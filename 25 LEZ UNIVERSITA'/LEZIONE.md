# 25 LEZ UNIVERSITA' – Risultati della prima prova, fgets, vettori di puntatori a stringhe (nomi dei mesi), vettori multidimensionali e matrici, leggi/stampa matrice, esercizi sulle matrici, dizionario come vettore di stringhe

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 24/11/2026, videolezioni ore 14:37 (circa 1 h 32 min) e 16:32 (circa 1 h 23 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Risultati della prima prova intermedia e la prova successiva
2. `fgets`: la versione sicura di `gets`, e come togliere l'a capo
3. Nome del mese dal numero: dallo switch al vettore di puntatori a stringhe
4. Numero del mese dal nome: ricerca lineare con `strcmp`, stampe di debug
5. Vettori e aritmetica dei puntatori
6. Vettori multidimensionali: in C una matrice è un vettore di vettori
7. Come è allocata una matrice e perché le funzioni devono conoscerne le dimensioni
8. Matrice di caratteri o vettore di puntatori?
9. Leggi matrice e stampa matrice; una riga passata a `inverti_vettore`
10. Esercizi sulle matrici e laboratorio (spirale, rotazione, ricerca, cruciverba, battaglia navale)
11. `scanf` che restituisce EOF
12. Un dizionario come vettore di stringhe; ordinarlo per la ricerca dicotomica

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 24/11)
- Esercizi e laboratorio sui vettori multidimensionali su Moodle, non riprodotti qui

---

## 1. Risultati della prima prova

- 228 presenti; **61,4%** con voto $\ge 18$; un altro **21%** fra 15 e 18 (comunque ammessi alla prova successiva, per cui basta 15); **17,5%** sotto 15, che dovranno fare l'esame completo. Leggermente peggio dell'anno precedente.
- Un sondaggio anonimo in aula mostra che **chi frequenta** ha ottenuto in proporzione risultati molto migliori.
- Consigli: se è andata male, recuperare subito, senza abbandonare; se è andata bene, continuare, perché gli argomenti si fanno più complessi. Gli elaborati si potranno vedere all'orale; per errori evidenti (es. lettura ottica sbagliata) contattare il prof.
- **Prossima prova:** scrivere **da zero, con carta e penna**, un programma: prima la **progettazione** (scomposizione in sottoproblemi, funzioni e interfacce, strutture dati), poi la traduzione in C, che è solo l'ultima fase. Per questo non si fa al computer: si sarebbe tentati di scrivere subito il C. La progettazione non si può delegare all'intelligenza artificiale.

---

## 2. `fgets`

`gets` è pericolosa (si ferma solo all'a capo e può scrivere oltre la fine della stringa). La versione sicura, che lavora sui file:

```c
char s[129];
fgets(s, 128, stdin);   /* al massimo 128 caratteri, dalla tastiera */
```

- Riceve anche il **numero massimo di caratteri** (la dimensione meno uno, per lasciare posto a `'\0'`) e il **file** da cui leggere: per il C la tastiera è il file standard **`stdin`**.
- Differenza: `fgets` mette nella stringa anche l'**a capo**: "ciao mondo" diventa `"ciao mondo\n"`.
- **Togliere l'a capo:** sta all'indice `strlen(s) - 1` (perché `strlen` è l'indice di `'\0'` e `'\n'` conta come un carattere qualsiasi), quindi basta sovrascriverlo:
  ```c
  s[strlen(s) - 1] = '\0';
  ```
  `strlen` viene calcolata prima della scrittura, quindi l'indice è giusto.
- Versione più robusta (non richiesta all'esame): se l'input era troppo lungo, `fgets` si è fermata prima e l'a capo non c'è; si sostituisce solo se c'è davvero:
  ```c
  l = strlen(s);
  if (s[l - 1] == '\n')
     s[l - 1] = '\0';
  ```
  In pratica però, se l'input è stato troncato, il dato è comunque incompleto.
- Nel programma dei palindromi serve togliere l'a capo, a meno di trattarlo come separatore da saltare insieme agli spazi.

---

## 3. Nome del mese dal numero

Sottoproblema dell'esercizio sul formato della data (le funzioni andranno nella libreria delle date). Interfaccia: riceve il numero e **scrive** il nome in una stringa passata come argomento → funzione `void`.

**Versione base** ("quella che regalano col pacchetto di patatine"), accettabile all'esame:

```c
switch (numero_mese)
{
   case 1: strcpy(nome, "gennaio"); break;
   /* ... */
}
```

**Versione migliore.** Una stringa, anche **costante**, è identificata dall'**indirizzo** del suo primo carattere: `strcpy(s, t)` e `strcpy(s, "gennaio")` ricevono in entrambi i casi solo due indirizzi. Quindi si può costruire un **vettore di puntatori** (`char *`) a stringhe costanti:

```c
char *nomi_mesi[13] = {"mese non valido", "gennaio", "febbraio", "marzo", /* ... */ "dicembre"};
```

- **13** elementi: lasciando l'indice 0 al "mese non valido", gli indici 1–12 coincidono con i numeri dei mesi.
- In memoria: il compilatore scrive le stringhe costanti una dopo l'altra (ognuna con il suo `'\0'`) e mette nel vettore i loro **indirizzi**. Non è un vettore che contiene le stringhe, ma i loro indirizzi; per chi le usa non fa differenza. Le stringhe costanti **non si possono modificare** (possono stare in memoria di sola lettura).
- `char s[]` e `char *s` come parametri sono la stessa cosa (nella libreria standard i prototipi usano `char *`). In alcuni linguaggi esiste un tipo `string`; qui si usa `char *` per vedere che sono puntatori.

```c
void nome_del_mese(int numero_mese, char nome[])
{
   if (numero_mese >= 1 && numero_mese <= 12)
      strcpy(nome, nomi_mesi[numero_mese]);
   else
      strcpy(nome, nomi_mesi[0]);
   return;
}
```

- Il controllo dell'indice è indispensabile: con 25 si accederebbe fuori dal vettore.
- **Vantaggi:** un'istruzione sola invece di dodici casi; e soprattutto il codice non ha i nomi "**hardwired**" (saldati e inamovibili): c'è una **tabella**, che si può sostituire con i nomi in inglese, francese, spagnolo… (e con una tabella multidimensionale si potrà scegliere la lingua).
- Prova: 4 → aprile; 1 → gennaio; 12 → dicembre; −1, 0, 13 → mese non valido. Stringa per il nome da 32 caratteri: basta che ci sia spazio in abbondanza.

---

## 4. Numero del mese dal nome

Interfaccia inversa: riceve la stringa e **restituisce** il numero con un `return`. Invece di una catena di `if (strcmp(nome, "gennaio") == 0) return 1; else if ...`, si **riusa la stessa tabella** con una **ricerca lineare**:

```c
int numero_del_mese(char nome[])
{
   int i;

   i = 1;                       /* l'indice 0 è "mese non valido" */
   while (i <= 12)
   {
      if (strcmp(nome, nomi_mesi[i]) == 0)
         return i;
      i++;
   }
   return -1;                   /* non trovato */
}
```

- `strcmp` restituisce **0 se le stringhe sono uguali** (come `confronta_date`).
- −1 se il nome non c'è: scritto male, o cercato in un'altra lingua ("January" nella tabella italiana).
- Alla prima prova mancava `i++` (si confrontava sempre il primo). Prove: gennaio → 1, dicembre → 12, "arpile" → −1, aprile → 4.
- **Stampe di debug** con compilazione condizionale, per seguire la ricerca:
  ```c
  #ifdef DEBUG
  printf("confronto la stringa all'indice %d: %s\n", i, nomi_mesi[i]);
  #endif
  ```
  compilando con `-D DEBUG`.

---

## 5. Vettori e aritmetica dei puntatori

In C, dopo l'allocazione, di un vettore resta solo l'indirizzo d'inizio e tutto si fa con l'**aritmetica dei puntatori**: se `v` è l'indirizzo del primo elemento, `v + 1` è quello del secondo, `v + 2` del terzo. Così si può passare a una funzione un vettore "da un certo punto in poi". Non è indispensabile (si può passare il vettore e l'indice d'inizio), ma bisogna **saperlo leggere**, anche perché è il tipo di codice che scrivono gli assistenti di IA.

---

## 6. Vettori multidimensionali

- Le matrici della matematica sono una serie di righe, cioè di vettori. In altri linguaggi esistono veri vettori multidimensionali; **in C un vettore a due dimensioni è un vettore di vettori**.
- Dichiarazione di una matrice di 10 righe e 5 colonne: `int matrice[10][5];` (due coppie di quadre separate: un vettore di 10 elementi, ognuno dei quali è un vettore di 5). Elemento: `matrice[i][j]` (non esiste la sintassi `[i, j]`).
- Vale per qualsiasi numero di dimensioni (es. punti in uno spazio con coordinate x, y, z).
- Conseguenza: una **riga** `m[i]` è a sua volta un vettore e si può passare a una funzione che lavora sui vettori, che non si accorge neppure che è una riga di una matrice.

---

## 7. Come è allocata una matrice

**Esempio:** `short int m[3][4];` (short int = 16 bit = 2 byte). La matrice è allocata **per righe, una dietro l'altra**: i 4 elementi della riga 0, poi i 4 della riga 1, poi quelli della riga 2.

- `m[1][2]` è il terzo elemento della seconda riga.
- `m[1]` è l'**indirizzo d'inizio della riga 1**: un sottovettore.
- `m` è l'indirizzo dell'intera matrice e coincide con `m[0]`.

**A cosa serve invertire una matrice riga per riga?** È la **modalità specchio** delle fotocamere: un programma (con ogni probabilità in C) passa una per una le righe dell'immagine a una funzione che inverte un vettore, con la dimensione pari al numero di colonne.

**Il problema delle dimensioni.** Per calcolare l'indirizzo di `m[i][j]` il compilatore deve sommare a `m` un offset di `i` righe intere più `j` elementi: per esempio `m[1][2]` = inizio + 1 riga + 2 elementi. Ma, come per i vettori, dopo l'allocazione la **dimensione di una riga non è più nota**. Quindi:

- un vettore monodimensionale si passa con il solo nome;
- un vettore multidimensionale si passa **specificando le dimensioni**. La prima si può omettere (il compilatore non ne ha bisogno: sforare il fondo è affare del programmatore); il prof consiglia di **scriverle sempre tutte**.
- Questo riduce la modularità: le funzioni sulle matrici devono conoscere le dimensioni a priori. L'alternativa è calcolare a mano gli indirizzi con i puntatori, ma è sconsigliata.
- **Attenzione:** `int v[10]` alloca 10 interi, `int *v` alloca **solo un puntatore**. `int v[10][4]` alloca 40 interi; `int *vp[10]` alloca solo 10 puntatori, e le righe andrebbero allocate a parte con l'allocazione dinamica.

---

## 8. Matrice di caratteri o vettore di puntatori?

I nomi dei mesi si possono memorizzare anche in una **matrice di caratteri** inizializzata, per esempio `char nomi_mesi[13][20] = {"mese non valido", "gennaio", ...};`.

- Con il **vettore di puntatori** le stringhe sono costanti, messe dal compilatore da qualche parte, e **non si possono modificare**; con la **matrice** è uno spazio di memoria proprio, inizializzato, e **si può scrivere**.
- Nella funzione dei mesi si usano allo stesso modo.
- La matrice spreca spazio (ogni riga è lunga 20, i nomi sono più corti): per stringhe costanti il vettore di puntatori è di gran lunga il più efficiente.

---

## 9. Leggi matrice e stampa matrice

In `vetlib.h` si definiscono le dimensioni massime, per esempio `#define N_RIGHE 20` e `#define N_COLONNE 20` (maiuscole per le costanti, minuscole per i valori effettivi, come `DIM` e `dim`).

```c
void leggi_matrice(int m[N_RIGHE][N_COLONNE], int *p_n_righe, int *p_n_colonne)
{
   int i, j, n_righe, n_colonne;

   printf("numero di righe: ");
   scanf("%d", &n_righe);
   printf("numero di colonne: ");
   scanf("%d", &n_colonne);
   for (i = 0; i < n_righe; i++)
   {
      for (j = 0; j < n_colonne; j++)
      {
         printf("m[%d][%d]: ", i, j);
         scanf("%d", &m[i][j]);
      }
   }
   *p_n_righe = n_righe;
   *p_n_colonne = n_colonne;
   return;
}
```

- Righe e colonne effettivamente riempite sono **due** valori: non si possono restituire con un `return`, quindi si passano **by reference**.
- `m[i][j]` è un intero come un altro: nella `scanf` serve `&m[i][j]` (come `&v[i]`).
- La matrice è già scritta nel chiamante (il nome è un indirizzo).

```c
void stampa_matrice(int m[N_RIGHE][N_COLONNE], int n_righe, int n_colonne)
{
   int i, j;

   for (i = 0; i < n_righe; i++)
   {
      for (j = 0; j < n_colonne; j++)
         printf("%5d ", m[i][j]);   /* 5 colonne per numero: restano incolonnati */
      printf("\n");
   }
   return;
}
```

Nel main: `leggi_matrice(m, &n_righe, &n_colonne);` poi `stampa_matrice(m, n_righe, n_colonne);`. Prova con 3 × 4 e i numeri da 1 a 12: stampata per righe e allineata.

**Una riga è un vettore:** chiamando `inverti_vettore(m[riga_da_invertire], n_colonne)` con la riga 1 si ottiene 1 2 3 4 / 8 7 6 5 / 9 10 11 12. Chiedendo la riga 4 (che non esiste) il programma non ha fatto nulla di visibile, ma si è rischiato molto: si è acceduto fuori dalla matrice, e poteva dare risultati sbagliati o piantarsi.

---

## 10. Esercizi sulle matrici e laboratorio

- **Matrice a spirale** (difficile): riempire una matrice quadrata $n \times n$ (al massimo 10 × 10) con numeri crescenti a spirale. Strategia suggerita: si riempie una **cornice** alla volta, dall'esterno verso l'interno; ogni cornice parte da un elemento della diagonale (0,0), (1,1), (2,2)… e si divide in **quattro tratti** di $n-1$ elementi (destra, giù, sinistra, su), dal primo al penultimo elemento di ogni lato. Ciclo esterno sul contatore dei numeri scritti (fino a $n^2$), quattro cicli interni; a ogni cornice si incrementano le coordinate di partenza. Con $n$ dispari, il numero che avanza va al centro alla fine.
- **Ruota matrice** di 90°: conviene una **seconda matrice** in cui copiare la prima ruotata (farlo nella stessa matrice richiede un ordine degli spostamenti complicato). Leggendo per righe si scrive per colonne: la prima riga va nell'ultima colonna, quindi mentre la riga cresce la colonna decresce.
- **Cerca in matrice** (facile, "si fa sotto la doccia"): è una ricerca lineare con due for; restituisce vero/falso e, by reference, i due indici dove ha trovato.
- **`strcmp` ricorsiva:** facoltativa.
- **Cruciverba:** cercare una parola in orizzontale e in verticale partendo da ogni punto. In orizzontale le righe sono vettori; in **verticale** una colonna **non è un vettore** (i suoi elementi non sono contigui in memoria) e non si può passare a una funzione come tale: serve una funzione apposita.
- **Laboratorio sui vettori multidimensionali** (WPL): spirale, rotazione e **battaglia navale**. Il campo di gioco è una matrice di codici (int o char) che rappresentano le navi; in input righe del tipo `portaerei 1 8 V` (nome, coordinate d'inizio, direzione orizzontale/verticale). Per ogni riga: chiedere a una funzione la lunghezza della nave (4 tipi da 5, 4, 3, 2 caselle), posizionarsi e riempire le caselle, **dopo aver controllato** che la nave non esca dal campo e non si sovrapponga ad altre.

---

## 11. `scanf` che restituisce EOF

Per leggere `portaerei 1 8 V`:

```c
while (scanf("%s %d %d %s", tipo_nave, &riga, &colonna, orientamento) != EOF)
   /* inserisci la nave */
```

- Per l'orientamento conviene `%s` anche se è un solo carattere: salta i separatori, mentre `%c` leggerebbe lo spazio dopo il numero.
- Quando non riesce più a decodificare l'input secondo i codici di formato (es. l'utente ha premuto Ctrl-D), la `scanf` **restituisce EOF**: così si sa che l'input è finito anche senza conoscere in anticipo il numero di righe. Tornerà utilissimo con i file.

---

## 12. Un dizionario come vettore di stringhe

```c
#define MAX_PAROLE 100
#define MAX_LUNGHEZZA_PAROLA 32

char dizionario[MAX_PAROLE][MAX_LUNGHEZZA_PAROLA];
int n_parole;
```

Ogni **riga** della matrice è usata come una stringa. A differenza della matrice di numeri non serve restituire il numero di colonne: ogni riga ha la sua lunghezza, segnata da `'\0'`.

```c
int leggi_dizionario(char dizionario[MAX_PAROLE][MAX_LUNGHEZZA_PAROLA])
{
   int i;

   i = 0;
   while (i < MAX_PAROLE && scanf("%s", dizionario[i]) != EOF)
      i++;
   return i;
}

void stampa_dizionario(char dizionario[MAX_PAROLE][MAX_LUNGHEZZA_PAROLA], int n_parole)
{
   int i;

   for (i = 0; i < n_parole; i++)
      printf("%s\n", dizionario[i]);
   return;
}
```

- **L'ordine delle condizioni conta:** `&&` valuta prima l'operando di sinistra e, se è falso, **non valuta** il destro. Con `i < MAX_PAROLE` a sinistra, quando il dizionario è pieno la `scanf` non viene neppure chiamata. Con l'ordine inverso la `scanf` scriverebbe prima fuori dalla matrice e solo dopo si uscirebbe dal ciclo. È una **struttura standard**: quando si legge direttamente in un vettore senza sapere quanti dati arriveranno, prima il controllo dello spazio, poi la lettura.
- `dizionario[i]` è una stringa (un indirizzo): nella `scanf` non serve `&`.
- Prova con la redirezione dell'input: `dizionario < divinacommedia.txt` carica le prime 100 parole ("nel mezzo del cammin di nostra vita…"); alcuni caratteri si vedono male perché il file contiene codici non ASCII standard.

**Ordinare il dizionario.** Con molte ricerche ripetute la ricerca lineare è lenta, tanto più che confrontare stringhe costa più che confrontare interi: `strcmp` scorre i caratteri (un milione di stringhe da circa 32 caratteri → decine di milioni di confronti). Un dizionario vero è **ordinato**, e su dati ordinati si applica la **ricerca dicotomica**, di complessità $O(\log_2 n)$.

Per ordinarlo si riprende il **selection sort** cambiando solo le parti legate al tipo di dato:

- `minimo_in_sottodizionario` confronta con `strcmp(...) < 0` invece di `<`;
- `swap_stringhe` fa le tre assegnazioni con `strcpy`, usando una stringa come variabile d'appoggio;
- alla swap si passano `dizionario[i]` e `dizionario[j]` **senza `&`**: sono già indirizzi.

È lo stesso passaggio fatto a suo tempo dai numeri alle date (da `a > b` a `confronta_date`).

**L'unica cosa da capire bene:** in C una matrice è un vettore di vettori; quindi tutto ciò che si faceva con un vettore si può fare con una riga, e con una matrice di caratteri ogni riga è una stringa.

---

## Esercizi proposti dal prof (da fare)

- Laboratorio sulle stringhe: completare la conversione del formato della data usando la tabella dei nomi dei mesi.
- Laboratorio sui vettori multidimensionali (WPL): **matrice a spirale**, **ruota matrice**, **battaglia navale**.
- Esercizi sulle matrici: cerca in matrice, cruciverba; facoltativa la `strcmp` ricorsiva.
- Far "depositare" vettori multidimensionali e dizionario: la prossima lezione si completa l'esempio (ordinamento e ricerca dicotomica).
