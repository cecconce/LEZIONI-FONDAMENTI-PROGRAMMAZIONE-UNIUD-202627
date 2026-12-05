# 03 LEZ UNIVERSITA' – Rilevare l'overflow, esercizi sulle rappresentazioni, BCD e codice Gray, numeri reali in virgola mobile (IEEE 754)

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/09/2026, videolezioni ore 10:31 (56 min) e ore 11:37 (43 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi (proiettore guasto, Welcome Day)
2. Come il calcolatore rileva l'overflow: i due ultimi riporti
3. Overflow e programmi: il flag e la responsabilità del programmatore
4. Esempi di esercizi su conversioni e complemento a 2
5. Altre codifiche (cenni): BCD e codice Gray
6. Numeri con la virgola: notazione posizionale e conversione della parte frazionaria
7. Numeri periodici a seconda della base e propagazione degli errori
8. Virgola fissa e virgola mobile (*floating point*)
9. Lo standard IEEE 754: singola, doppia e quadrupla precisione

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 30/09)
- Slide ed esercizi sulla codifica dell'informazione sono su Moodle, non riprodotti qui

---

## 1. Avvisi

- Il proiettore dell'aula era guasto: la lezione è stata fatta alla lavagna seguendo l'ordine delle slide.
- Un docente della commissione Orientamento ha ricordato il **Welcome Day per le matricole** (lunedì 5 ottobre, ore 12, auditorium della nuova biblioteca): servizi informatici, esami, tutor per fisica e matematica.
- Il prof insiste: riguardare ogni giorno la lezione precedente, perché il materiale non si può accumulare.

---

## 2. Rilevare l'overflow

**L'idea.** Il calcolatore non può accorgersi dell'overflow confrontando il risultato con il massimo rappresentabile: un numero troppo grande, dentro il calcolatore, non esiste. Serve un controllo fatto **durante** la somma, guardando i **due ultimi riporti**.

**I simboli del prof.** $C_n$ è il riporto che esce dalla colonna più significativa (quello che si perde), $C_{n-1}$ è il riporto che entra in quella colonna (C sta per *carry*).

$$\text{overflow} \iff C_n \neq C_{n-1}$$

Chi conosce la logica: è lo XOR fra $C_n$ e $C_{n-1}$. Nei circuiti della somma c'è proprio una porta XOR che fa questo confronto.

**Con i numeri (4 bit, complemento a 2).** Si dimostra in modo **esaustivo**, provando i quattro casi possibili (con pochi bit si può fare così):

- $1010 + 1010$ ($-6 - 6$): $C_n = 1$, $C_{n-1} = 0$ → overflow. Il risultato $0100$ è positivo, ma la somma di due negativi non può esserlo. Se nella colonna più significativa non entra riporto ma ne esce uno, lì c'erano due 1: due negativi che danno un positivo.
- $0110 + 0110$ ($6 + 6$): $C_n = 0$, $C_{n-1} = 1$ → overflow. Il risultato inizia con 1 (negativo). Se entra un riporto ma non ne esce, lì c'erano due 0: due positivi che danno un negativo.
- $1010 + 0011$ ($-6 + 3$): riporti $0$ e $0$ → nessun problema, risultato $1101 = -3$.
- $1101 + 0110$ ($-3 + 6$): riporti $1$ e $1$ → si perde un bit ma l'effetto dei riporti è neutro, risultato $0011 = 3$, corretto.

Esempio iniziale: $1101 + 1010$ ($-3 - 6$) dà $0111 = 7$, positivo e sbagliato: anche qui i due riporti erano diversi.

---

## 3. Overflow e programmi

- Il calcolatore scrive comunque i bit del risultato e mette a 0 o 1 un **flag** di overflow, poi **va avanti**. Il programma non si ferma da solo: per accorgersene deve controllare quel bit dopo ogni somma, con istruzioni in più.
- Il compilatore che useremo (**GCC**), se non glielo si chiede esplicitamente, non genera quei controlli: il programma "funziona" ma può dare risultati sbagliati.
- Perché? Per avere codice più veloce. Il programmatore bravo **dimensiona i dati** (quanti bit servono) in modo che l'overflow non possa capitare, e allora i controlli sarebbero solo tempo perso. Nella maggior parte dei casi i dati sono molto più piccoli del massimo rappresentabile, ma bisogna sapere che il problema esiste.

