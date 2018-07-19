## Programowanie obiektowe
> paradygmat programowania, w którym programy definiuje się za pomocą obiektów – elementów łączących stan (czyli dane, 
> nazywane najczęściej polami) i zachowanie (czyli procedury, tu: metody). Obiektowy program komputerowy wyrażony jest jako 
> zbiór takich obiektów, komunikujących się pomiędzy sobą w celu wykonywania zadań.

> Największym atutem programowania, projektowania oraz analizy obiektowej jest zgodność takiego podejścia z rzeczywistością > mózg ludzki jest w naturalny sposób najlepiej przystosowany do takiego podejścia przy przetwarzaniu informacji.

# Cztery filary programowania obiektowego
***
## Abstrakcja
> każdy model w systemie to taki abstrakcyjny wykonawca. Jak masz jakąś metodę i ją wywołujesz, to nie wiesz jak ona działa w środku. Generalnie abstrakcja rozwiązuje Twoje problemy na poziomie designu. Czyli tak jak interfejs/klasa abstrakcyjna. Abstrakcja ukrywa niepotrzebne dane, a podaje wymagane. Skupia się na tym co obiekt robi, a nie jak to robi. To tak jakbyś patrzył na telefon. Bardziej obchodzą Cię jego właściwości zewnętrzne, a nie to jaka jest tam płyta główna i jak połączone są poszczególne podzespoły.

## Enkapsulacja/Hermetyzacja/Kapsułkowanie
***
> Ukrywanie implementacji. Rozwiązuje problem na poziomie implementacji, czyli ukrywa różne rzeczy wewnątrz. Zabezpiecza dane przed dostępem z zewnątrz. Ukrywa jak obiekt działa, czyliu ukrywa tak jakby mechaniznm (bebechy) obiektu. Porównuując do telefonu, to obudowa to taka trochę hermetyzacja.

## Polimorfizm
***
**Statyczny** - odbywa się na poziomie kompilacji. Nie mamy na niego wpływu w trakcie działania programu
> * **przeciążanie metod** (w jednej klasie metody o tej samej nazwie. Różnią się liczbą/rodzajem argumentów, Nie można przeciążyć metod, które różnią się tylko zwracanym typem). 
> * **Przeciążanie operatorów** - pozwala na zmianę działanie wbudowanych operatorów. Używamy słówka kluczowego **operator++, a bezpośrednio ponim operator, który chcemy przeciążyć. Przykładowa metoda przeciążająca operator wygląda tak: public static Pudelko operator+(Pudelko a, Pudelko b). Przeciążany operator ma zwracany typ oraz listę parametrów.

> Operatory przeciążalne i nieprzeciążalne
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/UploadFile/prvn_131971/overloading-in-C-Sharp/Images/table5.7.gif)

**Dynamiczny** - Odbywa się w trakcie działania programu. Polega na różnym zachowaniu tych samych metod polimorficznych (o tych samych deklaracjach) w klasach będących w relacji dziedziczenia
> * metodami polimorficznymi są metody abstrakcyjne i metody statyczne
> * pozwala na znaczne skrócenie i uproszczenie kodu programu
> * metody polimorficzne są przesłaniane
> * **Interfejs polimorficzny** - „umowa”, mówiąca jakie metody polimorficzne muszą implementować klasy pochodne. Dzięki temu grupa klas posiada jeden interfejs polimorficzny ale wiele tych samych metod o różnych zachowaniach (wielopostaciowość metod polimorficznych)
> * **interfejs polimorficzny** - zbiór metod polimorficznych (wirtualnych i abstrakcyjnych) występujących w klasie bazowej, których implementacją obarczamy klasy pochodne.
> * możemy przesłonić funkcję niepolimorficzną ale wtedy kompilator informuje, że przesłoniliśmy metodę niepolimorficzną i czy na pewno jest to przez nas działanie celowe. Kod się kompiluje. Jednak jak chcemy pozbyć się ostrzeżenia, to dopisujemy **new** przed nazwą klasy i ostrzeżenie znika.
> * Jak przesłaniamy metodę przy pomocy override, to zawsze brana jest implementacja ta, którą posiada typ obiektu na którym wywołujemy, czyli w skrócie różne implementacje w zależności od typu klasy obiektu. W przypadku przesłaniania metod nie polimorficznych, czyli bez użycia virtual lub abstract

## Dziedziczenie
***
> klasa dziedzicząca and. **subclass** lub **derived class**
> * klasa przejmuje metody o właściwości klasy bazowe. Chyba, że klasa bazowa posiada modyfikatory dostępu, które tego zabraniają.