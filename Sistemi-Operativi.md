# Cos'è il Computer
L'uomo (inteso come umanità) ha sempre cercato di **inventare** strumenti che gli facilitassero il lavoro.

Così il martello, gli permette di battere in maniera più efficace; la sega di "spezzare" il legno in maniera più pulita e tronchi più spessi; l'automobile gli permette di spostarsi più velocemente e comodamente...

Con il passare del tempo, gli strumenti hanno via via reso il lavoro dell'uomo sempre più facile e permesso di realizzare progetti sempre più complessi e grandiosi... fino, in alcuni casi, a sostituire completamente l'uomo (automazione).

L'ultima frontiera di questo processo e' la sostituzione e potenziamento della mente umana.
Il Computer e' nato come Calcolatore per aiutare l'uomo nell'eseguire calcoli, con la sua evoluzione sta sostituendo l'uomo in altre funzionalità del cervello (intelligenza artificiale).

# Come e' fatto il Computer
Il computer è un **sistema informatico**.

**Sistema** vuol dire che è un insieme di più parti.

**Informatico** vuol dire che ha la particolarità, rispetto ad altri sistemi (come quello meccanico, elettrico...), di avere anche una componente **immateriale** (l'informazione).

Come il cervello che è costituito da una parte **materiale** (i neuroni) ed una **immateriale** (il collegamento tra i neuroni), così il computer è costituito da **Hardware** (parte materiale) e **Software** (parte immateriale).

### Hardware (Hard + Ware significa la PARTE + DURA) in breve HW
E' l'insieme di tutti i circuiti (motherboard, Processore, memoria...) e le parti meccaniche (il case, l'hard disk, il DVD drive, tastiera, mouse, schermo, i connettori...).

### Software (Soft + Ware significa la PARTE + SOFFICE) in breve SW, (in Italiano si parla di Programmi)
E' l'insieme di **istruzioni** e **dati** che determinano la funzionalità del computer.

L'**Hardware** senza il **Software** non ha nessun utilizzo, così il **Software** non può' funzionare senza l'**Hardware**.

Lo stesso Hardware può eseguire Software completamente diversi così la "stessa" macchina può assumere funzionalità completamente differenti (word processor, videogioco...).

## Le funzioni delle componenti principali dell'Hardware
1. La Central Processing Unit (CPU) - E' la parte centrale del Computer che contiene ed esegue la parte SoftWare
2. Le Periferiche - Tutte quelle parti che servono all'interazione tra **UTENTE** e **Computer** come la Tastiera, il mouse, gli altoparlanti, il microfono, la webcam, la stampante....

# La Central Processing Unit (CPU)
1. Il componente principale della CPU e' il **PROCESSORE** che ha il compito di eseguire le istruzioni del SW
2. Il Processore e' collegato direttamente alla **MEMORIA di SISTEMA** (RAM) che contiene i Programmi (SW) in esecuzione. La RAM ha la particolarita' di essere molto veloce il che aiuta il Processore nell'escuzione veloce delle istruzioni in essa contenuta, ma una volta spento il Computer, perde il suo contenuto.
3. Mentre la RAM perde il suo contenuto quando il computer viene spento la **MEMORIA di MASSA**, pur essendo molto piu' lenta della RAM, mantiene il suo contenuto. La **MEMORIA di MASSA** e' quindi utilizzata per contenere tutti i programmi che possono essere eventualmente eseguiti dal Computer. La **MEMORIA di MASSA** non e' collegata al Processore direttamente, ma tramite una interfaccia, non puo' quindi essere usata direttamente per l'escuzioni dei programmi.
4. IL **BIOS** e' contenuto normalente nella ROM. Come la RAM, la ROM e' collegata direttamente alla CPU e quindi contiene un programma (il BIOS) che viene eseguito dalla CPU, ma come la Memoria di Massa mantiene il suo contenuto anche se il computer viene spento. La ROM e' usata per contenere il Programma di Avvio del Computer appunto il BIOS.

# Le Periferiche
Chiamate cosi' per distinguerle dalla parte **centrale** (CPU), non hanno un collegamento **diretto** con la CPU, ma necessitano di una **interfaccia** che si interpone. Le interfaccie piu' comuni sono USB, BLUTOOTH, SCASI, SATA...
## Le Periferiche di INPUT
Sono quelle parti del computer che servono a inserire i dati nel computer come la TASTIERA, il MOUSE, il MICROFONO, il JOYSTICK, lo SCANNER...
## Le Periferiche di OUTPUT
Sono quelle parti del computer che permettono di comunicare all'UTENTE il risultato dell'esecuzione del Programma come lo SCHERMO, gli ALTOPARLANTI, la STAMPANTE...
## Le Periferiche di INPUT/OUTPUT
Generalmente le periferiche per la trasmissione e ricezione di dati come la scheda di WIFI, la scheda della LAN (Ethernet)...

# Sequenza di Avvio di un Computer
1. Il Processore inizia ad eseguire il programma contenuto nel BIOS, il quale verifica il funzionamento delle varie componenti della CPU e delle Periferiche. Quindi il BIOS procede a trasferire il Sistema Operativo (SO) dalla Memoria di Massa alla RAM e quindi avvia l'esecuzione del SO.
2. Il SO si occupa di avviare tutti quei Programmi (Processi) di Sistema per offrire all'UTENTE la completa funzionalita' del Computer.
3. L'Utente avra' quindi la possibilita' di interagire con il Computer tramite una Shell di Comandi o una Interfaccia Grafica (GUI) e avviare le Applicazioni per le varie funzionalita'.

## Il BIOS (Basic Input Output System)
E' Il programma di avvio del Computer, normalmente contenuto in una ROM (Read Only Memory).

La ROM, come la RAM, e' collegata in modo **diretto** al Processore e quindi le istruzioni contenute nel BIOS possono essere eseguite. Inoltre la ROM non perde il suo contenuto allo spegnimento del computer e quindi il BIOS puo' essere eseguito immediatamente all'accensione.

La ROM contenente il BIOS e' fisicamente collocate sulla Motherboard, insieme al Processore, alla RAM tra le altre cose.

Il BIOS e' quindi fornito dall'azienda che costruisce la Motherboard ed e' responsabile della configurazione iniziale delle componenti montate sulla Motherboard e i test di verifiche del loro corretto funzionamento.

Inoltre il BIOS e' in grado di fare tutte quelle operazioni di **base** per l'accesso alle periferica di Input e di Output. Quindi e' in grado di leggere per esempio i tasti premuti dall'utente da tastiera e di visualizzare immagini sullo schermo del Computer.

Le funzionalita' offerte all'utente dal BIOS sono molto limitate e pertanto non sufficienti per un uso **completo** del computer.

E' quindi responsibilita' del BIOS di andare a prelevare il Sistema Operativo dalla Memoria di Massa e trasferirlo nella Memoria di Sistema (RAM), dove verra' eseguito.

Il Sistema Operativo usera' quelle funzionalita di **base** offerte dal BIOS. Se, per esempio, il Sistema Operativo deve accedere ai pulsanti della tastiera, lo fara' tramite una richiesta al BIOS. Il BIOS ha quindi anche una funzione di traduzione delle richieste dal Sistema Operativo per accedere alle varie parti Hardware del computer (vedi le periferiche).

## Il Sistema Operativo
A differenza del BIOS il Sistema Operativo contiene tutti quei programmi per un uso completo del Computer.

Le funzioni fondamentali di un SO sono:
1. La gestione e l'organizzazione della Memoria di Massa (File System)
2. Il trasferimento dei programmi dalla Memoria di Massa alla RAM per la loro esecuzione (caricare il programma)
3. La gestione e l'esecuzione dei programmi (Scheduler)
4. La gestione delle risorse Hardware (I programmi per accedere alle risorse HW fanno le richieste al SO che poi vi accede per loro conto)
5. Un interfaccia Utente che dia la possibilita' all'utente di interagire con il Computer

### File System
La memorizzazione dell'informazione nella Memoria di Massa viene gestita e organizzata in una struttura gerarchica (ad albero rovesciato) di **files**.

Il **file** (Documento) e' una sequenza di 1 e 0 che rappresentano un informazione (programma e/o dati).

La **Memoria di Massa** e' il **supporto** fisico in cui queste informazioni vengono memorizzate e organizzate.

Come nel mondo fisico/cartaceo dove i documenti sono organizzati in cartelle, e le cartelle sono raccolte in armadietti, che a loro volta sono raccolti in stanze... cosi' da facilitarne l'accesso quando serveno, nello stesso modo i files (documenti elettronici) sono organizzati in cartelle e sotto-cartelle, realizzando cosi' una struttura ad **albero rovesciato**.

Il **File System** e' il **"sistema"** per gestire, organizzare, e accedere ai vari **Files**

### Trasferimento dell'informazione dalla Memoria di Massa alla RAM
Come accennato precedentemente, affinche' il Processore possa accedre alle istruzioni e ai dati, questi devono trovarsi nella RAM.

Ma la RAM, che tra l'altro ha dimensioni limitate, non mantiene il suo contenuto una volta il Computer viene spento.

Affinche' la RAM contenga le informazioni a cui il Processore deve poter accedere, prima o poi e' necessario trasferirle dalla Memoria di Massa, che le ha ritenute anche dopo lo spegnimento del Computer, alla RAM.

Inoltre queste informazioni possono essere contenute in Files differenti e dovranno essere accomodote in RAM in modo da non sovrascrivere una informazione con un altra.

Il SO deve poter accedere quindi al File System e trasferire le informazioni, gestendo lo spazio disponibile nella RAM.

### Scheduler
Quando i vari Programmi si trovano in RAM, e' il SO, sotto indicazione dell'utente, che determina l'esecuzione di un programma piuttosto che un altro.

Oltre ai programmi utente, ricordiamo che in RAM ci sono tutti quei programmi (di sistema) che costituiscono il SO, e l'esecuzione del programma utente deve poter lasciare del tempo per eseguire le operazioni del SO stesso.

### Gestione delle risorse comuni
Il File System (Memoria di Massa), la RAM, il Processore, le periferiche... sono risorse che i vari programmi devono poter accedere.

Il SO si occupa della gestione delle varie risorse, e riceve le richieste di accesso dai programmi, vi accede per conto loro, e quindi restituisce il risultato dell'avvenuto accesso.

### Interfaccia Utente
L'Interfaccia Utente permette all'utente di interagire con il Computer.

Il SO offre degli strumenti di INPUT per ricevere infromazioni dall'utente (vedi tastiera, mouse...) e di OUTPUT (vedi schermo, altoparlanti...) per conmunicare informazioni all'utente.

Normalmente vi sono 2 tipi di interfaccie utente:
1. Interfaccia a **linea di comando** (Shell), dove l'utente interagisce scrivendo i vari comandi in modo testuale e riceve comunicazioni dal SO/Programmi in modo testuale sullo schermo.
2. Interfaccia **Grafica** (GUI), dove solitamente viene usata la metafora della scrivania (Desktop) per avere una rappresentazione grafica.

La selezione degli oggetti sulla scrivania corrispondono ai comandi che l'utente intende impartire al Computer.

## Tipi di Sistemi Operativi
Esistono vari tipi di Sistemi Operativi, a seconda delle funzionalita' offerte agli utenti che si traduce nella complessita' e dimensione del codice che lo costituisce.

### Multi Utente
A differenza dei SO mono-utenti, un SO multi-utente offre tutte quelle funzionalita' che permettono a piu' utenti di usare il Computer. Questo implica che le modifiche apportate da un utente non influiscano l'uso del computer da un altro utente.

Il fatto che ci siano piu' utenti che usano il Computer, implica che ce ne sara' uno in particolare che gestisce la manutenzione del Computer stesso. Affinche' questo Gestore/Amministratore abbia la possibilita' di manuntenere e apportare modifiche al Computer stesso, dovra' avere dei privilegi particolari che un utente normale non dovrebbe avere.

In oltre, visto che alcuni utenti potrebbero avere la necessita' di collaborare tra loro, i SO multi-utente offrono la gestione di **gruppi**, cosi' che alcuni files potrebbero essere condivisi tra i membri del gruppo.

### Multi Processing
Normalmente l'esecuzione di un programma lo si puo' pensare come una sequenza di istruzioni che devono essere eseguite su dei dati.

Una volta il programma termina la sua funzione/elaborazione esce dando la possibilita' all'utente di avviare un altro programma.

Ci sono situazioni in cui un utente puo' voler usare piu' programmi contemporaneamente, oppure, in un SO Multi-User piu' utenti collegati contemporaneamente allo stesso computer (tramite terminali), fanno richieste in modo contemporaneao e richiedono l'esecuzioni di diversi programmi contemporaneamente.

I SO che offrono queste possibilita' sono chiamati Multi-Processing, e devono poter gestire la condivisione delle risorse comuni (Processore, RAM, Memoria di Massa...) affinche' ogni Programma possa essere avere la disponibilita' delle risorse che necessita.