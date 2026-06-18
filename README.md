# Zadania z Javy: interfejsy funkcyjne, klasy zagnieżdżone i rekordy

Cztery małe aplikacje konsolowe (Java 17+). Każde zadanie jest w osobnym folderze
i uruchamia się niezależnie:

```
cd zadanie1-walidacja
javac *.java
java Main
```

## Zadanie 1 – Walidacja użytkownika

`UserForm` to **rekord** (proste, niezmienne dane). W zwartym konstruktorze sprawdzamy,
że email i hasło nie są puste. `UserValidator` trzyma listę reguł typu `Predicate<UserForm>`,
a każdą regułę dodajemy jako **lambdę**. Metoda `isValid` zwraca `true`, gdy wszystkie reguły
przejdą.

## Zadanie 2 – Kalkulator ceny usługi

`PriceStrategy` to własny **interfejs funkcyjny** (`@FunctionalInterface`, dokładnie jedna
metoda `calculate`). Dzięki temu trzy sposoby liczenia ceny (standardowa, z rabatem,
weekendowa) zapisujemy jako krótkie **lambdy**, a `PriceCalculator` dostaje wybraną strategię
jako parametr.

## Zadanie 3 – Zamówienie w sklepie

`OrderItem` to **statyczna klasa zagnieżdżona** w `Order`. Jest statyczna, bo pozycja nie
potrzebuje dostępu do konkretnego obiektu zamówienia – tworzymy ją przez
`new Order.OrderItem(...)`. `OrderSummary` to **rekord** z podsumowaniem zamówienia.

## Zadanie 4 – Konto biblioteczne

`FineCalculator` to **niestatyczna klasa wewnętrzna** – korzysta z pól konkretnego konta
(`borrowedBooks`, `lateDays`), więc musi być powiązana z instancją `LibraryAccount`. Dlatego
tworzymy ją składnią `account.new FineCalculator()`. `MessagePrinter` to interfejs funkcyjny
użyty jako **lambda** do wypisania komunikatu.
