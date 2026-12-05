# 07 LEZ UNIVERSITA' – Correzione degli esercizi (massimo e minimo, coerenza delle variabili), lettura di un numero da tastiera carattere per carattere, valore più vicino, primo e secondo massimo con i flag

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 08/10/2026, videolezioni ore 14:34 (1 h 1 min) e ore 15:52 (34 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Presentazione del collaboratore per le esercitazioni
2. Correzione degli esercizi: massimo e minimo
3. Istruzioni inutili e valori "magici"
4. Coerenza fra nome, significato e valore delle variabili
5. Lettura di un numero da tastiera: dai codici ASCII al valore
6. Valore più vicino a un numero dato (inferiore e superiore)
7. Primo e secondo massimo di una sequenza con i flag
8. Avvisi: dalla settimana dopo si inizia il linguaggio C

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 08/10)
- Proposte di lavoro delle esercitazioni (diagrammi di flusso e algoritmi) e soluzioni svolte in aula sono su Moodle, non riprodotte qui

---

## 1. Collaboratore per le esercitazioni

Il prof ha presentato il suo collaboratore, il prof. David Palma (nome dalla trascrizione), che seguirà soprattutto la parte di **laboratorio** e il supporto tecnico (PC, compilatore). Messaggio: davanti a un ostacolo non fermarsi mai, chiedere subito aiuto a uno dei due.

---

## 2. Massimo e minimo: errori nelle soluzioni

- **"Se è maggiore del massimo aggiorna il massimo, altrimenti aggiorna il minimo":** sbagliato. Con $10, 2, 9$: il 9 non supera il massimo, quindi diventa il minimo (al posto del 2). Massimo e minimo vanno controllati **separatamente**, con due if distinti.
- **Inizializzare a 0** massimo e minimo: non funziona con i numeri negativi (e il minimo con 0 è ancora peggio).
- **Inizializzare il massimo al minimo valore rappresentabile in C:** due errori "strategici":
  1. si sta scrivendo un **algoritmo**, che può essere implementato in qualsiasi linguaggio (non tutti hanno una costante del genere);
  2. quel valore è un valore valido come gli altri: non può fare da segnale di "massimo non ancora inizializzato" (una sequenza potrebbe contenere proprio quel valore). Per questo si usano i **flag**.
- **Massimo dei pari inizializzato con il primo valore letto:** se il primo è dispari e molto grande, nessun pari lo scalzerà e il risultato sarà un dispari. Va inizializzato con il **primo valore valido**, che non è detto sia il primo letto.
- Mettere tutto l'algoritmo dentro un `if (lunghezza > 0)`: per ora va bene; più avanti si vedranno tecniche per snellire il codice.

---

## 3. Istruzioni inutili e valori "magici"

- Inizializzare `max` a 0 e poi, al primo giro (contatore 0), sovrascriverlo con il valore letto: l'istruzione iniziale è **inutile**, e il prof la considera proprio **sbagliata**: chi legge il codice si chiede cosa gli sfugga, se manchi un'istruzione. Mostra che non si è capito come funzionano le cose.
- **Non usare i codici ASCII numerici** (es. 48 per lo zero): sono come chiamare un contatore "Gertrude". Funzionerebbe, ma il programma deve **spiegarsi da solo** (anche alla nonna, a cui conviene spiegare le cose: se lei capisce, avete capito anche voi). In un programma pieno di numeri non si capirebbe quale 48 è un codice ASCII.
- **Che il programma giri è condizione necessaria ma non sufficiente** perché sia corretto e utile in un contesto professionale. Usare simboli e formalismo corretti fa parte del progettare da ingegneri, anche fuori dal software.

---

## 4. Coerenza delle variabili

**Regola del prof.** Nome, significato e valore di ogni variabile devono essere **sempre coerenti**. Se il contatore conta i valori già letti, deve valere esattamente quel numero.

- Se si legge il primo valore fuori dal ciclo, il contatore va subito incrementato (o inizializzato a 1).
- **Sbagliato** "aggiustare" la condizione con `cnt < lunghezza - 1` perché uno l'ho già letto: funziona, ma è una "martellata" che rende il programma incomprensibile. Con 10 righe si sopravvive, ma i programmi veri entrano in progetti da centinaia di migliaia di righe.

---

## 5. Lettura di un numero da tastiera

**Il problema.** Leggere un numero digitato sulla tastiera un **carattere alla volta** (codici ASCII) e mettere il **valore** rappresentato in una variabile. È ciò che succede ogni volta che scriviamo un numero su un dispositivo digitale.

**Cosa serve sapere.**

- **Fine del numero:** si preme Invio. In C l'a capo si scrive `'\n'` (apice singolo, backslash, n).
- **Valore di una cifra:** le cifre sono consecutive nella tabella ASCII, quindi

$$\text{valore} = \text{cifra\_letta} - \text{'0'}$$

  dove `'0'` (fra apici singoli) è il codice ASCII del simbolo zero. **Mai** scrivere 48.
- Il simbolo di diverso in C è `!=`.
- Leggere un carattere sarà una funzione di libreria (in C si chiamerà `getchar`).

**Struttura di controllo.** È una sequenza con terminatore, come quella dei voti:

```
leggi cifra_letta;
while (cifra_letta != '\n')
{
   ...
   leggi cifra_letta;
}
```

