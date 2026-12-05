# 02 LEZ UNIVERSITA' – Storia dei sistemi di calcolo, bit e byte, ordini di grandezza, notazione posizionale e conversioni di base, esadecimale, complemento a 2

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 29/09/2026, videolezioni ore 14:30 (1 h 43 min), ore 16:41 (51 min) e ore 17:47 (32 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Requisiti del corso e helpdesk
2. Breve storia dei sistemi di calcolo (non è materia d'esame)
3. Bit, byte, word
4. Ordini di grandezza: K, M, G, T e i "numeri magici"
5. Codifica e interpretazione delle informazioni
6. Notazione posizionale in una base qualunque
7. Conversioni di base: moltiplicazioni successive e divisioni successive
8. Base 16 (esadecimale) e trucchi per i numeri binari piccoli
9. Aritmetica finita: la circonferenza dei numeri
10. Numeri negativi: modulo e segno, complemento a 2, overflow

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 29/09)
- Slide ed esercizi sulla codifica dell'informazione (con soluzioni) sono su Moodle, non riprodotti qui

---

## 1. Requisiti e avvisi

- Primo instant poll: circa il doppio degli iscritti sono di Ingegneria gestionale rispetto a Elettronica.
- Per problemi tecnici (informatici e non, anche banchi rotti): **helpdesk dell'ateneo**, aprendo un ticket nella categoria giusta.
- **Requisiti:** saper leggere e scrivere, un po' di inglese (le parole chiave dei linguaggi), aritmetica, algebra elementare (al massimo espressioni come $a_{n-1} x^{n-1} + \dots$), saper usare un computer e un browser. **Nessuna conoscenza di programmazione.** Patto: se il prof usa qualcosa oltre questi requisiti, va fermato.
- Studenti stranieri con difficoltà di italiano: parlarne col prof.
- Lunedì 05/10 niente lezione (aula occupata).

---

## 2. Breve storia dei sistemi di calcolo

Non è materia d'esame, ma molte scelte di oggi vengono da lì (le reti, per esempio, sono nate quando la sicurezza non era un problema).

- **Il bisogno:** i metodi matematici (per esempio gli sviluppi in serie per calcolare $\sin x$) richiedevano troppi conti a mano: l'uomo è lento, sbaglia, si annoia. A fine Settecento in Francia si tabularono i valori (come le tavole dei logaritmi): 100 persone per due anni, ogni conto fatto due volte, 17 volumi.
- **Macchine a ingranaggi.** Schickard (1623) e poi la **Pascalina** di Pascal: somme con riporto. Facevano anche le sottrazioni grazie alla rappresentazione in **complemento alla base**: è esattamente il complemento a 2 dei computer di oggi. Leibniz aggiunse catene e pulegge (come le "moltipliche" della bicicletta) per moltiplicazioni e divisioni. Le calcolatrici meccaniche sono rimaste negli uffici fino a metà Novecento.
- **Babbage** (Ottocento): la *difference engine* (sviluppi in serie, polinomi fino al sesto grado con numeri di 20 cifre) e la *analytical engine*, mai completate. Idee rimaste: operazioni e dati codificati su **schede perforate** (prese dai telai automatici), cioè il primo **programma**; e la possibilità di **cambiare l'ordine** delle operazioni (tornare indietro e ripetere), per questo programmi brevi girano a lungo: le istruzioni si ripetono.
- **Hollerith** (1890): censimento USA con schede perforate; dalla sua azienda nascerà IBM.
- **Base 2** (1938): distinguere due valori opposti è molto più facile e affidabile che distinguerne dieci.
- **Relè** (Z3): interruttori comandati da un elettromagnete, più veloci e affidabili degli ingranaggi. Poi la guerra: decifrare i messaggi (Enigma) provando tutte le chiavi prima che il messaggio perda valore, e le tavole balistiche (Mark I di IBM).
- **Valvole** (triodo, 1906): stessa funzione dei relè ma senza parti in movimento. **ENIAC**: 18.000 valvole, ancora in decimale.
- **Von Neumann** (EDVAC): **dati e istruzioni nella stessa memoria**. Quasi tutti i computer di oggi sono "macchine di von Neumann"; le istruzioni con codice dell'operazione e indirizzi degli operandi sono l'antenato del linguaggio macchina. La memoria veloce a linee di ritardo a mercurio è l'antenata della **cache**; c'era già il **clock**.
- **Il bug:** le cimici facevano il nido nelle schede calde a valvole e causavano cortocircuiti; *debug* era toglierle.
- **Transistor e circuiti integrati:** silicio drogato, niente calore delle valvole; poi miliardi di transistor in un chip, fino al **microprocessore** (un computer intero su un chip). Da qui l'**Internet of Things** (oggetti "smart") e, all'opposto, i **data center** (oggi spinti dall'IA, con problemi di sostenibilità). Il prof ha un laboratorio IoT aperto agli studenti con progetti.

---

## 3. Bit e byte

**Il bit** (*binary digit*) vale convenzionalmente 0 o 1, ma vuol dire solo **due valori opposti**, associati a un fenomeno fisico: luce accesa/spenta in una fibra ottica, corrente in un verso o nell'altro, campo magnetico in un senso o nell'altro. Distinguere due stati è più economico e dà meno errori. Il mondo fisico "trama contro di noi" (rumore, disturbi, attenuazione): le scelte di codifica decidono quanto bene lo si gestisce.

- **Byte:** insieme ordinato di **8 bit**, con un bit meno significativo (LSB) e uno più significativo (MSB). **Su un byte ci sono $2^8 = 256$ combinazioni** (da sapere senza pensarci).
- **Word:** 2, 4 o 8 byte, cioè 16, 32 o 64 bit: $2^{16}$, $2^{32}$, $2^{64}$ combinazioni.

---

## 4. Ordini di grandezza

**Perché.** Un ingegnere deve prima di tutto stimare l'ordine di grandezza ("spannometria applicata"): non ha senso un risultato con cinque decimali sbagliato di un fattore $10^6$. Esempio: capire al volo se un servizio di video richiede 10 GB o 5 TB di cloud.

**I multipli.** Per fortuna $2^{10} = 1024 \approx 10^3$:

| prefisso | decimale | binario |
|:-:|:-:|:-:|
| K (kilo) | $10^3$ | $2^{10}$ |
| M (mega) | $10^6$ | $2^{20}$ |
| G (giga) | $10^9$ | $2^{30}$ |
| T (tera) | $10^{12}$ | $2^{40}$ |
| P (peta) | $10^{15}$ | $2^{50}$ |

Poi exa, zetta, yotta (statistiche mondiali di traffico e storage). Di 3 in 3 cifre in decimale, di 10 in 10 in binario.

**Numeri magici** (con le regole delle potenze):

- $2^4 = 16$; $2^8 = 256$;
- $2^{16} = 2^6 \cdot 2^{10} = 64\text{K} \approx 65.000$ (esattamente 65.536);
- $2^{24} = 2^4 \cdot 2^{20} = 16$ milioni: sono i colori della codifica *true color* (3 byte, uno per colore primario);
- $2^{32} = 2^2 \cdot 2^{30} = 4$ miliardi.

**Con i numeri.** Numerare gli abitanti del pianeta con interi da 32 bit non funziona: siamo più di 4 miliardi.

---

## 5. Codifica e interpretazione

Le informazioni del mondo reale vanno **codificate** in bit e i bit vanno poi **interpretati** per tornare informazione.

- **Numeri:** notazione posizionale (in base 2 invece che 10). I negativi si complicano (complemento alla base); i reali ancora di più (parte frazionaria, irrazionali con infinite cifre, periodici).
- **Testi:** serve una **tabella** arbitraria che associa a ogni simbolo una sequenza di bit.
- **Audio, immagini, video:** **campionamento**: divido l'informazione in pezzetti, ognuno approssimato da un valore numerico.

**Attenzione:** una sequenza di bit non dice cosa rappresenta (numero, pixel, istruzione macchina, lettera). È il programma che deve mantenere la coerenza tra codifica e interpretazione: se sbaglia, non ha modo di accorgersene.

**Compressione e ridondanza** (solo un cenno): si comprime per ridurre i bit (zip; MP3, MP4/MPEG, JPEG, dove più compressione = meno qualità; la voce al telefono è molto compressa). Al contrario si **aggiunge informazione ridondante** per accorgersi degli errori (una particella alfa può cambiare un bit: un 30 e lode archiviato che diventa 18). Un file "corrotto" è uno in cui la ridondanza non torna più.

---

## 6. Notazione posizionale

**L'idea.** Un numero ($N$, "il valore vero", come i sassolini del pastore che conta le pecore) è un concetto astratto; le cifre in una certa base sono solo una sua **rappresentazione**. Distinguere le due cose è fondamentale nei cambi di base.

**I simboli del prof.** In base $B$, con cifre $a_i \in \{0, \dots, B - 1\}$:

$$N = a_{n-1} B^{n-1} + \dots + a_1 B^1 + a_0 B^0$$

**Con i numeri.**

- $1022_3 = 1 \cdot 3^3 + 0 \cdot 3^2 + 2 \cdot 3 + 2 = 35_{10}$
- $10010_2 = 1 \cdot 2^4 + 1 \cdot 2^1 = 18_{10}$ (in base 2 si chiama **binario puro**)
- "$3354_5$" non ha senso: in base 5 la cifra 5 non esiste (5 si scrive $10_5$).

---

## 7. Conversioni di base

**Il trucco.** Raccolgo $B$ a fattor comune ripetutamente:

$$N = a_0 + B\Big(a_1 + B\big(a_2 + \dots + B(a_{n-1})\big)\Big)$$

**Da cifre a valore (moltiplicazioni successive).** Parto dalla cifra più significativa: moltiplico per $B$, sommo la cifra successiva, e così via. $1022_3$: $1 \cdot 3 + 0 = 3$; $3 \cdot 3 + 2 = 11$; $11 \cdot 3 + 2 = 35$. È ciò che fa un programma quando **legge un numero dalla tastiera**: dai tasti "1", "2", "7" calcola $((1 \cdot 10) + 2) \cdot 10 + 7 = 127$, facendo i conti nei circuiti binari.

**Da valore a cifre (divisioni successive).** Divido per $B$: il resto è $a_0$, poi divido il quoziente e così via fino a quoziente $0$; le cifre si leggono dall'ultimo resto al primo. $35 : 3 = 11$ resto $2$; $11 : 3 = 3$ resto $2$; $3 : 3 = 1$ resto $0$; $1 : 3 = 0$ resto $1$ $\Rightarrow$ $1022_3$. È ciò che fa un programma per **scrivere un numero sul display** ($127 \to$ resti $7, 2, 1$).

Molto più comodo che sommare potenze, sia a mano sia in un programma.

---

## 8. Base 16 (esadecimale)

**Perché.** Con i bit le sequenze diventano lunghe: la base 16 le scrive in forma compatta. (La base 8, ottale, esiste ma si usa poco.) Cifre: $0$–$9$ e poi $A = 10$, $B = 11$, $C = 12$, $D = 13$, $E = 14$, $F = 15$; si indica con pedice $16$ o con H.

**Il trucco.** $16 = 2^4 = 10000_2$. Dividere per una potenza della base è banale (come dividere $3.467.921.232$ per $1000$: le ultime tre cifre sono il resto). Quindi per passare da binario a esadecimale **raggruppo i bit a 4 a 4 partendo da destra** e scrivo ogni gruppo con una cifra esadecimale:

$$100\,1011\,1011\,0101_2 = 0100\;1011\;1011\;0101 = 4BB5_{16}$$

Al contrario, ogni cifra esadecimale si "esplode" in 4 bit. Scrivere in esadecimale è scrivere in binario in forma compatta.

**Numeri binari piccoli senza tabelle.** Aggiungere uno $0$ a destra moltiplica per la base (per 2): $1 \to 10 = 2 \to 100 = 4 \to 101 = 5$; $1011 = 101$ "spostato" $+1 = 5 \cdot 2 + 1 = 11 = B$; $11 = 3$, $110 = 6$, $1100 = 12 = C$; $111 = 7$, $1110 = 14$, $1111 = 15 = F$. Su 4 bit si va da $0$ a $15$. $F$ (tutti uni) si incontrerà spesso.

---

## 9. Aritmetica finita

- Su $n$ bit in binario puro si rappresentano i valori da $0$ a $2^n - 1$ (tutti uni; aggiungendo $1$ si ottiene $1$ seguito da $n$ zeri, cioè $2^n$).
- Esiste la formula $n = \lceil \log_2(N + 1) \rceil$, ma **non serve**: si ragiona con le potenze di 2 vicine. 50.000 non sta in un byte (max 255) ma sta in 16 bit (circa 64.000).
- I circuiti hanno un numero **finito** di bit (non c'è il 33° flip-flop): la retta dei numeri diventa una **circonferenza**, dopo l'ultimo valore si torna a $0$. Su 3 bit, $101 + 100$ ($5 + 4$) dà $001$: il riporto si perde e il risultato è sbagliato ($9$ non è rappresentabile su 3 bit). Come accorgersene si vedrà più avanti.

---

## 10. Numeri negativi

**Modulo e segno** (un bit di segno e il resto per il valore): facile da leggere ma pessimo per i conti. Ci sono **due zeri** ($000$ e $100$ = "meno zero") e sulla circonferenza i negativi crescono **in senso opposto** ai positivi, quindi la somma come "spostamento" non funziona.

**Complemento a 2.** Rappresentazione "in complemento a 2": i positivi in binario puro (il bit più significativo è $0$), i negativi con il complemento a 2 (il bit più significativo risulta $1$). Non è un bit di segno, ma dice quale rappresentazione è stata usata. **Bisogna sempre dire su quanti bit si lavora.**

**Perché funziona** (ragionamento facoltativo). $-B$ si scrive come $B^n - |B|$, dove $B^n$ è solo "virtuale" (su $n$ cifre non ci sta e il suo 1 si perde). $A + (B^n - |B|)$ dà $A - |B|$ se il risultato è positivo; se è negativo, il risultato è già in complemento e ricomplementandolo si ottiene il valore. I numeri seguono lo **stesso ordine** sulla circonferenza e non c'è il doppio zero: la somma funziona sempre.

**Come si calcola.** Metodo lungo: invertire tutti i bit (complemento a 1) e sommare 1 (scomodo se ci sono tanti riporti). **Metodo veloce:** da destra copio tutti gli 0 fino al primo 1 **compreso**, poi inverto tutti gli altri bit.

**Con i numeri (5 bit).**

- $7 = 00111 \Rightarrow -7 = 11001$. Verifica: ricomplementando $11001$ si riottiene $00111 = 7$.
- $-7 + 10$: $11001 + 01010 = 00011 = 3$ (il riporto finale si perde).
- $-7 + 4$: $11001 + 00100 = 11101$, negativo: ricomplemento $\Rightarrow -00011 = -3$.
- $-1 = 11111$ (sempre tutti uni: in esadecimale $FF\dots F$). $-7 - 1$: $11001 + 11111 = 11000 \Rightarrow -01000 = -8$.

**Intervallo.** Su $n$ bit si va da $-2^{n-1}$ a $2^{n-1} - 1$. Caso particolare: su 8 bit $-128 = 10000000$, che ricomplementato resta uguale: è il valore "in più" guadagnato eliminando il doppio zero.

**Overflow.** Con pochi bit: $3 + 6$ dà un numero negativo (senza nemmeno perdere il riporto!), $-3 - 6$ dà $+7$ (perdendo il riporto, come in somme corrette). Il computer non può accorgersene confrontando col massimo rappresentabile: un valore troppo grande dentro il computer non esiste proprio. Esiste una tecnica per rilevare l'overflow durante la somma: si vedrà nella lezione successiva.

---

## Esercizi proposti dal prof (da fare)

- Esercizi sulla codifica dell'informazione su Moodle (conversioni di base ecc.): prima farli, poi confrontare con le soluzioni.
- "Fare amicizia" con le potenze di 2 e i multipli (K, M, G, T): stimare ordini di grandezza.
- Rifare le conversioni con moltiplicazioni e divisioni successive con un numero diverso da 127.
- Esercitarsi con le conversioni binario ↔ esadecimale e con i numeri binari piccoli.
- Ripassare tutto prima della lezione successiva (si riparte dall'overflow).
