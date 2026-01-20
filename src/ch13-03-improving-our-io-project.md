## Ulepszanie naszego projektu I/O

Dzięki tej nowej wiedzy o iteratorach możemy ulepszyć projekt I/O z
Rozdziału 12, używając iteratorów, aby uczynić miejsca w kodzie jaśniejszymi i bardziej
zwięzłymi. Zobaczmy, jak iteratory mogą ulepszyć naszą implementację
funkcji `Config::build` i funkcji `search`.

### Usuwanie `clone` za pomocą iteratora

W Listingu 12-6 dodaliśmy kod, który przyjmował wycinek wartości `String` i tworzył
instancję struktury `Config` przez indeksowanie do wycinka i klonowanie
wartości, pozwalając strukturze `Config` posiadać te wartości. W Listingu 13-17
odtworzyliśmy implementację funkcji `Config::build` taką, jaka była
w Listingu 12-23.

<Listing number="13-17" file-name="src/main.rs" caption="Reprodukcja funkcji `Config::build` z Listingu 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

W tamtym czasie powiedzieliśmy, aby nie martwić się o nieefektywne wywołania `clone`, ponieważ
usuniemy je w przyszłości. Cóż, ten czas nadszedł!

Potrzebowaliśmy `clone` tutaj, ponieważ mamy wycinek z elementami `String` w
parametrze `args`, ale funkcja `build` nie jest właścicielem `args`. Aby zwrócić
własność instancji `Config`, musieliśmy sklonować wartości z pól `query`
i `file_path` struktury `Config`, aby instancja `Config` mogła posiadać swoje
wartości.

Dzięki naszej nowej wiedzy o iteratorach możemy zmienić funkcję `build`, aby
przejęła własność iteratora jako swojego argumentu zamiast pożyczać wycinek.
Użyjemy funkcjonalności iteratora zamiast kodu, który sprawdza długość
wycinka i indeksuje do określonych lokalizacji. To wyjaśni, co
funkcja `Config::build` robi, ponieważ iterator będzie uzyskiwać dostęp do wartości.

Gdy `Config::build` przejmie własność iteratora i przestanie używać operacji indeksowania,
które pożyczają, możemy przenieść wartości `String` z iteratora do
`Config` zamiast wywoływać `clone` i dokonywać nowej alokacji.

#### Bezpośrednie używanie zwróconego iteratora

Otwórz plik _src/main.rs_ swojego projektu I/O, który powinien wyglądać tak:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Najpierw zmienimy początek funkcji `main`, którą mieliśmy w Listingu
12-24, na kod w Listingu 13-18, który tym razem używa iteratora. To
nie skompiluje się, dopóki nie zaktualizujemy również `Config::build`.

<Listing number="13-18" file-name="src/main.rs" caption="Przekazywanie wartości zwracanej przez `env::args` do `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

Funkcja `env::args` zwraca iterator! Zamiast zbierać
wartości iteratora do wektora, a następnie przekazywać wycinek do `Config::build`, teraz
przekazujemy własność iteratora zwróconego z `env::args` do
`Config::build` bezpośrednio.

Następnie musimy zaktualizować definicję `Config::build`. Zmieńmy
sygnaturę `Config::build`, aby wyglądała jak Listing 13-19. To nadal się nie
skompiluje, ponieważ musimy zaktualizować ciało funkcji.

<Listing number="13-19" file-name="src/main.rs" caption="Aktualizacja sygnatury `Config::build`, aby oczekiwała iteratora">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

Dokumentacja biblioteki standardowej dla funkcji `env::args` pokazuje, że
typ iteratora, który zwraca, to `std::env::Args`, i ten typ implementuje
cechę `Iterator` i zwraca wartości `String`.

Zaktualizowaliśmy sygnaturę funkcji `Config::build` tak, aby
parametr `args` miał typ generyczny z ograniczeniami cechy `impl Iterator<Item =
String>` zamiast `&[String]`. To użycie składni `impl Trait`, którą
omówiliśmy w sekcji ["Używanie cech jako parametrów"][impl-trait]<!-- ignore -->
Rozdziału 10, oznacza, że `args` może być dowolnym typem, który implementuje cechę
`Iterator` i zwraca elementy `String`.

Ponieważ przejmujemy własność `args` i będziemy mutować `args` przez
iterowanie po nim, możemy dodać słowo kluczowe `mut` do specyfikacji
parametru `args`, aby uczynić go mutowalnym.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### Używanie metod cechy `Iterator`