**Il corpo: ancora l'elemento neutro.** A mano faremmo "parto da 1, per 10 più 2 fa 12, per 10 più 7 fa 127". Ma la prima cifra non deve essere un caso speciale: si parte da **0** (elemento neutro della somma) e il primo giro è $0 \cdot 10 + 1$. Così tutte le cifre, prima compresa, sono trattate allo stesso modo:

```
pippo <- 0;
leggi cifra_letta;
while (cifra_letta != '\n')
{
   pippo <- pippo * 10 + (cifra_letta - '0');
   leggi cifra_letta;
}
```

(Il nome `pippo` è stato scelto in aula per scherzo: contiene il valore parziale, cioè la parentesi più interna della scomposizione $N = a_0 + B(a_1 + B(\dots))$ vista nella lezione 02, che a ogni giro si allarga fino a diventare il numero intero.)

**Domande in aula.**

- Si moltiplica sempre per 10 anche con 50 cifre: la prima cifra viene moltiplicata tante volte quanti sono i giri successivi.
- **Qui non serve un contatore** perché la sequenza ha un terminatore. Ma dipende dal problema: per una media con sentinella il contatore serve, per dividere.
- **Sentinella:** un valore fuori dall'insieme dei valori possibili, che l'algoritmo sa essere il terminatore. Qui `'\n'` non è una cifra e non può essere confuso.

---

## 6. Valore più vicino a un numero dato

(La prima parte della spiegazione non è nella registrazione: gli appunti partono dalla seconda videolezione.)

- Se due valori sono **equidistanti** dal numero cercato, uno sotto e uno sopra, servono due risultati: il più vicino **inferiore** e il più vicino **superiore**, ciascuno con il suo **flag** "inizializzato" (all'inizio falso). Alla fine si può avere solo il superiore (tutti i numeri sono più grandi), solo l'inferiore, o entrambi.
- Variante: il **valore pari** più vicino. I flag servono perché potrebbe non esserci nessun pari.
- Lasciato come lavoro individuale, da fare **in entrambe le versioni**: sequenza con lunghezza nota all'inizio e sequenza con sentinella.

---

## 7. Primo e secondo massimo

**Il problema.** Una specie di podio a due posti: data una sequenza di punteggi positivi terminata da $-1$, stampare il primo e il secondo massimo.

**Errori nelle soluzioni.**

- `max1` e `max2` inizializzati a 0: non generale (valori costretti a essere positivi) e, con un solo valore inserito, si stamperebbero comunque due massimi.
- Scrivere a ogni giro il numero letto in entrambi: restano sempre uguali all'ultimo numero.
- Se arriva un numero più grande di `max1` e si sovrascrive `max1` senza prima spostarlo in `max2`, il vecchio primo massimo si perde. Con `max1` = 10, `max2` = 8 e arriva 11: deve diventare `max1` = 11, `max2` = 10.
- `max2 < numero < max` è una scrittura matematica che il C non permette così (si scriverà diversamente).

**La logica corretta**, con due flag `max1_inizializzato` e `max2_inizializzato` (entrambi falsi all'inizio):

```
if (max1_inizializzato == falso)
{
   max1 <- numero;
   max1_inizializzato <- vero;
}
else
{
   if (numero > max1)
   {
      max2 <- max1;          /* prima si fa scorrere il vecchio primo */
      max1 <- numero;
      max2_inizializzato <- vero;
   }
   else
   {
      if (max2_inizializzato == falso)
      {
         max2 <- numero;
         max2_inizializzato <- vero;
      }
      else
      {
         if (numero > max2)
         {
            max2 <- numero;
         }
      }
   }
}
```

- L'**ordine** conta: prima `max2 <- max1`, poi `max1 <- numero`.
- Se `max1` non è inizializzato, non lo è nemmeno `max2` (i valori scorrono dal primo al secondo).
- I flag servono anche per varianti come "il podio della classifica femminile", dove solo alcuni valori sono candidati validi.
- Da qui il prof inizia a usare `==` per il confronto, come in C.

Il prof ammette che è complicato: va capito provandolo **a mano con delle sequenze**, poi rifatto da zero ricostruendo il ragionamento.

---

## 8. Avvisi

- Dalla settimana successiva si inizia il **linguaggio C**: si continueranno a scrivere algoritmi, ma per tradurli in C.
- I **forum** di Moodle non sono a senso unico: il prof invita a rispondere alle domande dei compagni (se la risposta è sbagliata la corregge lui, e così imparano in tre).
- Le proposte di lavoro sono tutte nella sezione esercitazioni di Moodle: vanno guardate e fatte senza aspettare che il prof lo ricordi.

---

## Esercizi proposti dal prof (da fare)

- Valore più vicino a un numero dato (inferiore e superiore, con flag), in due versioni: lunghezza nota e sentinella.
- Valore **pari** più vicino a un numero dato.
- Primo e secondo massimo: provarlo a mano con delle sequenze, completarlo (stampe finali con i controlli sui flag) e poi riscriverlo da zero.
- Divisione intera per **sottrazioni successive** (si toglie il divisore finché il resto è più piccolo del divisore; si ottengono quoziente e resto): provare prima con carta e penna.
- Le altre proposte di lavoro su diagrammi di flusso e algoritmi su Moodle.
