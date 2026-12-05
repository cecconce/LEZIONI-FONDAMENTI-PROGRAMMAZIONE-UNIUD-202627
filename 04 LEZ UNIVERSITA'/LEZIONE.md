# 04 LEZ UNIVERSITA' – Codifica dei testi (tabella ASCII), dal sorgente all'eseguibile, algoritmi, programmazione strutturata, primo algoritmo: la potenza

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 01/10/2026, videolezioni ore 14:34 (55 min) e ore 15:43 (44 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi e domande (perché l'eccesso 127)
2. Codifica dei testi: la tabella ASCII
3. Le tre proprietà della tabella ASCII da sapere
4. ASCII standard ed esteso
5. Dal programma sorgente all'eseguibile: editor, compilatore, linker, librerie
6. Compilatore e interprete
7. Dal problema al programma: algoritmo e implementazione
8. Proprietà degli algoritmi e input non fidato
9. Strutture dati; lessico, sintassi e semantica
10. Programmazione strutturata e diagrammi a blocchi
11. Primo algoritmo: $y = x^n$ con moltiplicazioni successive

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 01/10)
- Slide (tabella ASCII, diagrammi a blocchi) ed esercizi sui testi sono su Moodle, non riprodotti qui

---

## 1. Avvisi e domande

- Invito a **Collegamenti**, il festival di divulgazione scientifica dell'Università di Udine (eventi a Udine, Pordenone, Gorizia); il prof partecipa a un incontro sull'intelligenza artificiale. Nella pausa ha raccolto le opinioni degli studenti sull'IA.
- Metodo consigliato: riguardare la lezione subito, fare gli esercizi, ripeterla ad alta voce fra compagni "come se l'esame fosse domani", e portare le domande alla lezione dopo.
- **Perché eccesso 127?** È una scelta dello standard: con 8 bit di esponente si va da 0 a 255 e lo zero va messo più o meno a metà; anche 128 sarebbe andato bene.
- Il codice Gray con molte cifre non serve: basta sapere perché esiste.

---

## 2. Codifica dei testi: la tabella ASCII

**L'idea.** I testi sono già una convenzione (lingue, alfabeti): la loro codifica è un'altra convenzione, fissata da una **tabella** che associa a ogni simbolo un numero. È la tabella **ASCII** (*American Standard Code for Information Interchange*): lettere dell'alfabeto inglese, punteggiatura, simboli comuni e **caratteri di controllo**.

- Per anni IBM ha usato una tabella diversa e incompatibile (**EBCDIC**), anche per ragioni commerciali.
- Lettere accentate e simboli di altre lingue sono fuori dalla parte standard e possono dare problemi nel passaggio fra sistemi.

**Caratteri di controllo.** Non sono simboli grafici. I più importanti sono quelli per **andare a capo**: *line feed* (avanza la carta di una riga) e *carriage return* (riporta il carrello a inizio riga), nati come comandi alle vecchie stampanti a rullo. Oggi ne basterebbe uno, ma esistono **due formati** di file di testo: a capo con CR + LF oppure solo con LF. Il problema salterà fuori portando i sorgenti C da Windows a Linux. Altro esempio storico: *bell*, il campanello che avvisava dell'arrivo di un messaggio.

**Il resto della tabella.** Maiuscole, minuscole, cifre, spazio (un codice senza simbolo grafico), parentesi, punteggiatura. Maiuscola e minuscola sono **simboli diversi**: è il programma che deve sapere che sono la stessa lettera.

**Regola del prof.** I valori numerici della tabella **non vanno imparati né usati** nei programmi: in C c'è una forma simbolica per indicare il codice ASCII di un carattere, molto più leggibile. Vanno invece sapute le proprietà.

---

## 3. Le tre proprietà da sapere

1. **Le lettere (maiuscole e minuscole) sono consecutive e in ordine alfabetico.** Confrontare i codici equivale a confrontare l'ordine alfabetico: serve per **ordinare**. Vale solo se le due lettere sono entrambe maiuscole o entrambe minuscole (le minuscole hanno codici più grandi della Z maiuscola).
2. **La distanza fra una lettera maiuscola e la sua minuscola è costante** (non ci sono buchi). Togliendo o aggiungendo questa distanza si passa da minuscola a maiuscola e viceversa, per uniformare prima di confrontare. Una lettera è minuscola se il suo codice è compreso fra quello di "a" e quello di "z": un confronto aritmetico.
3. **Le cifre sono consecutive e in ordine**, ma il codice della cifra **non è il suo valore** (il codice di "0" non è 0). Il valore di una cifra si ottiene come differenza:

$$\text{valore} = \text{codice della cifra} - \text{codice di '0'}$$

**A cosa serve.** Quando premo "5" sulla tastiera il programma riceve un codice ASCII; sottraendo il codice di "0" ottiene il valore 5, che poi entra nell'algoritmo delle moltiplicazioni successive per costruire numeri di più cifre (lezione 02).

---

## 4. ASCII standard ed esteso

- L'ASCII standard usa **7 bit** (valori fino a 127). I valori sopra 127 (bit più significativo a 1 su un byte) sono l'**ASCII esteso**, che **non è standard**: ci sono tante tabelle diverse, paese per paese, con le lettere accentate.
- Nei programmi (non nelle interfacce grafiche) si usa solo l'ASCII standard: i linguaggi non ammettono altro e la visualizzazione può cambiare da terminale a terminale. Al posto delle lettere accentate si usano lettera + apostrofo (accento acuto o grave sono entrambi nell'ASCII standard).

