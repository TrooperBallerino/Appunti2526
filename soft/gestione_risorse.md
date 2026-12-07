# Gestione delle Risorse
## Panoramica sulle Risorse 
Le risorse sono suddivisibili in classi di risorse
#### Tipi di Assegnazione
**Risorse ad assegnazione statica** : avviene alla creazione del processo (come aree di memoria e file descriptor) 
**Risorse ad assegnazione dinamica** : il loro utilizzo viene richiesto durante l'esecuzione di un processo, che vengono poi rilasciato quando ha finito di utilizzarle
#### Tipi di Richiesta
**Richiesta Bloccante** : il processo si sospende finché non gli viene assegnata la risorsa
**Richiesta Non Bloccante** : se non gli viene assegnata la risorse, il processo non si sospende
#### Mutua esclusione
**Risorse Seriali** (o con accesso mutualmente esclusivo) : una risorsa che non può essere assegnato a più processi (es. processori)
**Risorse Non Seriali** : piuttosto ovvio conoscendo la definizione di quelle seriali (es. file di sola lettura) 
#### Prerilasciabilità
**Risorse prerilasciabili** (o preemptable) : una risorsa è prerilasciabile se il gestore di risorse può sottrarla al processo prima che venga rilasciata, e il processo viene quindi sospeso finché non gli viene restituita la risorsa 
Lo stato della risorsa non cambia o il suo stato è facilmente salvabile (es. processore)
**Risorse non prerilasciabili** : il gestore di risorse non può sottrarle al processo a cui sono state assegnate, perché il loro stato non è salvabile e quindi ripristinabile (es. stampanti)
## Deadlock
*Definizione* Deadlock o stallo permanente
Due (o più) processi hanno bisogno di diverse risorse ciascuno, ma uno ha la mutua esclusione su parte delle risorse necessarie all'altro processo e viceversa.
Si presenta se la risorsa è mutualmente esclusiva, non prerilasciabile e le richieste dei processi sono bloccanti

**Attesa circolare** : *n* processi sono in deadlock (il processo i attende una risorsa assegnata a *i*+1 per ogni *i* < *n*, e il processo *n* attende una risorsa assegnata al processo 0)
### Grafo di Holt
Grafo diretto, bipartito (due tipi di nodi, nodi classi di risorse e nodi processi):
**Rappresentazione** :
- Nodi *classi di risorse* : rettangoli con dentro puntini (le risorse singole)
- Nodi di *processi* : cerchi
- gli archi *risorsa* -> *processo* indicano un assegnamento di risorsa
 - gli archi *processo* -> *risorsa* indicano una richiesta di risorsa
### Metodi di Gestione
- **Deadlock detection and recovery** : il sistema può entrare in uno stato di deadlock, algoritmo che rileva questo stato e ha un algoritmo di recovery
- **Deadlock prevention/avoidance** : non esegue azioni non safe (algoritmo di controllo)
- **Ostrich Algorithm** : viene ignorato il problema, lasciando la responsabilità ai programmatori utenti
#### Deadlock Detection
Si mantiene un grafo di Holt e lo si usa al fine di riconoscere gli stati di deadlock
##### Teorema
Se le risorse sono ad accesso mutualmente esclusivo, seriali e non pre-rilasciabili (e abbiamo una sola risorsa per classe)
Si verifica uno stato di deadlock <=> c'è un ciclo nel grafo di Holt 

*Definizione* Riducibilità di un Grafo di Holt
Un grafo di Holt si dice riducibile se c'è almeno un nodo processo con solo archi entranti
La riduzione consiste nel eliminare tutti gli archi di quel nodo e riassegnare le risorse
##### Teorema
Se le risorse sono ad accesso mutualmente esclusivo, seriali e non pre-rilasciabili
Lo stato NON è di deadlock <=> il grafo di Holt è *completamente riducibili*, ovvero esiste una sequenza di passi di riduzione che elimina tutti gli archi del grafo
### Deadlock Recovery
#### Checkpoint e Rollback
**Checkpoint** : periodicamente il sistema operativo salva lo stato dei processi
**Rollback** : quando si verifica un deadlock
### Deadlock Prevention
*Attaccando la condizione di mutua esclusione*
Permette in ogni caso la condivisione di risorse, come con la tecnica dello spooling
*Tecnica spooling* 
Es. un 

*Attaccando la condizione di richiesta bloccante*
Ogni processo deve allocare totalmente le proprie risorse (ma non sempre sono date dall'inizio)

*Attaccando la condizione di assenza di pre-rilascio*
Non sempre 

*Attaccando la condizione di attesa circolare*
**Allocazione gerarchica** : ogni classe di risorse ha una priorità e ogni processo può allocare solamente le risorse che hanno una priorità maggiore di quelle che ha già allocato, e quindi se vuole una risorsa con priorità inferiore deve liberare tutte le risorse con priorità maggiore o uguale a quella richiesta.
### Deadlock Prevention
**Algoritmo del Banchiere**
Simula il comportamento di un banchiere (sistema operativo) che concede (allocazione) prestiti (risorse) a dei clienti (processi)
*Descrizione* :
- un banchiere desidera condividere un capitale fisso con un numero prefissato di clienti
- ogni cliente deve specificare la sua necessità massima all'inizio (che non può superare il massimo capitale) e può eseguire 2 azioni: richieste di prestito e restituzioni

Un cliente può fare richieste multiple, ma non può mai eccedere il capitale massimo dichiarato all'inizio e deve restituire i soldi in un tempo finito
Il banchiere deve sempre soddisfare le richieste dei clienti concedendo immediatamente i soldi o facendoli attendere fino a disponibilità

*available* = capitale disponibile
*p*(i) = soldi prestati al cliente i
*n*(i) = credito residuo del cliente i (massimo del cliente - soldi prestati al cliente)

*Stato SAFE* (Definizione)
Le richieste di ogni cliente *i* possono essere soddisfatte dalle risorse disponibili più tutte le risorse detenute dai processi *j* (*j<i*)

*Stato UNSAFE* (Definizione)
Lo Stato non è safe, condizione necessaria ma non sufficiente per avere un deadlock (è possibile ma non è detto)

Per controllare se un prestito è sicuro simuli le situazioni allocando le risorse 

Usando l'algoritmo del banchiere partendo da uno stato safe è impossibile avvenga un deadlock

**Algoritmo del Banchiere Multivaluta**
Avendo *k* valute, l'algoritmo del banchiere multivaluta è come *k* algoritmi del banchiere semplici
Ogni valuta è  analoga a una classe di risorse

*available*(k) = capitale disponibile della valuta k
*p*(i, k) = soldi di valuta k prestati al cliente i
*n*(i, k) = credito residuo di valuta k del cliente i (massimo del cliente - soldi prestati al cliente)
#### Ostrich Algorithm (Algoritmo dello Struzzo)
Algoritmo maggiormente utilizzato (utilizzato dai sistemi UNIX-like)
**Algoritmo** : Fare finta che i deadlock non possano verificarsi
**Motivazioni** : Il costo per evitare i deadlock può essere troppo dispendiosa