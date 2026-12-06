# 12 LEZ UNIVERSITA' – Lezione di esercizi: un errore tipico sul primo e secondo massimo, int o double, primo e secondo massimo (versione semplice e con i flag), valori logici in C, debug con le printf, presentazione del laboratorio 1

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 19/10/2026, videolezione ore 10:38 (1 h 38 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Programma della settimana e laboratorio
2. Analisi di un esercizio postato sul forum: primo e secondo massimo sbagliato
3. `float`, `double` e `int`: quale usare
4. Primo e secondo massimo con almeno due numeri
5. Primo e secondo massimo dei soli multipli di 5, con i flag
6. Valori logici in C: perché evitare `== VERO`
7. Risposte sparse: a cosa servono i flag, divisibilità, `%g`, word count, buffer
8. Radice quadrata con il metodo di Newton (indicazioni)
9. Presentazione del laboratorio 1: linea di comando, compilatore, errori, printf di debug

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 19/10)
- Scheda del laboratorio Lab01 e file di prova sono su Moodle/SharePoint, non riprodotti qui

---

## 1. Programma della settimana

- Lezione dedicata agli **esercizi**: è il momento di consolidare strutture di controllo e traduzione in C, perché il passo successivo sono le **funzioni**, che servono a scomporre problemi complessi in sottoproblemi (ognuno con il suo algoritmo). Dubbi e difficoltà vanno tirati fuori questa settimana.
- Martedì: laboratorio nelle aule A030-A031 (seminterrato, accesso dal cortile interno lato segreteria studenti). Primo turno cognomi da **Lu** a **Z**, secondo da **A** a **Lo**; la volta successiva si invertono. Servono le credenziali di Ateneo.
- Mercoledì niente lezione; giovedì lezione ed esercizi.
- Le domande si possono fare anche con un sistema anonimo sperimentato quest'anno.

---

## 2. Un errore tipico: primo e secondo massimo

Una soluzione postata sul forum leggeva il primo valore in `max1`, poi nel ciclo:

```c
if (valore > max1)
{
   max2 = max1;
   max1 = valore;
}
else if (valore > max2)
   max2 = valore;
```

**Cosa c'è di sbagliato.**

1. Al primo valore non più grande di `max1`, lo si confronta con `max2`, che **non è mai stato inizializzato**: contiene un valore casuale (quello rimasto in memoria). Spesso vale 0, e allora con soli numeri positivi il programma **sembra** funzionare: testare con casi diversi.
2. Il **contatore non viene mai incrementato**: il ciclo non finisce.

**La lezione.** Entrambi gli errori sarebbero emersi:

- scrivendo prima l'**algoritmo** invece di partire dal C (ci si concentra sul problema, non su `scanf`);
- facendo la **traccia della computazione**: con la sequenza 10, 7, 3, 12, al secondo giro bisogna confrontare 7 con `max2` e nella colonna di `max2` non c'è nulla; al giro dopo il contatore vale ancora 1, cosa impossibile.

---

## 3. `float`, `double` o `int`?

- `float` non si usa praticamente più (lo si trova negli esempi vecchi): il tipo standard per i reali è **`double`**.
- Intero o reale **dipende dalle specifiche**: contatori, persone, punteggi interi, fattoriale, Fibonacci sono interi; se il testo parla di numeri reali, `double`.
- Codici di formato: `%d` per gli `int`, **`%lf`** per i `double` (ricordarlo come "long float": `%d` era già preso), sia in `scanf` che in `printf`.

---

## 4. Primo e secondo massimo (almeno due numeri)

Versione facile: le specifiche garantiscono una sequenza lunga almeno 2, quindi si possono leggere subito due valori.

```
leggi la lunghezza n (>= 2)
leggi il primo valore, leggi il secondo valore
assegna a primo e secondo massimo i valori corretti
contatore = 2
while (contatore < n)
{
   leggi il nuovo valore
   aggiorna primo e secondo massimo
   contatore++
}
stampa il risultato
```

- Il contatore parte da 2 perché conta i valori **già letti**.
- La struttura del ciclo è quella solita, sicuramente corretta; i due passi generici si dettagliano **top-down**.

**Valori iniziali:** se il primo valore è maggiore del secondo, primo massimo = primo valore e secondo massimo = secondo valore; altrimenti il contrario.

