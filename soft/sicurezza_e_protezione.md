# Sicurezza e protezione
## Introduzione
**Sicurezza**: problema generale, gestisce il sistema informatico, ma anche aspetti amministrativi, legali e finanziari
**Trust**: misura della fiducia sulla sicurezza di un sistema informatico (concetto "relativo": diversi gradi)
**Protezione**: insieme dei meccanismi utilizzati per proteggere il sistema informatico
### Obiettivi della sicurezza (CIA)
- **(Data) Confidentiality**: mantenere la segretezza/riservatezza dei dati
- **(Data) Integrity**: evitare che dati vengano alterati
- **(System) Availability**: garantire che il sistema continuerà a operare
### Attacchi a un sistema
- **Disclosure**: furto d'informazione (attacco alla *confidentiality*)
- **Alteration**: modifica di dati (attacco alla *integrity*)
- **Denial of service**: impedisce l'accesso a un servizio (attacco all'*availability*)
## Politiche e Meccanismi
**Security policy**: descrive (formalmente o informalmente) i requisiti di sicurezza del sistema
**Meccanismi**: implementano la security policy
(La componente che prende decisioni "politiche" può essere separata da quella che implementa i meccanismi, il che permetta maggiore flessibilità)
### La scelta di una politica di sicurezza
Dipende da:
- il tipo di attacchi e attaccanti attesi
- il valore delle informazioni contenute nel sistema
- i costi dovuti all'utilizzatore di una politica

## Crittografia
![[crypt1.png]]
### Tipi di segretezza
- **Security by obscurity**: la sicurezza si otterrebbe mantenendo segreti gli algoritmi (poco credibile)
- **Sicurezza basata su dati**: Si mantengono segrete le chiavi (spazi di chiavi molto grandi, brute force difficile), ma l'algoritmo può essere pubblico 
### Sistemi crittografici
- **Chiave simmetrica**: stessa chiave di crittazione e decrittazione (chiave segreta)
- **Chiave asimmetrica**: chiavi di crittazione e decrittazione diverse (chiave pubblica (una pubblica una no))
#### Crittografia simmetrica
**Vantaggi**
- Molto veloce e semplice (implementabile in hardware)
**Svantaggi**
- Distribuzione delle chiavi molto difficile per mantenere la segretezza

## Attacchi
L'obiettivo di un attacco è acquisire il controllo (totale o in parte) della macchina
Ci sono due macro-categorie di attacchi:
- **Attacco interno**
- **Attacco esterno**
#### Elementi coinvolti nella protezione
- **Hardware**
- **Sistema operativo**, che fornisce i meccanismi di autenticazione e di autorizzazione
- **Librerie e tool di sistema**, spesso eseguito come superutente
- **Applicazioni**, possono fornire una base per un attacco
- **Utente** (l'anello più debole)
#### Escalation di un attacco
![[security1.png]]
### Vulnerabilità del software
#### Errori di programmazione
- Violazione dei limiti (**buffer overflow**): Fornire al programma dati di dimensioni superiori a quelle previste
**Rischi**: Segmentation fault, l'attaccante prende il controllo della macchina
- errori tempo-controllo/tempo-utilizzo (**TOCTOU**)
#### Codice maligno
- cavalli di troia (*trojan*) : all'apparenza hanno un funzionamento innocuo, ma in realtà segnalano informazioni private al creatore o corrompono dei file (es. spyware, login spoofing, ...)
- bombe logiche, scattano al verificarsi di una certa condizione (es. un dipendente scompare dai database dei salari)
- backdoor, una porta viene lasciata aperta in un software cosicché si possano aggirare la protezione del sistema
- virus e worn, si riproducono autonomamente


