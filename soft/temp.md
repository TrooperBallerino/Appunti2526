## Programmazione Concorrente
#### Produttore Consumatore
Processo che produce (scrive) dati
Processo che consuma (legge) dati
I dati sono in una singola variabile
Semaforo full e empty

*shared* Object buffer;
Semaphore empty = new Semaphore(1);
Semaphore full = new Semaphore(0);

*process* **Producer** {
	while(true) {
		Object val = produce();
		empty.P();
		buffer = val;
		full.V();
	}
}

_process_ **Consumer** {
	while(true) {
		full.P();
		Object val = buffer;
		empty.V();
		consume(val);
	}
}

#### Buffer Limitato
Problema simile al Produttore-Consumatore
Invece che in una variabile singola i dati sono collezionati in un array circolare
Ci sono sempre due semafori, quello empty è inizializzato alla size dell'array

#### Buffer Limitato - Produttore/Consumatori Multipli
C'è un semaforo mutex (ovvero per la mutua esclusione) aggiuntivo


**Lezione 11/11/26**
#### Produttori Consumatori Multipli con il Message Passing
Se vogliamo usare  il message passing sincrono, diventa necessario utilizzare un server 

*process* Produttore {
	while(true) {
		x = produce();
		send(x, server);
	}
}

*process* Consumatore {
	while(true) {
		send("richiesta dato", server);
		x = receive(server);
		consume(x);
	}
}

process Server {
	while (true) {
		msg = receive(*);
		// Guardo il tipo di messaggio
		if (msg.type == "prod") {
			// recupero il valore prodotto
			x = msg.value;
			if (consumatori.isEmpty()) {
				valori.push(x)
			} else {
				dest = consumatori.pop();
				send(x, dest);
			}
		} else {
			// è un consumatore
			if(valori.isEmpty()) {
			consumatori.push(msg.sender);
			} else {
				x = valori.pop();
				send(x, msg.sender);
			}
		}
	}
}

Lezione 19/11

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
	L'individuazione degli indirizzi viene eseguito da un componente hardware apposito: il *Memory Management System* (MMU)
	*Spazio di indirizzamento logico*: ogni processo è associato a uno spazio di indirizzamento
	*Spazio di indirizzamento fisico*: ogni indirizzo logico è associato a un indirizzo fisico ed è l'MMU a occuparsi della traduzione da uno spazio all'altro
####  Lo spazio d'indirizzamento di un processo
![[Pasted image 20261119144535.png]]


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

# Sicurezza