---

## 5. Dal sorgente all'eseguibile

1. **Editor di testo** (specializzato per programmi, con le parole chiave colorate): si scrive il **programma sorgente** in un file di testo fatto solo di codici ASCII. Parente di un word processor, ma senza formattazione.
2. **Compilatore**: traduce le istruzioni del linguaggio **ad alto livello** (come il C, con parole chiave inglesi ed espressioni) in tante istruzioni elementari di **linguaggio macchina**. La traduzione segue regole fisse (in pratica tabelle che dicono quale sequenza di istruzioni macchina corrisponde, ad esempio, a un `while`). Produce un **file oggetto**, binario e non leggibile con un editor.
3. **Linker**: il file oggetto è "quasi pronto": mancano le parti già scritte da altri e raccolte nelle **librerie** (input/output, file, funzioni matematiche). Il linker unisce file oggetto e librerie e genera il **file eseguibile**.

Nell'uso normale compilazione e collegamento avvengono con **un solo comando**, ma internamente sono due passaggi.

---

## 6. Compilatore e interprete

- L'**interprete** traduce ed esegue **un'istruzione alla volta**, prima di leggere la successiva. Non tutti i linguaggi ne hanno uno.
- Esempio tipico: l'**interprete dei comandi** del sistema operativo (la "finestra nera" dei film sugli hacker). Permette cose impossibili col mouse e soprattutto di **automatizzare**: si mettono sequenze di comandi in un file (es. rinominare 10.000 file in un colpo).
- Va bene per comandi interattivi e sequenze da ripetere; va **male** per programmi con elaborazioni iterative, perché a ogni giro del ciclo le istruzioni vanno ritradotte: molto più lento. Per questi serve il compilatore.

---

## 7. Dal problema al programma

- Il problema arriva da un **committente** che non sa programmare. Serve un **esperto del dominio** (es. un commercialista per un software di contabilità fiscale) che insieme al programmatore definisce l'**algoritmo**, cioè la procedura che risolve il problema.
- **Implementazione** = tradurre l'algoritmo in un programma con un linguaggio di programmazione, che poi viene compilato ed eseguito sui dati dell'utente.
- Il nome "algoritmo" viene dal matematico persiano al-Khwarizmi.

---

## 8. Proprietà degli algoritmi

Un algoritmo deve essere:

- **eseguibile** (realizzabile): solo operazioni elementari che l'esecutore sa fare. L'esecutore è il programma in C, quindi chi progetta l'algoritmo deve conoscere il linguaggio;
- **non ambiguo**: la traduzione nel linguaggio deve essere quasi meccanica; se serve "intelligenza" in fase di traduzione, l'algoritmo non era abbastanza dettagliato e bisogna tornare indietro;
- **finito**: deve sempre terminare. Nei nostri casi sarà sempre così; esistono però problemi di cui non si sa se terminano (esempio del prof: cercare $n$ sette consecutivi nelle cifre di $\pi$);
- **corretto**: deve dare il risultato giusto per qualsiasi insieme di dati d'ingresso.

