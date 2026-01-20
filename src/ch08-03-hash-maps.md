## Przechowywanie kluczy z powiązanymi wartościami w mapach haszujących

Ostatnią z naszych powszechnych kolekcji jest mapa haszująca. Typ `HashMap<K, V>`
przechowuje mapowanie kluczy typu `K` do wartości typu `V` używając _funkcji
haszującej_, która określa, jak umieszcza te klucze i wartości w pamięci.
Wiele języków programowania wspiera ten rodzaj struktury danych, ale często
używają innej nazwy, takiej jak _hash_, _map_, _object_, _hash table_,
_dictionary_ lub _associative array_, żeby wymienić tylko kilka.

Mapy haszujące są użyteczne, gdy chcesz wyszukać dane nie przez użycie indeksu, jak
możesz z wektorami, ale przez użycie klucza, który może być dowolnego typu. Na przykład
w grze możesz śledzić wynik każdej drużyny w mapie haszującej, w której
każdy klucz to nazwa drużyny, a wartości to wynik każdej drużyny. Mając nazwę
drużyny, możesz pobrać jej wynik.

Omówimy podstawowe API map haszujących w tej sekcji, ale wiele więcej dobroci
kryje się w funkcjach zdefiniowanych na `HashMap<K, V>` przez bibliotekę standardową.
Jak zawsze, sprawdź dokumentację biblioteki standardowej po więcej informacji.

### Tworzenie nowej mapy haszującej

Jednym ze sposobów utworzenia pustej mapy haszującej jest użycie `new` i dodanie elementów za pomocą
`insert`. W Listingu 8-20 śledzimy wyniki dwóch drużyn, których
nazwy to _Blue_ i _Yellow_. Drużyna Blue zaczyna z 10 punktami, a
drużyna Yellow zaczyna z 50.

<Listing number="8-20" caption="Tworzenie nowej mapy haszującej i wstawianie niektórych kluczy i wartości">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

Zauważ, że musimy najpierw użyć `use` dla `HashMap` z części kolekcji
biblioteki standardowej. Z naszych trzech powszechnych kolekcji ta jest najmniej
często używana, więc nie jest uwzględniona w funkcjach wprowadzonych do zakresu
automatycznie w preludium. Mapy haszujące mają również mniejsze wsparcie z
biblioteki standardowej; nie ma wbudowanego makra do ich konstruowania, na przykład.

Tak jak wektory, mapy haszujące przechowują swoje dane na stercie. Ta `HashMap` ma
klucze typu `String` i wartości typu `i32`. Jak wektory, mapy haszujące są
homogeniczne: Wszystkie klucze muszą mieć ten sam typ, a wszystkie wartości
muszą mieć ten sam typ.

### Dostęp do wartości w mapie haszującej

Możemy uzyskać wartość z mapy haszującej przez podanie jej klucza do metody `get`,
jak pokazano w Listingu 8-21.

<Listing number="8-21" caption="Dostęp do wyniku drużyny Blue przechowywanego w mapie haszującej">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

Tutaj `score` będzie miał wartość powiązaną z drużyną Blue, a
wynik będzie `10`. Metoda `get` zwraca `Option<&V>`; jeśli nie ma
wartości dla tego klucza w mapie haszującej, `get` zwróci `None`. Ten program
obsługuje `Option` przez wywołanie `copied`, aby uzyskać `Option<i32>` zamiast
`Option<&i32>`, a następnie `unwrap_or`, aby ustawić `score` na zero, jeśli `scores` nie
ma wpisu dla klucza.

Możemy iterować po każdej parze klucz-wartość w mapie haszującej w podobny sposób, jak
robimy z wektorami, używając pętli `for`:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

Ten kod wypisze każdą parę w arbitralnej kolejności:

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### Zarządzanie własnością w mapach haszujących

Dla typów, które implementują trait `Copy`, jak `i32`, wartości są kopiowane
do mapy haszującej. Dla posiadanych wartości, jak `String`, wartości zostaną przeniesione, a
mapa haszująca będzie właścicielem tych wartości, jak pokazano w Listingu 8-22.

<Listing number="8-22" caption="Pokazywanie, że klucze i wartości są własnością mapy haszującej po ich wstawieniu">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

Nie możemy użyć zmiennych `field_name` i `field_value` po tym, jak
zostały przeniesione do mapy haszującej za pomocą wywołania `insert`.

