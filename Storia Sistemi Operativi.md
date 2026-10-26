### Storia dei Sistemi Operativi
#### Generazione 0 e 1 di elaboratori (XIX secolo, 1944-1955)
- Generazione 0: macchina analitica di Babbage, ancora nessun sistema operativo
- Generazione 1: macchine a valvole, ancora nessun sistema operativo
#### Generazione 2 di elaboratori (1955-1965)
Primi transistor, ancora si usano batch
Viene definito un job, ovvero un programma la cui esecuzione veniva richiesta dall'utente (un predecessore di quello che ora chiamiamo processo)
Vengono utilizzati i *monitor residenti* (ovvero dei rudimentali sistemi operativi):
1. Il controllo era inizialmente del monitor
2. Il monitor cedeva il controllo al job corrente
3. Il controllo torna al monitor quando il job termina
Quindi il monitor riusciva a eseguire una sequenza di job
**Difetti dei monitor**:
- Il processore rimaneva inutilizzato durante le operazione di lettura e scrittura e durante il caricamento dei job
- Anche molta memoria restava inutilizzata
**Miglioramenti**:
- Caricamento di numerosi job su nastro (off-line)
- Elaborazione (output su nastro)
- Stampa dell'output su nastro (off-line)
![[Generazione_2.png]]
#### Generazione 3 di elaboratori (1965-1980)
Primi circuiti integrati, iniziano a esserci le prima interfacce, vengono adottati i primi linguaggi di alto livello (soprattutto il C) e di shell scripting e quindi anche i primi compilatori
L'accesso dei computer è attraverso terminale, iniziano a esserci anche i primi editor testuali e grafici

Iniziano a esserci i primi sistemi operativi che sfruttano le tecniche di multiprogrammazione e time sharing
**Multiprogrammazione**: passare il controllo a un altro job quando quello corrente è impegnato in periodi di I/O -> viene implementato il primo *scheduler* di processi (o di job in questo caso)
**Time Sharing**: l'esecuzione della CPU viene suddivisa in quanti di tempo, a ogni job viene concesso un quanto per volta e alla fine del quanto il job viene interrotto per lasciare il controllo a un altro job, i context switch avvengono così frequentemente che più utenti possono interagire con i programmi in esecuzione -> scheduler time sliced
Grazie al time sharing gli utenti potrebbero eseguire un tanti programmi, cosa che rende necessaria la gestione di memoria virtuale, e siccome potrebbero esserci diversi utenti il sistema operativo deve anche implementare meccanismi di protezione (del file system, della memoria, ...)

Nasce il sistema operativo UNIX, padre dello standard POSIX (adottato da BSD, Linux, MacOS)
#### Generazione 4 di elaboratori (1980-)
Dei grandi computer per piccoli sviluppatori