# 11 LEZ UNIVERSITA' – Installare il compilatore (Mac, Windows, Linux) e Visual Studio Code, turni di laboratorio, lo switch, break e continue, conteggio dei voti, il '\n' nel buffer e le letture miste

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27 (all'inizio interviene il prof. Luca Di Gaspero)
- **Data della lezione:** 15/10/2026, videolezione ore 14:36 (1 h 44 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Installare il compilatore su Mac (command line tools)
2. Installare il compilatore su Windows (GCC portabile con Cygwin) e alternativa con macchina virtuale Linux
3. Visual Studio Code e il modo giusto di lavorare: terminale + `code nomefile.c`
4. Turni per il laboratorio
5. Lo `switch`: `case`, `break`, `default`
6. `break` e `continue` fuori dallo switch: vietati
7. Esercizio: conteggio dei voti con lo switch
8. Condizione di uscita con due sentinelle: and, or e De Morgan
9. Il problema dell'a capo rimasto nel buffer
10. Versione "nerd": lettura dentro la condizione
11. Letture miste (`getchar` + `scanf`) e come svuotare il buffer

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione della videolezione (lezione del 15/10)
- Istruzioni di installazione del compilatore, file zip del GCC portabile e compendio dei comandi Unix sono su Moodle ("Installazione e utilizzo del compilatore C"), non riprodotti qui

---

## 1. Compilatore su Mac

Mostrato dal prof. Di Gaspero.

- Aprire l'app **Terminale** e dare il comando `xcode-select --install`: scarica dal sito Apple i *command line tools* (una decina di minuti, dipende dalla rete). Se sono già installati lo dice.
- Dopo l'installazione si può usare `gcc` da linea di comando. Il messaggio parla di **clang**: è un altro compilatore C che risponde anche al nome `gcc`, per i nostri scopi equivalente.
- **Visual Studio Code**: si scarica dal sito (riconosce il sistema operativo) e si trascina nella cartella Applicazioni. Dentro VS Code il terminale si apre tirando su il bordo della barra di stato, oppure con la palette dei comandi (Cmd+Shift+P su Mac, Ctrl+Shift+P su Windows) scrivendo "terminal".
- Sull'iPad non ci sono compilatori.

---

## 2. Compilatore su Windows (e Linux)

- Su Moodle, in fondo alla pagina del corso: istruzioni (riprese anche nella prima scheda di laboratorio) e un piccolo compendio di **comandi Unix**, utili perché il terminale del Mac e Linux li usano, e alcuni sono emulati anche nell'ambiente Windows proposto.
- La soluzione raccomandata è un **GCC portabile** preparato dal prof: un file zip che contiene una cartella Cygwin e pochi altri file. Si scompatta e se ne copia il contenuto in una cartella del computer **o su una chiavetta USB** (così lo si porta in giro).
- Nella radice c'è **`cygwin.bat`**: con un doppio clic apre una finestra di terminale in cui funziona `gcc`, esattamente come a lezione. Conviene crearsi accanto una cartella per i programmi.
- **Prova d'installazione:** compilare il file di esempio con `gcc -o hello.exe hello.c` (il compilatore non deve dire nulla), poi eseguire `hello`: deve scrivere "Hello World".
- **Alternativa (più laboriosa, facoltativa):** un virtualizzatore come **Oracle VirtualBox**, dentro cui si crea una macchina virtuale (un computer simulato, contenuto in due soli file) e si installa Linux, per esempio Ubuntu. In Linux GCC c'è già. Se qualcosa non funziona, lasciar perdere e non perderci tempo.

---

## 3. Visual Studio Code e il modo giusto di lavorare

VS Code è gratuito e completo (non una versione ridotta) e riconosce già il C; se chiede di installare estensioni o aggiornamenti si può accettare, ma non è indispensabile.

**Metodo raccomandato dal prof:** dalla finestra di terminale (quella aperta con `cygwin.bat`, o il terminale di Mac/Linux) ci si sposta nella cartella di lavoro e si scrive

```
code esercizio.c
```

Si apre l'editor già sul file (se esiste viene caricato, altrimenti creato) **nella cartella in cui si sta lavorando**. Si lavora con due finestre: editor e terminale per compilare ed eseguire.

**Perché non usare "File → Salva con nome":** l'editor propone di salvare in un'altra cartella (per esempio Documenti). Negli anni scorsi molti studenti hanno perso mezz'ore in laboratorio perché avevano **due copie del file** in cartelle diverse: correggevano una e compilavano l'altra, e l'errore non spariva mai. Essere sistematici: terminale, `code nomefile.c`, e da lì due finestre. Il prof sconsiglia anche il terminale integrato dentro VS Code.

---

## 4. Turni per il laboratorio

Il laboratorio di martedì è diviso in due turni (14:30–16:30 e 16:30–18:30) per mancanza di posti, con la divisione per cognome intorno alla lettera L/M (si è fatto girare l'elenco per contare). I turni si **scambiano ogni settimana**; quale gruppo comincia per primo è stato deciso alla morra cinese: il primo turno è toccato alla seconda parte dell'alfabeto.

---

## 5. Lo `switch`

L'ultima struttura di controllo del C che mancava.

**L'idea.** Lo switch valuta un'espressione che deve valere un **numero intero** (non una stringa, una data o altro) e **salta** al `case` con quel valore esatto, poi prosegue da lì in giù.

```c
switch (risposta)
{
   case 's':
   case 'S':
   case 'y':
   case 'Y':
      favorevoli++;
      break;
   case 'n':
   case 'N':
      contrari++;
      break;
   default:
      printf("voto non valido\n");
}
```

- Siccome si prosegue dal punto trovato, si possono **elencare più valori** che devono fare la stessa cosa (qui 's', 'S', 'y', 'Y': i caratteri sono codici ASCII, quindi interi).
- **`break`** fa uscire dallo switch e riprendere dopo la chiusa graffa. Senza break l'esecuzione "cade" nei casi successivi: dopo `favorevoli++` incrementerebbe anche `contrari`.
- **`default`**: raccoglie tutti i valori non elencati. Se manca e il valore non corrisponde a nessun case, non si esegue nulla. Dopo il default (che si mette per ultimo) il break non serve.
- Lo switch è "povero": non accetta condizioni come `case a < b`, solo valori esatti (`case 27:`).
- `scanf("%c", &risposta)` legge un singolo carattere, come `getchar`.

---

## 6. `break` e `continue` fuori dallo switch

`break` e `continue` (quest'ultimo fa saltare al giro successivo del ciclo) alterano il flusso strutturato. A parte il `break` nello switch, dove è parte della struttura, sono **vietati**. Usarli dimostra due errori:

1. si viola la **programmazione strutturata** (ogni blocco ha un solo ingresso e una sola uscita; un ciclo si completa e torna alla condizione);
2. si è scritto **direttamente in C**, perché negli algoritmi strutturati queste istruzioni non esistono.

Se sembrano necessari, il ciclo è stato progettato male.

---

## 7. Esercizio: conteggio dei voti

**Specifiche.** Le persone passano una alla volta davanti al computer, scrivono il voto e premono Invio. Valori accettati:

| Voto | Caratteri |
|---|---|
| astenuto | `a`, `A`, `-` |
| favorevole | `s`, `S`, `y`, `Y`, `f`, `F` |
| contrario | `n`, `N`, `c`, `C` |
| fine votazione | `x`, `X` |

Alla fine si stampano i tre contatori.

**Algoritmo** (si parte sempre dal while): una sequenza di dati terminata da una **sentinella** (la x), quindi

```
inizializza i contatori a 0
leggi il primo voto
while (voto_letto != 'x' && voto_letto != 'X')
{
   analizza il voto e aggiorna i contatori   (switch)
   leggi il voto successivo
}
stampa i contatori
```

- `voto_letto` va inizializzato prima del primo giro e aggiornato a ogni giro (`voto_letto = getchar();` in entrambi i punti).
- I contatori partono da 0, l'elemento neutro della somma.
- Nello switch: un gruppo di case per categoria con l'incremento e il `break`, e il `default` che stampa "voto non valido".
- Per la traduzione in C mancano le dichiarazioni (`int astenuti, favorevoli, contrari;`, e `voto_letto` di tipo `char`, perché contiene codici ASCII), le `printf` finali e la "liturgia" del main.

---

## 8. Due sentinelle: and, or e De Morgan

Perché `&&` e non `||`? Si resta nel ciclo se il voto **non è né** x minuscola **né** X maiuscola: devono essere vere entrambe le disuguaglianze.

Con l'or la condizione sarebbe **sempre vera**. Verifica a tre casi (una specie di tabella della verità), con `c != 'x' || c != 'X'`:

| Carattere letto | `c != 'x'` | `c != 'X'` | or |
|---|---|---|---|
| `a` | vero | vero | vero |
| `x` | falso | vero | vero |
| `X` | vero | falso | vero |

Ragionare al contrario va benissimo: la condizione di **uscita** è `c == 'x' || c == 'X'`, e quella per restare è la sua negazione `!(c == 'x' || c == 'X')`, equivalente all'and per il **teorema di De Morgan**. Quando si combinano espressioni logiche conviene sempre provarle così, caso per caso.

---

## 9. L'a capo rimasto nel buffer

**Prova:** F Invio, C Invio, X Invio. Il risultato: 1 favorevole, 1 contrario, e **due "voto non valido"**.

**Perché.** Nel buffer della tastiera ci sono `F \n C \n X \n`. La prima `getchar` prende F (conteggiata); la successiva prende il **`'\n'`**, che non è una x e finisce nel default. Lo stesso dopo C. Alla X si esce; l'ultimo `'\n'` resta nel buffer e viene buttato alla fine del programma. Il programma ha fatto esattamente ciò che gli è stato detto: nessuno gli aveva detto cosa fare con gli a capo.

**Correzione:** aggiungere nello switch un caso previsto che non fa nulla:

```c
case '\n':
   break;
```

Gestire anche spazi o testi qualsiasi scritti dall'utente porterebbe a una serie di controlli che esula dall'esercizio.

---

## 10. Versione "nerd": lettura dentro la condizione

```c
while ((voto_letto = getchar()) != 'x' && voto_letto != 'X')
```

- L'and si valuta **da sinistra a destra**: prima l'assegnazione con la `getchar` e il confronto con 'x'; il secondo confronto usa il valore appena letto.
- Se il primo operando è falso il C non valuta il secondo (con l'and il risultato è già falso).
- Così non serve la lettura prima del ciclo né in fondo al corpo. Bisogna saperla leggere, ma non è obbligatorio scriverla.
- Provare sempre con più dati, non con uno solo.

---

## 11. Letture miste e svuotare il buffer

**Perché insistere sull'input.** I veri programmi leggono poco da tastiera: elaborano automaticamente **file**. Per il C la tastiera **è un file**, e le funzioni per i file saranno quasi le stesse: bisogna sapere esattamente cosa fa ogni lettura.

**Esempio.** Un ciclo di 5 giri legge un codice (B = base, H = altezza) con `getchar` e un valore intero con `scanf("%d", &n)`, poi stampa ciò che ha letto.

- Primo giro, input `H 23` Invio: legge H e 23. Corretto.
- Secondo giro, input `B 12`: stampa "ho letto il codice *a capo* e il valore 23"… Il `%d` legge **fino alla fine del numero** e lascia nel buffer il `'\n'`: la `getchar` del giro dopo prende quello.

**Svuotare il buffer fino all'a capo:**

```c
while (getchar() != '\n')
   ;
```

- La `getchar` serve solo a **consumare** caratteri, che non si salvano: si butta via tutto fino al `'\n'` compreso.
- Il corpo è l'**istruzione vuota** `;` (equivale a `{ }`).
- Il giro successivo riparte da una riga pulita. È un'alternativa anche per i voti: dopo ogni lettura del voto, svuotare la riga.
- Serve raramente, ma aiuta a capire cosa succede.

Il problema delle letture miste compare in uno degli esercizi proposti.

---

## Esercizi proposti dal prof (da fare)

- Finire tutti gli algoritmi proposti finora e tradurli in C.
- Installare il compilatore sul proprio computer e verificare l'installazione con il programma "Hello World".
- Provare la versione del conteggio dei voti con lo svuotamento del buffer (`while (getchar() != '\n');`) al posto del `case '\n'`.
