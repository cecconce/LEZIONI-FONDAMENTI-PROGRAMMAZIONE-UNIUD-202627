# 13 LEZ UNIVERSITA' – Le funzioni: modularità, riutilizzabilità e collaudo; coefficiente binomiale e fattoriale, passaggio per valore, prototipi, funzione di lettura con controllo, void e return, volume della sfera

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 26/10/2026, due videolezioni: ore 10:37 (1 h 4 min) e ore 11:56 (31 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Programma della settimana: le funzioni
2. Perché le funzioni: modularità, riutilizzabilità, collaudabilità, leggibilità
3. Esempio: coefficiente binomiale con la funzione fattoriale
4. Argomenti come variabili locali inizializzate: passaggio per valore
5. Niente input/output dentro le funzioni di calcolo
6. Funzioni tutte allo stesso livello, prototipi e file header
7. Dal laboratorio: controllo dei dati d'ingresso come funzione
8. Funzioni senza argomenti, funzioni `void` e `return`
9. Esercizio: volume della sfera (e altri solidi)

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 26/10)
- Slide sulle funzioni e raccolta di esercizi proposti sono su Moodle, non riprodotte qui

---

## 1. Programma della settimana

Dopo gli algoritmi di base si passa alla progettazione di programmi complessi, con la **scomposizione in sottoproblemi** realizzata tramite le **funzioni**. Ci sono modi di usarle che "funzionano" ma che, dal punto di vista del software di qualità professionale, non valgono nulla: bisogna impostarle bene fin da subito. (Il prof ha la voce compromessa: lezione in "regime di sopravvivenza".)

---

## 2. Perché le funzioni

Permettono la progettazione **top-down**: dal problema visto al livello più alto si scende a sottoproblemi sempre più semplici, ognuno risolto con un piccolo algoritmo traducibile in C.

- **Modularità:** ogni funzione si occupa **solo** del suo sottoproblema e non condivide informazioni con il resto del programma.
- **Riutilizzabilità:** il sottoproblema va pensato **in generale**, non come pezzo di quello specifico esercizio. Come la `printf`, che stampa qualunque cosa in qualunque programma. Se una funzione non è riutilizzabile, non vale nulla.
- **La regola di eBay:** scrivere la funzione come se si dovesse venderla. Nessuno compra "la funzione per l'esercizio dell'altro ieri"; qualcuno compra "la funzione che calcola il fattoriale di un numero qualsiasi".
- Per essere generale, la funzione deve ricevere **solo i dati che le servono** e restituire **solo i risultati previsti**: prima si progetta l'**interfaccia** con il resto del mondo, poi l'algoritmo interno.
- **Collaudabilità:** una funzione indipendente si prova da sola e in tutti i casi, anche quelli che nel problema specifico non capitano. Una volta collaudata, si usa ovunque in sicurezza.
- **Leggibilità e manutenzione:** codice chiaro, facile da correggere e aggiornare se cambiano le specifiche.

---

## 3. Esempio: il coefficiente binomiale

**Definizione:**

$$\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$$

Servono **tre fattoriali** su valori diversi ($n$, $k$, $n-k$). Senza funzioni bisognerebbe scrivere tre volte il ciclo, una per variabile; con una funzione si scrive **una sola soluzione** e la si usa tre volte.

**Nel main:** si leggono `n` e `k`, si controlla che i dati siano coerenti ($n \ge k$ e $k \ge 0$), e si stampa con `%lf` il risultato di `coefficiente_binomiale(n, k)`. Si usa come una funzione di libreria (come `sin(x)`), ma questa volta la si scrive noi.

**Le funzioni:**

```c
double coefficiente_binomiale(int n, int k)
{
   return fattoriale(n) / (double) (fattoriale(k) * fattoriale(n - k));
}

int fattoriale(int n)
{
   ...ciclo già noto, risultato in nfat...
   return nfat;
}
```

- Prima del nome si scrive il **tipo del valore restituito** (`double`), poi la **lista degli argomenti**.
- I fattoriali sono interi: per evitare la divisione intera con troncamento serve il **cast** a `double` (lezione 09).
- Il corpo di `coefficiente_binomiale` è **la definizione riscritta**: niente variabili e cicli annidati da inventare. Il fattoriale si sa già calcolare.
- `return espressione;` restituisce il valore al chiamante.
- Il prof ha mostrato anche una versione "da nerd" del fattoriale con `*=` e `--`: funziona, ma è da evitare; serve solo come esercizio di lettura del codice.

