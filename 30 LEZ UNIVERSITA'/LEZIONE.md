# 30 LEZ UNIVERSITA' – Scegliere l'algoritmo (memorizzare tutto o elaborare man mano), i tre modi di leggere un file, il parser, passare vettori, matrici e file alle funzioni, leggi_vettore_persone ed estrai_dati, laboratorio su file e struct

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 02/12/2026, videolezione ore 10:39 (circa 1 h 51 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: laboratorio, programma fino a Natale, perché imparare a programmare
2. Da dove partire: le due famiglie di problemi
3. Separare l'elaborazione dall'input/output
4. Come leggere il dato: carattere per carattere, formato fisso, formato da interpretare
5. Il parser e la robustezza; che cosa si assume all'esame
6. `stdout` passato come file; errori nei dati letti da file
7. Ripasso: come si passano vettori, scalari, puntatori a file, matrici
8. `leggi_vettore_persone` con `fgets`
9. `estrai_dati`: il parser della riga, `sscanf` su un sottovettore `s + i`
10. `scrivi_compleanni` e la prova
11. L'ultima esercitazione di laboratorio sulla programmazione

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 02/12)
- Lucidi "Scegliere un algoritmo" (nella sezione "varie slide"), esercizio dei compleanni sistemato ed esercitazione di laboratorio: su Moodle

---

## 1. Avvisi

- Giovedì laboratorio: un turno unico dalle 14:30 (i frequentanti sono calati), con il prof. David Palma fino alle 18:30. Scopo: sistemare tutto ciò che è in sospeso prima della pausa (lunedì niente lezione).
- È l'**ultima esercitazione** sulla parte di programmazione: con file e struct si è alle soglie dei temi d'esame. Fino a fine dicembre: strutture dati e algoritmi, alternati a esercizi per la **seconda prova intermedia** (prevista il martedì pomeriggio prima di Natale, da confermare).
- Programmare serve anche fuori dall'informatica: i principi sono gli stessi in MATLAB, e il corso è stato fornito anche agli studenti di meccanica, che lo avevano chiesto.
- Per le domande dei più timidi resta aperto un sondaggio anonimo ("il confessionale").

---

## 2. Da dove partire: due famiglie di problemi

(Lucidi "Scegliere un algoritmo".) Prima di tutto: gli algoritmi classici (es. ordinamento) non si inventano, si **studiano** dalla letteratura e si applicano.

La prima grande domanda: **tengo tutti i dati in memoria e poi li elaboro, oppure li elaboro man mano che li leggo?**

| | Memorizzo tutto, poi elaboro | Elaboro man mano |
|---|---|---|
| Esempio | ordinare i compleanni | massimo e media delle temperature, la persona più anziana, stampare i nati nel 2000 |
| Struttura dati | un vettore (es. di struct) della dimensione massima, più il numero di elementi | una variabile o poche variabili (anche una struct) |
| Schema | finché ci sono dati: leggi e memorizza; poi elabora; poi genera il risultato | finché ci sono dati: leggi un dato, elaboralo, aggiorna (o stampa) il risultato |
| Indizio nel testo | "al massimo N righe" | nessuna dimensione massima (non serve) |

- La differenza **non è stilistica**: un sensore che registra una temperatura al secondo per un anno produce un vettore enorme, inutile e forse impossibile da allocare.
- Esempio d'esame di seconda famiglia: organizzare le auto per una gita, leggendo i passeggeri a piedi e riempiendo un'auto alla volta; quando è piena si stampa l'elenco e si legge la riga successiva del file delle auto.
- Il `main` di solito apre i file e chiama una funzione che fa tutto (salvo argomenti sulla linea di comando).

---

## 3. Separare elaborazione e input/output

