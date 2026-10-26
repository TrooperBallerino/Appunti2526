# Sistemi Operativi
## Introduzione
Il sistema operativo è un programma che controlla l'esecuzione di programmi applicativi e funge da interfaccia tra applicazioni e hardware, mantenendo efficiente e semplice l'utilizzo di quest'ultimo.
**Programma**: una sequenza di di istruzione (entità passiva)
**Processo**: un'istanza di un programma, vengono eseguiti le istruzioni all'interno del programma (entità attiva) -> possono esistere più processi dello stesso programma
#### Visione a livelli
1. Programmi utente e utenti (Livello più astratto)
2. Utilità di sistema (come editor, shell e compiler)
3. Libreria std del sistema (es. printf, ...)
4. Kernel: la parte più importante del sistema operativo, è il programma che astrae l'hardware gestendo l'I/O, i processi (ovvero la CPU) e la memoria
5. Hardware (Livello meno astratto)

#### Tipi di Struttura del Kernel
- Kernel Monolitico: kernel in un unico file binario (con tutte le funzionalità) -> ha un unico spazio d'indirizzamento
- Kernel Stratificato: ogni strato può usare solo chiamate agli strati inferiori con lo strato 0 che è lo strato hardware (poco prestante)
- MicroKernel: solo i servizi critici sono affidati al kernel (gestione CPU e memoria, comunicazione tra processi) -> tutti gli altri servizi sono considerati applicazioni utente (la comunicazione tra essi però è comunque gestita dal kernel)
- Kernel modulare: funzionalità del kernel aggiunte dinamicamente durante l'avvio o l'esecuzione per mezzo di moduli

#### Servizi offerti da un sistema operativo
- Interfaccia utente (grafica, touch screen, CLI)
- Esecuzione dei programmi
- File system
- Comunicazione tra processi (in locale o in macchine differenti), attraverso memoria condivisa o scambio di messaggi (attraverso protocolli specifici)
- Rilevamento ed elaborazione (specifica) degli errori
- Allocazione e gestione delle risorse -> logging (registrazione delle risorse utilizzate)
- Protezione (da errori) e sicurezza (da attacchi)
### Interrupt
**Definizione**: Segnale elettrico che notifica alla CPU degli eventi
**Tipi di interrupt**:
- *exception* (o *trap*): segnala qualche tipo di errore non gestibile dalla CPU
- *system call*: chiamata di sistema, passa il controllo dal processo al kernel
- *hardware* (come un'interruzione I/O)
La gestione di un interrupt funziona similmente a una CALL del linguaggio assembly:
1. Chiamata a una routine intermedia
2. Il sistema operativo accede al vettore di gestione di Interrupt
3. Il sistema operativo esegue la routine specifica per quell'interrupt

#### Chiamate di Sistema
Una chiamata di sistema è un'interfaccia tra gli utenti e i servizi offerti dal sistema operativo
Le chiamate di sistema hanno un solo codice univoco nella tabella dei servizi degli interrupt, l'effettivo codice univoco per system call deve essere inserito nel registro AX