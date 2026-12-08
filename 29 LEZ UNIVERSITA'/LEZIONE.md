# 29 LEZ UNIVERSITA' – Swap generica e C++, quanto conta la complessità (ricerca lineare contro dicotomica), vettori di indici, il parcheggio completato, i file (fopen, fclose, fgetc, fputc, fscanf, fprintf, perché non usare feof), progettare l'ordinamento dei compleanni

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 01/12/2026, videolezioni ore 14:36 (circa 1 h 09 min), 16:06 (circa 1 h 23 min) e 17:47 (circa 36 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Si può scrivere una swap valida per tutti i tipi? Puntatori a funzione e C++
2. Quanto pesa davvero la complessità: esperimento sul dizionario multilingua
3. Ricerca dicotomica e vettori di indici (ripasso su domanda)
4. Il parcheggio completato: `cerca_primo_posto_libero`, `cerca_veicolo`
5. Memoria centrale e memoria di massa, accesso sequenziale e casuale
6. Aprire e chiudere i file: `FILE *`, `fopen`, modalità r/w/a, `fclose`
7. Leggere e scrivere: `fgetc`, `fputc`, `stdin`/`stdout`, `fscanf`, `fprintf`
8. Il ciclo di lettura giusto e perché **non** usare `feof`
9. Esercizio quasi d'esame: ordinare i compleanni (progettazione top-down)

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 01/12)
- Gli esempi sui file e l'esercizio dei compleanni sono su Moodle

---

## 1. Una swap per tutti i tipi?

**Il problema.** La `swap` della libreria `utility` funziona solo con puntatori a `int`; per `double` o per `struct rettangolo` bisogna riscriverla. Lo stesso vale per il **confronto** negli ordinamenti: per gli interi basta `<`, per le date serve una funzione apposita.

- In C si potrebbe con i puntatori `void *` e conversioni di tipo, ma per scambiare gli **oggetti** il compilatore deve sapere che tipo sono: è macchinoso.
- Esiste il **puntatore a funzione**: il nome di una funzione, come il nome di un vettore, è l'indirizzo dove inizia il suo codice; lo si può passare a un'altra funzione (es. un ordinamento a cui si dà "la funzione di confronto si trova qui"). Nel corso non si userà.
- Il **C++** (orientato agli oggetti) risolve tutto nativamente: funzioni scritte una volta e applicate a tipi diversi, e l'**overloading degli operatori** (`>` che per le date chiama la funzione di confronto). Più potente, ma lo stesso simbolo non vuol dire sempre la stessa cosa.
- Perché partire dal C: il C++ richiede basi di programmazione non a oggetti, e su molti dispositivi (es. IoT) c'è solo un compilatore C.

---

## 2. Quanto pesa la complessità, in pratica

**Dove conta tantissimo.** Problemi con enormi quantità di dati: alcuni sono **esponenziali** e considerati non trattabili (es. il **commesso viaggiatore**), si affrontano con ricerche locali. Esempi: la logistica di Amazon (se la risposta arriva in dieci minuti, nel frattempo sono arrivati mille ordini), l'orario delle lezioni con tutti i suoi vincoli.

**Anche nel piccolo.** Un impiegato che aspetta 10 secondi a ogni caricamento invece di 3 fa un terzo del lavoro: spesso non è questione di complessità ma di codice scritto meglio (indici, organizzazione della memoria).

**L'esperimento.** Dizionario multilingua con 2323 parole in quattro lingue (preparato con l'aiuto di ChatGPT): si cerca a ciclo ogni parola in ogni lingua, come un server di traduzione sotto stress.

- Prima versione, con la stampa di ogni risultato: lineare e dicotomica sembrano andare quasi alla stessa velocità. **La misura è falsata**: il tempo è quasi tutto nell'output, non nella ricerca. Bisogna sempre chiedersi *che cosa* si sta misurando.
- Seconda versione: con un parametro di compilazione (`MOSTRA_SOLO_CONTATORE`) si stampa solo un asterisco ogni milione di ricerche → la dicotomica è **enormemente** più veloce.

**La morale.** Al singolo utente cambia mezzo secondo; per il server vuol dire hardware 100 volte più veloce (o 100 macchine) per servire gli stessi utenti, con costi ed energia. Nel parcheggio, invece, il tempo fisico dei robot rende inutile ottimizzare. Questa scelta è del **progettista** e non si delega né ai programmatori né all'intelligenza artificiale.