**Prove:** $n=4$, $k=2$ dà 6; $n=k$ dà 1; $n=6$, $k=7$ dà "dati non validi" ($n-k$ sarebbe negativo). Il programma si comporta come un programma normale, ma è fatto di tre funzioni.

---

## 4. Argomenti e passaggio per valore

**L'idea chiave.** La lista degli argomenti è una **dichiarazione di variabili locali** della funzione, **inizializzate** con i valori passati nella chiamata.

- Chiamando `coefficiente_binomiale(a, b)` dal main, all'ingresso nella funzione `n` prende il valore di `a` e `k` quello di `b`. Nella chiamata si possono mettere espressioni qualsiasi, anche costanti (`coefficiente_binomiale(5, b)`).
- **Nome e cognome:** le variabili locali hanno come "cognome" il nome della funzione. Se anche nel main ci sono `n` e `k`, sono **altre variabili**: `n` del main e `n` di coefficiente_binomiale (come due compagni che si chiamano entrambi Jacopo: stesso nome, persone diverse).
- Viene fatta una **copia del valore**: è il passaggio **by value**.
- Non serve una funzione `fattoriale` diversa per ogni variabile (`int fattoriale(int k)`…): l'argomento potrebbe chiamarsi anche `pippo`. A ogni chiamata la stessa variabile locale ospita di volta in volta $n$, $k$ e $n-k$.

---

## 5. Niente input/output nelle funzioni di calcolo

Le vecchie versioni del fattoriale avevano `printf`/`scanf` per leggere e stampare: ora non servono più. L'input/output sta **in periferia**: una funzione (o parte del main) legge i dati, le funzioni di elaborazione calcolano, un'altra parte stampa. Nelle funzioni di calcolo, salvo funzioni dedicate all'input/output, **mai** input/output.

---

## 6. Funzioni allo stesso livello, prototipi, header

