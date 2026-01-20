## Przykładowy program używający struktur

Aby zrozumieć, kiedy możemy chcieć użyć struktur, napiszmy program, który
oblicza pole prostokąta. Zaczniemy od użycia pojedynczych zmiennych, a
następnie zrefaktoryzujemy program, aż będziemy używać struktur.

Stwórzmy nowy projekt binarny z Cargo o nazwie _rectangles_, który przyjmie
szerokość i wysokość prostokąta określone w pikselach i obliczy pole
prostokąta. Listing 5-8 pokazuje krótki program z jednym sposobem zrobienia
dokładnie tego w pliku _src/main.rs_ naszego projektu.

<Listing number="5-8" file-name="src/main.rs" caption="Obliczanie pola prostokąta określonego przez oddzielne zmienne szerokości i wysokości">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

Teraz uruchom ten program używając `cargo run`:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

Ten kod udaje się obliczyć pole prostokąta przez wywołanie funkcji
`area` z każdym wymiarem, ale możemy zrobić więcej, aby uczynić ten kod czytelnym
i zrozumiałym.

Problem z tym kodem jest widoczny w sygnaturze `area`:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

Funkcja `area` ma obliczać pole jednego prostokąta, ale
funkcja, którą napisaliśmy, ma dwa parametry i nigdzie w naszym
programie nie jest jasne, że parametry są powiązane. Byłoby bardziej czytelne i bardziej
zarządzalne zgrupowanie szerokości i wysokości razem. Omówiliśmy już jeden sposób,
w jaki moglibyśmy to zrobić, w sekcji ["Typ krotka"][the-tuple-type]<!-- ignore -->
Rozdziału 3: używając krotek.

### Refaktoryzacja za pomocą krotek

Listing 5-9 pokazuje inną wersję naszego programu, która używa krotek.

<Listing number="5-9" file-name="src/main.rs" caption="Określanie szerokości i wysokości prostokąta za pomocą krotki">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

W pewnym sensie ten program jest lepszy. Krotki pozwalają nam dodać trochę struktury i
teraz przekazujemy tylko jeden argument. Ale w inny sposób ta wersja jest mniej
jasna: Krotki nie nazywają swoich elementów, więc musimy indeksować części
krotki, czyniąc nasze obliczenie mniej oczywistym.

Pomylenie szerokości i wysokości nie miałoby znaczenia dla obliczenia pola, ale jeśli
chcemy narysować prostokąt na ekranie, miałoby to znaczenie! Musielibyśmy
pamiętać, że `width` jest indeksem krotki `0`, a `height` jest indeksem krotki
`1`. Byłoby to jeszcze trudniejsze dla kogoś innego do zrozumienia i zapamiętania,
gdyby mieli używać naszego kodu. Ponieważ nie przekazaliśmy znaczenia
naszych danych w naszym kodzie, teraz łatwiej jest wprowadzić błędy.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### Refaktoryzacja za pomocą struktur

Używamy struktur, aby dodać znaczenie przez etykietowanie danych. Możemy przekształcić krotkę,
której używamy, w strukturę z nazwą dla całości, a także nazwami dla
części, jak pokazano w Listingu 5-10.

<Listing number="5-10" file-name="src/main.rs" caption="Definiowanie struktury `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

Tutaj zdefiniowaliśmy strukturę i nazwaliśmy ją `Rectangle`. Wewnątrz nawiasów
klamrowych zdefiniowaliśmy pola jako `width` i `height`, z których oba mają
typ `u32`. Następnie w `main` utworzyliśmy konkretną instancję `Rectangle`,
która ma szerokość `30` i wysokość `50`.

