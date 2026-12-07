# 20 LEZ UNIVERSITA' – Istruzioni per la prova intermedia, laboratorio 3 (istogramma normalizzato e istogramma delle lettere, redirezione dell'input), truffa dei codici SMS, complessità degli algoritmi, selection sort e bubble sort

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 16/11/2026, videolezione ore 10:37 (1 h 49 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Come si svolge la prima prova intermedia
2. Laboratorio 3: istogramma verticale normalizzato (fattore di scala)
3. Istogramma delle lettere di un testo
4. Altri esercizi del laboratorio 3 (scorrimento circolare, resto in monete)
5. Redirezione dell'input: la Divina Commedia come input
6. Domande: funzioni void, che cos'è un vettore
7. Pausa culturale: la truffa dei codici SMS dell'autenticazione a due fattori
8. Complessità degli algoritmi: dimensione, caso peggiore/migliore/medio, notazione O
9. Esempio: la torre di Hanoi è esponenziale
10. Selection sort
11. Bubble sort

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 16/11)
- Testo del laboratorio 3 (lab03 sui vettori) e file della Divina Commedia su Moodle, non riprodotti qui

---

## 1. La prima prova intermedia (17/11)

- Appello alle **14:30**: si aspetta fuori, chiamata in ordine alfabetico, posto assegnato.
- Al posto si tengono solo **due penne** e un documento: la tessera universitaria ufficiale (anche sull'app) oppure un documento fisico con foto. Tutto il resto (telefono compreso) resta nello zaino, lontano.
- **70 minuti, 14 domande** (circa 5 minuti a domanda). Programma: tutto fino ai primi vettori.
- Foglio letto in automatico (quasi 240 iscritti): a destra una colonna di **pallini da annerire bene a penna**, niente crocette. I pallini **non si possono correggere**: si ragiona e si scribacchia a sinistra, accanto al testo, e si annerisce solo quando si è sicuri.
- Una sola risposta corretta, salvo indicazione esplicita.
- Punteggio: risposta giusta $+\frac{30}{14}$; risposta sbagliata una penalità proporzionale, $-\frac{30}{14}\cdot\frac{1}{k-1}$ con $k$ risposte possibili (trascrizione incerta sul fattore esatto), così che rispondere a caso non renda in media.
- La prova serve soprattutto a capire se si è in pari e se il metodo di studio funziona.

---

## 2. Istogramma verticale normalizzato

Le esercitazioni ora non sono più sincrone con il laboratorio: si caricano in WPL. Il **lab03** parte dall'istogramma verticale (già fatto a lezione: va rifatto da zero).

**L'idea del fattore di scala.** Nella prima versione ogni riga valeva un'unità. Con valori fino a 1000 servirebbero 1000 righe: si calcola invece di quanto scende la quota a ogni riga.

$$\text{fattore di scala} = \frac{\text{valore massimo}}{\text{ALTEZZA\_MASSIMA}}$$

**Con i numeri.** Massimo 1000, altezza 20 → ogni riga vale 50. Massimo 732 → ogni riga vale 36,6: per questo il fattore è un **`double`** (la divisione intera introdurrebbe un errore che si accumula; con il `double` l'errore si distribuisce).

```c
fattore_di_scala = v[indice_del_massimo] / (double) ALTEZZA_MASSIMA;
/* ... nel ciclo, a fine riga: */
quota_corrente -= fattore_di_scala;   /* quota_corrente ora è double */
```

- Il cast a `double` serve perché sia il vettore sia l'altezza sono interi.
- Se il massimo è $\le 20$ il disegno non cambia (fattore 1); se è maggiore viene "schiacciato" entro 20 righe.
- Prova: 30 valori uguali → colonna alta 20. Con 30 valori di un tipo e 10 di un altro → 20 e circa 6–7 asterischi: c'è sempre un **arrotondamento** dovuto alle 20 righe (valori vicini possono sembrare uguali).
- Compilazione: vanno messe tutte le librerie (`vetlib.c`, `utility.c`, `figurelib.c`), anche quella della linea orizzontale che qui non si usa: le librerie si richiamano a vicenda e il compilatore deve trovare tutto il codice citato.

---

## 3. Istogramma delle lettere di un testo

Stesso problema, ma i contatori contano **quante volte compare ogni lettera** in un testo.

**A cosa serve:** con un testo abbastanza lungo dà la distribuzione statistica delle lettere di una lingua. Applicazioni: disposizione dei tasti sulle tastiere, **compressione** (meno bit ai simboli più frequenti), **criptoanalisi** dei codici a sostituzione semplici (i simboli più frequenti corrispondono probabilmente alle lettere più frequenti).

**Quanti contatori?** Si contano solo le minuscole (le maiuscole si convertono). La risposta "da programmatori" non è un numero ma un'espressione simbolica:

$$\texttt{'z'} - \texttt{'a'} + 1$$

perché le minuscole sono contigue nella tabella ASCII ed estremi inclusi. È una costante intera (i codici ASCII sono interi).

**Lettura del testo:** non si chiede la lunghezza, si legge fino a **EOF** come nel word count.

```c
inizializza_vettore(contatori, dim, 0);
while ((carattere_letto = getchar()) != EOF)
{
   carattere_letto = tolower(carattere_letto);
   if (carattere_letto >= 'a' && carattere_letto <= 'z')
      contatori[carattere_letto - 'a']++;
}
```

- `tolower` (con `#include <ctype.h>`; esiste anche `toupper`) trasforma una maiuscola in minuscola e lascia invariati gli altri caratteri.
- I caratteri che non sono lettere (spazi, punteggiatura, accentate) si **ignorano** senza messaggi di errore.
- **Offset:** l'indice è `carattere_letto - 'a'`, così 'a' → 0, 'b' → 1, …

**Stampa:** massimo in sottovettore, fattore di scala e algoritmo restano **identici** (modularità). Cambiano solo:

- le etichette, che sono lettere: `printf("%c", i + 'a');` (`%c` stampa il simbolo di un codice ASCII);
- le colonne, larghe **una** sola posizione (`"*"` o `" "`), perché le etichette sono di un carattere.

In alternativa si può far variare direttamente il codice: `for (codice_ascii = 'a'; codice_ascii <= 'z'; codice_ascii++) printf("%c", codice_ascii);` (con un nome di variabile più leggibile di `i`, che fa pensare a un indice).

---

## 4. Altri esercizi del laboratorio 3

- **Ricerca in un vettore:** aspettare la spiegazione degli algoritmi di ricerca.
- **Scorrimento circolare:** spostare tutti gli elementi di una posizione. È insidioso: se si copia il 7 al posto del 3, il 3 è perso (e la `swap` non è la soluzione). **Suggerimento:** lavorare **al contrario**, partendo dal fondo, salvando in una variabile temporanea l'elemento che "esce" e rimettendolo alla fine nella posizione rimasta libera.
- **Resto in monete:** ha già la complessità di un tema d'esame. È il calcolo del resto di una macchinetta del caffè (con 3 € per 2,40 € non dà solo monete da 10 centesimi, ma per esempio 50 + 10). Usa un vettore legato ai valori delle monete; se ne parlerà.

Su una domanda: una versione con una funzione `max_array` va bene, ma è meno generale di `massimo_in_sottovettore`, che servirà presto.

---

## 5. Redirezione dell'input

Per provare l'istogramma su un testo lungo (su Moodle c'è la **Divina Commedia** in `.txt`) non lo si scrive a mano: si usa la **redirezione dell'input** della linea di comando.

```
wordcount < divinacommedia.txt
```

- Il segno `<` dice al programma di usare il file **come se fosse la tastiera**. L'EOF che a mano si dà con Ctrl-D si trova alla fine del file: il programma funziona identico.
- Allo stesso modo: `istogramma_verticale_testo_normalizzato < divinacommedia.txt`.
- Esiste anche la redirezione dell'output.
- La distribuzione delle **lunghezze** delle parole richiederebbe un programma diverso (riconoscere le parole come nel word count e contarne le lunghezze).

---

## 6. Domande

- **Le funzioni void passano tutto by reference?** Più o meno: sono void le funzioni che fanno output, oppure quelle che modificano i dati passati by reference e quindi non devono restituire nulla.
- **Che cos'è un vettore?** Un **insieme ordinato di variabili** dello stesso tipo, di nome `v[0]`, `v[1]`, …: il compilatore le crea ma non ci mette niente dentro, come per una variabile qualsiasi. Il contenuto lo decide il programma.

---

## 7. Pausa culturale: la truffa dei codici SMS

- **Autenticazione a più fattori:** oltre a username e password serve un secondo dispositivo (notifica o codice SMS sul telefono). Arriverà anche a Udine per le nuove norme di cybersicurezza.
- Il prof ha ricevuto la telefonata di un **bot con intelligenza artificiale** che, fingendosi un corriere Amazon, confermava il suo indirizzo e poi chiedeva di leggere a voce un codice SMS "per confermare la consegna".
- In realtà il truffatore stava facendo il login su un account della vittima: il codice arriva dal servizio vero, e chi lo comunica autentica l'attaccante, che può cambiare le password e usare l'account per altri attacchi.
- Regole: i codici SMS **non si comunicano mai a nessuno**, si inseriscono solo nella pagina di login che si sta usando; i servizi veri non li chiedono mai a voce. Se è successo: controllare subito tutti gli account e cambiare le password. Essere "paranoici" e avvisare familiari e amici.

---

## 8. Complessità degli algoritmi

Finora si sono usati "problemi giocattolo" con pochi dati; con grandi quantità di dati conta la **complessità**: quanto un algoritmo è adatto a crescere.

- **Problema** (es. ordinare un vettore) e **istanza** (quel vettore specifico); la **dimensione** è il numero di dati $n$.
- Si contano le **operazioni elementari chiave** (leggere, confrontare, scambiare, scrivere un dato), indipendenti dal linguaggio e dall'architettura: un computer tre volte più veloce cambia solo una costante. Interessa il comportamento **asintotico**, per $n \to \infty$.
- $N_A(I)$ = numero di operazioni dell'algoritmo $A$ sull'istanza $I$. Conta anche la **probabilità** $P(I)$ che un'istanza si presenti.
  - **caso peggiore:** $\max_I N_A(I)$
  - **caso migliore:** $\min_I N_A(I)$
  - **caso medio:** $\sum_I N_A(I)\,P(I)$
- Il caso peggiore è quello che dà garanzie: un sistema che funziona "quasi sempre" può bloccarsi proprio nel caso peggiore (esempio: il blocco mondiale della posta Microsoft, con server che si sovraccaricano a catena). Se però le istanze pesanti sono rarissime e si possono prevenire, un algoritmo con buon caso medio può convenire.
- **Complessità di un problema:** il caso peggiore del **miglior algoritmo conosciuto**. Si scrive $O(g(n))$: il numero di operazioni cresce al più come $k \cdot g(n)$ (limite superiore).

**Con i numeri:**

| $g(n)$ | $n = 10$ | $n = 1000$ |
|---|---|---|
| $n$ (lineare) | 10 | 1000 |
| $n^2$ (quadratica) | 100 | 1 000 000 |
| $2^n$ (esponenziale) | 1024 | circa $10^{300}$ |

$O(1)$ (costante) è il caso ideale ma rarissimo; $O(\log_2 n)$ cresce pochissimo; $O(n)$ va bene; con gli esponenti la crescita diventa ingestibile.

---

## 9. La torre di Hanoi è esponenziale

Spostare una torre di $n$ dischi = due spostamenti di una torre di $n-1$ più una mossa:

- $n=2$: 3 mosse; $n=3$: 7; $n=4$: 15; in generale $2^n - 1$ mosse, **sempre** (non ci sono configurazioni favorevoli).
- A una mossa al secondo: $n=5$ → 31 s; $n=10$ → circa 17 min; $n=15$ → circa 9 ore; $n=20$ → circa 12 giorni; $n=64$ → circa 585 miliardi di anni. (La leggenda dei monaci e della fine del mondo fu inventata per vendere il gioco.)

Prima di inventare algoritmi nuovi si studiano quelli **classici** per i problemi classici: per i vettori, **ordinamento e ricerca**.

---

## 10. Selection sort

**L'idea** (ordinamento decrescente, come i punteggi di una gara): si cerca il massimo del sottovettore che parte dall'elemento corrente e lo si scambia con l'elemento corrente; quella posizione è ormai sistemata e si ripete sul resto.

**Con i numeri:** 3, 12, 4, 2, 3, 9, 10 (esempio della lavagna, trascrizione incerta sull'ordine iniziale) → si porta il 12 in testa → poi il 10 al secondo posto → poi il 9 al terzo… finché il sottovettore rimasto ha un solo elemento.

- **Trucco:** il massimo si cerca nel sottovettore che **comprende** l'elemento corrente; se il massimo è già lì, si scambia l'elemento con se stesso. La `swap` funziona anche così (riscrive lo stesso valore) e si evita un caso particolare.
- L'**indice** restituito da `massimo_in_sottovettore` è proprio ciò che serve per fare lo scambio.

```
parti dal primo elemento
while (indice corrente < indice dell'ultimo elemento)   /* sottovettore di almeno 2 elementi */
{
   cerca l'indice del minimo nel sottovettore [corrente, ultimo]
   scambia l'elemento all'indice del minimo con l'elemento corrente
   passa all'elemento successivo
}
```

(Questa versione con il **minimo** ordina in senso crescente.)

**Complessità:** il ciclo esterno gira circa $n$ volte; la ricerca del minimo visita $n-i$ elementi. In totale circa

$$\frac{n^2}{2} - \frac{n}{2}$$

iterazioni: per $n \to \infty$ conta solo il termine $n^2$, quindi $O(n^2)$.

---

## 11. Bubble sort

- Si scorre il vettore confrontando gli elementi **a due a due** e scambiandoli se non sono in ordine (5 e 3 → si scambiano): a ogni passata gli elementi "leggeri" salgono come bolle.
- Versione decente: si conta il **numero di scambi** di ogni passata; se resta 0, il vettore è ordinato e ci si ferma.
- Caso migliore (vettore già ordinato): una passata, $O(n)$. Caso peggiore: $n$ passate da $n$ confronti, $O(n^2)$. Complessità: $O(n^2)$.

---

## Esercizi proposti dal prof (da fare)

- Lab03: rifare da zero l'istogramma verticale; completare l'**istogramma verticale normalizzato**; scrivere l'**istogramma verticale delle lettere** di un testo e provarlo sulla Divina Commedia con la redirezione dell'input.
- Lab03: scorrimento circolare di un vettore (partire dal fondo); guardare il resto in monete. Aspettare la spiegazione per la ricerca in un vettore.
- Scrivere in `vetlib.c` la funzione `minimo_in_sottovettore` (partendo da `massimo_in_sottovettore`) e due funzioni di ordinamento con il **selection sort**: crescente (con il minimo) e decrescente (con il massimo).
- Scrivere in `vetlib.c` anche il **bubble sort** con il conteggio degli scambi.
