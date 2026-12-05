# 06 LEZ UNIVERSITA' – Esercizi sugli algoritmi: conteggio dei voti con sentinella, errori tipici, stile di programmazione, massimo di una sequenza e variabili flag

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 07/10/2026, videolezione ore 10:32 (1 h 50 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Presentazione del team di Formula Student dell'ateneo
2. Il dilemma dell'auto a guida autonoma come spunto per un algoritmo
3. Esercizio: contare i voti sì/no in una sequenza con sentinella
4. Errori tipici nelle soluzioni degli studenti
5. Stile di programmazione del corso (graffe e indentazione)
6. Riepilogo: come partire senza bloccarsi
7. Robustezza e if annidati
8. Massimo di una sequenza di lunghezza nota
9. Variabili flag (segnalatori)

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 07/10)
- Le soluzioni proposte dagli studenti sono sul forum didattico di Moodle, non riprodotte qui

---

## 1. Formula Student

Due studenti del team universitario di Formula Student (auto elettrica monoposto progettata e costruita dagli studenti) hanno presentato le gare (prove statiche e dinamiche), i reparti (elettronica, powertrain, software e firmware, guida autonoma, costi) e la ricerca di nuovi membri di qualsiasi anno. Il prof sottolinea che sono progetti multidisciplinari: servono anche il software e la parte gestionale.

---

## 2. Il dilemma della guida autonoma

Ripreso dalla pausa del giorno prima: un'auto che non può frenare deve scegliere se deviare o no, in diverse situazioni (votazione per alzata di mano in aula, con risultati diversi a seconda dei casi). Spunto per l'esercizio: un'azienda decide chiedendo il parere a tutti i dipendenti, che votano uno alla volta.

---

## 3. Esercizio: contare i voti

**Specifiche.** Leggere una sequenza di voti, ciascuno "sì" o "no", terminata da un voto speciale "fine". Alla fine stampare **quanti** sì e **quanti** no (due contatori, non una copia dei voti). Non si sa prima quanti dipendenti voteranno.

**Soluzione costruita in aula.**

```
cont_si <- 0;
cont_no <- 0;
leggi voto;
while (voto != fine)
{
   if (voto è sì)
   {
      cont_si <- cont_si + 1;
   }
   else
   {
      cont_no <- cont_no + 1;
   }
   leggi voto;
}
stampa cont_si;
stampa cont_no;
```

- La struttura di controllo è quella **standard della sequenza con sentinella**: si ricopia "dagli appunti di due pagine prima". Lavorare per gradi (prima il controllo, poi il corpo) serve proprio a riusarla.
- L'ordine delle due inizializzazioni dei contatori è indifferente perché non dipendono l'una dall'altra (se $y$ venisse inizializzata con $x$, invece, $x$ andrebbe inizializzata prima).

---

## 4. Errori tipici (dalle soluzioni postate)

- **Usare `=` per assegnare.** Per ora si usa la freccia $\leftarrow$ ("metti nella scatola"): assegnare e confrontare sono cose diverse e il C le scrive diversamente (lo si vedrà).
- **Anticipare il C** (`printf`, `==`, dichiarazioni di variabili): chi ha già programmato deve fare "un bel reset" e usare solo ciò che è stato spiegato, per non cadere nel "lato oscuro del C".
- **`{ ... } while (condizione)` in fondo senza `do`:** non è un costrutto strutturato. Il while sta all'inizio, oppure è un do-while.
- **Il primo "bug" del corso.** Con "se sì incrementa i sì, altrimenti incrementa i no" dentro un **do-while**, anche "fine" viene contato come un no (traccia con sì, sì, no, fine: risultato 2 e 2). Il programma fa esattamente ciò che c'è scritto: "altrimenti" vuol dire "non sì", non "no". Con il while e la lettura prima del ciclo il problema non c'è.
- **`else if`:** per ora non si usa. Non è un costrutto a sé, ma un if dentro il ramo else (con le graffe omesse): lo si capirà quando si vedrà il C.
- **Leggere prima quanti sono i votanti:** è fuori dalle specifiche (qualcuno è alla macchinetta del caffè, qualcuno arriva in ritardo). Non si "bara" con le specifiche.
- **Dimenticare la lettura:** "valore inserito" non si riempie da solo, serve un'istruzione esplicita di input.
- **If al posto di while:** si somigliano ma non sono intercambiabili. If = decidere una volta; while = ripetere finché la condizione è vera.
- **`if ... else (condizione)`:** l'else non ha condizione; il compilatore lo rifiuterebbe.

Perché preferire il while con doppia lettura al do-while: in C si potrà fare lettura e controllo direttamente nella condizione del while, senza riscrivere l'algoritmo.

---

## 5. Stile di programmazione del corso

Come in un'azienda con il suo **manuale di stile** (qui "FPSDA srl"), il corso impone un formato:

```
struttura di controllo
{
   istruzioni (3 spazi a destra)
}
```

