# Gestione della Memoria

## Introduzione

#### Memory Manager
*Definizione* : parte del sistema operativo che gestisce la memoria principale (e a volte anche la secondaria), tenendo traccia della memoria libera e occupata, allocando la memoria dei processi e liberandola

#### Binding
*Definizione* : associazione diretta tra indirizzi di memoria e dati/istruzioni

Il binding si categorizza a seconda del momento nel quale avviene:
- Compilazione (codice assoluto):
	Gli indirizzi vengono calcolati al momento della compilazione e resteranno sempre gli stessi 
	utile per kernel o istruzioni per micro-controllori
	non permette multiprogrammazione
- Caricamento (codice rilocabile):
	Gli indirizzi sono relativi a un indirizzo di base (o al PC), e il loader si preoccupa di modificare tutti i riferimenti agli indirizzi di memoria coerentemente
	Permette multiprogrammazione
	Il loader deve modificare tutti i riferimenti (quindi ha bisogno di formati specifici dei file)
- Esecuzione:
	L'individuazione degli indirizzi viene eseguito da un componente hardware apposito: il *Memory Management Unit* (MMU)
	*Spazio di indirizzamento logico*: ogni processo è associato a uno spazio di indirizzamento
	*Spazio di indirizzamento fisico*: ogni indirizzo logico è associato a un indirizzo fisico ed è l'MMU a occuparsi della traduzione da uno spazio all'altro
####  Lo spazio d'indirizzamento di un processo
![[mem_structure.png]]
## Allocazione
*Definizione*: consiste nel reperire e assegnare uno spazio di memoria fisica a un processo (quando viene attivato o quando ne richiede altra)
Ci sono diversi tipi di allocazione classificate per:
##### Contiguità
- **Allocazione contigua**: tutto lo spazio di memoria assegnato a un processo è formato da celle consecutive
- **Allocazione non contigua**: è possibile assegnare a uno stesso processo aree di memoria separate
##### Dinamicità
- **Statica**: non è possibile rilocare il programma durante l'esecuzione (la propria area di memoria deve rimanere invariata da attivazione a terminazione)
- **Dinamica**: il processo può essere spostato durante l'esecuzione
##### Frammentazione di memoria
Spreco di memoria (blocchi liberi inutilizzabili) tipico dell'allocazione statica e contigua
- **Interna**: dovuta a allocazioni in blocchi della dimensione diversa da quella richiesta
- **Esterna**: dovuta a continue allocazioni e deallocazioni
Si può risolvere con la compattazione: rilocazione dei processi in modo da eliminare i frammenti di memoria -> processo molto dispendioso e poco interattivo
### Allocazioni di tipo statico
#### Allocazione a partizioni fisse
La memoria disponibile viene suddivisa in partizioni
Durante l'attivazione, a un processo viene assegnata una partizione opportuna
Allocazione di tipo contigua e statica
Implementazione molto semplice, ma è poco efficiente (spreco di memoria (frammentazione interna) e limitazione del parallelismo)
#### Allocazione a partizioni dinamiche
La memoria disponibile viene assegnata ai processi che ne fanno richiesta (senza partizionamento precedente)
Allocazione di tipo contigua e statica
Poco efficiente (spreco di memoria (frammentazione esterna) per effetto della terminazione dei processi)
### Allocazioni di tipo dinamico
#### Strutture dati
Necessario l'utilizzo di strutture dati per mantenere informazioni sulle aree di memoria allocate (es. mappe di bit, liste con puntatori)
##### Mappa di bit
???
##### Lista con puntatori
Si mantiene lista dei blocchi allocati e liberi di memoria
Ogni elemento specifica:
- se si tratta di un processo (P) o di un blocco libero (H)
- la dimensione del blocco
**Allocazione di memoria**:
1. Un blocco libero viene selezionato
2. Se necessario, viene suddiviso in due parti (la parte allocata e la parte libera)
**Deallocazione di memoria**:
- Crea un nuovo blocco libero oppure si accorpa a seconda dei blocchi liberi attorno
#### Scelta del blocco libero
Concettualmente indipendente dalla struttura dati adottata
##### First Fit
Scorre la lista dei blocchi liberi finché non ne trova una abbastanza grande
##### Next Fit
Molto simile al first fit, ma parte dall'ultima allocazione a cercare
##### Best Fit
Cerca il blocco libero più piccolo, più lenta e frammentaria della First Fit
##### Worst Fit
Cerca il blocco libero più grande (per evitare i problemi di frammentazione del Best Fit e del First Fit), potrebbe risultare difficile allocare grandi processi
## Paginazione
Approccio contemporaneo al problema
Elimina la frammentazione esterna e riduce l'allocazione interna
Necessita di hardware adeguato (MMU)
### Approccio:
Gli indirizzi di memoria sono divisi in blocchi di dimensione fissa chiamati *pagine*.
La memoria fisica viene suddivisa in blocchi della stessa dimensione delle pagine, chiamati *frame*.
Quando un processo viene allocato, vengono reperite ovunque i frame utili a contenere le sue pagine
La tabella delle pagine conserva ogni associazione tra pagine e frame
#### Dimensione delle pagine
- Potenza di due
- Con pagine troppo grandi c'è più frammentazione interna
- Con pagine troppo piccole la tabella può crescere velocemente di dimensione 
=> tipicamente 4 KB
### Tabella delle pagine 
Dove manteniamo la tabella?
- Registri dedicati (nella MMU o nella CPU): molto costosa
- Memoria principale: può essere molto lenta
##### Translation Lookaside Buffer (TLB)
Una memoria costituita da un insieme di registri ad alta velocità, ognuno di essi viene suddiviso in due parti (key e value)
Funge da cache per la tabella delle pagine (quindi si basa sul principio di località)
Hardware costoso
Azione di *Lookup*:
1. Viene richiesta la ricerca di una chiave
2. Viene simultaneamente confrontata con tutte le chiavi
3. *TLB hit* (la chiave è presente): si ritorna il valore corrispondente
4. *TLB miss* (la chiave non è presente): si utilizza la tabella delle pagine
## Segmentazione
Le aree di memoria di un processo viene suddiviso in aree differenti dal punto di vista funzionale
Ogni segmento ha un nome (tipicamente un indice) e una dimensione
Ogni riferimento a un segmento è della seguente forma: <nome, offset>
La segmentazione del processo è in mano al programmatore (o al compilatore)
Dimensione tipica di un segmento: 64KB-1MB
Allocare segmenti di lunghezza variabile è molto simile al problema di allocare memoria continua 

