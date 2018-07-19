## KISS
***
> KEEP IT SIMPLE STUPID

> **Opis**
> * nasz kod powinien być tworzony i utrzymany w taki sposób aby był dla wszystkich jak najbardziej zrozumiały i jasny
> * nasz kod powinien być jak najprostszy w zapisie, bez skomplikowanych udziwnień
> * chodzi tutaj nie tylko o sam sposób tworzenia jak i zapisu kodu ale również o nazewnictwo naszych klas, metod, zmiennych oraz obiektów
> * Wszystko powinno być zapisywane w taki sposób aby nazwa zmiennej, obiektu, metody czy klasy broniła się sama i mówiła jakie jest jej przeznaczenie lub zastosowanie

## DRY
***
> DONT REPEAT YOURSELF

> **Opis**
> * Chodzi o to, abyśmy tworzyli kod, który pozwala uniknąć niepotrzebnych powtórzeń w kodzie, kodu, który robi to samo i się powtarza
> * Generalnie gdy na przykład posiadamy metody, które dodają nasze obiekty do bazy danych to metody dodające ten obiekt powinny znajdować się w jednej, odpowiednio scentralizowanej i przygotowanej do tego klasie. Może to być repozytorium CRUDa czy jakiś service. Ale generalnie nie ma sensu deklarować wielokrotnie metod dodających coś do bazy danych w wielu miejscach oddzielnie

## YAGNI
***
> YOU AIN’T GONA NEED IT

> **Opis**
> * w naszym programie powinniśmy umieszczać najistotniejsze funkcjonalności, które w danej chwili będą nam potrzebne
> * nie pisz kodu, który w danym momencie się nam nie przyda
> * piszmy w danej chwili tylko to co będzie nam potrzebne
> * jeśli nie mamy pewności, że dana metoda będzie nam potrzebna to jej nie definiujmy

## YAGNI
***
> YOU AIN’T GONA NEED IT

> **Opis**
> * Powinniśmy mówić naszym obiektom jakie są ich obowiązki (zadania do wykonania) a nie pytać w jakim są stanie

## SCA
***
> SEPARATION OF CONCERNS

> **Opis**
> * Żadna klasa naszego programu nie powinna dzielić odpowiedzialności z innymi klasami w naszym programie
> * Chodzi o to, aby każda klasa miała oddzielne zmartwienia i nie musiała martwić się o zadania klas pobocznych
> * Wszystkie klasy powinny być zaś rozłączne i osobliwe