---

## 4. Esempi di esercizi (raccolta su Moodle)

- **$-29$ in esadecimale su 8 bit.** Negativo → complemento a 2, quindi serve dire il numero di bit. Due passaggi: prima in binario (con il complemento a 2), poi si raggruppano i bit a 4 a 4 in cifre esadecimali. Il complemento si potrebbe fare direttamente in base 16, ma in binario è molto più semplice.
- **$7F_{16} + FF_{16}$** (8 bit, complemento a 2): si convertono le cifre in binario, si somma, poi si controlla l'overflow con $C_n$ e $C_{n-1}$.
  - $FF$ = tutti 1 → in complemento a 2 vale sempre $-1$ (non 255, che sarebbe la lettura in binario puro: bisogna sapere quale rappresentazione si usa).
  - $7F = 01111111$ → positivo. Trucco: è $10000000 - 1 = 128 - 1 = 127$, come in decimale un numero di tutti 9.
- Il prof consiglia di inventarsi altri esercizi e di giocarci anche fra compagni.
- Il sondaggio Moodle preparato per la pausa non funzionava; è stato usato il forum per raccogliere gli interessi degli studenti (spunto per un'attività di *matching*, che in passato è stato anche un tema d'esame).

---

## 5. Altre codifiche (cenni, non approfondite)

- **BCD** (*Binary Coded Decimal*): ogni cifra decimale codificata su 4 bit (solo i valori da 0 a 9). Comoda quando bisogna soprattutto **visualizzare** numeri decimali e fare pochi conti (i riporti in binario non funzionano bene con questa codifica).
- **Codice Gray**: tra un valore e il successivo **cambia un solo bit** (nel binario normale, da $0111$ a $1000$ cambiano tutti). Nato per le macchine a controllo numerico di una volta: se cambiano più bit insieme e uno arriva prima, si legge un valore intermedio sbagliato e la macchina fa uno scatto. Esempio di scelta tecnica nata da un problema pratico.

---

## 6. Numeri con la virgola: notazione posizionale

**L'idea.** Le cifre dopo la virgola funzionano come quelle della parte intera, con esponenti negativi.

**I simboli del prof.** Con cifre $a_{-1}, a_{-2}, a_{-3}, \dots$ dopo la virgola:

$$N = a_{-1} B^{-1} + a_{-2} B^{-2} + a_{-3} B^{-3} + \dots$$

e raccogliendo $B^{-1}$ ripetutamente:

$$N = B^{-1}\Big(a_{-1} + B^{-1}\big(a_{-2} + B^{-1}(a_{-3} + \dots)\big)\Big)$$

**Da cifre a valore.** Parto dalla cifra **più a destra**: divido per la base, sommo la cifra successiva, divido, … fino alla virgola. $0{,}127$: $7/10 = 0{,}7$; $+2 = 2{,}7$, $/10 = 0{,}27$; $+1 = 1{,}27$, $/10 = 0{,}127$.

**Da valore a cifre.** Moltiplico per la base: la parte intera è la cifra successiva, la parte frazionaria rientra nel ciclo. $0{,}127 \cdot 10 = 1{,}27$ → cifra 1; $0{,}27 \cdot 10 = 2{,}7$ → cifra 2; $0{,}7 \cdot 10 = 7{,}0$ → cifra 7; poi solo zeri. È quello che fa un programma per mostrare un numero sul display.

Sulla parte frazionaria basta aver capito il meccanismo: il prof non farà fare grandi conti.

---

## 7. Periodici e approssimazione