Proprietà desiderabili: **generalità** (pensare l'algoritmo per poterlo riusare, importante per le funzioni), **efficienza** (minimizzare le operazioni: conterà soprattutto nella parte di strutture dati e algoritmi, dove la scelta può fare la differenza fra secondi e ore), **comportamento prevedibile** con qualsiasi dato.

**Input non fidato.** Un programma che riceve dati diversi da quelli previsti (frazioni o lettere invece di interi) spesso si blocca o si comporta in modo imprevedibile: gli hacker sfruttano proprio questo. Ogni programma raggiungibile in rete riceve input non fidato. **In questo corso** il problema si tratta poco: nei temi d'esame si assume che i dati siano corretti (anche quando non è scritto).

---

## 9. Strutture dati; lessico, sintassi e semantica

- **Strutture dati:** come rappresentare in digitale la porzione di mondo che l'algoritmo manipola. Una serie di numeri non basta per i voti degli esami (servono matricola, data, esame, dati dello studente…); le strade di una città per un navigatore richiedono strutture ancora più ricche (incroci, collegamenti).
- Un linguaggio di programmazione ha tre gruppi di regole:
  - **lessico**: le parole e i simboli ammessi;
  - **sintassi**: come si combinano in frasi;
  - **semantica**: il significato, cosa fa quella combinazione.
- Lessico e sintassi li controlla il **compilatore**, che non perdona nemmeno una virgola e dice dove ha smesso di capire. La **semantica** resta a noi (anche l'IA, che ragiona su base statistica, al massimo segnala qualcosa di sospetto). Come nelle lingue: "io mangio la mela" e "la mela mangia Montessoro" sono entrambe sintatticamente corrette, solo una ha senso.
- Scrivere un programma: specificare l'algoritmo (**strutture dati** astratte e **strutture di controllo**) e poi implementarlo (tipi di dati concreti e costrutti del linguaggio).

---

## 10. Programmazione strutturata

**I diagrammi a blocchi** (usati solo all'inizio): blocchi funzionali ("fai questo"), blocchi di decisione (condizione vera/falsa), frecce che indicano il flusso.

**Il problema storico.** Usando i blocchi liberamente (istruzioni **GOTO**, salti ovunque) si ottenevano programmi illeggibili e impossibili da modificare senza effetti imprevisti: lo *spaghetti code*. Un programma che non si può correggere o aggiornare va buttato e riscritto, e nessuna azienda lo vuole.

**La soluzione: pochi blocchi fondamentali.**

- **sequenza**: un'operazione dopo l'altra;
- **if**: se la condizione è vera esegue un blocco, altrimenti niente; poi prosegue;
- **if-else**: un blocco se vera, un altro se falsa (l'if è un caso particolare con l'else vuoto);
- **while**: valuta la condizione; se vera esegue il corpo e torna a valutare; se falsa esce. Nel corpo qualcosa legato alla condizione deve cambiare, altrimenti il ciclo è infinito;
- **do-while**: prima esegue, poi decide se ripetere. Si può ricondurre al while (il blocco A ripetuto prima del ciclo). In C si ripete finché la condizione è **vera** (in Pascal l'analogo funziona al contrario).

**Teorema di Böhm-Jacopini:** qualsiasi algoritmo si può scrivere usando solo questi blocchi, quindi non si perde capacità espressiva.

**Un ingresso, un'uscita.** Ogni costrutto strutturato ha un solo punto di ingresso e uno di uscita (per questo i GOTO sono vietati). Così un blocco si può sostituire con un altro blocco o una sequenza di blocchi strutturati più dettagliati: è lo **sviluppo top-down**, che parte da una descrizione grossolana e la raffina passo passo, scomponendo il problema in sottoproblemi fino alle istruzioni elementari. Le parti che risolvono un sottoproblema diventeranno **moduli riusabili**.

---

## 11. Primo algoritmo: $y = x^n$

**Il contesto.** Molti sistemi hanno solo le quattro operazioni, non la potenza: va calcolata con **moltiplicazioni successive**.

**L'errore da evitare.** A mano faremmo $2 \cdot 2 = 4$, $4 \cdot 2 = 8$, $8 \cdot 2 = 16$: 3 moltiplicazioni, partendo già dalla base. Per un algoritmo si parte invece dall'**elemento neutro** della moltiplicazione, **1**, e si fanno **tante moltiplicazioni quant'è l'esponente**: $1 \cdot 2$, $\cdot 2$, $\cdot 2$, $\cdot 2$. Così funziona anche con $n = 0$: zero moltiplicazioni e risultato 1, come vuole la definizione. Partendo da 2 il caso $x^0$ sarebbe sbagliato. Lo stesso per le somme: si parte da **0**, l'elemento neutro della somma.

**L'algoritmo (diagramma a blocchi).**

1. Leggi $x$ e $n$.
2. $y \leftarrow 1$ (la freccia verso sinistra vuol dire "metti nel contenitore").
3. $cnt \leftarrow 0$: il contatore delle moltiplicazioni **già fatte**, all'inizio zero.
4. **while** $cnt < n$: $y \leftarrow y \cdot x$; $cnt \leftarrow cnt + 1$.
5. Stampa $y$.

**Regola del prof.** Il contatore parte da 0 e la condizione è **strettamente minore** del numero di ripetizioni. Partire da 1 con "minore o uguale" complica il programma, lo rende meno leggibile e sarà incompatibile con i vettori. Per ora, per ripetere si usa sempre il **while** e si ignora il do-while.

---

## Esercizi proposti dal prof (da fare)

- Esercizi sui testi e sui codici ASCII su Moodle (semplici).
- Eseguire **a mano** l'algoritmo della potenza con due valori di prova, tracciando i valori delle variabili a ogni passo.
- Poi, su un foglio bianco e senza guardare, **riscrivere l'algoritmo** da zero seguendo lo stesso ragionamento (elemento neutro, contatore, while).
