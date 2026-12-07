# Gestione CPU e processi

## Accenni all'hardware: CPU
Esistono diverse modalità di esecuzione della CPU (soprattutto per proteggere la CPU)
**Protection Rings**:
Livello 3 - Applicazione (Meno privilegi)
Livello 2 - Servizi OS (Driver, ...)
Livello 1 - Servizi OS 
Livello 0 - Kernel
(Livello -1 - Hypervisor (ovvero un creatore di virtual machine)) (Più privilegi)

### Tipi di Parallelismi
- **MultiProgramming** : esecuzione di più processi su uno stesso processore (*parallelismo apparente*) -> il numero di processi in memoria è detto *grado di*
- **MultiProcessing** : esecuzione su più processore (*parallelismo reale*)
- **Distributed Processing** : esecuzione su più macchine (*parallelismo reale*)

#### Multi-programmazione
**Time Sharing** (Una tecnica di multiprogrammazione) : l'esecuzione della CPU viene suddivisa in quanti di tempo, a ogni processo viene concesso un quanto per volta e alla fine del quanto il processo viene interrotto per lasciare il controllo a un altro processo, i context switch avvengono così frequentemente che più utenti possono interagire con i programmi in esecuzione -> *scheduler time sliced*
## Processi
Il processo è la forma attiva di un programma, per lo stesso programma ci possono essere più processi
Ogni processo è generato da un processo padre (*init* primo processo, dipende dall'OS)
Caratterizzato da tempi di attività della CPU (*CPU-burst*) e di attività di I/O (*I/O-burst*)
Se un processo ha CPU-burst molto lunghi si definisce *CPU-Bound*, analogamente sono definiti i processi *I/O-Bound*

#### Process Control Block
Il Process Control Block (o *PCB*, sotto segnato come *Process Table*) contiene informazioni del processo come:
- Risorse usate (gli indirizzi di memoria (per permettere la virtualizzazione di essa), lo stato del programma (*waiting*, *running*, *ready*), il *Program Counter*, il valore dei registri, informazioni dei dispositivi di I/O assegnati al processo (come i file aperti))
- L'identificatore univoco del processo (*PID*, Process Identifier) e l'identificatore univoco del padre (*PPID*)
- Informazioni sullo scheduling (come la priorità del processo)
![[proc_memory_image.png]]

**Struttura del Processo in memoria**
- **Sezione di Testo** : il codice eseguibile (dimensione fissa durante l'esecuzione)
- **Sezione dei Dati** : le variabili globali (dimensione fissa durante l'esecuzione)
- **Heap** : Spazio dedicato alla memoria allocata dinamicamente (dimensione variabile durante l'esecuzione)
- **Stack** : Spazio dedicato alle chiamate di funzione (ai parametri, agli indirizzi di ritorno e alle variabili locali, ovvero  l'*activation record*) (dimensione variabile durante l'esecuzione)
Il numero di stack del processo equivale al numero di rings di protezione della CPU
Le parti del processo swappabili (*swappable*) posso essere sia su RAM che su disco (virtualizzazione della memoria), l'indirizzo risiede nella Process Structure.
Siccome l'heap e lo stack crescono l'una verso l'altro, sta al sistema operativo certificare che non si sovrappongano.

**Stato del Processo**
- *Running* : Il processo è in esecuzione
- *Waiting* : Il processo è in attesa di qualche evento esterno (come il completamento di qualche azione di I/O)
- *Ready* : Il processo è pronto per essere messo in esecuzione

### Processi Multi-thread
Uno stesso processo che segue diversi percorsi è detto processo multi-thread
Tecnica più economica di due processi separati, siccome condividono gli stessi segmenti di dati e di testo, ogni thread ha un proprio stack
## Scheduling dei Processi
Lo *Scheduler* è una componente software del kernel che calcola la schedule dei processi (detta anche *job schedule*) seguendo una specifica politica di scelta

**Context Switch**
Viene eseguito quando lo scheduler viene richiamato da un interrupt
Il sistema operativo deve tenere conto di dover salvare lo stato del processo che viene interrotto (immagine della memoria e della CPU)

#### Metriche
- *Utilizzo della CPU* -> dev'essere massimizzato
- *Throughput* :  numero di processi completati per unità di tempo -> dev'essere massimizzato
- *Tempo di Turn Around* : tempo che intercorre tra la sottomissione e il completamento di un processo -> dev'essere minimizzato
- *Tempo di Attesa* : tempo trascorso nella coda ready -> va minimizzato
- *Tempo di Risposta* : tempo trascorso tra sottomissione e la prima risposta -> va minimizzato

#### Tipi di scheduler
- **Cooperativo** (o *non preemptive*) : Il controllo della risorsa è disponibile solo dopo che il processo ne cede il controllo
- **Preemptive** : Context Switch a ogni condizione del processo, il sistema operativo può fare scelte per ottimizzare l'uso di risorse, ma ha bisogno di componenti hardware (timer programmabili)

#### Politiche di Scheduling
- *First Come First Served*
  - Il processo che arriva per primo viene servito per primo (ovvero ottiene il controllo finché non lo cede) 
  - Implementabile semplicemente con una coda per i processi ready
  - Difetti: ha tempi medi di attesa e turn around molto lunghi e premia molto di più i processi CPU-bound di quelli I/O-bound
 - *Shortest Job First*
   - Il controllo della CPU viene assegnato al processo con il CPU-burst più corto (Algoritmo *Shortest CPU-Burst First*) -> Scheduler di tipo cooperativo
   - Ottimale per i tempi d'attesa, però può essere affetto da *starvation*, ovvero un processo viene continuamente escluso dall'utilizzo della CPU
   - Non è possibile implementarlo siccome il tempo di CPU-burst non è predicibile perfettamente, si può però approssimare
   - *Long Term Scheduler* : si chiede al job una predizione del tempo di CPU-burst
   - *Short Term Scheduler* : si approssima il tempo di CPU-burst conoscendo gli scorsi CPU-burst (media esponenziale dei tempi di CPU burst)
   - Implementazione non preemptive
   - Implementazione preemptive : se nella coda ready viene aggiunto un processo con un CPU-burst più corto di quello corrente viene interrotto quello corrente e il controllo viene lasciato al nuovo shortest job (variante *Shortest Remaining Time First*)
- *Round Robin*
  - Ogni processo ha a disposizione una quanto di tempo (durata del quanto decisa durante la progettazione dell'OS), finito quel quanto viene eseguito un interrupt e il sistema operativo lascia il controllo al prossimo processo nella coda ready
  - Stesse possibilità a tutti i processi -> potrebbe creare problemi (<u>es.</u> Il caricamento dei frame di un video potrebbero essere rallentate da altri processi meno utili)
- *Scheduling a Priorità*
  - Ogni processo ha una priorità, quindi si utilizza una coda prioritaria
  - La priorità può essere definita internamente (l'OS la calcola utilizzando una o più quantità misurabili) o esternamente (priorità determinata a livello utente)
  - Tipi di Priorità : 
    - *Priorità statica* :  non cambia nel tempo, può portare a problemi di starvation
    - *Priorità dinamica* : cambia nel tempo, con un algoritmo di *aging* (la priorità incrementa nel tempo) evita i problemi di starvation
- *Scheduling a classi di priorità*
  - I processi sono divisi in classi a seconda di specifiche caratteristiche, ogni classe ha una priorità e 
  - Variante *Scheduling multi-livello* nella quale ogni classe può avere una politica differente
- *Scheduling Real-Time*
  - Ci sono anche sistemi nel quale non dipende solamente la correttezza del risultato ma anche il tempismo con il quale viene emesso (non possono essere superate le deadline)
  - *Hard Real Time* o *Soft Real Time*
  - I processi vengono divisi in *periodici* (come controlli periodici) e *aperiodici* (processi generati da un evento sporadico)

## Concorrenza

### Problemi di Concorrenza
- Produttore-Consumatore (con varianti (buffer, produttori/consumatori multipli))
- Cena dei filosofi
- Scrittori-Lettori