- In C le funzioni sono **tutte allo stesso livello**: non si dichiarano funzioni dentro altre funzioni (a differenza del Pascal). Di solito si scrive prima il `main`, poi le funzioni che usa.
- Il compilatore legge il file **in una sola passata**: quando trova la chiamata a `fattoriale` dentro `coefficiente_binomiale`, deve già conoscere i **tipi degli argomenti** per generare il codice che copia i valori (non gli serve sapere cosa c'è dentro).
- Per questo in testa al file si scrivono i **prototipi**: la prima riga della definizione, fino alla chiusa tonda, **terminata da punto e virgola**:

```c
double coefficiente_binomiale(int n, int k);
int fattoriale(int n);
```

- Finito di scrivere le funzioni, si torna all'inizio e si aggiungono i prototipi.
- È il motivo dei **file header** (`#include <stdio.h>`…): contengono i prototipi delle funzioni di libreria, che non scriviamo noi. Poi il **linker** mette insieme tutte le funzioni in un unico eseguibile.

**Prossimo passo:** trasformare in funzioni i sottoproblemi già risolti (radice quadrata con Newton, MCD, …). Le sequenze vanno rimandate: per ora non si riesce a gestirle in modo abbastanza modulare.

---

## 7. Dal laboratorio: controllo dei dati d'ingresso

Esercizio: leggere $n$ numeri compresi fra −50 e 50 (e farne la media); un valore non valido va richiesto di nuovo.

**Soluzione proposta da uno studente:** nel ciclo della media, se il dato non è valido si stampa un messaggio e si **decrementa il contatore**. Sondaggio in aula: maggioranza di no, ma non tutti.

**Il problema.** Funziona per questo esercizio, ma **non è generale**: il sottoproblema "continua a chiedere il valore finché non è corretto" è mescolato con quello "calcola la media" (il testo chiedeva di disaccoppiarli). Se si toglie la media, il codice legge un valore e, se è sbagliato, non insiste.

**Struttura corretta:** il ciclo esterno per la sequenza e la media, e **dentro** un ciclo che insiste nella lettura. La parte interna diventa una funzione che legge **un solo valore**, indipendente da cosa c'è fuori:

```c
int leggi_valore(int min, int max)
{
   int n;

   printf("inserisci n: ");
   scanf("%d", &n);
   while (n < min || n > max)
   {
      printf("valore non accettabile, inserisci di nuovo n: ");
      scanf("%d", &n);
   }
   return n;
}
```

- Prima versione senza argomenti (`void`, con −50 e 50 fissi o con due `#define`); ma per "venderla" è meglio ricevere **minimo e massimo** come argomenti: così la può usare anche la segreteria per i voti da 0 a 30.
- Qui `n` è "n cognome leggi_valore": non ha niente a che fare con l'`n` del main che indica quanti valori leggere. È un cassetto di un'altra stanza.
- La `&` nella `scanf` passa l'**indirizzo** della variabile in cui mettere il valore letto.
- Le soluzioni si possono postare sul forum anche come foto.

---

## 8. Funzioni senza argomenti, `void` e `return`

- Senza argomenti la lista è **`void`**: `int leggi_numero(void)`. Si chiama comunque con le parentesi: `x = leggi_numero();`.
- Scrivere `x = leggi_numero;` (senza parentesi) è un errore grave: il nome di una funzione è un'espressione che vale il suo **indirizzo** in memoria; il compilatore al massimo dà un warning. (Avrà applicazioni più avanti.)
- `void` si usa anche come tipo restituito se la funzione **non restituisce nulla**, per esempio una funzione che stampa il nome dell'autore. Lì si scrive `return;` senza espressione.
- Alla chiusa graffa finale viene eseguito comunque un return implicito, ma **va sempre scritto**: è raro che una funzione non restituisca nulla (e un return vuoto sarebbe sbagliato), e il punto di uscita deve essere esplicito.
- Sulla ricorsione si tornerà più avanti.

---

## 9. Esercizio: volume della sfera

Testo: scrivere le funzioni per il volume di una **sfera**, di un **cubo** e di un **prisma retto a base triangolare**, e saperle collaudare.

**Pi greco:** `#define PI_GRECO 3.14` (sostituzione testuale) oppure `#include <math.h>` e la costante `M_PI` (maiuscola perché costante).

**Proposta di uno studente** (sondaggio: prevalenza di no):

```c
double v_sfera(int r)
{
   double v_sfera = 4 / 3 * pi_greco * r * r * r;
   return v_sfera;
}
```

Impostazione giusta (niente input/output, riceve i dati e restituisce il risultato), ma:

1. **Raggio `int`:** perché? Un raggio di 20,3 cm non si potrebbe calcolare e il "cliente" è perso. Se essere interi non è un vincolo del problema, usare `double`.
2. **`4 / 3` vale 1:** è una divisione fra interi, con troncamento. Almeno un operando deve essere reale: `4.0 / 3.0`.
3. **Convenzione:** le costanti definite con `#define` vanno in **maiuscolo**; `pi_greco` sembra una variabile.

**Versione raccomandata:**

```c
double volume_sfera(double r)
{
   return 4.0 / 3.0 * M_PI * r * r * r;
}
```

- Per il cubo di $r$ basta `r * r * r` (più semplice ed efficiente di `pow`, la funzione di libreria per le potenze: in C non c'è un operatore di elevamento a potenza).
- Dichiarare e inizializzare insieme una variabile è lecito, ma qui la variabile non serve: sparirebbe comunque alla fine della funzione. Si può scrivere direttamente `return espressione;`, come nelle `printf` si può passare direttamente un'espressione.

---

## Esercizi proposti dal prof (da fare)

- Trasformare in funzioni sottoproblemi già risolti: radice quadrata con il metodo di Newton, massimo comune divisore.
- Postare sul forum la propria soluzione del controllo dei dati d'ingresso, con la funzione di lettura separata dal calcolo della media.
- Scrivere le funzioni per il volume di sfera, cubo e prisma retto a base triangolare, con un main per collaudarle.
- Seconda parte: usare queste funzioni per leggere una sequenza di solidi (prima quanti sono, poi per ognuno il tipo e le sue dimensioni) e calcolare il volume totale.
- Provare a decifrare la versione "da nerd" del fattoriale con `*=` e `--`.
- Ripassare la lezione il giorno stesso: quella successiva sarà tutta sulle funzioni.
