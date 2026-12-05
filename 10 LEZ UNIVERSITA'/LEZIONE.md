# 10 LEZ UNIVERSITA' – Sicurezza del software, word count (caratteri, righe, parole con un flag di stato), EOF, #define VERO/FALSO e valori logici, il ciclo for e l'operatore virgola (Fibonacci)

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 14/10/2026, videolezione ore 10:35 (1 h 45 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Perché programmare bene: un attacco informatico reale e la sicurezza
2. Forum e valutazione fra pari
3. Word count: contare caratteri, righe e parole
4. Fine dell'input: Ctrl+D e `EOF`
5. Come funziona `getchar` con il buffer della tastiera
6. Contare caratteri e righe
7. Contare le parole: il flag "in parola"
8. `#define VERO` / `FALSO` e uso dei valori logici nelle condizioni
9. Esercizi per il laboratorio: input con controllo e numero esadecimale
10. Il ciclo `for` come while riscritto
11. Fibonacci con while e con for; l'operatore virgola

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 14/10)
- Raccolta di esercizi (word count in fondo alle esercitazioni) e scheda di laboratorio sono su Moodle, non riprodotte qui

---

## 1. Perché programmare bene

In apertura il prof ha mostrato un servizio del telegiornale su un attacco informatico al sistema di controllo dei frigoriferi di una catena di supermercati francese: temperature alzate in una notte, merce da buttare in centinaia di negozi, sospetti su hacker stranieri.

- Gli attacchi sfruttano **vulnerabilità, errori, disattenzioni** dei programmatori: tutto ciò che il programmatore non ha pensato. Solo una conoscenza profonda del dettaglio permette di prevenirli o limitarne i danni (sistemi totalmente sicuri probabilmente non esisteranno mai).
- L'**IA** genera codice su base statistica ("pappagalli stocastici"): per scrivere programmi corretti va controllata, ma per scrivere programmi che **attaccano** basta provare e vedere se fanno danni. Dà agli attaccanti strumenti potentissimi e automatici.
- Con l'**Internet of Things** gli oggetti in rete agiscono sul mondo reale: chi ne prende il controllo può fare danni concreti. Molto software di base è scritto in C.
- Anche chi non farà il programmatore dovrà saper discutere e controllare un progetto, o dirigere un team di sviluppo.

---

## 2. Forum e valutazione fra pari

Il prof invita a commentare le soluzioni dei compagni sul forum: esiste la metodologia della **peer evaluation** (gli studenti correggono gli esercizi l'uno dell'altro, e viene valutata anche la qualità delle correzioni). Guardare il lavoro altrui è istruttivo. Per allegare un programma al forum va usato un **allegato** (incollarlo nel testo HTML lo rovina).

---

## 3. Word count

Programma ispirato al comando `wc` di Linux/Unix: legge un testo da tastiera e conta **caratteri, righe e parole** fino alla fine dell'input.

**Algoritmo di primo livello.**

```
while (ci sono caratteri in input)
{
   aggiorna i contatori;
}
stampa i contatori;
```

Si sa già come diventerà la condizione in C (la lettura dentro il while della lezione 09), ma nell'algoritmo non ci si lega ancora al C. **Scomposizione:** i tre contatori sono tre sottoproblemi indipendenti, da sviluppare e provare uno alla volta, leggendo il testo una sola volta.

---

## 4. Fine dell'input: `EOF`

- Qui l'a capo non può fare da terminatore: un testo (una poesia) va a capo e l'a capo è un carattere come gli altri.
- Si termina con **Ctrl+D** (in alcuni contesti Ctrl+Z), che mette nel buffer il valore speciale **`EOF`** (*end of file*), scritto così, senza apici. Internamente vale $-1$: è il motivo per cui `getchar` restituisce un `int` e non un `char` (lezione 08).

```c
while ((carattere_letto = getchar()) != EOF)
```

Sono forme standard: lettura di un numero fino a `'\n'`, lettura di un testo fino a `EOF`. Si imparano e si riusano.

