# 23 LEZ UNIVERSITA' – Esercizi su vettori e stringhe: quando serve un vettore, fusione di vettori ordinati, strlen, panoramica delle funzioni sulle stringhe, str_insert

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 19/11/2026, videolezioni ore 14:35 (circa 1 h) e 15:56 (circa 33 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Esercizi individuali su vettori e stringhe
2. "Lunghezza massima 100" o "lunghezza ignota": l'indizio sul vettore
3. Fusione di due vettori ordinati (merge)
4. `my_strlen`: con il contatore e solo con l'indice
5. `scanf("%s")` o `my_gets`?
6. Panoramica: `strcpy`, `strcat`, `str_insert`, `strcmp`, `strncmp`, inversione delle parole, nomi abbreviati
7. `str_insert` svolta insieme

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 19/11)
- Il file degli esercizi su vettori e stringhe è su Moodle, non riprodotto qui; le soluzioni proposte in aula sono sul forum Moodle "Proposte di soluzione"

---

## 1. Esercizi individuali

Il lavoro individuale previsto è di circa **due ore per ogni ora di lezione**. Stringhe e vettori sono problemi molto simili: la differenza è che la stringa ha il **terminatore**, mentre per il vettore bisogna portarsi dietro la dimensione utilizzata. Metodo della lezione: il prof propone, gli studenti scrivono la soluzione e la mandano (foto o file `.c`, non copia-incolla, che diventa illeggibile) sul forum, poi si discute.

Dal file degli esercizi: dichiarare variabili per sequenze di dati; leggere una sequenza e stamparla al contrario (rifarlo in entrambi i modi: stampa al contrario e inversione in memoria); rifare istogramma orizzontale, verticale e verticale delle lettere (vanno caricati in WPL, sono parte del laboratorio sui vettori). Le matrici si vedranno più avanti.

---

## 2. Quando serve un vettore: l'indizio nel testo

- "La sequenza ha **lunghezza massima 100** ed è terminata da −1" → indizio forte che serve un vettore: si alloca `int v[100]`, lo si riempie fino al −1 e si tiene traccia della parte usata (il `dim` restituito da `leggi_vettore`).
- "La lunghezza è **ignota**" → indizio altrettanto forte che **non** bisogna memorizzare i dati. Neppure l'allocazione dinamica (che si vedrà) risolve: se i dati sono miliardi, il sistema operativo non concede un vettore così grande ("una pernacchia digitale"). Per il massimo di una sequenza basta il massimo temporaneo, anche con 100 miliardi di dati.
- È profondamente sbagliato partire sempre caricando la sequenza in un vettore: dipende dal problema.
- Se non c'è scritto nulla si ragiona a buon senso: per nome e cognome bastano poche decine di caratteri (100 per i nobili con dodici cognomi).

---

## 3. Fusione di due vettori ordinati

Esercizio: dati due vettori **già ordinati** `v1` e `v2`, copiarli in un terzo vettore `v3` **ordinato**.

- Copiare prima `v1` e poi `v2` darebbe un vettore disordinato, da riordinare.
- **Idea:** due indici scorrono `v1` e `v2`; a ogni passo si confrontano gli elementi correnti, si copia il **minore** in `v3` e si avanza solo l'indice del vettore da cui si è copiato.
- Si va avanti così finché ci sono elementi in **entrambi**; poi uno dei due è finito e si copia **tutto il resto dell'altro**.
- **Perché così:** si impara a lavorare con due vettori e due indici insieme; e con $n$ elementi in totale si fanno circa $n$ operazioni, $O(n)$. Copiare e poi ordinare costerebbe $O(n^2)$ (il bubble sort non avrebbe più il caso favorevole, perché il vettore unito non è ordinato).

---

## 4. `my_strlen`

La funzione di libreria `strlen` restituisce la **lunghezza** di una stringa, cioè quanti caratteri ci sono prima di `'\0'`. Si chiama `my_strlen` per non andare in conflitto. Per `"ciao"` restituisce 4.

