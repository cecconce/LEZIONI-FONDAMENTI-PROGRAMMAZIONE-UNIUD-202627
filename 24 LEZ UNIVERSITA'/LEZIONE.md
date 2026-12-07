# 24 LEZ UNIVERSITA' – Nomi abbreviati e inversione delle parole, laboratori su vettori e stringhe (resto in monete, strcmp, complemento a 2, palindromi, formato della data), supersomma di numeri lunghi, il codice scritto da un'IA

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 23/11/2026, videolezione ore 10:36 (1 h 45 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Programma della settimana
2. Nomi abbreviati: l'algoritmo in fasi
3. Invertire le singole parole di una stringa
4. Laboratorio sui vettori: il resto in monete
5. Laboratorio sulle stringhe: `strcmp`, complemento a 2, palindromi, conversione della data, `sprintf`
6. Supersomma: sommare numeri più grandi di 64 bit
7. Supersomma in C
8. Vibe coding: la stessa supersomma scritta da un'IA

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 23/11)
- Testi dei laboratori su vettori e stringhe (con l'elenco di frasi palindrome per il collaudo) su Moodle, non riprodotti qui

---

## 1. Programma della settimana

Oggi ancora stringhe; poi **vettori multidimensionali** (che permettono i vettori di stringhe) e infine le **struct**, per rappresentare informazioni sempre più articolate. Gli algoritmi su stringhe e vettori sono in genere sequenze di cicli semplici che, messi in fila, risolvono problemi complessi.

---

## 2. Nomi abbreviati

Da "Della Valle di Sotto, Pier Luigi" a "P. L. Della Valle di Sotto". Si fa come a mano, **in fasi**:

1. **Cerca la virgola:** `i = 0; while (s[i] != ',') i++;` (equivale a `for (i = 0; s[i] != ','; i++);`, che ha come corpo un `;` e a qualcuno non piace).
   1 bis. **Saltala:** `i++`.
2. **Fino alla fine della stringa prendi solo le iniziali**, con la stessa strategia del **word count**: un flag `in_parola` e un solo ciclo `while (s[i] != '\0')`, senza cicli annidati (con un ciclo interno è facile arrivare in fondo alla stringa e perdere il controllo nel ciclo esterno). Quando si entra in una nuova parola si copia l'iniziale nel risultato e poi `'.'` e `' '`:
   ```c
   str_risultato[j] = s[i];
   j++;
   str_risultato[j] = '.';
   j++;
   str_risultato[j] = ' ';
   j++;
   ```
   `j` (che parte da 0) è sempre l'indice del prossimo carattere da riempire. Scrivere `str_risultato[j++] = ...` fa la stessa cosa (usa il valore attuale e poi incrementa), ma è più "da nerd".
3. **Torna all'inizio e copia il cognome** fino alla virgola esclusa: `i = 0`, ma `j` **non** si azzera (si continua a scrivere dopo le iniziali):
   ```c
   i = 0;
   while (s[i] != ',')
   {
      str_risultato[j] = s[i];
      i++;
      j++;
   }
   ```
4. **Termina** con `'\0'`: la stringa è stata costruita carattere per carattere.

Si può assumere che il **formato sia rispettato** (non serve controllare che l'iniziale sia maiuscola): non è robustissimo, ma va bene per l'esercizio. È il lavoro tipico di quando si deve interpretare un file con un formato particolare: passare da una sequenza di codici ASCII a un'**informazione strutturata** (qui: una parte è il nome, una il cognome).

---

## 3. Invertire le singole parole

Esercizio del laboratorio. Stessa struttura del word count:

- quando si **entra** in una parola si salva `indice_inizio_parola = i`;
- quando se ne **esce** (si era in parola e il carattere corrente è un separatore) si salva `indice_fine_parola = i - 1`;
- si passa la coppia di indici a una funzione che inverte una **sottostringa** con il metodo dei due indici che convergono verso il centro (si ferma quando si incontrano o si incrociano).

Si potrebbe anche usare la funzione che inverte un vettore intero, passandole l'indirizzo `s + indice_inizio` e la dimensione `indice_fine - indice_inizio + 1` (sono puntatori), ma è meno comprensibile: meglio una funzione con indice di inizio e di fine espliciti.

---

## 4. Laboratorio sui vettori: il resto in monete

Il laboratorio sui vettori (da caricare in WPL) comprende istogrammi, ricerca lineare, scorrimento circolare (partire dal fondo) e il **calcolo del resto in monete**.

- Un vettore con i **valori** delle monete in centesimi: 1, 2, 5, 10, 20, 50, 100, 200.
- Un vettore di **contatori**, tutti a 0: quante monete di ciascun tipo dare.
- Si parte dalla moneta più grande; finché il resto non è 0: se il resto è $\ge$ valore della moneta corrente, si incrementa il suo contatore e si sottrae il valore dal resto; altrimenti si passa alla moneta immediatamente più piccola.

**Con i numeri:** resto 5,20 € = 520 centesimi. 520 ≥ 200 → una moneta da 2 €, resta 320; 320 ≥ 200 → un'altra, resta 120; 120 < 200 → si scende; 120 ≥ 100 → una da 1 €, resta 20; 20 < 100 e 20 < 50; 20 ≥ 20 → una da 20 centesimi, resta 0. Fine.

**Variante più veloce:** invece di togliere una moneta per volta, numero di monete = `resto / valore` (divisione intera) e nuovo resto = `resto % valore`. Se divisione intera e modulo non sono chiari, va benissimo la versione una moneta per volta.

---

## 5. Laboratorio sulle stringhe

Concatenazione, inserimento (già vista), e poi:

- **`strcmp`:** si avanza finché i caratteri sono uguali **e nessuna delle due stringhe è finita** (`s[i] != '\0' && t[i] != '\0'`). Alla prima differenza decide il codice ASCII maggiore (quella stringa viene dopo). Insidia: se una stringa finisce prima, quella **più corta viene prima** (una stringa precede la stessa stringa seguita da altro); se finiscono insieme sono uguali → 0.
- **Complemento a 2** su una stringa di '0' e '1': partendo dal **fondo** si copiano gli zeri fino al primo 1 compreso, poi si copiano **invertiti** tutti gli altri bit. Insidia: con il numero 0 l'1 non arriva mai; la condizione deve fermarsi anche all'inizio della stringa.
- **Palindromi:** una parola o frase che si legge uguale nei due versi (radar, oro, "o mordo tu un oro o aro un autodromo"; nell'elenco su Moodle ce ne sono molte, e in rete moltissime). Due indici, dall'inizio e dalla fine, che si **confrontano** (invece di scambiarsi come nella reverse) e convergono: alla prima differenza non è palindroma; se gli indici si incontrano senza differenze, lo è. Nelle frasi si **saltano gli spazi**: se uno dei due caratteri è uno spazio si sposta solo quell'indice e si rimanda il confronto al giro dopo.
- **Conversione del formato della data** (esercizio a cui il prof tiene molto): da "2006-02-14" (mese e giorno anche a una cifra) a "14 febbraio dell'anno 2006". Si estraggono i pezzi con cicli successivi (fino al primo `-`, poi fino al secondo, …) e la data va rappresentata **internamente con tre interi**: tenerla come stringhe è "profondamente, infinitamente sbagliato". La forma nativa di una data sono tre numeri, con cui si può calcolare il giorno successivo, la differenza fra date, il controllo di validità.
- **`sprintf`:** come la `printf`, ma scrive in una **stringa** passata come primo argomento:
  ```c
  sprintf(s, "%d %s dell'anno %d", giorno, nome_mese, anno);
  ```
  La stringa si può poi stampare o passare ad altre funzioni. Come ottenere "febbraio" dal numero 2 si vedrà con i **vettori di stringhe**.

---

## 6. Supersomma: l'idea

Sommare due numeri **più grandi** di quelli rappresentabili. È una versione semplificata di un problema concreto: in **crittografia** si fanno operazioni su numeri di migliaia di cifre (migliaia o decine di migliaia di bit), che non stanno in 64 bit; si spezzano in un vettore di parti e si scrivono funzioni che lavorano iterativamente sulle parti.

Qui i due numeri sono **stringhe** di cifre decimali (al massimo 256 caratteri compreso `'\0'`, che è anche il limite pratico dell'input da tastiera) e la funzione `supersomma(a, b, c)` scrive il risultato nella stringa `c`.

**Con i numeri:** 127 + 34 si fa **per colonne da destra**: 7 + 4 = 11, scrivo 1 e riporto 1; 2 + 3 + 1 = 6; resta solo l'1 di 127 → 161. Cioè:

- si parte dall'**ultimo carattere** di ciascuna stringa;
- si sommano le cifre finché ci sono in entrambe; poi si somma la cifra della stringa rimasta con il riporto;
- per non avere casi speciali, il **riporto parte da 0** anche alla prima colonna;
- il risultato è lungo al massimo **il più lungo dei due + 1** (l'eventuale ultimo riporto): ci si tiene sempre un posto in più, dove alla fine va il riporto oppure uno spazio (poi, volendo, si può far scorrere tutto a sinistra).

```
posiziona gli indici al fondo delle due stringhe
posiziona l'indice di c al massimo fra ia e ib, più 1
riporto = 0
while (ci sono caratteri in a e in b)
   somma a[ia], b[ib] e riporto, aggiornando il riporto; decrementa gli indici
while (ci sono caratteri in a)   somma a[ia] e riporto ...
while (ci sono caratteri in b)   somma b[ib] e riporto ...
scrivi l'eventuale riporto oppure uno spazio
```

(Gli `if (a non è finita)` / `else if (b non è finita)` attorno agli ultimi due while sono superflui, perché la condizione del while li comprende già, ma rendono la lettura più chiara.)

---

## 7. Supersomma in C

- **Indice dell'ultima cifra:** `strlen` è l'indice di `'\0'` (in "ciao" il terminatore ha indice 4), quindi `ia = strlen(a) - 1; ib = strlen(b) - 1;`.
- **Indice di c** con l'operatore condizionale `? :` (condizione, valore se vero, valore se falso):
  ```c
  ic = (ia > ib) ? (ia + 1) : (ib + 1);
  c[ic + 1] = '\0';   /* subito, prima di dimenticarlo: c ci arriva non inizializzata */
  ```
- **Una colonna:** cifra = codice ASCII meno `'0'` (come nella lettura di un numero); la somma può arrivare a 19, quindi si separano riporto e cifra con **divisione intera e modulo**; per riscrivere la cifra si rifà il codice ASCII sommando `'0'`.
  ```c
  while (ia >= 0 && ib >= 0)
  {
     somma = (a[ia] - '0') + (b[ib] - '0') + riporto;
     riporto = somma / 10;
     c[ic] = '0' + somma % 10;
     ia--;
     ib--;
     ic--;
  }
  ```
  Scorrendo all'indietro, "ci sono ancora caratteri" vuol dire indice $\ge 0$. Per i due cicli successivi si copia lo stesso blocco togliendo `b` (o `a`).
- **Alla fine:** `if (riporto > 0) c[ic] = '0' + riporto; else c[ic] = ' ';` (il riporto fra due cifre decimali è al massimo 1).
- In alternativa al modulo: `if (somma < 10)` la cifra è `somma`, altrimenti si sottrae 10 e il riporto è 1.
- Main: tre stringhe da 256, lettura con `scanf("%s")`, chiamata, `printf("a + b = %s\n", c)`; serve `#include <string.h>` per `strlen`. Si assume che l'utente scriva solo cifre.
- Prove: 1 + 1 = " 2" (con lo spazio iniziale riservato al riporto); 9 + 1 = 10; 99 + 1 = 100 (il riporto si propaga); con numeri lunghissimi il risultato è giusto, anche oltre ciò che starebbe in 64 bit.

---

## 8. Vibe coding: la supersomma scritta da un'IA

Il prof ha dato lo stesso testo come prompt a un assistente di IA per il codice. Il programma funziona, ma è istruttivo:

- dichiarazioni con inizializzazioni complesse, autoincrementi dentro gli indici (`c[k++] = ...`): da "C estremo", che bisogna **saper leggere**;
- scrive il risultato **al contrario** e poi lo inverte;
- un solo ciclo che continua finché c'è una cifra in `a` **o** in `b` **o** un riporto, considerando 0 la cifra di una stringa già finita: elegante, evita i cicli aggiuntivi;
- però scrive il codice dell'inversione **direttamente dentro** la funzione invece di chiamare una funzione `reverse` (che a sua volta usa la `swap`) già collaudata: funziona ma **non è modulare**, "prenderebbe un brutto voto".

Lezione: l'IA lavora su base **probabilistica**; per usarla professionalmente bisogna (1) saper leggere il codice, (2) saperlo verificare e non consegnarlo sperando che funzioni, (3) saperlo riscrivere o far riscrivere, specificando nel prompt la modularità voluta. La parte di **progettazione** dell'architettura del software resta a chi programma.

(Sui risultati della prova intermedia: la correzione con lettura ottica è in corso, forse pronti il giorno dopo.)

---

## Esercizi proposti dal prof (da fare)

- Completare i **nomi abbreviati** e l'**inversione delle singole parole**.
- Laboratorio sui vettori (WPL): istogrammi, ricerca lineare, scorrimento circolare, **resto in monete**.
- Laboratorio sulle stringhe (WPL): concatenazione, inserimento, `strcmp`, complemento a 2, palindromi (con le frasi di prova), nomi abbreviati, **conversione del formato della data** con rappresentazione interna a tre interi e `sprintf`.
- Supersomma: provare a togliere gli `if` superflui; scrivere lo **scorrimento a sinistra** del risultato quando non c'è riporto.
- Facoltativo: provare lo stesso prompt con vari assistenti di IA e discutere i risultati sul forum.
- Proporre contributi per le "pause ludoculturali".