---

## 5. `getchar` e il buffer

I tasti premuti diventano codici ASCII in un **buffer** (es. `c i a o \n m o n d o`). Quando si preme Invio, quella parte diventa disponibile. Ogni chiamata a `getchar` prende il **primo** carattere rimasto, lo restituisce e lo **toglie** dal buffer: la chiamata successiva prende il seguente. Con la lettura nella condizione del while, **ogni valutazione della condizione consuma un carattere**.

Va bene anche scrivere la lettura prima del while e alla fine del corpo: non è obbligatorio usare tutti gli accorgimenti del C.

---

## 6. Contare caratteri e righe

- **Caratteri:** contatore a 0, incrementato a ogni giro (`contatore_caratteri++`). Per cose così vicine al C, d'ora in poi si può scrivere C già nell'algoritmo (solo in alcuni punti).
- Le dichiarazioni dei tre contatori e la loro inizializzazione si fanno subito, all'inizio del `main`.
- **Prova:** "testo di prova" + Invio + Ctrl+D dà **15** caratteri: 14 visibili (spazi compresi) più l'a capo.
- **Righe:** si contano gli **`'\n'`**: `if (carattere_letto == '\n') contatore_righe++;` (una sola istruzione: graffe omesse).
- Le righe vuote vengono contate correttamente (Invio ripetuti = righe vuote).
- Un testo standard (come un file di testo) termina con a capo seguito da EOF. Se si preme Ctrl+D senza a capo, l'ultima riga incompleta non viene contata, ed è giusto. In C la tastiera è un file d'ingresso: con i file sarà tutto uguale.

---

## 7. Contare le parole

**Tentativi.**

- Contare gli **spazi**: "testo di prova" dà 2 parole (l'ultima finisce con un a capo).
- Contare spazi **o** a capo: dà 3, ma con più spazi consecutivi le parole vengono contate in più: non c'è nessun vincolo che i separatori siano uno per parola.
- Guardare il carattere **precedente**: poco operativo, perché il computer vede un carattere alla volta e al primo giro un precedente non c'è.

**La soluzione: una variabile di stato.** Come ragionerebbe chi legge un carattere alla volta? Deve ricordare **cosa sta facendo**: sta scorrendo una parola già contata, oppure dei separatori in attesa della prossima parola? Serve un flag `in_parola`:

- all'inizio `in_parola` è **falso** (non si è ancora dentro una parola);
- se il carattere **non è un separatore** e `in_parola` è falso → inizia una nuova parola: si incrementa il contatore e `in_parola` diventa **vero**;
- se il carattere non è un separatore e si era già dentro la parola → **non si fa nulla** (la parola è già contata);
- se il carattere è un **separatore** → `in_parola` diventa falso (senza chiedersi se lo era già: va messo falso in ogni caso).

```c
if (!(carattere_letto == ' ' || carattere_letto == '\n'))
{
   if (!in_parola)
   {
      contatore_parole++;
      in_parola = VERO;
   }
}
else
{
   in_parola = FALSO;
}
```

- "Non è un separatore" è più facile da esprimere di "è una lettera" (anche i numeri fanno parte delle parole). Si considerano separatori solo spazio e `'\n'` (esisterebbero anche altri, come la tabulazione `'\t'`). Con De Morgan diventerebbe "diverso da spazio **e** diverso da a capo", ma con il not non serve.
- Il flag può essere un `int`, un `char` o un `unsigned char` (un intero di un byte senza segno basta per 0 e 1).
- **Regola ribadita:** l'algoritmo per le parole era sbagliato, quindi lo si **cancella e riprogetta**, poi lo si ritraduce. Mai mettere toppe direttamente sul C.

Prova finale: un testo su più righe con 6 parole dà 6.

---

## 8. `#define VERO` / `FALSO` e valori logici

```c
#define FALSO 0
#define VERO 1
```

Il preprocessore sostituisce `FALSO` con 0 e `VERO` con 1: `in_parola = FALSO;` si legge meglio (si spiega anche "alla nonna").

**Usare il valore logico direttamente.** `in_parola` contiene già un valore logico, quindi:

- `if (!in_parola)` equivale a `if (in_parola == FALSO)`;
- `if (in_parola)` equivale a `if (in_parola == VERO)`.

Si legge quasi in italiano: "se non ero dentro una parola, conta". Il prof lo ha mostrato con le tabelle della verità: le due forme hanno gli stessi valori in tutti i casi. All'inizio va bene anche `== FALSO`, ma con le funzioni che restituiscono valori logici si scriverà `if (funzione(...))` senza confronti.

---

## 9. Esercizi per il laboratorio

Nella scheda di laboratorio (si possono anticipare):

- **Input con controllo dei dati:** rifiutare un valore fuori dall'intervallo richiesto e richiederlo finché non è corretto (come S3, che non accetta voti oltre il 30 e lode o sotto l'1).
- **Lettura di un numero esadecimale:** modificare l'algoritmo di lettura (base 16, cifre da 0 a 9 e da A a F).

