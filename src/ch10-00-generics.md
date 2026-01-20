# Typy generyczne, cechy i czasy życia

Każdy język programowania ma narzędzia do efektywnego radzenia sobie z duplikacją
koncepcji. W Rust jednym z takich narzędzi są _generyki_: abstrakcyjne zastępniki dla
konkretnych typów lub innych właściwości. Możemy wyrazić zachowanie generyków lub
jak odnoszą się do innych generyków bez wiedzy, co będzie na ich miejscu
podczas kompilacji i uruchamiania kodu.

Funkcje mogą przyjmować parametry pewnego typu generycznego, zamiast konkretnego typu
jak `i32` lub `String`, w taki sam sposób, w jaki przyjmują parametry z nieznanymi
wartościami, aby uruchomić ten sam kod na wielu konkretnych wartościach. W rzeczywistości już
używaliśmy generyków w Rozdziale 6 z `Option<T>`, w Rozdziale 8 z `Vec<T>` i
`HashMap<K, V>` oraz w Rozdziale 9 z `Result<T, E>`. W tym rozdziale
zbadasz, jak definiować własne typy, funkcje i metody z generykami!

Najpierw przejrzymy, jak wyodrębnić funkcję, aby zmniejszyć duplikację kodu.
Następnie użyjemy tej samej techniki, aby stworzyć funkcję generyczną z dwóch funkcji, które
różnią się tylko typami swoich parametrów. Wyjaśnimy również, jak używać
typów generycznych w definicjach struktur i enumów.

Następnie nauczysz się, jak używać cech do definiowania zachowania w sposób generyczny. Możesz
łączyć cechy z typami generycznymi, aby ograniczyć typ generyczny do akceptowania
tylko tych typów, które mają określone zachowanie, w przeciwieństwie do dowolnego typu.

Na koniec omówimy _czasy życia_: odmianę generyków, która daje
kompilatorowi informacje o tym, jak referencje odnoszą się do siebie nawzajem. Czasy życia pozwalają
nam dać kompilatorowi wystarczające informacje o pożyczonych wartościach, aby mógł
zapewnić, że referencje będą poprawne w większej liczbie sytuacji, niż mógłby bez
naszej pomocy.

## Usuwanie duplikacji przez wyodrębnienie funkcji

Generyki pozwalają nam zastąpić konkretne typy symbolem zastępczym, który reprezentuje
wiele typów, aby usunąć duplikację kodu. Przed zanurzeniem się w składnię generyków
najpierw przyjrzyjmy się, jak usunąć duplikację w sposób, który nie obejmuje
typów generycznych, przez wyodrębnienie funkcji, która zastępuje konkretne wartości
symbolem zastępczym reprezentującym wiele wartości. Następnie zastosujemy tę samą
technikę, aby wyodrębnić funkcję generyczną! Patrząc na to, jak rozpoznać
zduplikowany kod, który możesz wyodrębnić do funkcji, zaczniesz rozpoznawać
zduplikowany kod, który może używać generyków.

Zaczniemy od krótkiego programu w Listingu 10-1, który znajduje największą
liczbę na liście.

<Listing number="10-1" file-name="src/main.rs" caption="Znajdowanie największej liczby na liście liczb">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

Przechowujemy listę liczb całkowitych w zmiennej `number_list` i umieszczamy referencję
do pierwszej liczby na liście w zmiennej o nazwie `largest`. Następnie iterujemy
przez wszystkie liczby na liście, a jeśli bieżąca liczba jest większa niż
liczba przechowywana w `largest`, zastępujemy referencję w tej zmiennej.
Jednak jeśli bieżąca liczba jest mniejsza lub równa największej liczbie widzianej
do tej pory, zmienna się nie zmienia, a kod przechodzi do następnej liczby
na liście. Po rozważeniu wszystkich liczb na liście `largest` powinien
odnosić się do największej liczby, która w tym przypadku wynosi 100.

Otrzymaliśmy teraz zadanie znalezienia największej liczby na dwóch różnych listach
liczb. Aby to zrobić, możemy zduplikować kod z Listingu 10-1 i użyć
tej samej logiki w dwóch różnych miejscach w programie, jak pokazano w Listingu 10-2.

<Listing number="10-2" file-name="src/main.rs" caption="Kod do znajdowania największej liczby na *dwóch* listach liczb">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Chociaż ten kod działa, duplikowanie kodu jest żmudne i podatne na błędy. Musimy również
pamiętać o aktualizacji kodu w wielu miejscach, gdy chcemy go zmienić.

Aby wyeliminować tę duplikację, stworzymy abstrakcję przez zdefiniowanie
funkcji, która operuje na dowolnej liście liczb całkowitych przekazanej jako parametr. To
rozwiązanie sprawia, że nasz kod jest jaśniejszy i pozwala nam wyrazić koncepcję znajdowania
największej liczby na liście abstrakcyjnie.

W Listingu 10-3 wyodrębniamy kod, który znajduje największą liczbę, do
funkcji o nazwie `largest`. Następnie wywołujemy funkcję, aby znaleźć największą liczbę
na dwóch listach z Listingu 10-2. Moglibyśmy również użyć funkcji na dowolnej innej
liście wartości `i32`, którą możemy mieć w przyszłości.

<Listing number="10-3" file-name="src/main.rs" caption="Abstrakcyjny kod do znajdowania największej liczby na dwóch listach">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

Funkcja `largest` ma parametr o nazwie `list`, który reprezentuje dowolny
konkretny wycinek wartości `i32`, który możemy przekazać do funkcji. W rezultacie,
gdy wywołujemy funkcję, kod działa na konkretnych wartościach, które przekazujemy.

Podsumowując, oto kroki, które podjęliśmy, aby zmienić kod z Listingu 10-2 na
Listing 10-3:

1. Zidentyfikuj zduplikowany kod.
1. Wyodrębnij zduplikowany kod do ciała funkcji i określ
   wejścia i wartości zwracane tego kodu w sygnaturze funkcji.
1. Zaktualizuj dwie instancje zduplikowanego kodu, aby zamiast tego wywoływały funkcję.

Następnie użyjemy tych samych kroków z generykami, aby zmniejszyć duplikację kodu. W
taki sam sposób, w jaki ciało funkcji może operować na abstrakcyjnej `list` zamiast
konkretnych wartości, generyki pozwalają kodowi operować na abstrakcyjnych typach.

Na przykład, powiedzmy, że mamy dwie funkcje: jedną, która znajduje największy element w
wycinku wartości `i32`, i jedną, która znajduje największy element w wycinku wartości `char`.
Jak wyeliminowalibyśmy tę duplikację? Przekonajmy się!
