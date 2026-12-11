Lezione 29/10

Meccanismi avanzati
 - Static Nested Classes <- mappato su classi normali
 - Inner Classes <- mappato su classi Static Nested 
 - Local Classes <- mappato su classi Inner
 - Anonymous Classes <- mappato su classi Local
 - Lambda
 - Enumarations <- mappato su una classe progettata apposta

-- (Static) Nested Classes --

class Outer {
	static class Inner {
		...
	}
	...
}

Situazioni in cui è utile gestire un problema con diverse classi
senza atomizzare le diverse classi in più file sorgenti

Outer è detta God Class

-- Inner Classes (Instance) --

class Outer {
	class Inner {
		...
	}
	...
}

Stesse situazioni delle classi innestate statiche
Ma ha il riferimento all'oggetto (Outer.this.)

-- Local Classes --

-- Anonymous Classes --

class Outer {
	Inner methodName() {
		return new Inner() {
			...
		};
}

es.
Collections.sort(Collection, Comparator)
invece di creare un nuovo comparator potremmo fare
Collections.sort(Collection, new Comparator() {
	compare();
})

riduce sempre di più la verbosità del linguaggio Java

Lezione 19/11

Implementazione di default delle interfacce (non solo più contratti) -> utile per le lambda
### Buone abitudini
Design for change: pensare all'implementazione del progetto in modo che non sia rigido e quindi pronto a un possibile cambiamento (molti pattern sono usati per questo)
final in ogni posto
implementare toString() a ogni classe
controllo delle variabile (tirare eccezioni ovunque)
creare metodi invece di copia-incolla (DRY)
No magic numbers
Usare metodi statici per creare gli oggetti invece di *new*


Guarda slide ricette per lista delle buone abitudini