Il giorno dopo: installazione del compilatore.

---

## 10. Il ciclo `for`

Un while tipico ha **inizializzazione** (A), **condizione** (B), corpo e **aggiornamento** (C):

```c
contatore = 0;              /* A */
while (contatore < n)       /* B */
{
   ...istruzioni...
   contatore++;             /* C */
}
```

In C il `for` è **esattamente lo stesso while, scritto diversamente**:

```c
for (contatore = 0; contatore < n; contatore++)
{
   ...istruzioni...
}
```

Si usa spesso con i contatori, ma non solo: con le stringhe sarà comodo per cicli con sentinella che non hanno nulla a che fare con un conteggio.

---

## 11. Fibonacci con while e con for; l'operatore virgola

Partendo da una soluzione postata da uno studente sul forum (ripulita dall'HTML):

- $F_0 = 0$, $F_1 = 1$: con un indice $i$, se $i \le 1$ allora $F = i$; altrimenti $F = F_1 + F_2$ (i due precedenti), poi i valori "scorrono": $F_2 \leftarrow F_1$, $F_1 \leftarrow F$.
- Il ciclo va da $i = 0$ con `i <= n`, perché si vuole stampare anche l'elemento di indice $n$. Prove: $F_5 = 5$, $F_{10} = 55$.
- Il prof sposta l'inizializzazione di $i$ prima del while (stile) e aggiunge spazi per la leggibilità, cosa che raccomanda a tutti.

**Versione con for.** Per semplificare si partono già calcolati i primi due termini e si inizia da $i = 2$. Ma l'inizializzazione e l'aggiornamento richiedono **più istruzioni**, e nel `for` il primo `;` chiude già la parte A.

**L'operatore virgola** (definito dal prof "uno sporco trucco"): unisce più espressioni in una sola, valutate **da sinistra a destra**. Siccome le assegnazioni sono espressioni, si possono mettere più assegnazioni nelle parti A e C:

```c
for (f1 = 1, f2 = 0, i = 2, f = f1; i <= n; f = f1 + f2, f2 = f1, f1 = f, i++)
{
   ...stampa...
}
```

(Ricostruzione dalla lavagna, da verificare provandola.) È lo stesso codice del while, solo spostato; il compilatore ignora a capo e spazi, quindi non cambia nulla. Il prof lascia da provare se la versione con for funziona.

Dalla lezione successiva: lo `switch` e il compilatore.

---

## Esercizi proposti dal prof (da fare)

- Rifare da zero il word count, in particolare il conteggio delle parole con il flag e l'uso del valore logico nelle condizioni.
- Dalla scheda di laboratorio: lettura di numeri con controllo dei dati d'ingresso (richiesta ripetuta finché il valore è nell'intervallo) e lettura di un numero esadecimale.
- Provare la versione di Fibonacci con il `for` e l'operatore virgola e verificare che dia gli stessi risultati della versione con while.
- Riguardare la lezione: servirà quella successiva.
