# 05 LEZ UNIVERSITA' – Esercizi su complemento a 2 e floating point, traccia della computazione, come costruire un algoritmo con il while, media con contatore e con sentinella, forma testuale degli algoritmi, fattoriale e seno con lo sviluppo in serie

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 06/10/2026, videolezioni ore 14:38 (1 h 31 min), ore 16:32 (54 min) e ore 17:48 (35 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Testimonianza di una studentessa più grande e prove intermedie
2. Esercizio: somma in complemento a 2 su 16 bit e overflow
3. Esercizio: decodificare un numero in virgola mobile
4. Esercizio di logica: trovare la base
5. Traccia della computazione dell'algoritmo della potenza
6. Media di $n$ voti: lunghezza nota (contatore)
7. Media con valore sentinella
8. Il procedimento per costruire un algoritmo con un ciclo
9. Forma testuale degli algoritmi (sintassi tipo C) e commenti
10. Fattoriale
11. Seno di $x$ con lo sviluppo in serie (do-while)
12. Valore assoluto e if con il ramo vero

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 06/10)
- Raccolta di esercizi, procedimento per costruire gli algoritmi (nei lucidi) ed esercizi svolti in aula sono su Moodle, non riprodotti qui

---

## 1. Testimonianza e avvisi

- Una studentessa che sta facendo la tesi con il prof ha raccontato la sua esperienza: **stare al passo**, venire a lezione, non avere paura di fare domande (anche banali) al prof, a ricevimento, sul forum o fra compagni. È uno dei pochi corsi molto pratici dei tre anni.
- Il prof ricorda le **prove intermedie**: permettono di superare l'esame prima degli appelli ufficiali.
- Gli esercizi vanno provati prima della correzione in aula: se non li si è mai visti, la spiegazione serve a poco.

---

## 2. Esercizio: $8000_{16} + FFFF_{16}$

**Il contesto conta.** Si lavora su **16 bit** (4 cifre esadecimali) in **complemento a 2**. Facciamo questi conti per capire cosa succede nei circuiti, non per amore della base 2.

**Attenzione.** Se i numeri sono già scritti così, **sono già in complemento a 2**: non bisogna complementarli di nuovo. Il complemento a 2 si applica se l'esercizio dà numeri decimali con il segno (es. "$-27 + 10$ su 16 bit").

**Svolgimento.** $1000\,0000\,0000\,0000 + 1111\,1111\,1111\,1111 = 0111\,1111\,1111\,1111$ con un riporto perso. $C_n = 1$, $C_{n-1} = 0$: **overflow**.

**Verifiche.**

