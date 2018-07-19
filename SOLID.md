# S
***
### Single responsibility principle (Zasada jednej odpowiedzialności)
> Klasa powinna mieć tylko jedną odpowiedzialność
> Nigdy nie powinno być więcej niż jednego powodu do modyfikacji klasy

**Sposoby łamania zasady**
> * Możemy rozważyć moduł, który generuje i drukuje raport. Odpowiada on za dwa procesy, a tym samym mogą wystąpić dwa powody do jego modyfikacji. Po pierwsze, może zmienić się treść generowanego raportu, po drugie – format, w jakim jest on drukowany. Zasada pojedynczej odpowiedzialności mówi, że oba te procesy powinny być niezależne i zaimplementowane w postaci dwóch oddzielnych klas lub modułów, które komunikują się ze sobą za pomocą publicznych interfejsów.
> * --

#