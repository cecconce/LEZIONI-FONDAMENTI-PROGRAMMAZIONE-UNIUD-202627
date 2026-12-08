# 28 LEZ UNIVERSITA' – Avvisi sulle prove, interpretare una data testuale (while e atoi, sscanf con %*c, sprintf), come sbaglia la sscanf, typedef, il parcheggio robotizzato con un vettore tridimensionale di struct

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/11/2026, videolezioni ore 10:37 (circa 1 h 04 min) e 11:50 (circa 42 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: laboratorio, ponte dell'8 dicembre, seconda e terza prova intermedia
2. Dove sta andando il corso (file, strutture dati, algoritmi)
3. Convertire una data testuale "AAAA-MM-GG" in una `struct data`: con i while e `atoi`
4. La stessa cosa con `sscanf` e `%*c`; `sprintf`
5. Esperimenti: quando la `sscanf` sbaglia senza dirlo
6. Ancora su `typedef`
7. Il parcheggio robotizzato: rappresentare i dati
8. La struct del posto auto e la data con l'orario
9. Il ciclo principale e la funzione `parcheggia`

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 30/11)
- Gli esempi con la `sscanf` (anche quelli che funzionano male) sono su Moodle

---

## 1. Avvisi

- Giovedì laboratorio, con l'assistenza del prof e del prof. Palma; si aggiunge un'esercitazione.
- Lunedì 7 dicembre niente lezione (ponte con l'8): due giorni da dedicare a consolidare il materiale, soprattutto per chi è rimasto indietro.
- **Seconda prova intermedia:** intenzione di farla martedì 22 dicembre (da confermare, mancano aule e sorveglianza).
- A **gennaio** una **terza prova intermedia** su strutture dati e algoritmi, poi l'**orale**, prima del primo appello scritto: chi completa le prove chiude l'esame prima della sessione; gli altri hanno comunque tutti gli appelli.
- Il prof chiede più partecipazione ai forum, anche commentando il lavoro dei compagni: "siete una comunità di studenti".

---

## 2. Dove sta andando il corso

Con struct e vettori multidimensionali ci si avvicina ai problemi tipici dei temi d'esame. Manca un piccolo passo, i **file** (non si possono inserire a mano dati complessi), ma quasi tutto ciò che si fa con tastiera e monitor resterà uguale. Poi si passerà agli algoritmi classici con strutture dati avanzate e **dinamiche** (es. le mappe di un navigatore). I programmi diventano più lunghi: molte parti andranno completate nel lavoro individuale.

---

## 3. Da "2026-11-30" a una `struct data`: con i while

Ripresa dell'esercitazione sulla conversione di formato della data: anche se l'uscita è una stringa, il passaggio intermedio deve essere l'**interpretazione come tre interi**, così si possono riusare le funzioni sulle date. Ora i tre numeri vanno in una `struct data`.

**L'algoritmo a parole:**

1. copia i caratteri in una stringa temporanea finché non trovi il `-`; termina con `'\0'`; `d.anno = atoi(temp);`
2. stesso ciclo fino al secondo `-` → `d.mese = atoi(temp);`
3. ultimo ciclo fino al `'\0'` → `d.giorno = atoi(temp);`

`atoi` (libreria standard) converte una stringa di cifre decimali nel numero intero rappresentato: è quello che si era implementato a mano con moltiplicazioni per la base e somme.

È la soluzione che dà il **controllo totale** ed è la base per interpretare formati di qualsiasi complessità (un **parser**): va saputa scrivere.

---

## 4. Con `sscanf` e con `sprintf`

`sscanf` è come la `scanf`, ma prende l'input da una **stringa** passata come primo argomento:

```c
sscanf(s, "%d%*c%d%*c%d", &d.anno, &d.mese, &d.giorno);
```

- `%d` legge finché trova cifre (si ferma al 6 di 2026); `%*c` legge un carattere e lo **butta via** (l'asterisco = leggi senza assegnare); niente spazi nel formato, altrimenti la `sscanf` cercherebbe uno spazio.
- **Attenzione:** la `sscanf` **non avanza** nella stringa: chiamandola più volte sulla stessa stringa riparte sempre dall'inizio.
- Con nomi di più parole `%s` si ferma agli spazi: bisogna saper scorrere la stringa a mano.
- Esistono anche le espressioni regolari nei formati, ma il prof non le insegna ora: si perderebbe l'occasione di imparare a scrivere un parser.

`sprintf` fa il contrario: "stampa" su una stringa (primo argomento) quello che `printf` manderebbe a video. Per i formati semplici la `sscanf` si sostituisce facilmente con un while; la conversione inversa è più laboriosa, quindi la `sprintf` è comoda.

**Per l'esame:** se il formato è semplice va bene la `sscanf` con `%*c`; meno bene con le espressioni regolari. Con le funzioni di alto livello, un piccolo errore fa crollare tutto (valutazione zero), mentre un errore in un while scritto a mano mostra comunque che l'impostazione era giusta. E con il codice generato dall'IA sarà sempre più importante saper controllare cosa c'è dentro. Per l'esercitazione: farla **in tutti e due i modi**.

Nel programma di prova la stringa si legge con `fgets(s, 99, stdin)`: rispetto a `gets` ha anche la dimensione massima (non sfora) e il **file pointer**; `stdin` è il "file" tastiera. Più avanti, dai file, si leggerà con `fscanf`.

---

## 5. Quando la `sscanf` sbaglia (senza dirlo)

Prova con "2026-11-30" → anno 2026, mese 11, giorno 30. Poi tre esperimenti:

| Versione | Cosa succede |
|---|---|
| asterisco anche sui `%d` (`%*d`) | i numeri vengono letti e scartati: le variabili restano con valori **casuali** (ciò che c'era in memoria) — "non funziona mai" |
| tre `%s` in stringhe temporanee, poi `atoi` | il primo `%s` legge tutta la "parola" fino al terminatore, quindi "2026-11-30" finisce intera nella prima stringa; `atoi` si ferma al `-` → anno 2026, mese e giorno 0 o casuali |
| formato in ingresso con due `-` di fila | il primo viene scartato da `%*c`, il secondo diventa il segno del numero → mese **−11** |

**La morale.** `scanf`/`sscanf` non controllano il formato: lo assumono corretto. Il programma non si pianta, va avanti con numeri sbagliati, e in un programma che macina dati il risultato è sbagliato senza che nessuno se ne accorga. Se il formato è garantito molte soluzioni sono equivalenti; se può contenere errori, alcune sono **più robuste** (i while scritti a mano permettono di aggiungere controlli).

---

## 6. Ancora su `typedef`

Con `typedef struct data data;` lo "studente quadratico medio" finisce per usare `data` anche come nome di variabile: un nome minuscolo che sembra una variabile ma è un tipo (e l'editor non lo colora come i tipi base). Per questo il prof raccomanda di scrivere sempre `struct data`: una scelta pedagogica che evita un errore frequente.

---

## 7. Il parcheggio robotizzato

**Il problema.** Nei parcheggi robotizzati l'auto si lascia all'ingresso e un sistema di ascensori e slitte motorizzate la sistema in un posto, senza rampe né spazi di manovra: più auto nello stesso spazio e più sicurezza (è il parcheggio a riconsegnare l'auto, riconoscendo l'utente). Dietro c'è un software che sa quali auto ci sono e dove, per restituirle e far pagare il tempo di sosta.

**La rappresentazione.** Piani, ognuno con file di posti, ognuna con tanti posti: un **vettore a tre dimensioni**. In ogni posto molte informazioni eterogenee sullo stesso veicolo → una **struct**. Il parcheggio è quindi un vettore tridimensionale di struct:

```c
struct posto_auto parcheggio[N_PIANI][N_FILE][N_POSTI];   /* es. 4 piani, 5 file, 12 posti */
```

**Serve un vettore di indici?** (domanda in aula) Si potrebbe, ma i posti sono comunque pochi e ogni riconsegna richiede minuti di movimento del robot: risparmiare microsecondi nella ricerca complica il software senza beneficio. Basta la **ricerca lineare**.

Fra le due parti il prof ha fatto una breve digressione su come le nuove tecnologie permettano ai ladri di aggirare sistemi di sicurezza delle auto apparentemente sicuri.

---

## 8. Che cosa c'è in un posto auto

- **Non** servono piano, fila e posto: sono **impliciti negli indici** della posizione della struct nel vettore.
- Prima di tutto un **flag `occupato`** (0 libero, 1 occupato): se il posto è vuoto non c'è una targa da leggere. Basta un `char`.
- La **targa**: una stringa (es. 10 caratteri).
- **Data e ora di arrivo**, per calcolare il costo.
- Eventualmente un **codice proprietario** (la tessera su cui addebitare; permette anche controlli: non si riconsegna un'auto a chi presenta una tessera diversa da quella dell'arrivo).
- La data e ora di ritiro **non** va nella struct: all'arrivo non si conosce, e quando si conosce il posto si libera; serve solo per il calcolo.

**Data e orario (sondaggio in aula).** Una proposta aggiungeva ore e minuti dentro la `struct data`: **sbagliato**. La `struct data` (giorno, mese, anno) è "scolpita nel granito": se la si modifica non funzionano più tutte le funzioni sulle date (nemmeno la verifica di validità). Le due informazioni si **combinano**:

```c
struct orario
{
   int ore;
   int minuti;
   double secondi;    /* double per essere generali (es. osservazioni astronomiche) */
};

struct data_e_orario
{
   struct data d;
   struct orario o;
};

struct posto_auto
{
   char occupato;
   char targa[10];
   struct data_e_orario data_e_orario_di_arrivo;
   /* eventuale codice proprietario */
};
```

---

## 9. Il ciclo principale e `parcheggia`

```
gestisci_parcheggio()
   inizializza tutti i posti a libero
   while (1)                                  /* il sistema non si spegne mai */
      attendi un cliente                      /* simulato con una scanf */
      if (richiesta di parcheggio)
         if (parcheggia(...)) stampa "auto parcheggiata in posizione ..."
         else stampa "non ci sono spazi disponibili"
      else if (richiesta di ritiro)
         cerca la posizione del veicolo
         restituiscilo (qui entrano in gioco i robot)
         calcola e addebita il costo
```

Con più torri di consegna che lavorano insieme servirebbe un'architettura **client-server** (un client per torre, un server con la struttura dati del parcheggio): se ne riparlerà a Reti di calcolatori. (Il prof sogna un modellino in Lego Technic su cui far girare il software.)

**`parcheggia`** restituisce vero/falso (riuscito o no) e riceve il parcheggio, i dati del veicolo e del proprietario, data e ora di arrivo; per farsi dire **dove** ha parcheggiato riceve tre puntatori (piano, fila, posto) by reference. (Restituire una struct di coordinate impedirebbe di restituire anche vero/falso.)

```
for (i = 0; i < N_PIANI; i++)
   for (j = 0; j < N_FILE; j++)
      for (k = 0; k < N_POSTI; k++)
         if (!parcheggio[i][j][k].occupato)
            riempi la struct (occupato = 1, targa, data e ora...)
            *p_piano = i; *p_fila = j; *p_posto = k;
            return 1
return 0                                       /* solo dopo tutti i cicli */
```

- **Errore da evitare:** niente `else return 0` dentro il ciclo; si restituisce 0 solo dopo aver controllato tutti i posti.
- Contatori di posti liberi o liste dei posti liberi: in questo caso il guadagno è impercettibile e non giustifica la complicazione. L'ottimizzazione utile nella realtà sarebbe un'altra: scegliere i posti in base alla **posizione fisica** (prima quelli vicini alla torre centrale, per muovere meno e consumare meno).
- La ricerca per la **riconsegna** è simile, con un `strcmp` sulla targa; lì la posizione è essenziale. Meglio tenere separate la ricerca e l'azionamento del robot: a volte si vuole solo sapere dov'è un'auto.

---

## Esercizi proposti dal prof (da fare)

- Esercitazione sulla conversione di formato della data: interpretare la stringa in una `struct data`, sia con i while e `atoi` sia con la `sscanf`; provare anche la `sprintf`.
- Scrivere programmi di prova per le funzioni di libreria che incuriosiscono (come gli esempi con la `sscanf`).
- Completare il parcheggio: inizializzazione, `parcheggia`, ricerca per la riconsegna, calcolo del costo.