Nasza funkcja `area` jest teraz zdefiniowana z jednym parametrem, który nazwaliśmy
`rectangle`, którego typ jest niemutowalnym wypożyczeniem instancji struktury `Rectangle`.
Jak wspomniano w Rozdziale 4, chcemy wypożyczyć strukturę, a nie
przejąć jej własności. W ten sposób `main` zachowuje swoją własność i może kontynuować
używanie `rect1`, co jest powodem, dla którego używamy `&` w sygnaturze funkcji i
tam, gdzie wywołujemy funkcję.

Funkcja `area` uzyskuje dostęp do pól `width` i `height` instancji `Rectangle`
(zauważ, że dostęp do pól wypożyczonej instancji struktury nie
przenosi wartości pól, dlatego często widzisz wypożyczenia struktur). Nasza
sygnatura funkcji dla `area` teraz mówi dokładnie, co mamy na myśli: Oblicz pole
`Rectangle`, używając jego pól `width` i `height`. To przekazuje, że
szerokość i wysokość są ze sobą powiązane i daje opisowe nazwy
wartościom zamiast używania wartości indeksów krotki `0` i `1`. To jest
wygrana dla jasności.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### Dodawanie funkcjonalności za pomocą traitów pochodnych

Byłoby przydatne móc wypisać instancję `Rectangle` podczas
debugowania naszego programu i zobaczyć wartości dla wszystkich jej pól. Listing 5-11 próbuje
użyć [makra `println!`][println]<!-- ignore -->, jak używaliśmy w
poprzednich rozdziałach. To jednak nie zadziała.

<Listing number="5-11" file-name="src/main.rs" caption="Próba wypisania instancji `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

Gdy kompilujemy ten kod, otrzymujemy błąd z tym głównym komunikatem:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

Makro `println!` może wykonywać wiele rodzajów formatowania i domyślnie nawiasy klamrowe
mówią `println!`, aby użyło formatowania znanego jako `Display`: wyjście przeznaczone
do bezpośredniej konsumpcji przez użytkownika końcowego. Typy prymitywne, które widzieliśmy do tej pory,
implementują `Display` domyślnie, ponieważ jest tylko jeden sposób, w jaki chciałbyś pokazać
`1` lub jakikolwiek inny typ prymitywny użytkownikowi. Ale ze strukturami sposób,
w jaki `println!` powinno formatować wyjście, jest mniej jasny, ponieważ jest więcej
możliwości wyświetlania: Czy chcesz przecinki, czy nie? Czy chcesz wypisać
nawiasy klamrowe? Czy wszystkie pola powinny być pokazane? Z powodu tej niejednoznaczności Rust
nie próbuje zgadnąć, czego chcemy, a struktury nie mają dostarczonej
implementacji `Display` do użycia z `println!` i symbolem zastępczym `{}`.

Jeśli będziemy kontynuować czytanie błędów, znajdziemy tę pomocną notatkę:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

Spróbujmy! Wywołanie makra `println!` będzie teraz wyglądać jak `println!("rect1 is
{rect1:?}");`. Umieszczenie specyfikatora `:?` wewnątrz nawiasów klamrowych mówi
`println!`, że chcemy użyć formatu wyjściowego o nazwie `Debug`. Trait `Debug`
umożliwia nam wypisanie naszej struktury w sposób, który jest przydatny dla programistów, abyśmy
mogli zobaczyć jej wartość podczas debugowania naszego kodu.

Skompiluj kod z tą zmianą. Cholera! Nadal otrzymujemy błąd:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

Ale znowu kompilator daje nam pomocną notatkę:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

Rust _ma_ funkcjonalność do wypisywania informacji debugowania, ale
musimy jawnie wyrazić zgodę, aby ta funkcjonalność była dostępna dla naszej struktury.
Aby to zrobić, dodajemy atrybut zewnętrzny `#[derive(Debug)]` tuż przed
definicją struktury, jak pokazano w Listingu 5-12.

<Listing number="5-12" file-name="src/main.rs" caption="Dodawanie atrybutu do wyprowadzenia traitu `Debug` i wypisywanie instancji `Rectangle` używając formatowania debugowania">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

