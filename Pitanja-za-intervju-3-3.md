- SOLID 
Opisuje pet dizajn principa koji teze da ucine dizajn softvera razumljivijim, fleksibilnijim i laksim za odrzavanje. 1.Single responsibility - klasa treba da sluzi samo za jednu stvar, 2.Open/Closed - otvoreno za razvoj, zatvoreno za modifikaciju, 3.Liskov substition - objekti trebaju biti zamenljivi sa njihovim podtipovima a da program i dalje ispravno funkcionise?, 4.Interface segregation - bolje vise specificnih interfejsa nego jedan opsti, 5.Dependency inversion - zavisnost od apstrakcija a ne od konkretnih stvari.

- DRY
Don't repeat yourself - princip po kome treba izbegavati ponavljanje paterna tokom pisanja softvera. To se postize apstrakcijom i normalizacijom podataka.

- KISS
Keep it simple, stupid - princip je izmislila americka mornarica (a ko bi drugi :)). Vecina sistema radi dobro ako su jednostavni a ne komplikovani. Izbegavati nepotrebnu slozenost.

- programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno programiranje, deklerativno programiranje)
PROCEDURALNO - blokovi naredbi i procedura koji se pozivaju i zatim izvrsavaju. Program je sled poziva i procedura i koda koji povezuje te pozive. OOP - koristi objekte kao osnovu. Zasniva se na tehnikama kao sto su nasledjivanje, modularnost, polimorfizam i enkapsulacija. FUNKCIONALNO - akcenat je na primeni funkcija a ne na stanjima i promenljivim podacima. Program je niz matematickih funkcija. DEKLARATIVNO - program opisuje zeljene rezultate a ne komande ili korake kojima se ti rezultati ostvaruju. Suprotno od imperativnog programiranja.


- abstract class vs interface
Moze se implementirati vise interfejsa istovremeno ali naslediti samo jedna klasa.
Apstraktnoj klasi je dozvoljeno da sadrzi neapstraktne metode, konstruktore, instantne initializere? i instancne varijable i clanove koji nisu public.
Apstraktne klase mogu biti nesto brze.

- virtual method

A virtual method is a declared class method that allows overriding by a method with the same derived class signature. Virtual methods are tools used to implement the polymorphism feature of an object-oriented language, such as C#. When a virtual object instance method is invoked, the method to be called is determined based on the object's runtime type, which is usually that of the most derived class.
- static method vs instance method

- method overload vs override
Overload - mogucnost kreiranja vise metoda istog imena ali sa razlicitim primenama.
Override - mogucnost da subklasa prosledi metod koji je dodeljen natklasi.

- design patterns (singleton, factory, decorator)
- Sta je to unit testing?
- Sta je to Continuous Integration / Continuous Delivery? Kako se unit testing uklapa u CI/CD?