- Un numero può avere un numero finito o infinito di cifre **a seconda della base**. $\frac{1}{3}$ in base 10 è $0{,}\overline{3}$, in base 3 è $0{,}1_3$ (la prima cifra dopo la virgola pesa proprio $3^{-1}$).
- Ci sono valori finiti in decimale che in binario diventano periodici, e viceversa: cambiando base può nascere un errore di approssimazione.
- Esempio: su una calcolatrice semplice $1 / 3 \cdot 3$ dà $0{,}999\dots$, non 1. Una volta arrotondato, l'errore si porta dietro nei calcoli successivi e può amplificarsi. Non si studia il calcolo numerico, ma bisogna sapere che esiste.

---

## 8. Virgola fissa e virgola mobile

**Virgola fissa** (*fixed point*): decido che in 32 bit una parte è intera e una frazionaria. Semplice ma quasi inutile: con 16 bit per la parte intera si arriva solo a 65.535, e la parte frazionaria resta limitata. Usata solo in architetture particolari.

**Virgola mobile** (*floating point*): deriva dalla notazione scientifica (es. velocità della luce $3 \cdot 10^8$ m/s). Tre parti: **segno**, **esponente**, **mantissa**. Rappresenta sia numeri molto grandi sia molto piccoli.

In binario:

$$N = \pm\, \text{mantissa} \cdot 2^{\text{esponente}}$$

- **Segno:** un bit, 1 = meno, 0 = più (niente complemento a 2).
- **Esponente:** in base 2 e in rappresentazione **eccesso $M$**: il valore $M$ significa esponente 0, i valori più piccoli sono negativi, i più grandi positivi. Con eccesso 127: $127 \to 0$, $126 \to -1$, $129 \to 2$. È una traslazione dell'origine, comoda per sommare gli esponenti.
- **Mantissa normalizzata:** nella forma "una cifra diversa da zero, virgola, il resto", come fa la calcolatrice ($953{,}22 \cdot 10^{10} = 9{,}5322 \cdot 10^{12}$). In binario la prima cifra è sempre 1, quindi **non si scrive** (bit implicito, "braccino corto"): nella mantissa va solo la parte dopo la virgola.
- **Lo zero** è un caso convenzionale: tutti i bit a 0.

**Con i numeri.** $11{,}25_{10} = 1011{,}01_2$ ($1011 = 11$, $0{,}01_2 = \frac14$). Normalizzo spostando la virgola di 3 posizioni: $1{,}01101 \cdot 2^3$. Con eccesso 127 l'esponente si scrive $127 + 3 = 130$; nella mantissa vanno i bit $01101\,000\dots$ (senza l'1 iniziale). Segno 0.

---

## 9. Lo standard IEEE 754 (1985)

È lo standard della virgola mobile usato in tutti i computer (non va imparato a memoria). Tre formati:

| formato | segno | esponente | mantissa | totale | $M$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| singola precisione | 1 | 8 | 23 | 32 bit (4 byte) | 127 |
| doppia precisione | 1 | 11 | 52 | 64 bit (8 byte) | 1023 |
| quadrupla precisione | 1 | 15 | 112 | 128 bit (16 byte) | 16383 |

$M$ sta circa a metà dei valori rappresentabili con i bit dell'esponente. Con eccesso 127 si va all'incirca da $2^{-127}$ a $2^{127}$.

**A cosa serve.** In C i tre formati corrispondono ai tipi **`float`**, **`double`** e **`long double`**. Quando un problema ha numeri molto grandi o molto piccoli, si torna a questi valori per scegliere il formato adatto.

---

## Esercizi proposti dal prof (da fare)

- Esercizi della raccolta su Moodle: conversioni di base, doppie conversioni (es. $-29$ in esadecimale su 8 bit), somme in esadecimale con verifica dell'overflow (es. $7F_{16} + FF_{16}$).
- Esercizi di conversione della parte frazionaria (senza esagerare).
- Un paio di esercizi IEEE 754: dal formato interno in esadecimale al valore decimale e viceversa (da fare una volta, per vedere come funziona).
- Inventarsi altri esercizi sulle rappresentazioni, anche con i compagni.
