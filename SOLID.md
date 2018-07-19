# S
***
### Single responsibility principle (Zasada jednej odpowiedzialności)
> * Klasa powinna mieć tylko jedną odpowiedzialność
> * Nigdy nie powinno być więcej niż jednego powodu do modyfikacji klasy

**Sposoby łamania zasady**
> * Możemy rozważyć moduł, który generuje i drukuje raport. Odpowiada on za dwa procesy, a tym samym mogą wystąpić dwa powody do jego modyfikacji. Po pierwsze, może zmienić się treść generowanego raportu, po drugie – format, w jakim jest on drukowany. Zasada pojedynczej odpowiedzialności mówi, że oba te procesy powinny być niezależne i zaimplementowane w postaci dwóch oddzielnych klas lub modułów, które komunikują się ze sobą za pomocą publicznych interfejsów.
> * --



# O
***
### Open/Close principle (Zasada otwarte-zamknięte)
> * Klasy (encje) otwarte na rozszerzenia i zamknięte na modyfikacje
> * Oznacza to, że można zmieniać zachowanie takiego elementu bez zmiany jest kodu źródłowego
> * Wymaga myslenia perspyktywistycznego
> * Ogólnie chodzi o to, że kod logiczny, który już napisaliśmy nie powinien mieć w przyszłości potrzeby modyfikacji
> * Plus powinien być zrobiony tak, że jak np dodamy nowy typ użytkownika, to, żeby program sobie z tym poradził

**Sposoby łamania zasady**
> * Mamy blok if/else i jakiegoś enuma. W zależności od wartości enuma blok if/else robi inne rzeczy. Dodajemy nową wartość do enuma i musimy modyfikowac blok if/else



# L
***
### Liskov substitution principle (Zasada podstawienia Liskov)
> * Funkcje które używają wskaźników lub referencji do klas bazowych, muszą być w stanie używać również obiektów klas dziedziczących po klasach bazowych, bez dokładnej znajomości tych obiektów
> * Czyli jak funkcja/metoda przyjmuje klasę bazową, to powinna również obsługiwać bez problemu klasy z niej dziedziczące

**Sposoby łamania zasady**
> * Dziedziczymy kwadratem po prostokącie. Mamy funkcję zmień szerokość przyjmującą prostokąt. Jeżeli podstawimy tam kwadrat, to nam się rozjedzie, bo zmienimy szerokość, a wysokość zostanie taka sama



# I
***
### Interface segregation principle (Zasada segregacji interfejsów)
> * Wiele dedykowanych interfejsów jest lepszych niż jeden ogólny

**Sposoby łamania zasady**
> * Ciężko określić, bo jest on dosyć ogólna, ale jeżeli mamy jakiś interfejs, który moglibyśmy rozbić na dwa, a tego nie zrobiliśmy, to łamiemy zasadę. Szybki przykład z głowy to interfejs DoWithCar posiadający metody Jedz(), Tankuj(). Powinien być rozibty na IJedziable() i ITankujable()



# D
***
### Dependency inversion principle
> * Wysokopoziomowe moduły nie powinny zależeć od modułów niskopoziomowych - zależności między nimi powinny wynikać z abstrakcji.
> * Mówi ona, że obiekty powinny być zależne od abstrakcji a nie od konkretnej klas
> * A po ludzku, w żadnej definicji funkcji i w żadnej deklaracji zmiennej nie powinniśmy używać nazwy klasy
> * Co to daje? Ano daje to możliwość podmieniania poszczególnych elementów programu. Powyższy przykład nie jest zależny już od klasy Person a od interfejsu IPerson. To jaki obiekt będziemy validować, nas zupełnie nie obchodzi. Ważne, żeby implementował nasz interfejs
> * powyższe podejście pozwala na łatwe wyciągnięcie jakiejś klasy do osobnej biblioteki i użycie jej w innym projekcie