## Segmentazione into Paginazione
Ogni segmento viene diviso in diverse pagine (anche non contigue)
La MMU deve poter supportare sia segmentazione che paginazione
Gode dei benefici di entrambi (condivisione e protezione della segmentazione, no frammentazione esterna della paignazione)
## Memoria Virtuale
Permette di eseguire processi non completamente allocati in memoria
Può essere molto inefficiente se implementato o usato male

#### Funzionamento
Seguendo la struttura di Von Neumann, le istruzioni e i dati sono sulla stessa memoria, però i processi non usano tutta la memoria che hanno allocato.
Ogni processo fa riferimento a uno spazio di indirizzi virtuale, questi indirizzi possono fare riferimento a un indirizzo nella memoria principale o in quella secondaria.
Quando vengono richiesti i dati in memoria secondaria, vengono spostati in quella principale e, nel caso sia piena, vengono spostati in secondaria.



### Gestione di page fault

In mancanza di frame liberi, occorre liberarne uno, serve un ottimo algoritmo per la scelta del frame da libera i frame che minimizza i page fault
Vengono valutati con stringhe di riferimenti in memoria (derivate da studio di processi reali o create in maniera random)

Logicamente, pensiamo che l'andamento dei page fault in funzione del numero di frame sia monotono decrescente
**Anomalia di Belady**: non sempre l'andamento segue le aspettive qui sopra descritte.
#### Algoritmo FIFO
Viene rimpiazzato il primo caricato
**Vantaggi**: semplice implementazione, non richiede hardware particolare
**Svantaggi**: potrebbe rimpiazzare pagine frequentemente utilizzate
#### Algoritmo MIN
Viene rimpiazzato un frame che non verrà più usato, o comunque quello che verrà usato più in là nel tempo (Algoritmo ottimale solo teorico)
Impossibile implementarlo siccome servirebbe conoscere a priori la stringa dei riferimenti, può essere utile come confronto con algoritmi applicabili
#### Algoritmo LRU (Least Recently Used)
Viene rimpiazzato il frame che viene non usato da più tempo
Algoritmo a stack (vedi definizione su slide (107))
##### Implementazione a contatori
Serve hardware specifico -> la MMU deve essere in grado di registrare anche i time-stamp di accesso alle pagine (contatore aumentato ogni accesso)
Poco efficiente (più memoria usata, bisogna trovare anche la pagina dei time-stamp ogni volta)
##### Implementazione a stack
Le pagine vengono immagazzinate in uno stack
Quando avviene un accesso a una pagina viene, se presente, tolta dallo stack e raggiunta, cosicché in testa abbia la pagina usata più di recente e in cosa quella usata meno di recente.
Per mantenere una double-linked list come implementazione dello stack, bisogna mantenere aggiornati 6 puntatori, ma esistono implementazioni hardware di questo meccanismo