Nello schema l'elaborazione è separata dalla generazione del risultato. Mettere l'input/output dentro la funzione di elaborazione è **sbagliato**: se poi serve la stessa elaborazione con un altro output, o senza output (i dati servono a un'altra parte del programma), la funzione non è riutilizzabile.

---

## 4. Come leggere il dato

A un livello più basso, per entrambe le famiglie, c'è il sottoproblema della lettura. Anche qui "faccio sempre così" (sempre `fgets`, sempre il vettore) è sbagliato.

1. **Carattere per carattere** con `fgetc` fino a EOF: word count, oppure **eliminare i commenti** da un file C (lo fa il preprocessore): una variabile di stato "sono dentro un commento", come "sono dentro una parola"; si smette di copiare dopo `/*` o `//` fino a `*/` o all'a capo. Raro con dati strutturati.
2. **Formato fisso** (si sa sempre quante parole e di che tipo: nomi di una sola parola, interi, date sempre uguali): `fscanf`. Es. una parola e due interi: `while (fscanf(fp, "%s %d %d", ...) != EOF)` (oppure `== 3`). Attenzione: un nome come "Pier Luca" rompe `%s`; dipende da come è definito il formato.
3. **Formato da interpretare** (separatori, campi irregolari): `fgets` della riga intera, poi una funzione `estrai_dati` che restituisce una **struct** (le struct si possono restituire).

`estrai_dati` è un sottoproblema a sé: non va scritto il codice di analisi della stringa dentro il ciclo di lettura. Così non si preoccupa di dove arriva la stringa e si può riusare con un altro file con lo stesso formato (succede nell'esercitazione).

**Ricerche e ordinamenti** nella parte di programmazione: salvo richiesta esplicita va bene qualsiasi algoritmo, anche la ricerca lineare o il selection sort, purché **scritti giusti** (gli altri si verificano nella parte di strutture dati e algoritmi).

---

## 5. Il parser

Il parser che mette i pezzi della stringa in una struct è una sequenza di cicli che avanzano nella stringa (prendi il nome, poi il cognome, poi la data...): è **l'unica** funzione che può essere più lunga del solito (normalmente mezza dozzina o una decina di righe; di più vuol dire che qualcosa non va).

- In ambito industriale è proprio qui che si mettono i **controlli sul formato**, per intercettare un errore prima che il programma si pianti o dia risultati sbagliati.
- Con le espressioni regolari questi controlli non si possono fare. Per un programma davvero robusto non si usa nemmeno `scanf("%d")`: se qualcuno scrive "1O" (con la lettera O) invece di "10", legge 1 e va avanti.
- **All'esame** (su carta e in WPL) si **assume** che il formato d'ingresso sia corretto: se dice "una parola e un numero", `"%s %d"` va benissimo. Ma bisogna saper scrivere il parser per il futuro. "Tatuatevelo."

---

## 6. `stdout` come file, errori nei dati

- `stdout` è un puntatore a file sempre disponibile (il monitor): passandolo a `ordina_compleanni` al posto di `fpout`, la funzione non se ne accorge e l'output va a video.
- Una "leggi data con controllo" da file non ha senso come da tastiera: il file non può correggersi. Se una data è sbagliata si ferma il programma, si segnala l'errore o si scarta il dato; dipende dal problema (su un milione di misure se ne scartano dieci corrotte segnalandolo, la media resta affidabile). Nei nostri programmi le date nel file sono corrette.
- In WPL vanno caricate le esercitazioni e anche i temi d'esame (esercitazione facoltativa): servono a voi, per farvi controllare la soluzione dai test automatici.

---

## 7. Ripasso: come si passano gli argomenti

Con il prototipo `int leggi_vettore_persone(struct persona amici[], int maxdim, FILE *fp)`:

| Argomento | Come si passa | Perché |
|---|---|---|
| `amici` (vettore di struct) | `struct persona amici[]`, chiamata senza `&` | il nome del vettore è l'indirizzo del primo elemento: by reference implicito, anche se è di struct |
| `maxdim` (scalare) | `int maxdim`, by value | il 1000 inizializza la variabile locale |
| `fpin` (file) | `FILE *fp`, senza `&` | è già un puntatore (lo restituisce `fopen`) |
| uno scalare da modificare | `&n` nella chiamata, `int *p_n` nel prototipo | by reference esplicito |
| matrice / vettore multidimensionale | `struct posto_auto parcheggio[N_PIANI][N_FILE][N_POSTI]` | servono le dimensioni (a rigore non la prima): la cosa più semplice è copiare la definizione |

I nomi locali possono coincidere con quelli del chiamante per comodità, ma sono variabili diverse.

---

## 8. `leggi_vettore_persone`

Il solito `leggi_vettore`, con una variabile temporanea `p` (facoltativa, ma per alcuni più chiara):

```
i = 0                                    /* indice del prossimo elemento vuoto */
while (c'è spazio && ci sono dati)
   metti in p i valori letti dalla riga del file
   amici[i] = p
   i++
return i                                 /* numero di persone lette */
```

```c
char s[100];

while (i < maxdim && fgets(s, 100, fp) != NULL)
{
   p = estrai_dati(s);
   amici[i] = p;          /* oppure direttamente amici[i] = estrai_dati(s); */
   i++;
}
return i;
```

- `fgets` legge al massimo n−1 caratteri (lascia posto al `'\0'`) e restituisce `NULL` a fine file. Ogni chiamata legge la riga successiva (la lettura è sequenziale: "i dati letti sono bruciati") e la riscrive nella stessa stringa `s`.
- **L'ordine nella condizione conta:** prima `i < maxdim`, poi la lettura. Se si leggesse direttamente in `amici[i]` (es. con `fscanf`) e il controllo venisse dopo, a vettore pieno si scriverebbe fuori. Con la valutazione abbreviata, se `i < maxdim` è falso la lettura non avviene.
- `fscanf` non può scrivere direttamente in una struct (non ne conosce la forma): serve `estrai_dati`.
- La dimensione delle stringhe "è un non problema": basta abbondare (100 per nome, cognome e data).

---

## 9. `estrai_dati`: il parser

Formato della riga: `nome, cognome, giorno/mese/anno`. Tecnica dell'esercizio dei nomi abbreviati: un indice `i` che avanza in `s`, un indice `j` che avanza nel campo della struct.

```c
struct persona estrai_dati(char s[])
{
   struct persona p;
   int i = 0, j = 0;

   while (s[i] != ',')                 /* copia il nome */
      p.nome[j++] = s[i++];
   p.nome[j] = '\0';
   i++;                                /* salta la virgola */
   while (s[i] == ' ')                 /* salta gli spazi */
      i++;
   j = 0;
   while (s[i] != ',')                 /* copia il cognome */
      p.cognome[j++] = s[i++];
   p.cognome[j] = '\0';
   i++;
   while (s[i] == ' ')
      i++;
   /* la data comincia in s[i] */
   sscanf(s + i, "%d%*c%d%*c%d", &p.data_di_nascita.giorno,
          &p.data_di_nascita.mese, &p.data_di_nascita.anno);
   return p;
}
```

- **`s + i` è un sottovettore:** `s` è l'indirizzo d'inizio, `s + i` l'indirizzo del carattere `i`. La `sscanf` riceve solo un indirizzo e comincia da lì, ignorando tutto ciò che c'era prima (`s + 0` è la stringa intera, `s + 1` parte dal secondo carattere).
- In alternativa si poteva copiare ogni pezzo della data in una stringa temporanea e usare `atoi`.
- `%*c`: legge lo `/` senza assegnarlo a nessuna variabile (senza asterisco servirebbe una variabile `char` inutile). Non è un puntatore.
- Accesso ai campi annidati: `p.data_di_nascita.mese`.
- Se la data fosse all'inizio della riga, dopo la `sscanf` bisognerebbe sapere fin dove è arrivata (si può farsi restituire il numero di caratteri letti, cosa che si vedrà più avanti): per questo nell'esercizio la data è in fondo.

---

## 10. `scrivi_compleanni` e la prova

```c
for (i = 0; i < n_amici; i++)
   fprintf(fp, "%d/%d %s %s\n", amici[i].data_di_nascita.giorno,
           amici[i].data_di_nascita.mese, amici[i].nome, amici[i].cognome);
```

Con la data in una struct si sceglie liberamente il formato di stampa (anche `%d-%d`). "Quando i dati sono organizzati bene, molte elaborazioni e la stampa diventano banali." Il bubble sort si ottiene dal solito cambiando il tipo e usando `swap_persone`.

Prova in aula (senza ancora l'ordinamento): le stringhe vengono lette bene, ma nel file d'uscita mese e giorno risultano sbagliati per un errore fatto di fretta; il prof sistema il programma e lo mette su Moodle.

---

## 11. L'esercitazione di laboratorio

1. **Magazzino:** un file ASCII con righe come `"vite da 6" 100` (nome fra virgolette, quantità). Caricarlo in un vettore `struct articolo articoli[100]` (nome e quantità) con `fgets` ed `estrai_dati` (più semplice di quella dei compleanni: la seconda parte è un `%d`).
2. **Progetto:** un file con lo **stesso formato** elenca ciò che serve (es. 100 chiodi da 2, 12 dadi esagonali da 6, 8 rivetti da 3, 12 viti da 6). Caricato il magazzino, riga per riga: ricerca lineare per nome; se l'indice è −1 vanno comprati tutti, se la quantità non basta va stampata la differenza. È il primo esercizio più un pezzo, e `estrai_dati` si scrive una volta e si riusa (qui riempie una sola variabile `struct articolo` corrente).
3. **Carta da regalo:** righe con oggetto, tre dimensioni e se la scatola è grezza o già decorata. Elaborazione man mano: per ogni scatola grezza si somma la superficie, senza memorizzare nulla (es. risultato 1,46 m²).
4. **Supersomme da file:** righe come `123 + 456 =`; si scrive `123 + 456 = 579` riusando la funzione `supersomma`. I numeri possono essere troppo grandi per `%d`: si legge con `"%s %s %s %s"` (il `+` e l'`=` si leggono e si scartano, il formato garantisce gli spazi). Con il `+` attaccato non funzionerebbe, ma il formato d'ingresso è garantito corretto.

---

## Esercizi proposti dal prof (da fare)

- Completare l'esercizio dei compleanni (bubble sort con `swap_persone` e confronto su giorno e mese) e confrontarlo con la versione su Moodle.
- Esercizio di approfondimento: eliminare i commenti `/* */` da un file C con una variabile di stato.
- Esercitazione di laboratorio WPL: magazzino, progetto, carta da regalo, supersomme da file.
- Caricare in WPL anche i temi d'esame per farli verificare dai test.
