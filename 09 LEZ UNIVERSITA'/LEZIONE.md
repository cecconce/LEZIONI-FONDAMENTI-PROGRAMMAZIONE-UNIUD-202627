# 09 LEZ UNIVERSITA' – Costanti, stringhe, dichiarazioni e variabili locali, operatori del C (divisione intera, resto, cast, logici, assegnazione, ++), strutture di controllo, prove intermedie, fattoriale e lettura con getchar in C

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 13/10/2026, videolezioni ore 14:34 (1 h 38 min) e ore 16:44 (1 h 33 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Metodo: la parte "liturgica" del C si studia sul libro
2. Costanti numeriche (attenzione all'ottale) e costanti carattere
3. Stringhe costanti e terminatore `'\0'`
4. Dichiarazioni, `#define` e `const`
5. Variabili locali, variabili globali e modularità
6. Espressioni e operatori aritmetici: divisione intera e resto
7. Il cast
8. Operatori relazionali e logici; vero e falso in C
9. L'assegnazione è un operatore; operatori compatti, `++` e `--`
10. Espressione condizionale e precedenza degli operatori
11. Come saranno le prove intermedie e l'esame
12. Strutture di controllo in C: graffe, if annidati, `else if`, divieto di `break` e `continue`
13. Esercizi sulle espressioni
14. Dall'algoritmo al C: fattoriale e overflow
15. Sistema S3 (iscrizione agli esami)
16. Esercizi proposti: Fibonacci, MCD, radice con Newton
17. Lettura di un numero con `getchar` e lettura dentro la condizione del while

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 13/10)
- Slide sul linguaggio C, tabella di precedenza degli operatori ed esercizi (tipi, espressioni, strutture di controllo) sono su Moodle, non riprodotti qui

---

## 1. Metodo

Le parti formali del linguaggio (regole degli identificatori, separatori, forma delle costanti…) vanno **studiate sul libro**: il prof in aula si concentra sugli aspetti essenziali e sugli esempi. Sono cose noiose ma da imparare a memoria, perché dietro un piccolo dettaglio si nascondono errori. Ogni argomento nuovo usa quelli vecchi (la notazione posizionale è diventata l'algoritmo di lettura del numero): bisogna studiare di volta in volta, anche in vista della prova intermedia.

---

## 2. Costanti

- Interi come al solito; numeri con la virgola con il punto; notazione scientifica con `e`: `1e-5` $= 1 \cdot 10^{-5}$, `6.22e23`.
- Esadecimale: prefisso `0x`.
- **Trappola:** un intero che **inizia con 0** è in **ottale**. `0147` non è 147. Succede, per esempio, allineando i numeri di una tabella con zeri a sinistra.
- **Costanti carattere:** un simbolo fra apici singoli (`'0'`, `'A'`) è il **codice ASCII** di quel simbolo. Vietato scrivere 48 al posto di `'0'` (purtroppo il compilatore non lo vieta). Caratteri speciali: `'\n'` (a capo), `'\0'` (vale 0, terminatore delle stringhe), `'\\'` (il backslash stesso).

---

## 3. Stringhe costanti

Una stringa fra doppi apici è una **sequenza di codici ASCII** (in futuro: un vettore) **terminata da `'\0'`**. Serve perché ogni funzione che la elabora (anche solo per stamparla) lavora un carattere alla volta con un ciclo, e deve sapere quando fermarsi.

- `"ciao"` ha 4 lettere ma occupa **5 byte**.
- **Domanda da prova intermedia:** `"A"` occupa 2 byte (`'A'` e `'\0'`) ed è una stringa; `'A'` è un solo byte, un intero. Sono tipi diversi.
- `""` è la **stringa vuota** (solo `'\0'`): è l'**elemento neutro della concatenazione**, da cui partire quando si costruisce un testo aggiungendo pezzi.
- Stringhe adiacenti (`"Hello" " world"`) vengono concatenate: si usa raramente, ma va saputo leggere. Ci sono parti del C che non serve usare ma che bisogna saper **leggere** nei programmi altrui.

---

## 4. Dichiarazioni, `#define` e `const`

- Il C è **tipizzato**: ogni variabile va dichiarata prima dell'uso, così il compilatore riserva lo spazio giusto e genera il codice adatto al tipo.
- Oggi il C permette di dichiarare quasi ovunque, ma è uno **stile pessimo**. Convenzione del corso: **tutte le dichiarazioni all'inizio** della funzione, come "il cast degli attori prima della recita". (Al compito, se manca una variabile, la si aggiunge a lato con un asterisco.)
- Più variabili: `int x, y, z;`. Si può inizializzare nella dichiarazione (`int x = 0;`), ma lo si farà di rado, per tenere separate dichiarazione e uso.
- **Costanti vere** con il preprocessore: `#define PI 3.14`. Prima della compilazione ogni `PI` viene sostituito dal testo `3.14`: più efficiente (nessun accesso alla memoria) e, con i nomi in MAIUSCOLO, subito riconoscibile.
- **`const`** non serve per le costanti: servirà con le funzioni, per dire che un argomento non può essere modificato (se ci si prova, il compilatore dà errore).
- **Definizione** (riserva memoria, scrive il corpo di una funzione) e **dichiarazione** (dice solo che esiste, es. una funzione scritta in un altro file) sono cose diverse, anche se nel parlare comune si confondono.

---

## 5. Variabili locali e globali

- Le variabili dichiarate in una funzione sono **locali**: le altre funzioni non le conoscono. Lo stesso nome (`contatore`, `i`) si può riusare in funzioni diverse: sono variabili diverse. Immagine del prof: la variabile ha un **nome** (`i`) e un **cognome** (la funzione, es. `main`); il compilatore costruisce proprio nomi così.
- **Variabili globali** (fuori da tutte le funzioni): **non si usano**. Non hanno cognome e bloccano quel nome su tutto l'eseguibile, librerie incluse: se un'altra funzione usa lo stesso nome, va in conflitto. Hanno senso solo in architetture particolari (es. un simulatore di una grande rete logica in cui tutto il programma lavora su un'unica struttura).
- Le variabili locali garantiscono la **modularità**: una funzione contiene tutto ciò che le serve e si può riusare ovunque senza riaprirne il sorgente (il fattoriale, scritto una volta, servirà sempre). È la vera ricchezza dei programmi.

---

## 6. Espressioni e operatori aritmetici

- **Espressione:** combinazione di operandi e operatori che ha un valore; può essere anche una sola costante, una variabile o una chiamata di funzione (`x = sin(x)`). In `printf("%d", pippo + 1)` si stampa il valore di un'espressione, non solo di una variabile.
- Precedenze come in aritmetica: prima `*` e `/`, poi `+` e `-`, da sinistra a destra.
- Operatori: `+ - * /` e **`%`**.

**La divisione `/` ha due significati** (fonte classica di errori):

- se almeno un operando è in virgola mobile → divisione **reale**;
- se entrambi sono interi → divisione **con troncamento**: `5 / 2` vale **2**.

**Il bug della media.** Con `int somma, n;` e `double media;`, `media = somma / n;` è **sbagliato**: la divisione si fa fra interi (5/2 = 2) e solo dopo il risultato viene convertito in `2.0`. È un bug che scappa facilmente perché il risultato "a spanne sembra giusto".

**Resto:** `a % b` è il resto della divisione intera, `a / b` il quoziente.

---

## 7. Il cast

`(tipo) espressione` restituisce lo **stesso valore convertito in un altro tipo**, solo temporaneamente.

- Per correggere la media: `media = somma / (double) n;` (o `(double) somma / n`): basta che **uno** dei due operandi sia `double` e la divisione diventa reale. Con 5 e 2 si ottiene 2,5.
- Non serve dichiarare `n` come `double`: magari nel resto dell'algoritmo deve essere intero. Si converte solo dove serve.
- Negli assegnamenti la conversione è automatica (`double z; z = n;` funziona da solo): lì il cast è superfluo.
- Bisogna essere sicuri che il cast venga applicato **prima** della divisione: in caso di dubbio si consulta la **tabella delle precedenze** o si mettono parentesi.

---

## 8. Relazionali, logici, vero e falso

- Relazionali: `<`, `>`, `<=`, `>=`, **`==`** (uguale), **`!=`** (diverso).
- In C non esiste un tipo "vero/falso": è tutto numeri. Convenzione: **0 = falso, diverso da 0 = vero**. Quindi è **sbagliato** controllare `== 1` per "vero": si confronta con 0.
- **Logici:** `&&` (AND), `||` (OR), `!` (NOT).
  - AND: vero solo se **entrambi** veri (vengo in auto da solo se ho la patente **e** l'auto).
  - OR: vero se **almeno uno** è vero (patente e auto, oppure mi dà un passaggio qualcuno).
  - NOT inverte: per la condizione di un ciclo, invece di ragionare al contrario si scrive `!(a == b)`. Non a caso il diverso è `!=`.
- Le leggi di De Morgan si possono usare, ma l'importante è che il programma sia giusto (un errore logico può far precipitare una sonda spaziale).

---

## 9. L'assegnazione è un operatore

- In C `x = espressione` è a sua volta un'**espressione**: ha come valore quello assegnato e, come effetto collaterale, lo lascia nella variabile. Utilissimo e pericoloso.
- **Utile:** si potrà leggere e confrontare in un colpo solo nella condizione del while (vedi §17).
- **Pericoloso:** `if (a = b)` invece di `if (a == b)` mette `b` in `a` e poi controlla se quel valore è diverso da zero. Il compilatore lo accetta (i più recenti almeno avvisano).
- `z = y = x = 10;` assegna 10 a tutti: non va usato, ma va saputo leggere.
- **Operatori compatti:** `x += 20` equivale a `x = x + 20`. Servono quando a sinistra c'è un nome lungo (es. un campo di una struttura dati complessa): non bisogna ricontrollare che i due lati siano uguali. Di solito si usano con `+`.
- **`++` e `--`:** incrementano o decrementano di 1 come effetto collaterale. `contatore++;` diventa il modo normale di incrementare un contatore.
  - `k++` vale il valore **vecchio** e poi incrementa; `++k` incrementa e vale il **nuovo**. Con $k = 7$: `x = k++` dà $x = 7$, $k = 8$; `x = ++k` dà $x = 8$, $k = 8$. Servirà con gli indici dei vettori.
  - **Vietato** usare più volte la stessa variabile in un'espressione con `++` o `--` (`i = i++`, `z = i++ * (i - 1)`): il risultato **non è definito**. Usarli poco e in modo standard: "invito al lato oscuro".
- **Il punto e virgola** termina qualsiasi espressione, anche inutile (`k + 1;`) o vuota (`;`). Ecco perché `while (cnt < n);` con il punto e virgola gira all'infinito: il corpo del ciclo è l'istruzione vuota, e la graffa dopo apre solo un blocco qualsiasi.

---

## 10. Espressione condizionale e precedenze

- `x = (a > b) ? k : k / 2;` vale `k` se la condizione è vera, `k / 2` se è falsa. Equivale a un if-else; va saputa leggere ma si userà raramente (somiglia al SE di Excel).
- La **tabella delle precedenze** non va imparata a memoria (non ci saranno domande del tipo "chi ha la precedenza su chi"), ma bisogna sapere che esiste e saperla trovare. Le parentesi non fanno mai male e rendono il codice più leggibile.
- Operatori bit a bit: rimandati.

---

## 11. Prove intermedie ed esame

- **Prima prova intermedia:** probabilmente nella **prima metà di novembre**, su codifiche, basi del C e semplici algoritmi fino a funzioni e vettori. È a **quiz con domande chiuse** e correzione automatica; dà accesso alla prova successiva. Non va sottovalutata: negli anni scorsi non tutti l'hanno superata.
- **Seconda prova:** a **fine dicembre**, prima delle vacanze. Scrivere un programma come nella parte di programmazione di un tema d'esame, **con carta e penna** (si valuta il progetto). Si può fotografare l'elaborato, poi a casa lo si ricopia al computer, lo si corregge (punti e virgola, dichiarazioni dimenticate; sperabilmente non l'algoritmo) e lo si carica su **VPL** (il modulo di Moodle che compila ed esegue i programmi). All'orale si difende l'elaborato e si spiega cosa si è dovuto correggere.
- **Gennaio:** prova scritta solo su **strutture dati e algoritmi** (porzioni di codice e domande aperte), poi l'orale.
- Le prove di programmazione e di strutture dati **non sono bloccanti**: si discutono all'orale. L'orale delle prove intermedie si fa prima del primo appello; chi non le supera ha comunque tutti gli appelli regolari.

---

## 12. Strutture di controllo in C

Si usano quelle già note: if, if-else, while, do-while (switch e for rimandati; il for in C è solo un while scritto diversamente).

- **Graffe con una sola istruzione:** si possono omettere, ma con cautela. Se poi si aggiunge una seconda istruzione indentata sotto l'if senza graffe, **non** fa parte dell'if: al compilatore l'indentazione non interessa. All'inizio meglio mettere sempre le graffe.
- `else { }` vuoto e `if (c) { } else { ... }` con il ramo vero vuoto sono **sbagliati**: si scrive `if (!(c)) { ... }`. Il prof non vuole vederlo: è il segno di chi non sa usare il not.
- **If annidati senza graffe:** l'`else` si lega sempre all'**if più vicino**, comunque sia indentato. Aggiungendo un if interno senza graffe si può cambiare il significato del programma. Si racconta che una capsula Mercury sia caduta per un errore di questo tipo.
- **`else if`** non è un'istruzione nuova: è un else il cui unico contenuto è un if, scritto sulla stessa riga togliendo graffe e a capo. Esempio: "pari? altrimenti divisibile per 3? altrimenti per 5? altrimenti nessuno". Comodo con molte alternative in fila, senza spostare il codice verso destra.
- **`break` e `continue` sono vietati:** equivalgono al GOTO e rompono la programmazione strutturata (il `break` si userà solo nello switch).
- **Programma bloccato:** con il punto e virgola dopo il while, il programma della potenza resta fermo senza stampare nulla. Si interrompe con **Ctrl+C** e si cerca il punto con delle `printf`.

---

## 13. Esercizi sulle espressioni (in aula)

- **Dichiarare variabili** della dimensione minima necessaria (a byte interi) per certi dati: lasciato come esercizio.
- **Valori crescenti:** `a < b < c < d` vale in matematica ma **non in C**: `a < b` dà 0 o 1, che poi viene confrontato con `c`… Il compilatore lo accetta, ma non significa nulla. Corretto: `a < b && b < c && c < d`.
- `(a < b) ? 1 : 0` è inutile: `a < b` vale già vero o falso.
- **$n$ pari:** l'espressione è `n % 2 == 0` (non un if, che è una struttura di controllo).
- **$n$ pari oppure maggiore di 10:** `n % 2 == 0 || n > 10`. È l'"oppure" **inclusivo** dell'OR logico, diverso dall'oppure esclusivo del linguaggio comune ("vino oppure acqua").
- **`ch` è una vocale:** confronti con `==` uniti da `||` per `'a'`, `'e'`, `'i'`, `'o'`, `'u'` e le maiuscole.
- Lasciati come esercizio: media di tre numeri, area di un triangolo, velocità finale nel moto uniformemente accelerato.

---

## 14. Dall'algoritmo al C: il fattoriale

Si copia l'algoritmo testuale nel file `.c`, lo si trasforma in **commenti** (`//`) e sotto ogni riga si scrive la traduzione: se il programma non funziona, si può controllare se l'errore è nella traduzione. Si dichiarano le variabili man mano necessarie, `leggi n` diventa `printf` + `scanf("%d", &n);`, la freccia diventa `=`, l'incremento può diventare `termine_corrente++`. Le strutture di controllo sono già scritte come in C. Non si ripensa l'algoritmo: si **traduce riga per riga**.

- **Errori di compilazione:** il compilatore segnala un errore alla riga 11 ("manca un `;` prima di `scanf`"): in realtà il punto e virgola mancava alla riga **prima**; il compilatore se ne accorge solo dopo.
- **Overflow:** 4! = 24, 5! = 120, 6! = 720 vanno bene, ma più avanti i risultati diventano strani, fino a valori più piccoli dei precedenti. Con `int` a 32 bit si arriva a circa $\pm 2$ miliardi: $13! \approx 6{,}2$ miliardi non ci sta più. Il bit di overflow viene impostato ma nessuno lo controlla (vedi lezione 03). Si può spostare il limite con `int64_t`, ma per numeri enormi (es. crittografia, con migliaia di bit) servono librerie che spezzano i calcoli a blocchi; più avanti si scriverà una "supersomma" con tantissime cifre.

---

## 15. Sistema S3

Uno studente ha mostrato in aula il portale **S3**: iscrizione agli appelli (servirà anche per le **prove intermedie**), carriera, mobilità (Erasmus), tirocini, bandi, questionari. Il **questionario di valutazione della didattica** si compila dai due terzi del corso ed è obbligatorio prima della prima iscrizione all'esame: il prof chiede di compilarlo con criterio e non all'ultimo momento.

---

## 16. Esercizi proposti (da Moodle)

- **Fibonacci:** i primi due termini sono 0 e 1, ogni termine successivo è la somma dei due precedenti (0, 1, 1, 2, 3, 5, 8, …).
- Massimo e minimo, primo e secondo massimo, valore più vicino (anche con due risultati): tradurre gli algoritmi già fatti e pensare ai dati di test.
- **Ricerca di un valore**, stampando **quante volte** è stato trovato (così la ricerca arriva per forza in fondo; il perché si capirà con le funzioni).
- **MCD:** per tentativi, decrementando di 1 finché si trova un divisore comune; oppure con il **metodo di Euclide** (sottrazioni successive del più piccolo dal più grande).
- **Radice quadrata con il metodo di Newton:** $n_1$ parte dal radicando, $n_2$ da 1; a ogni passo $n_1$ diventa la semisomma $\frac{n_1 + n_2}{2}$ e $n_2 = \frac{\text{radicando}}{n_1}$. I due valori convergono alla radice (rapidamente); se il radicando non è un quadrato perfetto ci si ferma quando $|n_1 - n_2|$ è minore della precisione voluta (di nuovo il valore assoluto, come nel seno).
- Equazione di secondo grado e potenza: ritradurre gli algoritmi.

---

## 17. Lettura di un numero con `getchar`

Traduzione dell'algoritmo della lezione 07:

- `cifra_letta` è un **`char`** (contiene un codice ASCII).
- **`getchar()`** (senza argomenti) restituisce il codice ASCII del **prossimo carattere** digitato. I tasti finiscono in un **buffer** che il programma riceve solo quando si preme **Invio**; ogni `getchar` ne consuma uno (`'1'`, `'2'`, `'7'`, `'\n'`).
- Il resto era già C: `pippo = pippo * 10 + (cifra_letta - '0');`.

Primo tentativo: stampava "ho letto il numero 10" perché stampava `cifra_letta` (il codice di `'\n'`) invece di `pippo`. Corretto, con 127 stampa 127. Con una traccia (`%c` stampa il **simbolo** di un codice ASCII) si vede `pippo` passare da 1 a 12 a 127.

**Lettura dentro la condizione.** Visto che l'assegnazione è un'espressione:

```c
while ((cifra_letta = getchar()) != '\n')
{
   pippo = pippo * 10 + (cifra_letta - '0');
}
```

Le **parentesi** intorno all'assegnazione sono indispensabili: senza, verrebbe fatto prima il confronto `!=` e in `cifra_letta` finirebbe il risultato del confronto. Così sparisce la doppia lettura (prima del ciclo e alla fine del corpo): è la struttura classica del C per le sequenze con sentinella.

---

## Esercizi proposti dal prof (da fare)

- Studiare sul libro le parti formali: costanti, identificatori, separatori, dichiarazioni, operatori.
- Esercizi su Moodle: dichiarazione di variabili della dimensione minima, espressioni, programmini (media di tre numeri, area del triangolo, moto uniformemente accelerato).
- Tradurre in C e provare: equazione di secondo grado, potenza, fattoriale, Fibonacci, massimo e minimo, primo e secondo massimo, ricerca di un valore (contando le occorrenze), valore più vicino (anche con due risultati), MCD (per tentativi e con Euclide), radice quadrata con Newton.
- Sperimentare con `getchar` e con la lettura dentro la condizione del while.