Jeśli wstawimy referencje do wartości do mapy haszującej, wartości nie zostaną przeniesione
do mapy haszującej. Wartości, na które wskazują referencje, muszą być poprawne przez co
najmniej tak długo, jak długo mapa haszująca jest poprawna. Będziemy rozmawiać więcej o tych kwestiach w
["Walidacja referencji za pomocą
czasów życia"][validating-references-with-lifetimes]<!-- ignore --> w Rozdziale 10.

### Aktualizowanie mapy haszującej

Chociaż liczba par klucz-wartość może rosnąć, każdy unikalny klucz może
mieć tylko jedną wartość powiązaną z nim w danym czasie (ale nie odwrotnie: Na
przykład zarówno drużyna Blue, jak i drużyna Yellow mogłyby mieć wartość `10`
przechowywaną w mapie haszującej `scores`).

Gdy chcesz zmienić dane w mapie haszującej, musisz zdecydować, jak
obsłużyć przypadek, gdy klucz ma już przypisaną wartość. Możesz zastąpić
starą wartość nową wartością, całkowicie ignorując starą wartość. Możesz
zachować starą wartość i zignorować nową wartość, dodając nową wartość tylko wtedy, gdy
klucz _nie_ ma już wartości. Lub możesz połączyć starą wartość i
nową wartość. Przyjrzyjmy się, jak zrobić każdą z tych rzeczy!

#### Nadpisywanie wartości

Jeśli wstawimy klucz i wartość do mapy haszującej, a następnie wstawimy ten sam klucz
z inną wartością, wartość powiązana z tym kluczem zostanie zastąpiona.
Mimo że kod w Listingu 8-23 wywołuje `insert` dwa razy, mapa haszująca będzie
zawierać tylko jedną parę klucz-wartość, ponieważ wstawiamy wartość dla klucza
drużyny Blue oba razy.

<Listing number="8-23" caption="Zastępowanie wartości przechowywanej z konkretnym kluczem">
```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

Ten kod wypisze `{"Blue": 25}`. Oryginalna wartość `10` została
nadpisana.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Dodawanie klucza i wartości tylko wtedy, gdy klucz nie jest obecny

Powszechne jest sprawdzenie, czy konkretny klucz już istnieje w mapie haszującej
z wartością, a następnie podjęcie następujących działań: Jeśli klucz istnieje w
mapie haszującej, istniejąca wartość powinna pozostać taka, jaka jest; jeśli klucz
nie istnieje, wstaw go i wartość dla niego.

Mapy haszujące mają specjalne API dla tego o nazwie `entry`, które przyjmuje klucz, który
chcesz sprawdzić, jako parametr. Wartość zwracana metody `entry` to enum
o nazwie `Entry`, który reprezentuje wartość, która może lub nie może istnieć. Powiedzmy,
że chcemy sprawdzić, czy klucz dla drużyny Yellow ma powiązaną
wartość. Jeśli nie, chcemy wstawić wartość `50`, i to samo dla
drużyny Blue. Używając API `entry`, kod wygląda jak Listing 8-24.

<Listing number="8-24" caption="Używanie metody `entry`, aby wstawić tylko wtedy, gdy klucz nie ma już wartości">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

Metoda `or_insert` na `Entry` jest zdefiniowana, aby zwrócić mutowalną referencję do
wartości dla odpowiedniego klucza `Entry`, jeśli ten klucz istnieje, a jeśli nie,
wstawia parametr jako nową wartość dla tego klucza i zwraca mutowalną
referencję do nowej wartości. Ta technika jest znacznie czystsza niż pisanie
logiki samodzielnie i dodatkowo lepiej współpracuje ze sprawdzaczem wypożyczeń.

Uruchomienie kodu w Listingu 8-24 wypisze `{"Yellow": 50, "Blue": 10}`.
Pierwsze wywołanie `entry` wstawi klucz dla drużyny Yellow z wartością
`50`, ponieważ drużyna Yellow nie ma jeszcze wartości. Drugie wywołanie
`entry` nie zmieni mapy haszującej, ponieważ drużyna Blue ma już
wartość `10`.

#### Aktualizowanie wartości na podstawie starej wartości

Innym powszechnym przypadkiem użycia map haszujących jest wyszukanie wartości klucza, a następnie
zaktualizowanie jej na podstawie starej wartości. Na przykład Listing 8-25 pokazuje kod, który
liczy, ile razy każde słowo pojawia się w jakimś tekście. Używamy mapy haszującej ze
słowami jako kluczami i zwiększamy wartość, aby śledzić, ile razy widzieliśmy
to słowo. Jeśli to pierwszy raz, gdy widzimy słowo, najpierw wstawimy
wartość `0`.

<Listing number="8-25" caption="Liczenie wystąpień słów używając mapy haszującej, która przechowuje słowa i liczby">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

Ten kod wypisze `{"world": 2, "hello": 1, "wonderful": 1}`. Możesz zobaczyć
te same pary klucz-wartość wypisane w innej kolejności: Przypomnij sobie z ["Dostęp do
wartości w mapie haszującej"][access]<!-- ignore -->, że iterowanie po mapie haszującej
odbywa się w arbitralnej kolejności.

Metoda `split_whitespace` zwraca iterator po podwycinków, oddzielonych
białymi znakami, wartości w `text`. Metoda `or_insert` zwraca mutowalną
referencję (`&mut V`) do wartości dla określonego klucza. Tutaj przechowujemy tę
mutowalną referencję w zmiennej `count`, więc aby przypisać do tej wartości,
musimy najpierw zdereferencjonować `count` używając gwiazdki (`*`). Mutowalna
referencja wychodzi poza zakres na końcu pętli `for`, więc wszystkie te
zmiany są bezpieczne i dozwolone przez zasady wypożyczania.

### Funkcje haszujące

Domyślnie `HashMap` używa funkcji haszującej o nazwie _SipHash_, która może zapewnić
odporność na ataki typu denial-of-service (DoS) obejmujące tablice
haszujące[^siphash]<!-- ignore -->. To nie jest najszybszy algorytm haszujący
dostępny, ale kompromis dla lepszego bezpieczeństwa, który przychodzi ze spadkiem
wydajności, jest tego wart. Jeśli profilujesz swój kod i stwierdzisz, że domyślna
funkcja haszująca jest zbyt wolna dla twoich celów, możesz przełączyć się na inną funkcję
przez określenie innego hashera. _Hasher_ to typ, który implementuje
trait `BuildHasher`. Będziemy rozmawiać o traitach i jak je implementować w
[Rozdziale 10][traits]<!-- ignore -->. Niekoniecznie musisz implementować
własny hasher od podstaw; [crates.io](https://crates.io/)<!-- ignore -->
ma biblioteki współdzielone przez innych użytkowników Rusta, które zapewniają hashery implementujące wiele
powszechnych algorytmów haszujących.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

## Podsumowanie

Wektory, łańcuchy i mapy haszujące zapewnią dużą ilość funkcjonalności
niezbędnej w programach, gdy musisz przechowywać, uzyskiwać dostęp i modyfikować dane. Oto
kilka ćwiczeń, które powinieneś być teraz przygotowany do rozwiązania:

1. Mając listę liczb całkowitych, użyj wektora i zwróć medianę (gdy posortowana,
   wartość w środkowej pozycji) i modę (wartość, która występuje najczęściej;
   mapa haszująca będzie tutaj pomocna) listy.
1. Konwertuj łańcuchy na Pig Latin. Pierwsza spółgłoska każdego słowa jest przenoszona na
   koniec słowa i dodawane jest _ay_, więc _first_ staje się _irst-fay_. Słowa,
   które zaczynają się od samogłoski, mają _hay_ dodane na końcu zamiast tego (_apple_ staje się
   _apple-hay_). Pamiętaj o szczegółach dotyczących kodowania UTF-8!
1. Używając mapy haszującej i wektorów, utwórz interfejs tekstowy, aby pozwolić użytkownikowi dodać
   nazwy pracowników do działu w firmie; na przykład "Add Sally to
   Engineering" lub "Add Amir to Sales". Następnie pozwól użytkownikowi pobrać listę
   wszystkich osób w dziale lub wszystkich osób w firmie według działu, posortowanych
   alfabetycznie.

Dokumentacja API biblioteki standardowej opisuje metody, które wektory, łańcuchy
i mapy haszujące mają, które będą pomocne dla tych ćwiczeń!

Wchodzimy w bardziej złożone programy, w których operacje mogą się nie udać, więc to
idealny czas, aby omówić obsługę błędów. Zrobimy to następnie!

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