**Ambiguità delle specifiche:** con 10, 10, 5 il secondo massimo è 10 o 5? Si sceglie di contare le **istanze**, come in un podio: due atleti a pari merito con 10 occupano primo e secondo posto. Con l'altra scelta l'algoritmo cambierebbe.

**Aggiornamento:**

```
if (valore > primo_massimo)
{
   secondo_massimo ← primo_massimo      (il vecchio primo scala al secondo posto)
   primo_massimo ← valore
}
else if (valore > secondo_massimo)
   secondo_massimo ← valore
```

Con 10, 7, 5, 12: all'inizio 10 e 7; il 5 non tocca nulla; il 12 diventa primo, il 10 scala a secondo, il 7 esce. Tutto è ormai quasi C (le frecce diventano `=`).

---

## 5. Con un filtro: solo i multipli di 5, con i flag

Per generalizzare: primo e secondo massimo **dei soli numeri divisibili per 5** (come la classifica di una sola categoria). Ora non si possono inizializzare i massimi con i primi due valori, perché potrebbero non andare bene, e cicli di lettura dedicati "finché non trovo un valore buono" complicherebbero tutto (il valore potrebbe non esserci mai).

**Soluzione: due flag**, `primo_massimo_inizializzato` e `secondo_massimo_inizializzato`, entrambi falsi all'inizio; il contatore parte da 0 e **ogni valore** viene gestito dentro il ciclo, senza casi speciali.

```
if (valore divisibile per 5)
{
   if (primo massimo non inizializzato)
   {
      primo_massimo ← valore
      primo_massimo_inizializzato ← VERO
   }
   else   /* il primo massimo era inizializzato */
   {
      if (valore > primo_massimo)
      {
         secondo_massimo ← primo_massimo
         secondo_massimo_inizializzato ← VERO
         primo_massimo ← valore
      }
      else if (secondo massimo inizializzato)
      {
         if (valore > secondo_massimo)
            secondo_massimo ← valore
      }
      else   /* primo secondo valore buono */
      {
         secondo_massimo ← valore
         secondo_massimo_inizializzato ← VERO
      }
   }
}
```

- Quando il primo massimo scala, non importa se il secondo era già inizializzato: viene sovrascritto e il flag messo a vero senza chiederselo.
- Quando il secondo massimo è inizializzato e il valore non lo supera, il valore si butta: l'`else` non serve.
- Modificare l'**algoritmo** (e non il C) per le nuove specifiche è molto più semplice, perché si lavora a un livello più alto.
- Nei rami `else` conviene scrivere un **commento** che ricordi cosa significano.
- **Divisibilità per 5:** `valore % 5 == 0` (`%` dà il resto della divisione intera).

---

## 6. Valori logici in C

- Con `#define FALSO 0` e `#define VERO 1`, "primo massimo non inizializzato" diventa `if (!primo_massimo_inizializzato)`, quasi come in inglese. All'inizio il flag vale 0, `!0` è vero e si entra nel ramo; dopo vale 1, `!1` è falso e si va nell'else.
- `== FALSO` non dà problemi (il falso è solo 0). **`== VERO` è rischioso:** in C vero è *qualsiasi valore diverso da 0*. Una funzione può restituire 25 per dire vero (per esempio confrontando due numeri con una sottrazione: differenza 0 = uguali, diversa da 0 = diversi), e `25 == 1` è falso.
- I flag si dichiarano di un tipo intero (`int`, `char`, `unsigned char`): i valori logici in C sono sempre interi.
- Per ora `#define VERO`/`FALSO` aiuta la leggibilità; con le funzioni si scriverà `return 0` per falso e un valore diverso da 0 per vero.

---

## 7. Risposte sparse

- **A cosa servono i flag.** Il computer fa una sola cosa alla volta: non può guardare un valore e intanto "ricordarsi" in che stato si trova. Lo stato va scritto in una variabile (un "cassetto"), che si riapre negli `if` quando bisogna decidere.
- **`n % 5` usato come condizione?** Meglio `n % 5 == 0` o `n % 5 != 0`: il resto è un risultato aritmetico, non un valore logico; scriverlo esplicitamente rende chiaro il significato. I flag sono sempre solo vero o falso (algebra di Boole).
- **`%g`:** formato che sceglie da solo tra notazione decimale ed esponenziale a seconda della grandezza del numero. Per dettagli di questo tipo: **manuale** e **microprogrammi di prova**, abituarsi a sperimentare.
- **Valore più vicino:** stessa struttura, con flag per i valori non ancora inizializzati (anche per il caso di due valori equidistanti, uno sopra e uno sotto).
- **Word count:** ripasso del flag "dentro una parola" (lezione 10). Per capire a fondo un algoritmo si può riempire il ciclo di **printf**: carattere letto, valore del flag, ramo dell'if in cui si è entrati.
- **Buffer della tastiera:** dopo un numero letto con `%d` resta il `'\n'`; per ripulire si usa `while (getchar() != '\n');` (lezione 11). Con i file il problema sarà più raro, ma il `'\n'` in fondo alle righe ricomparirà.

