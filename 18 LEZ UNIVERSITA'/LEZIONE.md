# 18 LEZ UNIVERSITA' – Valutazione della didattica e tutor, la prima prova intermedia, vettori: stampa al contrario e inversione con due indici, quando memorizzare una sequenza, istogramma con un vettore di contatori, inizializzare un vettore con una funzione

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27 (all'inizio intervengono il prof. Antonio Abramo, presidente del corso di studi in Ingegneria Elettronica, e i tutor)
- **Data della lezione:** 09/11/2026, videolezione ore 10:34 (1 h 53 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. La valutazione della didattica e il processo di qualità
2. I tutor (informativi, inclusione, didattici)
3. Registrazioni e prove intermedie; conoscenze pregresse
4. La prima prova intermedia (17/11) e i questionari
5. Ripasso: vettori passati by reference, compilare anche le librerie usate
6. Stampare un vettore al contrario
7. Invertire un vettore con due indici
8. A cosa serve: tornare indietro sulla traccia del GPS
9. Memorizzare una sequenza solo quando serve
10. Istogramma: un vettore di contatori
11. Inizializzare un vettore con una funzione (e perché non con le graffe)
12. Leggere la sequenza e contare le occorrenze; stampare l'istogramma orizzontale

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 09/11)
- Slide del processo di qualità (con contatti e QR dei gruppi dei tutor) e scheda del prossimo laboratorio sono altrove, non riprodotte qui

---

## 1. Valutazione della didattica

Presentata dal prof. Abramo.

- I **questionari** di valutazione sono **anonimi** e sono il canale principale per far arrivare richieste e segnalazioni a docenti, corso di studi e Ateneo.
- Organi coinvolti: il **nucleo di valutazione** d'Ateneo, il **presidio della qualità**, la **commissione paritetica docenti-studenti** del dipartimento (metà docenti e metà studenti, scrive una relazione sui questionari) e la **commissione di assicurazione della qualità** del corso di studi. Segnalazioni su infrastrutture (banchi, prese, computer dei laboratori) vengono girate all'Ateneo.
- Si compilano su **S3** (dal prossimo anno sostituito da un altro sistema): domande su conoscenze preliminari, chiarezza delle modalità d'esame, disponibilità del docente, interesse, soddisfazione, più un campo libero. Ogni docente vede il proprio risultato confrontato in forma anonima con gli altri.
- Il ritmo ideale è circa **40 CFU all'anno**, non come obbligo ma come aiuto a non restare indietro. Il presidente si dichiara disponibile per qualsiasi problema.

---

## 2. I tutor

- **Tutor informativi** (studenti di magistrale o dottorato), separati per Gestionale ed Elettronica: piano di studi, organizzazione, difficoltà, più avanti tirocinio e tesi. Su appuntamento, nell'aula tutor (vicino alla C1).
- **Tutor per l'inclusione e l'accessibilità** (novità di quest'anno): per chi ha certificazioni DSA, misure dispensative, iter burocratici, pari opportunità.
- **Tutor didattici** per le materie più difficili del primo anno, **Analisi** e **Fisica**, con gruppi dedicati.

---

## 3. Registrazioni, prove intermedie, conoscenze pregresse

- Nei questionari qualcuno aveva chiesto lezioni registrate e prove intermedie, che in questo corso **ci sono già**: segno che bisogna comunicare di più. Meglio segnalare i problemi **subito**, durante il corso: i miglioramenti richiesti nei questionari andranno a beneficio degli studenti dell'anno dopo.
- Il prof. Abramo: le registrazioni sono un **supporto**, non un sostituto della lezione in presenza (che permette l'interazione); le prove intermedie aiutano, ma non devono far saltare le lezioni degli altri corsi.
- Montessoro: il corso **parte da zero**; servono solo italiano, un po' d'inglese e le quattro operazioni. Chi non ha fatto programmazione alle superiori deve studiare tutto, ma è proprio l'obiettivo del corso (anzi, averla imparata in modo limitato può essere peggio). Se qualcosa sembra dare per scontate conoscenze non spiegate, va detto.

---

## 4. La prima prova intermedia

- **Martedì 17 novembre.** Argomenti: tutto quanto fatto finora, compresa una prima parte di programmazione sui vettori (quella di questa settimana).
- Risposte da segnare "a puntini", ma con domande di programmazione: scegliere il completamento o la forma corretta di pezzi di codice, o cosa fa un frammento di codice. Non si scrive codice a mano.
- **Questionari:** si possono compilare da quando sono stati svolti i due terzi del corso; il termine ultimo è l'iscrizione al primo esame, ma il prof consiglia di farlo prima, con calma (con le iscrizioni automatiche agli appelli successivi si rischia di saltarlo).

---

## 5. Ripasso

- Il nome del vettore è l'indirizzo del primo elemento: i vettori si passano **by reference** e la funzione può modificarli.
- Se una libreria ne usa un'altra, vanno compilate entrambe (come `datelib.c` con `utility.c` per la `swap`).

---

## 6. Stampare un vettore al contrario

Esercizio proposto sul forum. La funzione riceve il vettore e il numero di dati effettivi; l'indice parte dall'**ultimo indice valido** $n\_dati - 1$ e scende fino a 0 **compreso**:

```c
void stampa_vettore_al_contrario(int v[], int n_dati)
{
   int i;

   for (i = n_dati - 1; i >= 0; i--)
      printf("v[%d] = %d\n", i, v[i]);
   return;
}
```

Prova: 10, 20, 30, 40, 50 → stampati come `v[4] = 50`, …, `v[0] = 10`. (Al primo tentativo mancava il prototipo in `vetlib.h`.)

---

## 7. Invertire un vettore

Ora si vuole **modificare** il contenuto: invertire davvero l'ordine degli elementi.

**Strategia:** scambiare il primo con l'ultimo, poi i due più interni, e così via fino al centro, fermandosi al momento giusto (continuando si riscambierebbe tutto, tornando all'ordine iniziale).

- Un indice `i` va avanti dall'inizio, un indice `j` torna indietro dalla fine. Si continua **finché `i < j`**.
- Con un numero **dispari** di elementi `i` e `j` si incontrano sull'elemento centrale, che resta al suo posto; con un numero **pari**, dopo aver scambiato i due centrali `i` supera `j`. La stessa condizione funziona in entrambi i casi: **nessun caso speciale**.
- Una proposta di uno studente faceva il doppio degli scambi: funziona, ma questa fa la metà del lavoro.

```c
void inverti_vettore(int v[], int n_dati)
{
   int i, j;

   i = 0;
   j = n_dati - 1;
   while (i < j)
   {
      swap(&v[i], &v[j]);
      j--;
      i++;
   }
   return;
}
```

- Si riusa la **`swap`** (quindi `vetlib.c` include `utility.h`, e servirà anche negli ordinamenti).
- **Attenzione:** `v` è già un indirizzo, ma `v[i]` è **un intero** come un altro: alla swap si passa `&v[i]`.
- È `void`: il suo effetto è modificare il vettore.
- Prova: ora 50, 40, 30, 20, 10 sono davvero in `v[0]`, …, `v[4]`: non è una stampa al contrario.
- **Uno o due indici?** Due: si ragiona per "primo e ultimo", e calcolare l'altro indice con espressioni del tipo $n\_dati - 1 - i$ funziona ma è meno leggibile. Una variabile in più non costa nulla.

---

## 8. A cosa serve invertire

Un GPS (o un'app per le escursioni) memorizza la posizione ogni tot secondi **in un vettore**. Per la funzione "torna indietro", invece di riscrivere tutto il software di visualizzazione per leggere la traccia al contrario, si **inverte il vettore** e lo si passa al software esistente. Manipolare i dati in un vettore è spesso più efficace che duplicare il codice.

---

## 9. Memorizzare una sequenza solo quando serve

Errore tipico dei principianti: "prima carico la sequenza in un vettore, poi vedo". Una sequenza si memorizza in un vettore **solo se serve elaborarla lì** (come per l'inversione). Per il massimo basta una variabile con il massimo temporaneo: primo e secondo massimo si sono risolti prima ancora di conoscere i vettori.

I vettori servono anche per memorizzare **informazioni ricavate** dai dati, come nel caso seguente.

---

## 10. Istogramma: un vettore di contatori

Un **istogramma** non rappresenta i valori letti, ma **quante volte** compare ciascun valore (le *occorrenze*). Esempio: il grafico dei voti della prova intermedia, con quanti hanno preso 30, 29, 28…

**Idea:** un **vettore di contatori**, in cui il **dato letto fa da indice** del contatore da incrementare: letto 28, si incrementa il contatore di indice 28.

```
inizializza il vettore di contatori a 0
leggi la sequenza e per ogni valore incrementa il contatore corrispondente
stampa l'istogramma del vettore di contatori
```

- I contatori partono da **0** (elemento neutro della somma).
- Per semplicità i valori vanno da 0 a `DIM - 1` (qui 20 contatori, per vederli in una schermata).
- I dati fuori intervallo vanno **scartati**: un voto 35 non ha un contatore, e usarlo come indice uscirebbe dal vettore.

**Incremento:**

```c
if (dato_letto >= 0 && dato_letto <= dim - 1)
   contatori[dato_letto]++;
else
   printf("dato %d non accettabile\n", dato_letto);
```

Si potrebbe anche leggere il dato con la funzione di lettura con controllo; nel dubbio si possono mettere **entrambi i controlli** (soprattutto se una funzione viene da fuori: "l'ho comprata su eBay per 15 centesimi, magari non funziona").

---

## 11. Inizializzare un vettore con una funzione

In aula molti non sapevano da dove partire: si è ripreso il metodo.

1. **Sottoproblema:** inizializzare il vettore. Lo si delega a una funzione.
2. **Interfaccia:** riceve il vettore (by reference, per poterci scrivere) e la dimensione. È `void`: scrive nel vettore, non restituisce un valore.
3. Per venderla a più "clienti" le si passa anche il **valore** di inizializzazione (un giorno potrebbe servire 1 invece di 0).
4. **Algoritmo:** si parte da un while.

```
parti dal primo elemento
while (ci sono elementi nel vettore)
{
   scrivi il valore nell'elemento corrente
   passa all'elemento successivo
}
```

```c
void inizializza_vettore(int v[], int dim, int valore_iniziale)
{
   int i;

   for (i = 0; i < dim; i++)
      v[i] = valore_iniziale;
   return;
}
```

(Versione con while: `i = 0; while (i < dim) { v[i] = valore_iniziale; i++; }`.)

**Differenza con `leggi_vettore`:** quella restituisce un valore (quanti dati ha letto) oltre a modificare il vettore; qui non c'è nulla di utile da restituire (il numero di elementi è già noto).

**Perché non `int contatori[DIM] = {0};`?**

- elencando meno valori il resto viene messo a 0, ma per inizializzare a 1 non funziona;
- non si può usare una variabile come valore fra le graffe;
- vale **solo nella dichiarazione**, cioè nel main: la funzione di conteggio dovrebbe fidarsi che chi ha scritto il main se ne sia ricordato. Un vettore appena allocato contiene **valori casuali** (quello che c'era in memoria).

**Ancora più robusto:** l'inizializzazione si chiama **dentro** la funzione che legge la sequenza e conta le occorrenze, così non dipende dal fatto che il chiamante l'abbia fatta prima. La funzione "conta le occorrenze" fa tutto ciò che serve.

---

## 12. Contare le occorrenze e stampare l'istogramma

```c
void leggi_sequenza_calcola_occorrenze(int contatori[], int dim)
{
   int lunghezza_sequenza, contatore_sequenza, dato_letto;

   inizializza_vettore(contatori, dim, 0);
   printf("inserisci la lunghezza della sequenza: ");
   scanf("%d", &lunghezza_sequenza);
   contatore_sequenza = 0;
   while (contatore_sequenza < lunghezza_sequenza)
   {
      printf("inserisci il dato: ");
      scanf("%d", &dato_letto);
      if (dato_letto >= 0 && dato_letto <= dim - 1)
         contatori[dato_letto]++;
      else
         printf("dato %d non accettabile\n", dato_letto);
      contatore_sequenza++;
   }
   return;
}
```

- Il vettore `int contatori[DIM]` lo alloca il main e lo passa.
- **Collaudo separato:** prima di scrivere l'istogramma si controlla il vettore di contatori con `stampa_vettore`, che c'è già. (Alla prima prova mancava l'incremento di `contatore_sequenza`.) Con dati come 6, 6, 10, 22 (scartato), 6, 5, 0, 20 (scartato: l'ultimo indice è 19) i contatori risultano corretti.

**Istogramma orizzontale:** lo si sa già fare: è un ciclo che chiama la funzione **`disegna_linea`** del laboratorio con il valore di ogni contatore.

```c
void stampa_istogramma_orizzontale(int v[], int dim)
{
   int i;

   for (i = 0; i < dim; i++)
   {
      printf("v[%02d]: ", i);
      disegna_linea(v[i]);
   }
   return;
}
```

`%02d` scrive l'indice su due cifre con lo zero davanti (00, 01, 02…), così le barre sono incolonnate. `disegna_linea` va a capo alla fine di ogni barra.

---

## Esercizi proposti dal prof (da fare)

- Completare il programma dell'istogramma orizzontale.
- Riscrivere `inverti_vettore` con un `for`, usando l'operatore virgola (due inizializzazioni e due aggiornamenti).
- Pensare a una strategia per l'**istogramma verticale** (asterischi che crescono verso l'alto, ma righe stampate dall'alto in basso): se ne parlerà giovedì.
- Usare i due giorni senza lezione per mettersi in pari prima della prova intermedia del 17/11 (per dubbi si può scrivere al prof. Palma).
- Compilare il questionario di valutazione con anticipo, quando verrà aperto.