Następnie naprawimy ciało `Config::build`. Ponieważ `args` implementuje
cechę `Iterator`, wiemy, że możemy wywołać na nim metodę `next`! Listing 13-20
aktualizuje kod z Listingu 12-23, aby używał metody `next`.

<Listing number="13-20" file-name="src/main.rs" caption="Zmiana ciała `Config::build`, aby używało metod iteratora">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

Pamiętaj, że pierwsza wartość w wartości zwracanej przez `env::args` to nazwa
programu. Chcemy ją zignorować i przejść do następnej wartości, więc najpierw wywołujemy
`next` i nic nie robimy z wartością zwracaną. Następnie wywołujemy `next`, aby uzyskać
wartość, którą chcemy umieścić w polu `query` struktury `Config`. Jeśli `next` zwraca
`Some`, używamy `match`, aby wyodrębnić wartość. Jeśli zwraca `None`, oznacza to, że
podano za mało argumentów i zwracamy wcześnie wartość `Err`. Robimy
to samo dla wartości `file_path`.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### Wyjaśnianie kodu za pomocą adapterów iteratorów

Możemy również wykorzystać iteratory w funkcji `search` w naszym projekcie I/O,
która jest odtworzona tutaj w Listingu 13-21 tak, jak była w Listingu 12-19.

<Listing number="13-21" file-name="src/lib.rs" caption="Implementacja funkcji `search` z Listingu 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

Możemy napisać ten kod w bardziej zwięzły sposób, używając metod adaptera iteratora.
Dzięki temu możemy również uniknąć posiadania mutowalnego pośredniego wektora `results`.
Styl programowania funkcyjnego preferuje minimalizację ilości mutowalnego stanu, aby
uczynić kod jaśniejszym. Usunięcie mutowalnego stanu może umożliwić przyszłe ulepszenie,
aby wyszukiwanie odbywało się równolegle, ponieważ nie musielibyśmy zarządzać
współbieżnym dostępem do wektora `results`. Listing 13-22 pokazuje tę zmianę.

<Listing number="13-22" file-name="src/lib.rs" caption="Używanie metod adaptera iteratora w implementacji funkcji `search`">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

Przypomnij sobie, że celem funkcji `search` jest zwrócenie wszystkich linii w
`contents`, które zawierają `query`. Podobnie do przykładu `filter` w Listingu
13-16, ten kod używa adaptera `filter`, aby zachować tylko linie, dla których
`line.contains(query)` zwraca `true`. Następnie zbieramy pasujące linie do
innego wektora za pomocą `collect`. Znacznie prostsze! Możesz również dokonać tej samej zmiany,
aby używać metod iteratora w funkcji `search_case_insensitive`.

Dla dalszego ulepszenia zwróć iterator z funkcji `search` przez
usunięcie wywołania `collect` i zmianę typu zwracanego na `impl
Iterator<Item = &'a str>`, aby funkcja stała się adapterem iteratora.
Zauważ, że będziesz musiał również zaktualizować testy! Przeszukaj duży plik
używając swojego narzędzia `minigrep` przed i po dokonaniu tej zmiany, aby zaobserwować
różnicę w zachowaniu. Przed tą zmianą program nie wydrukuje żadnych wyników,
dopóki nie zbierze wszystkich wyników, ale po zmianie wyniki
będą drukowane w miarę znajdowania każdej pasującej linii, ponieważ pętla `for` w
funkcji `run` może wykorzystać leniwość iteratora.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### Wybór między pętlami a iteratorami

Następne logiczne pytanie brzmi, który styl powinieneś wybrać we własnym kodzie i
dlaczego: oryginalną implementację w Listingu 13-21 czy wersję używającą
iteratorów w Listingu 13-22 (zakładając, że zbieramy wszystkie wyniki przed
ich zwróceniem, a nie zwracamy iteratora). Większość programistów Rusta
woli używać stylu iteratora. Jest trochę trudniejszy do opanowania na
początku, ale gdy już poczujesz różne adaptery iteratorów i co
robią, iteratory mogą być łatwiejsze do zrozumienia. Zamiast majstrować przy różnych
elementach pętli i budować nowe wektory, kod skupia się na wysokopoziomowym
celu pętli. To abstrahuje część powszechnego kodu, aby
łatwiej było zobaczyć koncepcje, które są unikalne dla tego kodu, takie jak
warunek filtrowania, który każdy element w iteratorze musi spełnić.

Ale czy te dwie implementacje są naprawdę równoważne? Intuicyjne założenie
może być takie, że pętla niższego poziomu będzie szybsza. Porozmawiajmy o wydajności.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