---

## 8. Radice quadrata con il metodo di Newton

Si parte dal testo dell'esercizio (lo pseudocodice è quasi già C). Indicazioni per la traduzione:

- il valore assoluto in C è la funzione `abs`: la condizione diventa del tipo `abs(n1 - n2) > epsilon` (nota negli appunti, non detta a lezione: nella libreria standard `abs` lavora sugli interi, per i `double` c'è `fabs` di `math.h`; verificare sul manuale);
- `epsilon` (la precisione voluta) si legge da tastiera o si definisce come costante;
- `n1` e `n2` devono essere `double`.

Il prof invita a postare la traduzione su Moodle per discuterla.

---

## 9. Presentazione del laboratorio 1

**Parte 1: linea di comando** (vale per Windows, Mac e Linux).

- Aprire il terminale (in Windows `cmd`, oppure `cygwin.bat`). Il terminale lavora in una cartella precisa: se è una cartella di sistema come `System32`, spostarsi altrove (in laboratorio sul disco D con `D:`).
- Creare una cartella di lavoro (`md FPSDA` in Windows, `mkdir` in Unix) ed entrarci con `cd FPSDA`.
- Vedere il contenuto: `dir` (Windows) o `ls -al` (Unix). Compaiono `.` (la cartella stessa) e `..` (la cartella **padre**).
- Scrivere il programma con **`code hello.c`** dal terminale (mai aprire VS Code dalla sua icona: si rischiano due copie dello stesso file).
- Visualizzare un file: `type` (Windows), `more` (Unix). Copiare: `copy` / `cp`, utile per partire da un programma già scritto senza modificarlo.
- I comandi della scheda vanno dati **tutti e nell'ordine**.

**Compilare ed eseguire.**

- Da ora si compila con l'opzione **`-Wall`** (mostra tutti i *warning*, che possono essere importanti).
- In Windows si esegue scrivendo il nome del programma; in Unix serve `./nome` (prendilo da questa cartella).

**Parte 2: capire i messaggi di errore.** Si compila un programma volutamente sbagliato (scaricato dalla cartella dei file utili, non va riscritto). Il compilatore legge dall'inizio alla fine e segnala gli errori nell'ordine in cui li trova, con il **numero di riga**. Metodo: leggere il **primo** errore, guardare la riga, correggere **solo quello**, ricompilare. Lo scopo non è correggere il programma ma imparare cosa dice il compilatore per errori noti (per esempio `integer` al posto di `int`).

**Parte 3: input con `scanf`.** Provare letture con un `%d` alla volta o con più `%d` separati da spazi, inserendo i dati tutti insieme o uno per riga: la `scanf` legge finché nel buffer ci sono dati compatibili con il formato.

**Parte 4: printf di debug.** Due programmi sbagliati (una somma di una sequenza, e uno che gira all'infinito, da fermare con Ctrl+C): aggiungere una `printf` quasi a ogni istruzione per ottenere in automatico la **traccia della computazione** e vedere dove sbaglia. È il "kit di sopravvivenza" del debug.

**Parte 5: programmi da sviluppare** (algoritmo, poi C): controllo dei dati d'ingresso (rifiutare e richiedere valori fuori da un intervallo, per esempio da −50 a 50) e lettura di un numero esadecimale.

---

## Esercizi proposti dal prof (da fare)

- Primo e secondo massimo (versione con almeno due numeri): controllare l'algoritmo con qualche sequenza, tradurlo in C e farlo girare.
- Completare la traduzione in C della versione con i multipli di 5 e i flag.
- Radice quadrata con il metodo di Newton: tradurre l'algoritmo in C e postarlo su Moodle.
- Sperimentare con microprogrammi i formati di `printf`/`scanf` di cui non si è sicuri (per esempio `%g`, `%.2lf`).
- Svolgere la scheda del laboratorio 1, compresi i due programmi proposti: controllo dei dati d'ingresso e lettura di un numero esadecimale.