- Due negativi (iniziano per 1) danno un positivo (inizia per 0): impossibile.
- In decimale: $FFFF = -1$ (tutti uni); $8000$ è il numero più negativo, $-2^{15} = -32768$ (caso particolare: complementandolo resta uguale, e l'1 iniziale contribuisce al valore). La somma vera sarebbe $-32769$, fuori dall'intervallo $[-2^{15},\ 2^{15} - 1]$.

Ma il circuito non può saperlo dai valori: lo sa solo dai riporti $C_n$ e $C_{n-1}$.

---

## 3. Esercizio: decodificare $3E000000_{16}$ (singola precisione)

Le cifre esadecimali sono solo un modo compatto di scrivere i bit: i campi del floating point **non coincidono** con le cifre, quindi bisogna passare ai bit.

$3 = 0011$, $E = 1110$ ($F - 1$), poi tutti zeri:

$$\underbrace{0}_{\text{segno}}\ \underbrace{0111\,1100}_{\text{esponente}}\ \underbrace{000\dots0}_{\text{mantissa}}$$

- Segno $0$ → positivo.
- Mantissa tutta a zero → $1{,}0$ (l'1 è sottinteso per standard).
- Esponente $01111100$: trucco del prof, è $01111111 - 11 = 127 - 3 = 124$. In eccesso 127: $124 - 127 = -3$.

$$N = +1{,}0 \cdot 2^{-3} = 0{,}001_2 = 0{,}125$$

Questi conti li fanno le librerie di input/output, ma serve sapere che le cifre sono finite: le conversioni si fermano a un certo punto e nasce un arrotondamento. Per questo esistono formati con più bit.

---

## 4. Esercizio di logica: in che base vale $AB + 1 = B0$?

- Nella colonna di destra $B + 1$ dà $0$ con riporto: lo si capisce perché a sinistra $A$ è diventato $B$.
- $B + 1 = 0$ con riporto vuol dire che $B$ è l'**ultima cifra** della base (come $9 + 1$ in base 10). Quindi $B = x - 1$, cioè $x = B + 1 = C$: **base 12**.
- Senza riporto (es. $AB + 1 = AC$) la base non si potrebbe determinare (13, 14, 16…); con "$C0$" l'esercizio non avrebbe senso.

---

## 5. Traccia della computazione

**L'idea.** Si esegue l'algoritmo **a mano**, mettendosi nei panni del computer: "diventare stupidi", eseguire riga per riga senza pensare a cosa dovrebbe venire. Si costruisce una tabella con le variabili in colonna e il tempo che scorre verso il basso.

**Le variabili come scatole.** Ogni variabile è un contenitore con un nome; fra una scrittura e la lettura successiva il valore non cambia. Il processore fa una cosa alla volta, quindi deve "mettere da parte" ciò che gli servirà dopo (come il contatore).

**Con i numeri** ($x = 3$, $n = 2$):

| passo | $cnt$ | $cnt < n$ | $y$ |
|:-:|:-:|:-:|:-:|
| inizio | 0 | vera | 1 |
| 1° giro | 1 | vera | 3 |
| 2° giro | 2 | falsa ($2 < 2$ no) | 9 |

Si esce e si stampa $9$.

**A cosa serve.** Verificare l'algoritmo prima di scrivere il programma e capire come lavora davvero l'esecutore. Il programmatore tende ad affezionarsi al suo codice ("ogni scarrafone è bello a mamma sua"): bisogna avere il coraggio di metterlo in crisi con i casi scomodi.

**Domanda in aula.** L'algoritmo vale per esponenti non negativi; con base negativa funziona (i segni si moltiplicano), con esponente negativo servirebbe un algoritmo diverso, con le divisioni.

---

## 6. Media di $n$ voti con lunghezza nota

**L'idea.** Media = somma dei valori diviso il loro numero. Come per la potenza, la somma parte dall'**elemento neutro**, $0$, e somma **tutti** i valori, primo compreso (il primo non è un caso speciale e viene letto dentro il ciclo).

**Primo livello.** Leggi $n$; leggi e somma gli $n$ valori; media $\leftarrow$ somma $/ n$; stampa la media. Solo il secondo blocco richiede un algoritmo.

**Il ciclo.**

- inizializzazioni: $somma \leftarrow 0$, $cnt \leftarrow 0$;
- condizione: $cnt < n$;
- corpo: leggi valore; $somma \leftarrow somma + valore$; $cnt \leftarrow cnt + 1$.

Con $n = 0$ il ciclo non fa giri, ma poi si calcolerebbe $0 / 0$: per prudenza servirebbe un if-else prima della divisione.

**Perché non il do-while?** Esegue sempre almeno un giro: con una sequenza vuota (es. la media dei voti di chi non ha ancora dato esami) proverebbe a lavorare su un valore che non esiste. Il while va sempre bene.

---

## 7. Media con valore sentinella

**L'idea.** Di solito la lunghezza della sequenza **non si sa prima** (come gli articoli alla cassa del supermercato): la sequenza finisce con un **valore sentinella**. Qui, con valori non negativi, la sentinella è $-1$.

**L'algoritmo.**

```
somma <- 0;
cnt <- 0;
leggi valore;
while (valore != -1)
{
   somma <- somma + valore;
   cnt <- cnt + 1;
   leggi valore;
}
```

- Il valore va letto **prima** del ciclo, perché la condizione lo usa; poi va letto il successivo alla fine di ogni giro.
- Il contatore serve per la media, ma non controlla il ciclo: lo controlla il valore letto.
- Funziona anche con la sequenza vuota (si inserisce subito $-1$).

**Traccia** con $10, 7, -1$: somma $0 \to 10 \to 17$, contatore $0 \to 1 \to 2$, poi $-1$ fa uscire.

**Proposte scartate.**

- Spostare la lettura in altri punti per "aggiustare" il caso iniziale: crea casi speciali e variabili incoerenti con il loro significato. Da evitare.
- Un ciclo **for**: nella programmazione strutturata non esiste; in C il for è solo un altro modo di scrivere un while.
- Tornare indietro **prima** della lettura per scriverla una volta sola: funzionerebbe, ma **non è un blocco strutturato**. In C si potrà ottenere un effetto simile mettendo la lettura dentro la condizione.

---

## 8. Il procedimento per costruire un algoritmo (da "tatuarsi")

1. **Individuare le operazioni ripetute** pensando a cosa si farebbe a mano → si parte a colpo sicuro con un **while**.
2. **Definire la condizione**: deve essere vera finché si continua. Se viene in mente solo la condizione di uscita $X$, si scrive "non $X$" senza sforzarsi di invertirla (per invertire condizioni complesse servirebbero le leggi di De Morgan).
3. **Inizializzazioni** prima del ciclo, per poter valutare la condizione già al primo giro (es. contatore a 0, lettura del primo valore).
4. **Aggiornamento** nel corpo: qualcosa che riguarda la condizione deve cambiare, altrimenti il ciclo è infinito.
5. Solo ora, con la parte di controllo che "gira il numero giusto di volte", si riempie il **corpo** (con le eventuali inizializzazioni, es. elemento neutro) e le **operazioni finali** dopo il ciclo (es. la divisione per la media).

---

## 9. Forma testuale degli algoritmi

I diagrammi a blocchi sono scomodi: si passa a una forma testuale che ricalca il C.

- **Blocco:** `{` istruzioni terminate da `;` `}`. Le graffe sulla tastiera italiana sono scomode (il prof consiglia la tastiera inglese a chi compra un computer per programmare).
- **Indentazione:** obbligatoria per la leggibilità (il prof usa **3 spazi**). I programmi devono essere leggibili da chiunque ci lavori.
- `if (condizione) { ... }` e `if (condizione) { ... } else { ... }`
- `while (condizione) { ... }`
- `do { ... } while (condizione);` — il **punto e virgola** dopo la condizione c'è **solo nel do-while**, non nel while né nell'if: un punto e virgola nel posto sbagliato in C fa danni.
- Moltiplicazione con `*`; minore o uguale con `<=` (i simboli matematici non sono nell'ASCII standard); nomi delle variabili senza spazi, con il trattino basso (es. `seno_di_x`).
- **Commenti** fra `/*` e `*/`: quando si raffina un passo, la versione meno dettagliata non si cancella ma si commenta, così resta scritto cosa si voleva fare.

La potenza diventa:

```
input x; input n;
y <- 1;
/* ripeti n volte y <- y * x */
cnt <- 0;
while (cnt < n)
{
   y <- y * x;
   cnt <- cnt + 1;
}
stampa y;
```

---

## 10. Fattoriale

$n! = n \cdot (n-1) \cdots 2 \cdot 1$.

Raffinamenti successivi: leggi $n$, calcola $n!$, stampa $n!$ (calcolo separato dall'input/output, come sarà nei programmi) → "moltiplica tutti i valori da 1 a $n$" → iterazione di moltiplicazioni → while:

```
n_fatt <- 1;               /* elemento neutro del prodotto */
termine_corrente <- 1;
while (termine_corrente <= n)
{
   n_fatt <- n_fatt * termine_corrente;
   termine_corrente <- termine_corrente + 1;
}
```

- Qui la condizione è `<=` perché anche $n$ va moltiplicato (il termine corrente non è un contatore di giri fatti).
- **Regola:** una variabile va sempre **inizializzata prima di usarla**: al primo giro `n_fatt` deve già contenere qualcosa.
- Si può anche andare a ritroso da $n$ a 1: è questione di gusto.

---

## 11. Seno di $x$ con lo sviluppo in serie

$$\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$$

**Il trucco.** Anche $x$ ha la stessa forma: $\frac{x^1}{1!}$. Quindi ogni termine è $\pm \frac{x^{i}}{i!}$ con $i$ dispari, e potenza e fattoriale sono algoritmi già scritti (si riusano).

**Quando fermarsi.** Si somma finché il termine appena calcolato non diventa più piccolo della **precisione richiesta** (es. $10^{-6}$, in C `1e-6`). Per saperlo bisogna aver **già calcolato** il termine: finalmente un caso in cui è comodo il **do-while**.

```
seno_di_x <- 0;       /* elemento neutro della somma */
indice_corrente <- 1;
segno <- 1;
do
{
   termine_calcolato <- segno * x^indice_corrente / indice_corrente!;
   seno_di_x <- seno_di_x + termine_calcolato;
   segno <- -segno;
   indice_corrente <- indice_corrente + 2;
}
while (!(|termine_calcolato| < precisione_richiesta));
```

- **Segni alterni:** invece di formule con $(-1)^{\dots}$ ("farsi male"), una variabile `segno` che vale $+1$ e $-1$ e si inverte a ogni giro.
- L'indice avanza **di 2 in 2** (solo dispari).
- La condizione di uscita è "termine più piccolo della precisione": si scrive con il **non** davanti. Va usato il **valore assoluto**, perché i termini sono anche negativi.
- La potenza non è un operatore del C: servirà una funzione.

---

## 12. Valore assoluto e if con il ramo vero

Esercizio in aula (soluzioni postate con foto sul forum Moodle). Una soluzione arrivata: "se $x > 0$ non fare nulla, altrimenti $x \leftarrow -x$". In forma testuale si vede il problema: verrebbe un if-else con il **ramo vero vuoto**.

**Regola:** se c'è una sola cosa da fare, va nel **ramo vero**; se serve, si inverte la condizione con il non:

```
if (!(x > 0))
{
   x <- -x;
}
```

Questi piccoli algoritmi (valore assoluto, potenza, fattoriale) diventeranno **funzioni** del C, moduli separati e riusabili: inutile ricopiarli dentro gli altri algoritmi.

Il prof invita a sbagliare liberamente negli esercizi inviati: le soluzioni sbagliate sono le più utili per capire.

---

## Esercizi proposti dal prof (da fare)

- Rifare da soli la traccia della computazione e riprogettare l'algoritmo della media con sentinella.
- Dalla raccolta su Moodle, con diagramma di flusso **e** forma testuale: fattoriale, radici dell'equazione di secondo grado (casi $\Delta > 0$, $\Delta = 0$, $\Delta < 0$ con radici complesse coniugate, con if-else annidati), seno di $x$ con lo sviluppo in serie.
- Scrivere il micro-algoritmo del valore assoluto (diagramma e forma testuale).
- Altri esercizi sulle somme in complemento a 2 e sul floating point delle slide.