**Versione di base** (quella che il prof chiede di scrivere almeno una volta): un contatore che parte da 0 (elemento neutro della somma) e si incrementa scorrendo la stringa fino al terminatore.

```c
int my_strlen(char s[])
{
   int i, contatore;

   contatore = 0;
   for (i = 0; s[i] != '\0'; i++)
      contatore++;
   return contatore;
}
```

**Osservazione:** stampando a ogni passo lettera, `i` e contatore si vede che **indice e contatore hanno sempre lo stesso valore**. Inoltre in "ciao" gli indici vanno da 0 a 4 e **4 è proprio l'indice di `'\0'`**: la lunghezza coincide con l'indice del terminatore. Quindi basta l'indice:

```c
int my_strlen(char s[])
{
   int i;

   for (i = 0; s[i] != '\0'; i++)
      ;   /* il ciclo non deve fare altro: l'aggiornamento avviene nel for */
   return i;
}
```

(È come `while (getchar() != '\n');`. La versione con il while è identica: inizializzazione, condizione e aggiornamento sono gli stessi.) Se invece si volessero contare solo i caratteri che **non** sono separatori, il contatore tornerebbe necessario, perché l'indice avanzerebbe sempre e il contatore no.

**Dalle proposte degli studenti:**

- Un controllo del tipo `if (str == NULL) return -1;` riguarda l'allocazione dinamica che si vedrà più avanti: per ora si può trascurare (se una funzione riceve un vettore, si assume che esista), per non perdere di vista il cuore del problema.
- Versioni con l'aritmetica dei puntatori (`*(str + i)`) sono giuste ma da "C estremo".

---

## 5. `scanf("%s")` o `my_gets`?

