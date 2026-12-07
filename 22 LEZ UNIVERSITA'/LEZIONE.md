# 22 LEZ UNIVERSITA' – Una domanda della prova (= al posto di ==), altezza dell'istogramma come parametro, ricerca lineare multipla, introduzione alle stringhe e buffer overflow, librerie .h/.c, my_gets e my_puts

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 18/11/2026, videolezioni ore 10:35 (circa 1 h 5 min) e 11:59 (circa 28 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Una domanda della prova: `if (a = 1)`
2. L'altezza dell'istogramma come parametro
3. Ricerca lineare multipla: il contatore come indice della prossima posizione libera
4. Quando (non) inizializzare un vettore
5. Le stringhe: vettori di `char` con il terminatore `'\0'`
6. Input/output di stringhe e il buffer overflow (il primo worm)
7. Ripasso: librerie, file `.h` e `.c`
8. Scrivere `my_gets` e `my_puts`

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 18/11)

---

## 1. Una domanda della prova: `if (a = 1)`

Un programmatore distratto scrive `if (a = 1) ... else ...` invece di `if (a == 1)`. Cosa succede? Non serve averlo sbagliato di persona: basta mettere insieme due definizioni.

- `=` è l'**assegnazione**: copia 1 in `a` e l'espressione **vale il valore assegnato**, cioè 1.
- In C **falso è 0** e **vero è qualsiasi valore diverso da 0**: 1 è vero.
- Risultato: `a` diventa 1 e si esegue **sempre il ramo vero**. Con `if (a = 0)` si eseguirebbe sempre il ramo else.

I compilatori recenti spesso danno un warning ("volevi scrivere `==`?"), ma non è garantito. Il C richiede di capire le cose a questo livello di dettaglio: la prova serviva anche a verificare che i vari pezzi si sappiano collegare.

---

## 2. L'altezza dell'istogramma come parametro

`ALTEZZA_MASSIMA` è un `#define`: il **preprocessore** sostituisce il testo con i caratteri `20` prima della compilazione (non sa neppure che è un numero). Per rendere la funzione più flessibile si può trasformarlo in un **parametro** `int altezza_massima` (minuscolo, perché ora è una variabile), da cambiare in ogni punto in cui compariva, e passarlo nella chiamata: `20` oppure un valore letto da tastiera.

---

## 3. Ricerca lineare multipla

Spunto da un intervento sul forum. La funzione riceve il vettore, la dimensione, il valore cercato e un vettore (della stessa dimensione) in cui scrivere gli **indici** dove il valore compare; restituisce **quante volte** l'ha trovato.

Non è il semplice conteggio delle occorrenze (che dà solo il numero) né la ricerca lineare (che si ferma al primo): si riusa la **struttura** dell'algoritmo, aggiungendo dei pezzi.

```
inizia dal primo elemento
while (ci sono ancora elementi)
{
   if (l'elemento è quello cercato)
   {
      copia l'indice nel vettore del risultato
      incrementa il contatore delle occorrenze
   }
   passa all'elemento successivo
}
return contatore delle occorrenze
```

```c
int ricerca_lineare_multipla(int v[], int dim, int valore_cercato,
                             int v_indici_valore_trovato[])
{
   int i, contatore_occorrenze;

   contatore_occorrenze = 0;
   i = 0;
   while (i < dim)
   {
      if (v[i] == valore_cercato)
      {
         v_indici_valore_trovato[contatore_occorrenze] = i;
         contatore_occorrenze++;
      }
      i++;
   }
   return contatore_occorrenze;
}
```

**La tecnica chiave:** quando si riempie un vettore poco per volta, il **numero di elementi già scritti è l'indice della prossima posizione libera** (il vettore parte da 0). Vale anche quando si scrive solo se si verifica una condizione, come qui. Errore visto sul forum: scrivere `v_indici[i++]`, mescolando l'indice che scorre i dati (`i`) con quello che riempie il risultato (`contatore_occorrenze`).