Teraz, gdy uruchomimy program, nie otrzymamy żadnych błędów i zobaczymy
następujące wyjście:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

Świetnie! To nie jest najładniejsze wyjście, ale pokazuje wartości wszystkich pól
dla tej instancji, co zdecydowanie pomogłoby podczas debugowania. Gdy mamy
większe struktury, przydatne jest mieć wyjście, które jest trochę łatwiejsze do odczytania; w
tych przypadkach możemy użyć `{:#?}` zamiast `{:?}` w łańcuchu `println!`. W
tym przykładzie użycie stylu `{:#?}` wyprowadzi następujące:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

Innym sposobem wypisania wartości używając formatu `Debug` jest użycie [makra `dbg!`][dbg]<!-- ignore -->, które przejmuje własność wyrażenia (w przeciwieństwie
do `println!`, które przyjmuje referencję), wypisuje plik i numer linii,
gdzie to wywołanie makra `dbg!` występuje w twoim kodzie wraz z wynikową wartością
tego wyrażenia i zwraca własność wartości.

> Uwaga: Wywołanie makra `dbg!` wypisuje do standardowego strumienia konsoli błędów
> (`stderr`), w przeciwieństwie do `println!`, które wypisuje do standardowego strumienia wyjściowego
> konsoli (`stdout`). Będziemy rozmawiać więcej o `stderr` i `stdout` w
> sekcji ["Przekierowywanie błędów do standardowego błędu" w Rozdziale
> 12][err]<!-- ignore -->.

Oto przykład, w którym jesteśmy zainteresowani wartością, która jest przypisywana do
pola `width`, a także wartością całej struktury w `rect1`:

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

Możemy umieścić `dbg!` wokół wyrażenia `30 * scale` i ponieważ `dbg!`
zwraca własność wartości wyrażenia, pole `width` otrzyma
tę samą wartość, jakby nie było tam wywołania `dbg!`. Nie chcemy, aby `dbg!`
przejęło własność `rect1`, więc używamy referencji do `rect1` w następnym wywołaniu.
Oto jak wygląda wyjście tego przykładu:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Możemy zobaczyć, że pierwszy fragment wyjścia pochodzi z _src/main.rs_ linia 10, gdzie
debugujemy wyrażenie `30 * scale`, a jego wynikowa wartość to `60` (formatowanie
`Debug` zaimplementowane dla liczb całkowitych polega na wypisaniu tylko ich wartości).
Wywołanie `dbg!` w linii 14 _src/main.rs_ wyprowadza wartość `&rect1`, która jest
strukturą `Rectangle`. To wyjście używa ładnego formatowania `Debug`
typu `Rectangle`. Makro `dbg!` może być naprawdę pomocne, gdy próbujesz
dowiedzieć się, co robi twój kod!

Oprócz traitu `Debug`, Rust dostarczył nam wiele traitów
do użycia z atrybutem `derive`, które mogą dodać przydatne zachowanie do naszych niestandardowych
typów. Te traity i ich zachowania są wymienione w [Dodatku C][app-c]<!--
ignore -->. Omówimy, jak zaimplementować te traity z niestandardowym zachowaniem, a
także jak stworzyć własne traity w Rozdziale 10. Jest również wiele
atrybutów innych niż `derive`; aby uzyskać więcej informacji, zobacz [sekcję "Atrybuty"
Referencji Rusta][attributes].

Nasza funkcja `area` jest bardzo specyficzna: Oblicza tylko pole prostokątów.
Byłoby pomocne powiązać to zachowanie bardziej ściśle z naszą strukturą `Rectangle`,
ponieważ nie będzie działać z żadnym innym typem. Przyjrzyjmy się, jak możemy kontynuować
refaktoryzację tego kodu przez przekształcenie funkcji `area` w metodę `area`
zdefiniowaną na naszym typie `Rectangle`.

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html
