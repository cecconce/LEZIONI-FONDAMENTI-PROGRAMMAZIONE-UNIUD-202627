# 15 LEZ UNIVERSITA' – Funzioni e date: lettura della data con controllo, puntatori passati ad altre funzioni, sommare n giorni a una data (giorno_successivo), giorno precedente, differenza fra date e confronto fra date, presentazione del laboratorio 2

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 28/10/2026, videolezione ore 10:36 (1 h 41 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. `leggi_data_con_controllo`: chiedere la data finché non è corretta
2. Puntatori: perché servono e come si passano a un'altra funzione
3. Un dubbio dal forum (l'ordine dei parametri)
4. Sommare $n$ giorni a una data: l'idea del bambino col calendario
5. Interfaccia di `somma_n_a_data`: valori e riferimenti
6. `giorno_successivo`
7. Prove e misura della qualità delle funzioni
8. Estensione: $n$ negativo e `giorno_precedente`
9. Differenza fra date e la funzione `confronta_date`
10. Presentazione del laboratorio 2

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 28/10)
- Scheda del laboratorio 2 e programmi di prova sono su Moodle, non riprodotti qui

---

## 1. `leggi_data_con_controllo`

L'esercizio di laboratorio "leggi un numero fra −50 e 50 e richiedilo se non va" era solo un esempio di una struttura che ora diventa utile: è ciò che fanno i siti di prenotazione quando rifiutano una data sbagliata e la richiedono.

**Sottoproblema:** leggi una data e richiedila finché non è corretta. **Interfaccia:** tre valori da restituire, quindi la funzione riceve gli **indirizzi** delle variabili del chiamante (`int *`), come la `scanf`.

```c
void leggi_data_con_controllo(int *p_giorno, int *p_mese, int *p_anno)
{
   leggi_data(p_giorno, p_mese, p_anno);
   while (!data_corretta(*p_giorno, *p_mese, *p_anno))
   {
      printf("data non corretta, inserirla di nuovo\n");
      leggi_data(p_giorno, p_mese, p_anno);
   }
   return;
}
```

- Si **riusano** `leggi_data` (lezione 14) e `data_corretta`: niente codice riscritto. È la stessa struttura della lettura di un numero con controllo, con `data_corretta` al posto del confronto.
- È `void`: i valori arrivano al chiamante tramite i puntatori.
- **Prove:** 31/2/2026 → "data non corretta, inserirla di nuovo"; 32/… → di nuovo; 28/2/2026 → accettata.

---

## 2. Puntatori: ripasso e dubbi

- Se la funzione ricevesse `int p_giorno` (senza asterisco), sarebbe una variabile qualsiasi con una **copia** del valore: modificarla non tocca il chiamante (il problema della `swap`).
- Con `int *p_giorno` la funzione riceve un **indirizzo**: `*p_giorno` è **sinonimo** di "giorno, cognome main". Si può leggere e scrivere la variabile del chiamante.
- **Perché a `leggi_data` si passa `p_giorno` e non `&p_giorno` o `*p_giorno`?** `p_giorno` contiene **già** l'indirizzo che serve (un numero come AF3428): non bisogna prenderne l'indirizzo né il contenuto.
- **Perché a `data_corretta` si passa `*p_giorno`?** Perché le serve il **valore** (il contenuto del cassetto), e non deve modificarlo: riceve una copia.

---

## 3. Un dubbio dal forum

Uno studente pensava che il suo controllo della data fallisse per colpa dei nomi diversi tra chiamata e funzione. Non c'entra: basta essere coerenti con **l'ordine** degli argomenti. Riprovato in aula, il programma dava correttamente "1/13/2024 data non corretta" (probabilmente non era stata salvata l'ultima versione).

---

## 4. Sommare $n$ giorni a una data

**Motivazione:** le date di scadenza (un prodotto scade $n$ giorni dopo il confezionamento), i parcheggi, le prenotazioni. Il problema "più difficile" della differenza fra date viene dopo.

**Proposte dal sondaggio:** "sommo $n$ al giorno e, se supero i giorni del mese, passo al mese successivo". Quasi, ma il computer fa cose elementari.

**L'idea:** come fa un bambino a contare quanti giorni mancano a Natale davanti a un calendario? **Conta un giorno alla volta col dito.** Quindi sommare $n$ a una data significa **ripetere $n$ volte "giorno successivo"**, così come la potenza ripeteva $n$ volte una moltiplicazione.

```
parti dalla data 1 (data corrente)
contatore = 0
while (contatore < n)
{
   calcola la data del giorno successivo
   contatore++
}
scrivi la data corrente nelle variabili del chiamante
```

- Come al solito si parte da un **while** (un `for` andrebbe benissimo, ma nel dubbio il while va sempre bene).
- Le parti quasi identiche al C ormai si possono scrivere direttamente in C.
- Nel main: `leggi_data_con_controllo`, poi si legge $n$, si chiama `somma_n_a_data` e si stampa con `scrivi_data`. Il controllo della data è un sottoproblema già risolto.

---

## 5. Interfaccia di `somma_n_a_data`

```c
void somma_n_a_data(int g1, int m1, int a1, int n,
                    int *p_g2, int *p_m2, int *p_a2)
```

- La **data di partenza** e $n$ si passano **by value**: non vanno modificati.
- La **data di arrivo** si passa **by reference**: la funzione deve scriverla nelle variabili del chiamante (tre valori non stanno in un `return`).
- Chiamata: `somma_n_a_data(giorno1, mese1, anno1, n, &giorno2, &mese2, &anno2);`
- Prima di sviluppare l'algoritmo, l'interfaccia deve essere chiara.

---

## 6. `giorno_successivo`

**Interfaccia:** riceve la data di "oggi" per valore e gli indirizzi dove scrivere "domani":

```c
void giorno_successivo(int g_oggi, int m_oggi, int a_oggi,
                       int *p_g_domani, int *p_m_domani, int *p_a_domani)
```

Il problema si è **semplificato**: non più $n$ giorni, ma uno solo.

**Uso nel ciclo:** una data corrente (`giorno_corrente`, `mese_corrente`, `anno_corrente`), inizializzata con la data di partenza, è il "dito del bambino":

```c
giorno_successivo(giorno_corrente, mese_corrente, anno_corrente,
                  &giorno_corrente, &mese_corrente, &anno_corrente);
```

Si passano sia i **valori** (per inizializzare "oggi") sia gli **indirizzi** (per farci scrivere "domani"): a ogni giro il dito avanza. Passando sempre `g1, m1, a1` si calcolerebbe sempre lo stesso domani. Alla fine la data corrente si copia in `*p_g2`, `*p_m2`, `*p_a2`.

**Algoritmo:**

```
somma 1 al giorno
if (ho superato i giorni del mese)
{
   metti a 1 il giorno e incrementa il mese
   if (ho superato dicembre)
      metti a 1 il mese e incrementa l'anno
}
scrivi la nuova data nelle variabili del chiamante
```

- Il controllo si scrive `if (g_oggi > giorni_del_mese(m_oggi, a_oggi))`: niente bisestile da gestire, `giorni_del_mese` è **già pronta e collaudata**. Con la versione non modulare di `data_corretta` vista nella lezione 14 bisognerebbe riscrivere tutto: non vale nulla come software.
- **Algoritmi operativi:** non "capisco in che mese sono" (il computer non capisce nulla, e il mese lo sa già), ma `if`, `else`, `while`: "confronto il numero ottenuto con i giorni di questo mese". Il prof scherza: anche al ristorante, "if ho voglia di funghi…".

---

## 7. Prove e qualità

**Prove:** 28/10/2026 + 1 → 29/10/2026; +2 → 30/10; +3 → 31/10; +4 → 1/11/2026 (cambio di mese); 25/12/2026 + 10 → 4/1/2027 (cambio d'anno). Non serve ripetere tutti i casi dei bisestili: si è usata una funzione già collaudata; il lavoro nuovo è solo il ciclo e `giorno_successivo`.

**Lunghezza delle funzioni ottenute:** `giorno_successivo` circa 10 istruzioni, `somma_n_a_data` circa 10, `giorni_del_mese` uno switch, `data_corretta` tre if e un return. È questo il tipo di valutazione da fare: le funzioni devono essere così semplici.

---

## 8. Estensione: $n$ negativo

Con $n$ negativo bisogna tornare indietro: serve **`giorno_precedente`** (esercizio). Idea: decrementare il giorno; se diventa 0, passare al mese precedente e mettere il giorno all'**ultimo giorno di quel mese** (di nuovo con `giorni_del_mese`); se si torna indietro dal 1° gennaio, decrementare anche l'anno.

In `somma_n_a_data` la struttura resta la stessa:

```
if (n >= 0)
   while (contatore < n)   → giorno_successivo
else
   while (contatore < -n)  → giorno_precedente
```

---

## 9. Differenza fra date

Serve per l'età in giorni, i parcheggi, le notti di una prenotazione. Qui il risultato è un solo intero, quindi basta il `return`: la funzione riceve due date (sei interi) e restituisce i giorni di differenza. Il main legge le due date e stampa il risultato con `%d`.

**Proposte:**

- "Trasformo la data in giorni": rispetto a che cosa? Serve un giorno di riferimento (per esempio l'inizio del calendario gregoriano), e calcolare i giorni da quel riferimento è **lo stesso problema**, solo spostato.
- "Finché le date sono diverse, sommo uno alla prima e incremento un contatore": è l'idea giusta.

**Algoritmo:**

```
parti dalla data di partenza (la precedente: eventualmente scambia le date)
contatore_giorni = 0
while (data corrente precedente alla data di arrivo)
{
   contatore_giorni++
   passa al giorno successivo
}
return contatore_giorni
```

- Meglio "**precedente**" che "diversa": esprime "non sono ancora arrivato".
- Con due date uguali non si entra nel ciclo e il risultato è 0: corretto.
- `giorno_successivo` c'è già. Manca un **confronto fra date**: non basta un `<` fra le singole componenti.

**`confronta_date`:** il confronto ha **tre** esiti possibili (uguali, prima precedente, prima successiva), quindi non può essere una funzione booleana. Si adotta la convenzione della funzione standard di confronto fra **stringhe** (che si userà molto): restituisce

- $0$ se le date sono uguali,
- $1$ se la prima è successiva alla seconda,
- $-1$ altrimenti.

La stessa funzione serve sia per il `while` sia per decidere se **scambiare** le date ricevute in ordine inverso, con una funzione `scambia_date` che riusa la `swap` della lezione 14. "Non si butta mai via niente." Completare il programma è lasciato come lavoro.

---

## 10. Presentazione del laboratorio 2 (funzioni)

- **Figure con asterischi:** una sequenza di coppie di caratteri (tipo di figura, per esempio `q` per quadrato, e una cifra per la dimensione), da leggere con un ciclo di `getchar`: niente `scanf` con `%s`, lo scopo è esercitarsi nella lettura carattere per carattere e nel disegno delle righe.
- Una funzione per la **spinta di Archimede**.
- **Giorni dall'inizio dell'anno**, riusando le funzioni del controllo della data.
- **Sommare $n$ a una data**, da rifare da zero senza guardare la soluzione (è il modo per impararla).
- **Approssimazione dei reali:** confrontare la radice quadrata con Newton scritta da noi con la funzione di libreria `sqrt`: spesso differiscono negli ultimi bit.
- **Fattoriale con `int` e con `long long int`** (32 e 64 bit): l'overflow arriva in momenti diversi; il programma è da scaricare e provare.
- Si comincerà a caricare le soluzioni sul sistema che servirà anche per l'esame (trascrizione: "WPL").

---

## Esercizi proposti dal prof (da fare)

- Scrivere `giorno_precedente` ed estendere `somma_n_a_data` ai valori negativi di $n$.
- Completare la differenza fra date: scrivere `confronta_date` (0, 1, −1) e `scambia_date` (riusando la `swap`), poi la funzione che conta i giorni, con un main di prova.
- Sul forum: proporre (anche in foto) un algoritmo per la differenza fra date.
- Rifare da zero, senza guardare la soluzione, `somma_n_a_data` e le funzioni sulle date.
- Laboratorio 2: figure con asterischi lette con `getchar`, spinta di Archimede, giorni dall'inizio dell'anno, `sqrt` contro la radice con Newton, fattoriale con `int` e `long long int`.