- Il chiamante deve allocare il vettore degli indici **grande almeno quanto quello dei dati** (nel caso estremo tutti gli elementi sono uguali al cercato): in C, dopo la dichiarazione, la dimensione non è più nota, quindi è responsabilità del programmatore.
- Nel main: si legge il vettore, si chiede il valore, si chiama la funzione e si stampa con `stampa_vettore(v_indici, numero_occorrenze)`: il valore restituito è anche la dimensione utilizzata del vettore degli indici.
- Prove: cercando 4 in 1, 2, 3 → 0 volte (nessun indice stampato); cercando 2 → 1 volta, indice 1; in 5, 1, 3, 3, 4, 3 (trascrizione incerta sulla sequenza esatta) cercando 3 → 3 volte.
- **A cosa serve:** con gli indici si può poi intervenire sul vettore proprio in quelle posizioni. È il modo di raccogliere informazioni in modo incrementale quando si verifica una condizione.
- Durante la compilazione: warning su `tolower` con un `char` (le funzioni di libreria lavorano con `int`): si può ignorare.

---

## 4. Quando (non) inizializzare un vettore

Nella proposta sul forum c'era un'inizializzazione a zero del vettore degli indici: è **inutile**. Se si scrive dall'inizio e si tiene traccia di quanti elementi sono stati scritti, si lavora sempre solo su quelli: che il resto valga 0 o valori casuali non importa.

Inizializzare **serve** quando si scrive in posizioni che dipendono dai dati, come nel **vettore di contatori** dell'istogramma, dove ogni contatore deve partire da 0.

---

## 5. Le stringhe

(I vettori **multidimensionali**, come le matrici, si vedranno più avanti.)

- Una stringa è un **vettore di `char`** (interi su 8 bit) che contiene codici ASCII.
- Particolarità: finisce con il carattere speciale **`'\0'`**, il **terminatore**. La costante `"ciao"` occupa **5 byte**: c, i, a, o e `'\0'` (era anche in una domanda della prova). Vale anche per le stringhe variabili.
- **Perché:** con gli altri vettori bisogna sempre portarsi dietro una variabile con la parte utilizzata (es. `stampa_vettore(v_indici, numero_occorrenze)`); con le stringhe il terminatore dice dove finiscono, e l'interfaccia delle funzioni si semplifica molto.
- **Attenzione:** funziona solo perché in un testo il valore 0 non è un dato possibile. Non usare mai 0 come terminatore di un vettore di `int` o `double`: lì 0 è un valore legittimo.

---

## 6. Input/output di stringhe e buffer overflow

| funzione | cosa fa |
|---|---|
| `scanf("%s", str)` | legge la prossima "parola": caratteri consecutivi fino al prossimo **separatore** (spazio, a capo, tab) |
| `gets(str)` | legge tutta la riga fino all'a capo |
| `printf("%s", str)` | stampa una stringa |
| `puts(str)` | stampa la stringa e va a capo |

- Si passa `str`, cioè il **nome** del vettore = l'**indirizzo** del primo elemento. La funzione riceve solo un puntatore e **non sa quanto è grande** la stringa: se il testo è più lungo, continua a scrivere in memoria oltre la fine.
- Per molto tempo non è stato un problema finché l'input veniva dalla tastiera. Ma in C la tastiera è uno **stream** come un file o una **connessione di rete**: programmi che usavano `gets` su dati ricevuti dalla rete erano sicuri solo finché l'altra parte rispettava il protocollo.
- **Buffer overflow:** inviando di proposito un dato più lungo, si sovrascriveva lo **stack** (il record di attivazione) con byte che erano istruzioni in codice macchina, e con un indirizzo di ritorno che le faceva eseguire. Così si prendeva il controllo del computer remoto e il programma si replicava sugli altri: il primo **worm** in rete (anni '80–'90).
- Oggi il compilatore impedisce di usare `gets` perché pericolosa. Anche `scanf("%s")` ha lo stesso problema, mitigabile con tecniche che si vedranno; per ora si semplifica, ma in ambito professionale va sempre considerato.
- Molti attacchi colpiscono sistemi vecchi, nati con input da tastiera, poi **collegati in rete**.