- La graffa aperta va **a capo**, allineata con quella chiusa. La forma con la graffa aperta in fondo alla riga è **deprecata** nel corso: era nata per risparmiare carta nelle stampe.
- Per il compilatore non cambia nulla, ma per la leggibilità sì. Esempio in aula: con la graffa a fine riga uno studente ha dimenticato una graffa chiusa; con le graffe allineate l'errore sarebbe stato evidente.
- Il prof ringrazia chi manda soluzioni sbagliate: fino al giorno dell'esame sbagliare è utile, anzi doveroso.

---

## 6. Riepilogo: come partire senza bloccarsi

1. **Operazione da ripetere:** cosa farei a mano? Chiedo il voto a ogni persona e faccio una crocetta nella colonna sì o no, finché l'usciere dice che non c'è più nessuno ("fine").
2. Scrivo **while**: `while (...) { ... }` (passo zero).
3. **Condizione:** `voto != fine`.
4. **Inizializzazione e aggiornamento** tipici della sequenza con terminatore: leggi prima del ciclo, leggi alla fine del corpo.
5. **Corpo:** contare = sommare 1 a un contatore; i due contatori partono da 0 (elemento neutro, e nessuno ha ancora votato). "Aggiorna i contatori" si raffina in un if-else.
6. Alla fine stampa i risultati.

---

## 7. Robustezza e if annidati

- Il programma funziona perché si assume che i dati siano corretti (solo sì, no, fine). Con un "forse" verrebbe contato come no.
- Versione più robusta: controllare esplicitamente anche "no" prima di incrementare (con un secondo if dopo il primo, oppure annidato). L'annidamento fa un controllo in meno ed è un po' più efficiente, ma qui l'efficienza non conta e la forma esplicita è anche più chiara.
- "Leggi sequenza" non è un'istruzione elementare: il calcolatore lavora un dato alla volta, quindi una sequenza richiede sempre un ciclo.

---

## 8. Massimo di una sequenza di lunghezza nota

**Struttura di controllo** (la "sorella" di quella con sentinella):

```
leggi lunghezza;
cnt <- 0;
while (cnt < lunghezza)
{
   ... 
   cnt <- cnt + 1;
}
```

**Perché `cnt < lunghezza`.** Il contatore dice quante volte ho già eseguito: parte da 0; dopo $n - 1$ giri vale $n - 1 < n$ e ne manca uno; dopo $n$ giri vale $n$ e si esce. Abitua anche a **contare da zero**, fondamentale in C.

**Proposte discusse.**

- Inizializzare `numero` a 0 e poi leggerlo subito: **inutile**, crea solo confusione. Una variabile va inizializzata prima di **leggerne** il valore, non prima di scriverci.
- `else valore <- valore`: non serve a nulla (la scatola contiene già quel valore).
- **Massimo inizializzato a 0:** con la sequenza $-7, -4, -12$ il risultato è 0, che non è nella sequenza. Sbagliato se i numeri possono essere tutti negativi.
- **Massimo inizializzato con il primo numero letto** prima del ciclo: buona idea, ma il contatore deve restare coerente con il numero di valori **già letti**. Così com'era, il ciclo cercava di leggere un quarto numero. Correzione: dopo la prima lettura contatore $\leftarrow$ contatore $+ 1$, oppure inizializzarlo direttamente a 1.
- **"Se il contatore è 0, il massimo è il numero letto":** funziona e porta all'idea generale dei flag.

---

## 9. Variabili flag

**L'idea.** L'algoritmo non "ricorda" da solo in che situazione si trova: lo stato va scritto esplicitamente in una variabile, una **flag** (bandierina). Qui lo stato è "il massimo ha già un valore?".

```
massimo_inizializzato <- falso;
... dentro il ciclo, dopo aver letto valore:
if (massimo_inizializzato è falso)
{
   massimo_corrente <- valore;
   massimo_inizializzato <- vero;
}
else
{
   if (valore > massimo_corrente)
   {
      massimo_corrente <- valore;
   }
}
```

**A cosa serve.**

- Con sequenza vuota si può stampare che non c'è un massimo.
- Soprattutto quando si cerca un massimo o un minimo solo fra **alcuni** elementi: esempio di una gara podistica con classifica assoluta, dove si cerca il tempo minimo di ogni categoria. Se nessun "junior" si è iscritto, il contatore non dice nulla (di dati ce ne sono tanti): serve una flag che dica se è stato trovato almeno un valore valido.

---

## Esercizi proposti dal prof (da fare)

- Rifare l'algoritmo del conteggio dei voti seguendo il procedimento passo passo.
- Scrivere l'algoritmo del massimo di una sequenza di lunghezza nota (con inizializzazione corretta del massimo).
- Per la lezione successiva: modificare l'algoritmo per trovare il **massimo dei soli numeri pari** inseriti (versione semplificata del problema della classifica per categorie).
