# 19 LEZ UNIVERSITA' – Istogramma orizzontale completato (formato %02d), istogramma verticale, indice del massimo in un sottovettore, etichette e fattore di scala

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 12/11/2026, videolezioni ore 14:42 (circa 46 min) e 15:46 (circa 40 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: prova intermedia di martedì, forum e WPL, laboratori asincroni
2. Istogramma orizzontale completato: il formato `%02d`
3. I due limiti dell'istogramma orizzontale: righe troppo lunghe e orientamento
4. Istogramma verticale: l'idea della "quota"
5. Indice del massimo in un sottovettore
6. Stampa verticale in C e le etichette alla base
7. Verso l'istogramma normalizzato: il fattore di scala

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 12/11)
- Testo dell'esercitazione di laboratorio (istogramma verticale) su Moodle, non riprodotto qui

---

## 1. Avvisi

- **Prima prova intermedia martedì alle 14:30**, nella solita aula: aspettare fuori, si viene chiamati in ordine alfabetico, identificati e fatti sedere secondo una disposizione prestabilita (i compiti sono tutti diversi). Il programma è tutto quanto fatto finora.
- Il prof insiste: **non saltare le lezioni** (di nessun corso) per preparare una prova; si studia nel tempo libero.
- **Forum:** iscriversi alle discussioni per ricevere le notifiche. Sul forum vanno le cose che il prof chiede di proporre e le domande (scrivendo esplicitamente qual è la domanda, non solo il codice). Gli esercizi di laboratorio vanno caricati **in WPL**, non sul forum.
- Le esercitazioni di laboratorio verranno presentate a lezione e poi svolte in modo **asincrono** (anche con il prof. Palma, in aula o in laboratorio). Quando si fa l'esercitazione si riparte **da zero**, senza modificare il file già pronto: serve a verificare di aver capito il processo.
- All'inizio è stato provato un sistema sperimentale di traduzione simultanea dell'audio delle lezioni (problema tipico: la **latenza**).

---

## 2. Istogramma orizzontale: il formato `%02d`

Il programma della volta scorsa (main, `vetlib`, `utility`, e una piccola `figurelib` con `disegna_linea`) ora stampa davvero l'istogramma.

- `%d` stampa un intero in decimale; `%2d` gli fa occupare **almeno 2 colonne**; `%02d` riempie la colonna libera con uno **zero** invece che con uno spazio.
- Esempio: il valore 9 con `%2d` diventa " 9", con `%02d` diventa "09".
- Serve a tenere **incolonnate** le barre: senza, gli indici da una cifra (0–9) e da due cifre (10–19) sposterebbero l'inizio delle righe.
- Consiglio: provare da sé i codici della `printf` con micro-programmi, guardando la documentazione della libreria standard (libro di testo, riassunto su Moodle).

Ripasso del funzionamento: la funzione che legge la sequenza usa il dato letto come **indice** del contatore da incrementare (solo se è fra 0 e `dim - 1`); il vettore di contatori è passato by reference, quindi i conteggi restano nel chiamante. La funzione di stampa non sa che sono contatori: stampa, per ogni elemento, tanti asterischi quanto vale.

---

## 3. I due limiti dell'istogramma orizzontale

1. **Righe troppo lunghe:** inserendo molti dati uguali la barra supera la larghezza della finestra, va a capo e l'istogramma si deforma. Con dati grandi (per esempio abitanti per comune, migliaia di persone) non si possono stampare migliaia di asterischi: serve un **fattore di scala**.
2. **Orientamento:** di solito i diagrammi a barre si disegnano **in verticale**. È la prima esercitazione di laboratorio.

Più avanti si farà una versione ancora più complessa: la distribuzione delle lettere in un testo molto lungo (frequenza delle lettere di una lingua).

---

## 4. Istogramma verticale: l'idea

Grazie alla modularità **il resto del programma non cambia**: serve solo una nuova funzione `stampa_istogramma_verticale` che riceve lo stesso vettore.

Il problema è che la stampa avviene **per righe, dall'alto in basso**: per ogni riga bisogna decidere, colonna per colonna, se stampare un asterisco o uno spazio.

**Con i numeri.** Vettore (indici 0–4): 0, 2, 0, 1, 3.

- La prima riga in alto rappresenta il **massimo** del vettore: quota 3. Solo l'indice 4 vale almeno 3 → un asterisco sopra il 4.
- Quota 2: valgono almeno 2 gli indici 1 e 4.
- Quota 1: gli indici 1, 3, 4.
- A quota 0 ci si ferma.

**Regola:** nella riga di quota $q$ si stampa un asterisco nella colonna $i$ se $v[i] \ge q$, altrimenti uno spazio.

```
calcola la quota iniziale come massimo del vettore
while (la quota rappresentata è maggiore di 0)
{
   per ogni elemento del vettore
      if (valore dell'elemento >= quota) stampa un asterisco
      else stampa uno spazio
   vai a capo
   decrementa la quota rappresentata
}
stampa le etichette alla base (gli indici)
```

