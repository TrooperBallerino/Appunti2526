# Fondamenti Avanzati

### Principi
- **KISS** : Keep It Simple Stupid
- **DRY** : Don't Repeat Yourself
- **OCP** : Open Closed Principle (open to extension, closed to modification) -> dichiarare sempre il tipo più generico possibile
- **SRP** : Single Responsability Principle

*Tag Interface* : interfaccia etichetta, non ha metodi ma è utile per capire alcune informazione sull'oggetto (es. Serializable)
## Forme di Dipendenza tra Classi
- *Uso* : Utilizzo nei suoi metodi
- *Composizione* : Oggetti come campi (si evolve poi in classi innestate e simili)
- *Specializzazione* : Ereditarietà
### Ereditarietà (in java)
Utile per rispettare il principio DRY
Massimo un genitore => si ricorre a interfacce e composizione
*keyword final* su un metodo lo rende non overridabile
*keyword final* su una classe la rende non estendibile 
Tutte le classi derivano direttamente o indirettamente dalla classe *Object*
*keyword instanceof* serve a capire se un oggetto è l'istanza di una certa classe (vale anche per le classi estese), però si cerca di non usarla
##### Visibilità dei Metodi
*keyword protected* rende visibile un campo o un metodo solo a chi eredita => tipicamente i campi sono sempre lasciati private
La visibilità dei metodi ereditati può solo essere resa più amplia
Estendendo una classe si possono solo aggiungere funzionalità
## Design Patterns
### Iterator
![[iterator_image.png]]
Interfaccia che astrae l'estrazione di dati da una sorgente
Le *collection* di java si basano su questo pattern (implementano tutte *iterable*)

### Strategy
Costruiamo un'interfaccia che  colleziona metodi generici e dopo sono le classi che la implementano che ne specificano la strategia (es. Comparator)
Molto spesso hanno un solo metodo, cosicché siano implementabile attraverso una lambda.
### Observer
???
### Template Method
Una classe astratta con due metodi:
- Metodo astratto
- Metodo non astratto che utilizza il metodo astratto
### Static Factory
In una classe, i costruttori sono privati, ma ci sono metodi statici legati alla creazione
### Method Factory e Abstract Factory
La creazione di un oggetto e il suo utilizzo vengono concettualmente separate
## Architectural Pattern
### Pattern Architetturale MVC
**MVC** : Model View Controller
Essendo un pattern, bisogna solo ispirarsi per l'effettiva architettura
Utile per ridurre le dipendenze
- **Model** : Modello del dominio applicativo (puro OOP)
- **Controller** : gestisce il coordinamento del model e della view
- **View** : gestisce le interazioni dell'utente (*input* e *output*) (la libreria grafica dev'essere considerata in questo campo)
Le dipendenze devono essere basate sulle interfacce (possibilmente con pochi metodi), siccome cambiano raramente
Quindi dobbiamo implementare le 3 componenti dell'MVC prima come interfacce (*ViewInterface*, *ViewObserver*, *ModelInterface*)