- Con `scanf("%s", s)`, scrivendo "  testo di prova  " si ottiene solo `testo`: salta gli spazi iniziali e si ferma al primo separatore.
- Con `my_gets(s)` si prende tutta la riga, spazi compresi (lunghezza 25 nell'esempio). In futuro si userà `fgets`, la versione sicura.
- Non c'è un "meglio": dipende dal formato dei dati. Una stringa è comunque solo una sequenza di codici ASCII terminata da `'\0'`; gli spazi possono separare informazioni diverse oppure **far parte** di un'informazione (nomi o cognomi composti: il prof racconta che all'anagrafe "Pier Luca" fu registrato con un trattino per non mandare in crisi i sistemi informativi dell'epoca).

---

## 6. Panoramica delle funzioni sulle stringhe

| funzione | cosa fa |
|---|---|
| `strcpy(s, t)` (nostra: `str_copy`) | copia la seconda stringa nella prima, **terminatore compreso** |
| `strcat(t, s)` | aggiunge `s` in fondo a `t`: il primo carattere di `s` va al posto del `'\0'` di `t`, e in fondo si rimette `'\0'` |
| `str_insert(t, s)` (non è in libreria) | inserisce `s` **all'inizio** di `t`: prima bisogna fare spazio spostando `t` in avanti |
| `strcmp(s, t)` | confronta in ordine alfabetico: 0 se uguali, negativo (per noi −1) se la prima precede, positivo (per noi +1) se la segue, come il confronto fra date |
| `strncmp(s, t, n)` | come `strcmp` ma su al massimo `n` caratteri |

- **Convenzione della libreria standard:** le funzioni sulle stringhe **scrivono nel primo argomento**.
- Le funzioni **`strn…`** hanno un argomento in più, il numero massimo di caratteri: servono per confrontare solo un prefisso (es. codici con lo stesso prefisso) e per **prevenire il buffer overflow**, passando la dimensione allocata.
- `strstr` è più complicata: si vedrà più avanti.
- **Inversione delle singole parole:** combina il word count (trovare indice di inizio e di fine di ogni parola) con l'inversione di un sottovettore a due indici.
- **Nomi abbreviati** (sapore da tema d'esame): da "Rossi, Mario" a "M. Rossi"; il caso interessante è "Della Valle di Sotto, Pier Luigi" → "P. L. Della Valle di Sotto". Fasi: cercare la virgola; identificare le parole del nome (come nel word count) e copiarne le iniziali con il punto; tornare all'inizio e copiare tutto fino alla virgola; terminare con `'\0'`. Pezzi semplici, ma da pensare prima come algoritmo.

---

## 7. `str_insert` svolta insieme

`str_insert(t, s)` mette `s` all'inizio di `t` (con `s = "ciao"` e `t = "mondo"` si ottiene `"ciaomondo"`). Il main legge le due stringhe con `my_gets` e stampa `t`. (A rigore `s` potrebbe essere dichiarata `const char s[]`, perché si legge soltanto; nella libreria standard il `const` c'è, qui per ora si tralascia.)

**La trappola:** spostando `t` in avanti partendo **dall'inizio** si sovrascrivono caratteri non ancora spostati (spostando "mondo" di 4, la M finisce sopra la O finale). E l'errore è subdolo: con una stringa da inserire **più lunga** di `t` (es. "goodbye", 7 caratteri) si scrive solo in zona libera e la funzione sembra funzionare, poi fallisce con "ciao". Come nello **scorrimento circolare**, si deve partire **dal fondo**.

**Algoritmo in due fasi:**

```
sposta in avanti il contenuto di t di una distanza pari alla lunghezza di s   (fai spazio)
copia il contenuto di s all'inizio di t, senza '\0'
```

- Nella seconda fase **non** si può usare `strcpy`: copierebbe anche `'\0'` e la stringa risultante sarebbe solo "ciao". Tutte le funzioni della libreria standard preservano il formato della stringa, terminandola.
- Le due fasi non meritano funzioni separate: non sono riutilizzabili, perché lasciano stringhe "sporche" (una spostata con un inizio senza senso, l'altra non terminata).

```c
void str_insert(char t[], char s[])
{
   int i, distanza;

   distanza = strlen(s);
   /* fase 1: fai spazio, partendo dal '\0' di t */
   i = strlen(t);              /* indice del terminatore */
   while (i >= 0)
   {
      t[i + distanza] = t[i];
      i--;
   }
   /* fase 2: copia s all'inizio di t, senza il terminatore */
   for (i = 0; s[i] != '\0'; i++)
      t[i] = s[i];
   return;
}
```

- Si parte da `strlen(t)` e non da `strlen(t) - 1`, perché anche `'\0'` va spostato (`strlen` è proprio l'indice del terminatore). Si continua finché `i >= 0`, perché anche il carattere di indice 0 va spostato.
- Si può usare un solo indice con `i + distanza` oppure due indici (lettura e scrittura): per l'economia del programma non cambia nulla.
- Per la seconda fase va bene andare in avanti, perché lo spazio è già libero; il terminatore non si scrive, perché dopo c'è il resto di `t`, già terminato.
- **Spazio sufficiente:** la funzione riceve solo due indirizzi e non può sapere se `t` è abbastanza grande; è responsabilità del chiamante (per questo esistono le `strn…`). Allocare dinamicamente un nuovo vettore non risolve in generale: se la funzione fosse chiamata in un ciclo su un miliardo di stringhe, si creerebbero un miliardo di vettori mai liberati.
- Il valore restituito da `strlen` è solo un numero: `strlen(s) + 27` non cambia la stringa. Serve per esempio per calcolare lo spazio necessario per concatenare tre stringhe (`strlen(s) + strlen(t) + strlen(k)`, più un carattere per ogni separatore).
- Consiglio: eseguire a mano con il disegno e le colonne di `i`, `distanza`, `i + distanza`.

---

## Esercizi proposti dal prof (da fare)

- Rifinire, collaudare ed eseguire a mano `str_insert` (aggiungere il prototipo).
- Scrivere la **fusione di due vettori ordinati**.
- Scrivere le proprie versioni di `strcpy` (ricordando il terminatore) e `strcat`.
- Scrivere la propria `strcmp` e poi la versione `strncmp`.
- Più avanti, con più esperienza: inversione delle parole di una stringa, nomi abbreviati, `strstr`.
- Completare e caricare in WPL gli istogrammi del laboratorio sui vettori.