##### LRU approssimato - reference bit
Poche MMU forniscono i meccanismi per l'algoritmo LRU, e quindi si dovrebbe implementare il FIFO invece
Molti sistemi forniscono il reference bit, che può aiutare ad approssimare l'algoritmo LRU
*Reference bit*: bit relativo a una pagina settato a 1 quando avviene un accesso a essa

### Thrashing
Un processo/sistema si dice in *thrashing* quando spende più tempo per la paginazione che l'esecuzione

**Possibili cause**:
- allocazione globale (i processi tendono a rubarsi i frame a vicenda)
- troppi processi -> continue allocazioni, non si riescono a mantenere le pagine dopo pochi passi per le continue richieste
### Working set
*Definizione*: Un working set di finestra Δ è l'insieme delle pagine accedute negli ultimi Δ riferimenti
Crea un concetto di località: le pagine nel working set sono quelle considerate attive e può essere una buona approssimazione delle pagine utili
Con Δ troppo piccolo rischi di non considerare utili pagine ancora utili
Con Δ troppo grande rischi di  considerare utili pagine non più utili

## Architetture a livelli di dischi, blocchi e file-system
Come ogni cosa anche qua abbiamo un architettura a più livelli:
1. **Livello fisico** (HDD: settori - SSD: pagine/erase blocks)
2. **Driver**: moduli del kernel che mappano le richieste di accesso a blocchi logici LBA e le traducono in effettivi comandi per la specifica tecnologia (Nel caso di server remoti si occupa di inoltrare le richieste)
3. **Dispositivo a blocchi** (**LBA logici**): interfaccia esposta sia da dispositivi hardware locali, che da dispositivi virtuali locali, che da dispositivi remoti.
4. **Strutture del filesystem**: inode, blocchi del filesystem (strutture create durante la formattazione)
5. **Filesystem** (es. ext4, xfs, ...):  implementano le API di accesso specifiche e le eventuali gestioni di volumi ridondanti, replicati e distribuiti.
6. **VFS  - Virtual File System**: offre API unificate (read, write, ...)
7. **Applicazioni**: utilizzano le chiamate alle API
### Device Driver
Ogni dispositivo di storage funziona in maniera diversamente, ma in ogni caso deve sempre esporre blocchi da 512 byte o da 4096 byte (4 KB)
Il livello dei driver si occupa di tradurre le richieste per blocchi logici in richieste per la tecnologia specifica. Questo livello è fornito da:
- **Driver per hardware**
- **Software di virtualizzazione locale** (loop devices, volumi LVM, file immagine)
- **Target iSCSI** (Fibre Channel): il server esporta LBA virtuali, ovvero l'iSCSI espone blocchi logici e on fisici
### Logical Block Addressing (LBA)
Livello di astrazione che offre una versione unificata dei dispositivi di storage locali, esponendo blocchi logici numerati (tipicamente di 512 o 4096 bytes)
Questo livello individua quale dev'essere il device driver a cui effettuare la richiesta
### Strutture dei File System
Il filesystem organizza i blocchi logici in strutture interne per mantenere file e dir.
**Formattazione**: azione preliminare che organizza i blocchi logici già creati dai livelli sottostanti. Si esegue in due momenti distinti:
- **Formattazione del Disco** (livello device driver): crea le partizioni dello storage, realizzata dai device driver
- **Formattazione del Filesystem** (livello filesystem): crea il file system all'interno di una partizione creata dalla formattazione del disco:
	  Crea nella partizione i blocchi del file system e li organizza in strutture dati (inizializzandone alcune)
##### Esempio *ext4*:
Blocchi del file system da 4KB (come i blocchi logici), un blocco può contenere:
- più **inode** (256 B): contiene metadati di un file (gli indici dei blocchi che contengono informazioni del file (proprietario, permessi, timestamp, puntatori ai blocchi dati))
- un **blocco dati**: contiene dati file o directory
- parte di una **struttura dati del file system**
Come struttura di blocchi abbiamo un **block group**, ovvero un insieme di diversi blocchi (una partizione di solito ne ha più di uno, però se è piccolina può anche averne solo uno). Un gruppo id blocchi contiene:
- **Superblocchi**: formati da più blocchi del file system, contengono informazioni sui file system di qualsiasi partizione (ne esiste uno principale, solitamente trovato ) (non troppo chiaro)
- **Bitmap degli Inode**: indica gli inode liberi e occupati
- **Bitmap dei Blocchi**: indica i blocchi liberi e occupati
- **Tabella degli Inode**: insieme dei blocchi che contengono Inode
- Altre strutture interne
### File System
Il file system implementa il modo in cui si accede ai file e alle directory al suo interno. Se implementa della ridondanza o le scritture incrementali, allora la gestione sarà più complessa.
Implementa operazioni base che poi verranno unificate dal virtual file system in un API "universale" (nel mondo linux)


