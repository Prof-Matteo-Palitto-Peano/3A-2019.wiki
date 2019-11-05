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

### Software (Soft + Ware significa la PARTE + SOFFICE) in breve SW che in Italiano si dice Programmi
E' l'insieme di **istruzioni** e **dati** che determinano la funzionalità del computer.

L'**Hardware** senza il **Software** non ha nessun utilizzo, così il **Software** non può' funzionare senza l'**Hardware**.

Lo stesso Hardware può eseguire Software completamente diversi così la "stessa" macchina può assumere a funzionalità completamente differenti (word processor, e videogioco...).

## Le funzioni delle componenti principali dell'Hardware
1. La Central Processing Unit (CPU) - E' la parte centrale del Computer che contiene ed esegue la parte SoftWare
2. Le Periferiche - Tutte quelle parti che servono aall'interazione tra **UTENTE** e **Computer** come la Tastiera, il mouse, gli altoparlanti, il microfono, la webcam, la stampante....

# La Central Processing Unit (CPU)
1. La parte centrale della CPU e' il **PROCESSORE** che ha il compito di eseguire le istruzioni del SW
2. Il Processore e' collegato direttamente alla **MEMORIA di SISTEMA** (RAM) che contiene i Programmi (SW) in esecuzione. La RAM ha la particolarita' di essere molto veloce il che aiuta il Processore nell'escuzione veloce delle istruzioni in essa contenuta, ma una volta spento il Computer ne perde il contenuto.
3. Mentre la RAM perde il suo contenuto quando il computer viene spento la **MEMORIA di MASSA**, pur essendo molto piu' lenta della RAM, mantiene il suo contenuto. La **MEMORIA di MASSA** e' quindi utilizzare per contenere tutti i programmi che possono essere eventualmente eseguiti dal Computer. La **MEMORIA di MASSA** non e' collegata al Processore direttamente, ma tramite una interfaccia, non puo' quindi essere usata direttamente per l'escuzioni dei programmi.
4. IL **BIOS** che come la RAM e' collegata direttamente alla CPU e quindi contiene un programma che viene eseguito dalla CPU, ma come la Memoria di Massa mantiene il suo contenuto anche se il computer viene spento. E' usata per contenere il Programma di Avvio del Computer.

# Le Periferiche
Chiamate cosi' per distinguerle dalla parte **centrale** (CPU), non hanno un collegamento **diretto** con la CPU, ma necessitano di una **interfaccia** che si interpone. Le interfaccie piu' comuni sono USB, BLUTOOTH, SCASI, SATA...
## Le Periferiche di INPUT
Sono quelle parti del computer che servono a inserire i dati nel computer come la TASTIERA, il MOUSE, il MICROFONO, il JOYSTICK, lo SCANNER...
## Le Periferiche di OUTPUT
Sono quelle parti del computer che permettono di comunicare all'UTENTE il risultato dell'esecuzione del Programma come lo SCHERMO, gli ALTOPARLANTI, la STAMPANTE...
## Le Periferiche di INPUT/OUTPUT
Generalmente le periferiche per la trasmissione e ricezione di dati come la scheda di WIFI, la scheda della LAN (Ethernet)...

# Sequenza di Avvio di un Computer
1. Il Processore inizia ad eseguire il programma contenuto nel BIOS, il quale verifica il funzionamento delle varie componenti della CPU e delle Periferiche ad esso connesso. Quindi il BIOS procede a trasferire il Sistema Operativo (SO) dalla Memoria di Massa alla RAM e quindi avvia l'esecuzione del SO.
2. Il SO si occupa quindi di asttivare tutti quei Programmi (Processi) di Sistema per offrire all'UTENTE la completa funzionalita' del Computer.
3. L'Utente avra' quindi la possibilita' di interagire con il Computer tramite una Shell di Comandi o una Interfaccia Grafica (GUI) e avviare le Applicazioni per le varie funzionalita'.

## Il BIOS (Basic Input Output System)
E' Il programma di avvio del Computer, normalmente contenuto in una ROM (Read Only Memory).

La ROM, come la RAM, e' collegata in modo **diretto** al Processore e quindi le istruzioni contenute nel BIOS possono essere eseguite. Inoltre la ROM non perde il suo contenuto allo spegnimento del computer e quindi il BIOS puo' essere eseguito immediatamente all'accensione.

La ROM contenente il BIOS e' fisicamente collocate sulla Motherboard, insieme al Processore, alla RAM tra le altre cose.

Il BIOS e' quindi fornito dall'azienda che costruisce la Motherboard ed e' responsabile della configurazione iniziale delle componenti montate sulla Motherboard e i test di verifiche del loro corretto funzionamento.

Inoltre il BIOS e' in grado di fare tutte quelle operazioni di **base** per l'accesso alle periferica di Input e di Output. Quindi e' in grado di leggere per esempio i tasti premuti dall'utente da tastiera e di visualizzare immagini sullo schermo del Computer.

Le funzionalita' offerte all'utente dal BIOS sono molto limitate e pertanto non sufficienti per un uso **completo** del computer.

E' quindi responsibilita' del BIOS di andare a prelevare il Sistema Operativo dalla Memoria di Massa e trasferirlo nella Memoria di Sistema (RAM) dove verra' quindi eseguito.

Il Sistema Operativo usera' quelle funzionalita di **base** offerte dal BIOS. Se il Sistema Operativo deve accedere ai pulsanti della tastiera, lo fara' usando tramite una richiesta al BIOS. Il BIOS ha quindi anche una funzione di traduzione delle richieste dal Sistema Operativo per accedere alle varie parti Hardware del computer (vedi le periferiche).

## Il Sistema Operativo