Le funzioni di base sulle stringhe vanno scritte da sé (sarà parte della prossima esercitazione di laboratorio su vettori e stringhe): servono per costruire algoritmi più complessi che in libreria non ci sono.

---

## 7. Ripasso: librerie `.h` e `.c`

- Ogni sottoproblema diventa una funzione con un'**interfaccia** (tutte e sole le cose che le servono) e il **codice** che implementa l'algoritmo.
- Le interfacce (**prototipi**) vanno nel file `.h`, che si include nel programma chiamante; il codice nel file `.c`, compilato insieme al main e alle altre librerie.
- Una libreria può **usarne altre**: `vetlib.c` include `vetlib.h`, `utility.h` (per la `swap` usata negli ordinamenti) e `figurelib.h` (per la linea dell'istogramma orizzontale). Svantaggio: bisogna compilare tutte le librerie collegate anche se non le si usa; poi il **linker** collega solo le funzioni usate.
- Nei grandi progetti (e nelle librerie del compilatore, come `stdio`) si usano librerie **precompilate**: si include solo `stdio.h`.
- Perché un `.c` include il proprio `.h`: il compilatore legge il file **in una sola passata**; se una funzione ne chiama un'altra scritta **più avanti**, il prototipo già incluso gliela fa conoscere. È indispensabile, per esempio, con due funzioni ricorsive che si chiamano a vicenda.

---

## 8. `my_gets` e `my_puts`

Si riscrivono le funzioni di libreria (con un nome diverso, altrimenti il linker troverebbe due funzioni con lo stesso nome): "una volta scritte, ci si è guadagnati il diritto di usare la libreria standard". Stringa dichiarata con una costante, per esempio `#define STR_LEN 64` (una potenza di 2, ma andrebbe bene anche 50).

**Lettura di una riga** (si costruisce tutto sulla `getchar`):

```c
void my_gets(char s[])
{
   int i;
   char carattere_letto;

   i = 0;
   while ((carattere_letto = getchar()) != '\n')
   {
      s[i] = carattere_letto;
      i++;
   }
   s[i] = '\0';
   return;
}
```

- Non si passa la dimensione: si assume che la stringa sia abbastanza grande (pericoloso, ma per ora va bene).
- **Il terminatore va aggiunto a mano:** la tastiera non produce mai `'\0'` (premendo invio arriva `'\n'`); `'\0'` fa parte della codifica interna delle stringhe. Si scrive in `s[i]`, perché `i` è sempre la prossima posizione libera.
- Differenza con `scanf("%s")`: quella si ferma al primo separatore, questa all'a capo.

**Stampa:**

```c
void my_puts(char s[])
{
   int i;

   for (i = 0; s[i] != '\0'; i++)
      putchar(s[i]);
   putchar('\n');
   return;
}
```

- Il for di C è un sinonimo del while: la condizione non deve essere un conteggio, qui è "il carattere corrente non è il terminatore". Forma tipica per scorrere le stringhe.
- Per simmetria con la lettura (che non ha messo `'\n'` nella stringa) si va a capo alla fine.
- Se la stringa passata non ha `'\0'` la funzione va avanti in memoria e il programma si pianta: tutte le funzioni (di libreria e nostre) devono garantire stringhe terminate.
- Prova: si scrive "testo di prova", invio, e viene ristampato.

Alla lavagna il prof ha mostrato anche una versione "in C estremo" della `gets` con l'aritmetica dei puntatori (`*(s + i)`), senza approfondirla.

---

## Esercizi proposti dal prof (da fare)

- Scrivere da soli, almeno nella forma più semplice, le funzioni di base sulle stringhe (saranno parte del prossimo laboratorio su vettori e stringhe).
- (Facoltativo) Rendere l'altezza dell'istogramma verticale un parametro della funzione.