- "Per ogni elemento del vettore" porta direttamente a un **for**.
- La funzione **non deve sapere** che i valori sono conteggi: fa solo il suo lavoro (stampare in verticale dei numeri). Domani potrebbe disegnare il profilo di una montagna. Quando ci si concentra su un sottoproblema ci si dimentica di quelli intorno.

---

## 5. Indice del massimo in un sottovettore

Calcolare il massimo è un **sottoproblema** → una funzione. Due scelte di progetto:

- **Sottovettore invece del vettore intero:** si passano l'indice di inizio e l'indice di fine, **estremi inclusi** (il secondo è l'ultimo indice buono, non la dimensione). Servirà in alcuni algoritmi di ordinamento; esempio pratico: il massimo di una quotazione di borsa solo fra il 2020 e il 2022. Per l'intero vettore si passano 0 e `dim - 1`.
- **Restituire l'indice, non il valore:** con l'indice si sa **dove** è il massimo e anche **quanto** vale ($v[\text{indice}]$); con il solo valore non si sa dove sia. Esempio: nelle gare con giuria si scartano voto minimo e massimo, e per farlo bisogna sapere dove sono.

**Vettore vuoto.** Il massimo di un vettore vuoto non esiste. Se `indice_inizio > indice_fine` il vettore è vuoto: può capitare quando gli estremi sono **calcolati** da un programma (un archivio di 0 voti dà estremi 0 e −1). Restituire 0 non va (0 è un indice valido); −1 andrebbe bene solo se concordato con chi chiama. Qui si stampa un messaggio e si esce con `exit`, dato che il problema non specifica cosa fare in caso di errore. Se inizio e fine sono **uguali** non c'è problema: un solo elemento, che è il massimo.

```c
int massimo_in_sottovettore(int v[], int indice_inizio, int indice_fine)
{
   int i, indice_max_corrente;

   if (indice_inizio > indice_fine)   /* per sicurezza */
   {
      printf("massimo_in_sottovettore chiamata con un vettore vuoto\n");
      exit(EXIT_FAILURE);
   }
   indice_max_corrente = indice_inizio;
   for (i = indice_inizio + 1; i <= indice_fine; i++)
      if (v[i] > v[indice_max_corrente])
         indice_max_corrente = i;
   return indice_max_corrente;
}
```

- Il for parte da `indice_inizio + 1` (il primo è già il massimo temporaneo) e usa `<=` perché `indice_fine` è un indice, non una dimensione.
- Come per `leggi_vettore`, la funzione non può sapere se il chiamante le passa estremi più grandi del vettore vero: deve fidarsi.
- Il prototipo va in `vetlib.h` insieme a quello della stampa verticale.

---

## 6. Stampa verticale in C ed etichette

```c
void stampa_istogramma_verticale(int v[], int dim)
{
   int i, indice_del_massimo, quota_corrente;

   indice_del_massimo = massimo_in_sottovettore(v, 0, dim - 1);
   quota_corrente = v[indice_del_massimo];
   while (quota_corrente > 0)
   {
      for (i = 0; i < dim; i++)
         if (v[i] >= quota_corrente)
            printf(" * ");
         else
            printf("   ");
      printf("\n");
      quota_corrente--;
   }
   for (i = 0; i < dim; i++)
      printf("%2d ", i);
   printf("\n");
   return;
}
```

- Alla prima prova mancava il `printf("\n")` a fine riga: tutte le righe finivano una dopo l'altra.
- **Etichette:** con 20 valori gli indici arrivano a due cifre, quindi ogni colonna occupa **3 caratteri**: `"%2d "` (due colonne per il numero più uno spazio). Di conseguenza anche asterischi e spazi devono occupare 3 colonne (`" * "` e `"   "`), con l'asterisco centrato sopra l'etichetta.
- Prova: con quattro 5, un 7 e due 8 le colonne risultano giuste, con il vuoto in corrispondenza del 6.

---

## 7. Il fattore di scala (istogramma normalizzato)

Idea per la versione **normalizzata**: un'altezza massima fissata, per esempio `#define ALTEZZA_MASSIMA 20`.

- Se il massimo è $\le$ `ALTEZZA_MASSIMA`, il fattore di scala è `1.0` (si stampa come prima).
- Altrimenti si calcola un fattore di scala (in generale **non intero**, quindi `double`).
- L'algoritmo non cambia: a ogni riga invece di `quota_corrente--` si fa `quota_corrente -= fattore_di_scala`. Come su una cartina: ogni riga (ogni "centimetro") rappresenta un salto di valori pari alla scala.
- Il `#define` vale dal punto in cui il preprocessore lo trova fino alla fine del file: si può mettere prima della funzione o, una volta consolidata, in `vetlib.h`.

---

## Esercizi proposti dal prof (da fare)

- Completare la stampa dell'istogramma verticale **normalizzato**: calcolare il fattore di scala e provarlo.
- Rifare da zero tutto il ragionamento dell'istogramma verticale per farlo proprio.
- Sperimentare i codici di formato della `printf` (`%2d`, `%02d`, …) con piccoli programmi.