---

## 3. Ricerca dicotomica e vettori di indici (ripasso)

- La dicotomica funziona su vettori (accesso diretto a ogni elemento) **ordinati**: guarda al centro, decide se andare sopra o sotto, ripete; si scrive bene in forma ricorsiva.
- Gli ordinamenti visti (insertion, selection, bubble) sono $O(n^2)$ e **spostano dati**: con `int` o `double` costa poco, con struct grandi o stringhe il compilatore copia molta memoria (`a = b` sembra un'istruzione sola).
- Se si ordina una volta sola (il dizionario cambia quando "l'Accademia della Crusca" aggiunge una parola) va bene; se si riordina spesso diventa un problema.
- E se servono **più criteri** (italiano→inglese e inglese→italiano; cognome e data di nascita)? Un insieme di dati non può essere ordinato in due modi: si lasciano i dati dove sono e si tiene **un vettore di indici per criterio**.
- "Questo è molto più importante del while": è la parte di progettazione.

---

## 4. Il parcheggio completato

Strutture di base riusabili: `struct data` (universale), `struct orario` (ore, minuti, `double` secondi; il prof invita a farne una libreria, parente stretta di quella degli angoli, magari con i giorni oltre le 24 ore), `struct posto_auto`.

**Due modi di scrivere `parcheggia`** (la scelta dipende dal contesto):

1. una funzione che cerca e occupa il posto (quella della lezione precedente);
2. una funzione di alto livello che delega:

```
parcheggia(parcheggio, targa, codice_proprietario, data_e_orario_arrivo)
   if (cerca_primo_posto_libero(parcheggio, &piano, &fila, &posto))
      parcheggia_veicolo(parcheggio, piano, fila, posto, targa, codice, data_e_orario)
      return 1
   else return 0
```

`cerca_primo_posto_libero` contiene i tre for; `parcheggia_veicolo` muove il robot e scrive i dati nella struct.

**Il ritiro.** `cerca_veicolo` va scritta come funzione a sé (si può voler sapere dov'è un'auto senza spostarla): tre for con `strcmp(parcheggio[i][j][k].targa, targa) == 0`, copia gli indici negli argomenti by reference e `return 1`; `return 0` solo alla fine (la targa può non esserci, anche per un errore di lettura). Se trovata: si calcola il costo (data e ora attuali meno quelle di arrivo), si chiama il robot, si rimette `occupato` a falso.

**Che cosa insegna.** L'algoritmo è banale (una ricerca lineare); la parte chiave è la **rappresentazione dei dati**. La posizione non si scrive nella struct: è la posizione della struct nel vettore (come una torre rappresentata da un vettore, un oggetto per piano). Per matrici enormi e quasi vuote (un milione per un milione con mille caselle occupate) esistono rappresentazioni alternative che memorizzano solo gli oggetti presenti con le loro coordinate: se ne parlerà con le strutture dati.

---

## 5. I file: memoria di massa e tipi di accesso

- **Memoria centrale:** usata direttamente dalla CPU, contiene programmi e dati in esecuzione, perde il contenuto allo spegnimento.
- **Memoria di massa** (hard disk, SSD, chiavette): non perde i dati, ma la CPU non può elaborarli lì; bisogna chiedere al sistema operativo di copiarli in memoria centrale (e viceversa). Il **file system** la mostra come cartelle e file.
- **Accesso sequenziale:** per arrivare a un dato bisogna leggere tutti quelli prima (nastro magnetico, come le cassette del Walkman). I nastri sono ancora fondamentali per i **backup dei data center** (petabyte = un milione di miliardi di byte), gestiti da robot che caricano le cassette.
- **Accesso casuale:** si accede a qualsiasi dato indipendentemente dal precedente ("casuale" non vuol dire a caso).
- In C i file si usano essenzialmente in modo sequenziale: sono **stream** (flussi). Per ora solo file **ASCII** (di testo); binari e accesso casuale più avanti.
- Un file finisce con **EOF**: da tastiera lo si simula con Ctrl-D, su disco lo scrive il sistema operativo. Il sistema operativo gestisce i file con il *file control block* e la *file allocation table* (dettagli che non ci riguardano).

---

## 6. Aprire e chiudere

Quattro operazioni: **aprire**, **chiudere**, **leggere/scrivere**, **controllare la fine**. "Pura liturgia: si fa così."

```c
FILE *fp;

if ((fp = fopen(nome_file, "r")) == NULL)
{
   printf("Apertura di %s fallita\n", nome_file);
   exit(EXIT_FAILURE);
}
/* ... lavoro sul file ... */
fclose(fp);
```

- `FILE` (maiuscolo) è la struttura gestita dalla libreria `stdio` e dal sistema operativo; a noi serve solo il **puntatore** (`FILE *`), un *handler* ("maniglia").
- `fopen(nome, modalità)`: il nome è di solito una variabile stringa, la modalità una costante. Se l'apertura fallisce restituisce `NULL`: si controlla **subito**, nella stessa istruzione dell'assegnazione. Dopo `exit` non serve l'`else`.

| Modalità | Effetto |
|---|---|
| `"r"` | lettura |
| `"w"` | scrittura: crea il file; **se esiste lo cancella** e lo ricrea vuoto (perso per sempre, niente cestino) |
| `"a"` | *append*: scrive in fondo senza cancellare (es. file di log) |
| `"r+"`, `"w+"` | modifica con accesso casuale: "un po' delicate" |

- Anche l'apertura in scrittura può fallire (disco pieno, dispositivo in sola lettura, mancano i permessi): va controllata.
- Prova in aula: aprire `pippo.txt` in lettura → fallita; un file esistente → ok. In scrittura: compare `pippo.txt` da 0 byte; riempito e riaperto con `"w"` torna a 0 byte.
- Togliere un pezzo da un file non si può: bisogna ricopiarlo senza quel pezzo. La libreria standard, portabile, offre solo le funzioni comuni a tutti i sistemi operativi; file "a record" richiedono librerie aggiuntive.

---

## 7. Leggere e scrivere

Quasi nulla di nuovo: le funzioni sono quelle già usate, con una `f` e il file come argomento.

| Tastiera / monitor | File |
|---|---|
| `getchar()` | `fgetc(fp)` |
| `putchar(ch)` | `fputc(ch, fp)` |
| `scanf(...)` | `fscanf(fp, ...)` |
| `printf(...)` | `fprintf(fp, ...)` |
| `gets(s)` | `fgets(s, dim, fp)` |

**Stampare un file** (come il comando *type*):

```c
while ((ch = fgetc(fp)) != EOF)
   putchar(ch);
```

(`fgetc` restituisce un `int` per poter restituire anche EOF, ma di fatto è un codice ASCII.)

**Copiare un file:** due file pointer `fpin` (`"r"`) e `fpout` (`"w"`), poi `while ((ch = fgetc(fpin)) != EOF) fputc(ch, fpout);` e chiusura di entrambi. Prova: `pippo.txt` copiato in `pluto.txt`.

**Tastiera e monitor sono file:** `stdin` e `stdout` (c'è anche `stderr` per i messaggi d'errore, un tempo mandati su stampante, oggi su file analizzati automaticamente). Usando `fputc(ch, stdout)` il file finisce sul monitor. `scanf` è una `fscanf` con `stdin` implicito, `printf` una `fprintf` con `stdout`: leggere e scrivere file lo sappiamo già fare.

**Copiare numeri:**

```c
while (fscanf(fpin, "%d", &numero_letto) != EOF)
   fprintf(fpout, "Ho letto il numero %d\n", numero_letto);
```

- Lavorando su file non si vede nulla: il programma deve funzionare per costruzione.
- Sondaggio in aula: con "2 4" nel file (con uno spazio) cosa si legge? **Due numeri separati**, 2 e 4: come la `scanf`, la `fscanf` si ferma allo spazio e alla lettura successiva salta gli spazi.
- Si userà quasi sempre `fscanf`; per formati complicati `fgets` più manipolazione di stringhe (con `fgets` il controllo è `!= NULL`, non `!= EOF`).

---

## 8. Perché non usare `feof`

`feof(fp)` dice se il file è finito. Il prof: **non usatela mai** ("never ever").

**L'esperimento.** Somma dei numeri di un file con `while (!feof(fpin)) { fscanf(...); somma += numero_letto; }`:

- con i numeri 2, 4, 67, 9, 1000, 0 dà 1082: giusto;
- spostando il 1000 in fondo (2, 4, 67, 9, 0, 1000) dà **2082**: sbagliato. Peggio di un programma che non funziona mai: a volte funziona.

**Perché.** Dopo l'ultimo numero nel file restano ancora degli a capo: il file **non è finito**, quindi si rientra nel ciclo. La `fscanf` non trova un altro `%d`, arriva a EOF e non scrive nulla in `numero_letto`, che conserva il valore precedente: il 1000 viene sommato due volte. Prima funzionava solo perché l'ultimo numero era 0. (Altrimenti "dopo un 30 non si potrebbe prendere un altro 30".)

**Il controllo giusto:** `while (fscanf(...) != EOF)`. In alternativa si può controllare il **numero di campi letti** restituito dalla `fscanf` (es. 3 per `"%d %d %s"`), come fa spesso il codice generato da ChatGPT; ma se si conosce il formato del file `!= EOF` è chiaro e robusto, anche con spazi in fondo.

---

## 9. Esercizio: ordinare i compleanni

**Il testo.** Da un file (es. `date.txt`, al massimo 1000 righe) con nome, cognome e data di nascita degli amici, produrre un file con le date **in ordine nell'anno** (solo giorno e mese) e la persona a cui fare gli auguri. Esempio: Mario Bianchi 3/12/1987, Pierluigi Rossi 12/3/1976, Francesco De Luca della Villa di Sotto 29/2/1988 → 29 febbraio Francesco, 12 marzo Pierluigi, 3 dicembre Mario.

**L'indizio "al massimo 1000 righe".** Serve perché bisogna **ordinare**, quindi caricare i dati in un vettore, e il vettore va dimensionato prima. Non sempre si carica il file in un vettore: per trovare il più giovane basta un minimo temporaneo, e funziona anche sull'anagrafe di tutti i cinesi (un vettore da più di un miliardo di persone non ci starebbe).

**Il metodo (obbligatorio "se volete sopravvivere"): top-down.** Prima i dati, poi i sottoproblemi e le interfacce, poi gli algoritmi, solo alla fine il C. Non partire da "while fscanf...".

```c
struct persona
{
   char nome[32];
   char cognome[32];
   struct data data_di_nascita;
};
```

- Il `main` non contiene "intelligenza": apre i file, chiama `ordina_compleanni(fpin, fpout)`, chiude. Così l'intero programma si può riusare come sottoproblema di un problema più grande.
- `void ordina_compleanni(FILE *fpin, FILE *fpout)`:

```c
struct persona amici[1000];   /* o con un #define */
int n_amici;

n_amici = leggi_vettore_persone(amici, 1000, fpin);
bubble_sort_persone(amici, n_amici);
scrivi_compleanni(amici, n_amici, fpout);
```

- Tre istruzioni risolvono il problema al primo livello; ogni funzione ignora le altre (chi legge non sa che poi si ordina, chi scrive non sa che c'era un file d'ingresso).
- `leggi_vettore_persone` è il vecchio `leggi_vettore`, con il file da cui leggere. `amici` si passa senza `&`: è un vettore, quindi già un indirizzo, anche se di struct; `amici[5] = ...` scrive nel vettore del chiamante come con gli `int`.
- `bubble_sort_persone` usa una `swap_persone` (in C non c'è una swap generica) e una funzione di **confronto su mese e giorno** che ignora l'anno.

**Passare il file pointer o il nome del file?** A volte lo impone la specifica. Il piccolo vantaggio del file pointer: per collaudare la funzione si può passare `stdin` o `stdout` senza toccarne il codice.

**Restituire il vettore al main?** Qui non serve: il risultato è il file. Per un altro problema si potrebbe scrivere una funzione diversa che riusa le stesse funzioni. Un vettore di struct non si può restituire con `return` (andrebbe passato by reference, spostando al chiamante la responsabilità di definirlo); una singola `struct persona` sì, vettori interni compresi. Ma è un'arma a doppio taglio: restituire una struct enorme come il dizionario multilingua copia un blocco di memoria gigantesco (infatti quel programma passa tutto by reference). Sulla freccia `->` (equivalente di `(*puntatore).campo`): "ci arriviamo".

---

## Esercizi proposti dal prof (da fare)

- Scrivere una libreria per data e orario (`struct orario`), sul modello di quella degli angoli.
- Completare il parcheggio (ricerca per il ritiro, calcolo del costo).
- Provare gli esempi sui file (stampa, copia, copia di numeri, somma con e senza `feof`).
- Completare l'esercizio dei compleanni: `leggi_vettore_persone`, `bubble_sort_persone` con `swap_persone` e il confronto su giorno e mese, `scrivi_compleanni` (materiale su Moodle).
