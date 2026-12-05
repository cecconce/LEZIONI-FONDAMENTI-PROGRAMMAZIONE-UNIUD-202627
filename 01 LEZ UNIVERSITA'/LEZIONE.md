# 01 LEZ UNIVERSITA' – Presentazione del corso, perché imparare a programmare con l'intelligenza artificiale, com'è fatto un calcolatore

- **Docente:** prof. Pier Luca Montessoro – Fondamenti di Programmazione, Strutture Dati e Algoritmi, Università di Udine, a.a. 2026/27
- **Data della lezione:** 28/09/2026, videolezione ore 10:33 (1 h 51 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Un corso unico da 12 CFU (due insegnamenti solo per ragioni burocratiche)
2. Organizzazione: Moodle, instant poll, forum, VPL, laboratori
3. Esame: scritto su carta, correzione su VPL, orale; prove intermedie
4. Libri di testo e metodo di studio
5. Cosa si impara e perché il linguaggio C
6. Vibe coding: serve ancora saper programmare?
7. Com'è fatto un calcolatore: CPU, memoria, bus, software

## Materiali su Drive (solo link)

- Cartella [FONDAMENTI DI PROGRAMMAZIONE](https://drive.google.com/drive/folders/1ncyXQ69hQutUFPCzCSNNLc0n44XYJ4BA) – contiene la trascrizione delle videolezioni (lezione del 28/09)
- Slide, video ed esercizi del docente sono su Moodle (e-learning dell'ateneo), non riprodotti qui

---

## 1. Un corso unico

**L'idea.** "Fondamenti di Programmazione" e "Strutture Dati e Algoritmi" compaiono come due insegnamenti solo per le tabelle ministeriali: è **un unico corso da 12 CFU**. Non ha senso separarli: non si programma senza strutture dati e algoritmi, e viceversa. Il prof è affiancato da un collaboratore per esercitazioni e laboratorio.

- Studio del prof: stanza B150 (polo dei Rizzi), dove si fanno anche gli orali, con un calendario per iniziale del cognome.
- Ricevimento ufficiale il mercoledì 8:30–10:30, ma il prof riceve quando è in ufficio; meglio in presenza che online.

**Perché essere qui.** La conoscenza rende liberi (per questo i regimi totalitari la limitano, per esempio alle donne): la laurea deve essere un effetto collaterale dell'imparare. Importante anche studiare in gruppo (spiegare a un compagno è il modo per capire se si è capito) e partecipare alla vita e agli organi dell'università, dove gli studenti votano.

---

## 2. Organizzazione

- **Corso in presenza.** La frequenza non è obbligatoria formalmente, ma i dati degli anni passati sono chiari: chi lavora durante il corso supera l'esame subito; chi si affida solo alle registrazioni (magari a velocità 2x o riassunte da un'IA) in gran parte abbandona o ci mette anni. Le lezioni sono videoregistrate **per ripassare**, non per sostituire la presenza.
- **Moodle** (piattaforma e-learning): slide (anche 6 per pagina, da stampare e annotare), video, file degli esercizi svolti in aula ordinati per data, una "serie" di video di laboratorio con temi d'esame svolti. Microsoft Teams non si usa.
- **Instant poll:** sondaggi anonimi dal cellulare durante la lezione (novità di quest'anno).
- **Forum tematici** (didattica, organizzazione, installazione del compilatore): le domande vanno lì e non per mail, perché rispondano anche i compagni (il prof modera e corregge) e perché la stessa domanda interessa a molti. La mail solo per cose personali.
- **VPL (Virtual Programming Lab):** si carica il programma, VPL lo esegue su dati di test e controlla i risultati. Risultati giusti non bastano: conta anche come è scritto il programma, e le esercitazioni caricate possono essere discusse all'orale.
- **Laboratori:** il principale è al seminterrato (aule A030-031), in due turni; si entra con le credenziali d'ateneo. Portare sempre una **chiavetta USB** per salvarsi il lavoro.
- **CFU:** ogni ora di lezione richiede in media **due ore di studio individuale**; le esercitazioni assistite ne coprono una parte. Gli esercizi assegnati vanno fatti prima della lezione successiva: a inizio lezione si discutono i problemi incontrati.
- **Pause "ludoculturali":** pause non registrate in cui si parla d'altro (tecnologia nell'arte, nello sport, nei social…); il prof chiede proposte di temi. Esempio di sicurezza: un oggetto qualsiasi con ricarica USB attaccato al computer può nascondere un microcomputer che installa un virus; lo stesso rischio c'è con le porte USB pubbliche.

---

## 3. Esame

- **Scritto su carta:** conta la **progettazione**, che si fa con la testa, carta e penna. Dopo la prova, al computer, si corregge il proprio programma, lo si fa girare e lo si carica su VPL.
- **Orale:** si discutono il compito scritto, la versione corretta su VPL e la parte teorica (strutture dati e algoritmi). Tutto insieme dà il voto.
- Lo scritto **non ha un voto di sbarramento**: tutti possono fare l'orale (e difendere un programma con errori; anche discutere un compito andato male è utile). Viceversa, un buon compito con un orale debole può far fallire l'esame.
- **Prove intermedie** (l'anno scorso tre): ciascuna dà accesso alla successiva e, dopo l'ultima e l'orale, l'esame si chiude **prima del primo appello**. La maggior parte di chi ha superato l'esame l'anno scorso l'ha fatto così. Date da definire.

---

## 4. Libri e metodo

- Testo consigliato: il Deitel, *Il linguaggio C – Fondamenti e tecniche di programmazione* (una delle edizioni recenti), che ha anche una parte su algoritmi e strutture dati. Un manuale cartaceo serve perché, cercando una cosa, si vede anche quello che c'è intorno.
- Approfondimenti: due libri su algoritmi e strutture dati; il Kernighan & Ritchie (il libro storico degli inventori del C); *C Traps and Pitfalls* per il "C estremo".
- **Metodo:** non si impara a risolvere *quell'*esercizio, ma un metodo per progettare la soluzione. Guardare la soluzione prima di aver provato "brucia una cartuccia": si perde l'occasione di imparare il processo mentale. Studiare con continuità, tutti i giorni.

---

## 5. Cosa si impara e perché il C

**Il programma.** Codifica delle informazioni (numeri, testi, ma anche audio, immagini, video); programmazione strutturata (un metodo rigoroso); il linguaggio C; strutture dati anche complesse e algoritmi classici; elaborazione di immagini e file audio in C; resilienza digitale, cybersecurity, intelligenza artificiale.

**Obiettivo:** analizzare un problema, definirne l'**algoritmo** (la tecnica risolutiva), scegliere le **strutture dati** e realizzarlo in C, con un metodo che funzioni sia per il problemino sia per il progetto da un milione di righe. Chi ha già programmato alle superiori spesso conosce gli strumenti ma non il metodo: chi parte da zero è avvantaggiato.

**Perché il C.** È tra i linguaggi più usati al mondo; lavora bene vicino all'hardware (il software dei droni, Android e i sistemi derivati da Unix sono in C); è alla base del C++; e dopo il C gli altri linguaggi si imparano più facilmente.

**Perché serve la qualità del software.** La sonda Schiaparelli (2016) si è schiantata su Marte per un errore software: credeva di essere a terra a circa 3 km di quota e ha sganciato il paracadute. Anche in contesti meno spettacolari (la logistica di un'azienda che produce migliaia di elettrodomestici) un errore costa caro.

---

## 6. Vibe coding: serve ancora programmare?

**L'esempio.** Chiedendo a un'IA di aumentare la risoluzione di una foto, l'immagine sembra perfetta da lontano, ma ingrandendo le scritte e i nomi sono storpiati: l'IA lavora in modo **statistico**, senza capire il dato. Con un programma generato succede lo stesso: quasi sempre funziona, ma piccoli errori possono restare nascosti finché non serve proprio quel caso (come la pressione dell'atmosfera di Marte, impossibile da testare sulla Terra).

**Cosa ne pensa l'IA stessa** (il prof ha chiesto a un'IA di preparare slide "se e perché" serve imparare a programmare):

- per usare bene l'IA bisogna saper **leggere, giudicare e correggere** quello che produce; si può accelerare solo ciò che si sa già fare, altrimenti non lo si può controllare;
- l'IA è utile per bozze, esempi, scheletri di progetto, spiegazioni del codice, generare test, come tutor se si sanno fare buone domande;
- **generare codice non è assumersene la responsabilità:** se il codice generato va in produzione ed è sbagliato, la colpa è di chi l'ha messo in produzione;
- restano necessari: definire problema e requisiti, verificare la correttezza, la manutenibilità, la sicurezza (programmi non vulnerabili agli attacchi);
- uso sensato: chiedere spiegazioni passo passo, confrontare soluzioni, generare test da verificare. Uso rischioso: copiare senza capire, consegnare codice che non si sa spiegare.

**Conclusione.** Saper programmare serve proprio per guidare l'IA. Le previsioni indicano che serviranno pochi esperti capaci di controllare ciò che l'IA produce, sempre più preziosi.

---

## 7. Com'è fatto un calcolatore

**L'idea.** Un computer è una **macchina** (nessuna intelligenza né coscienza), **elettronica** e **automatica**: esegue in sequenza istruzioni elementarissime (somma, sottrazione, "se il risultato è zero salta a un'altra istruzione", leggi o scrivi un numero in memoria, scambia dati con l'input/output). Dentro ci sono solo numeri. Il "trucco" è la velocità: **miliardi di operazioni al secondo**, che fanno sembrare intelligente il comportamento complessivo. Ma fa solo ciò che è scritto nel codice: non prende iniziative e non affronta imprevisti; il compito del programmatore è non lasciare imprevisti non gestiti.

Anche l'IA esegue un algoritmo noto, ma su miliardi di numeri ottenuti dall'apprendimento, che non hanno un significato leggibile: il risultato non è prevedibile né spiegabile.

**Hardware e software.**

- **Software:** l'insieme dei programmi (sequenze di istruzioni che risolvono un problema). Comprende il **sistema operativo** (senza, il computer è un "fermacarte"), i **compilatori e interpreti** (traducono i programmi nelle istruzioni elementari) e il software **applicativo**.
- **Firmware:** il software "di fabbrica" dentro dispositivi specifici.
- **Hardware:** la parte fisica.

**Lo schema.** Dispositivi di **input/output**, **memoria centrale** (RAM: contiene i dati che la CPU elabora direttamente) e **CPU**, collegati da tre **bus**: indirizzi (dove stanno le cose in memoria), dati (trasferimento) e controllo (cosa deve fare ogni parte). La CPU prende un'istruzione, la esegue, passa alla successiva o salta in base a una condizione elementare (risultato zero, negativo, positivo).

**Il compilatore.** Noi scriveremo in C, un linguaggio **ad alto livello** con parole inglesi e struttura testuale; il compilatore lo traduce nelle istruzioni elementari della macchina.

---

## Esercizi proposti dal prof (da fare)

- Collegarsi a Moodle e verificare di vedere il materiale del corso (e provare l'instant poll).
- Proporre temi per le pause ludoculturali.
