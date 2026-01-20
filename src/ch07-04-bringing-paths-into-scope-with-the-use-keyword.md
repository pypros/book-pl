## Wprowadzanie ścieżek do zakresu za pomocą słowa kluczowego `use`

Konieczność wypisywania ścieżek do wywoływania funkcji może wydawać się niewygodna i
powtarzalna. W Listingu 7-7, niezależnie od tego, czy wybraliśmy ścieżkę bezwzględną, czy względną do
funkcji `add_to_waitlist`, za każdym razem, gdy chcieliśmy wywołać `add_to_waitlist`,
musieliśmy również określić `front_of_house` i `hosting`. Na szczęście jest
sposób na uproszczenie tego procesu: Możemy utworzyć skrót do ścieżki za pomocą słowa kluczowego `use`
raz, a następnie użyć krótszej nazwy wszędzie indziej w zakresie.

W Listingu 7-11 wprowadzamy moduł `crate::front_of_house::hosting` do
zakresu funkcji `eat_at_restaurant`, aby musieć tylko określić
`hosting::add_to_waitlist`, aby wywołać funkcję `add_to_waitlist` w
`eat_at_restaurant`.

<Listing number="7-11" file-name="src/lib.rs" caption="Wprowadzanie modułu do zakresu za pomocą `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

Dodanie `use` i ścieżki w zakresie jest podobne do utworzenia dowiązania symbolicznego w
systemie plików. Przez dodanie `use crate::front_of_house::hosting` w korzeniu
crate'a, `hosting` jest teraz poprawną nazwą w tym zakresie, tak jakby moduł `hosting`
został zdefiniowany w korzeniu crate'a. Ścieżki wprowadzone do zakresu za pomocą `use`
również sprawdzają prywatność, jak każde inne ścieżki.

Zauważ, że `use` tworzy tylko skrót dla konkretnego zakresu, w którym
`use` występuje. Listing 7-12 przenosi funkcję `eat_at_restaurant` do nowego
modułu potomnego o nazwie `customer`, który jest wtedy innym zakresem niż instrukcja `use`,
więc ciało funkcji się nie skompiluje.

<Listing number="7-12" file-name="src/lib.rs" caption="Instrukcja `use` ma zastosowanie tylko w zakresie, w którym się znajduje.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

Błąd kompilatora pokazuje, że skrót nie ma już zastosowania w module
`customer`:

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

Zauważ, że jest również ostrzeżenie, że `use` nie jest już używane w swoim zakresie! Aby
naprawić ten problem, przenieś `use` również do modułu `customer` lub odwołaj się do
skrótu w module nadrzędnym za pomocą `super::hosting` w module potomnym
`customer`.

### Tworzenie idiomatycznych ścieżek `use`

W Listingu 7-11 mogłeś się zastanawiać, dlaczego określiliśmy `use
crate::front_of_house::hosting`, a następnie wywołaliśmy `hosting::add_to_waitlist` w
`eat_at_restaurant`, zamiast określić ścieżkę `use` aż do
funkcji `add_to_waitlist`, aby osiągnąć ten sam rezultat, jak w Listingu 7-13.

<Listing number="7-13" file-name="src/lib.rs" caption="Wprowadzanie funkcji `add_to_waitlist` do zakresu za pomocą `use`, co nie jest idiomatyczne">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

Chociaż zarówno Listing 7-11, jak i Listing 7-13 wykonują to samo zadanie, Listing
7-11 jest idiomatycznym sposobem wprowadzenia funkcji do zakresu za pomocą `use`. Wprowadzenie
modułu nadrzędnego funkcji do zakresu za pomocą `use` oznacza, że musimy określić
moduł nadrzędny podczas wywoływania funkcji. Określenie modułu nadrzędnego podczas
wywoływania funkcji jasno pokazuje, że funkcja nie jest zdefiniowana lokalnie,
jednocześnie minimalizując powtarzanie pełnej ścieżki. Kod w Listingu 7-13 jest
niejasny co do tego, gdzie `add_to_waitlist` jest zdefiniowany.

Z drugiej strony, podczas wprowadzania struktur, enumów i innych elementów za pomocą `use`,
idiomatyczne jest określenie pełnej ścieżki. Listing 7-14 pokazuje idiomatyczny sposób
wprowadzenia struktury `HashMap` biblioteki standardowej do zakresu binarnego
crate'a.

<Listing number="7-14" file-name="src/main.rs" caption="Wprowadzanie `HashMap` do zakresu w idiomatyczny sposób">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

Nie ma silnego powodu za tym idiomem: To po prostu konwencja, która się
pojawiła, a ludzie przyzwyczaili się do czytania i pisania kodu Rusta w ten sposób.

Wyjątkiem od tego idiomu jest sytuacja, gdy wprowadzamy dwa elementy o tej samej nazwie
do zakresu za pomocą instrukcji `use`, ponieważ Rust na to nie pozwala. Listing 7-15
pokazuje, jak wprowadzić dwa typy `Result` do zakresu, które mają tę samą nazwę, ale
różne moduły nadrzędne, i jak się do nich odwoływać.

<Listing number="7-15" file-name="src/lib.rs" caption="Wprowadzenie dwóch typów o tej samej nazwie do tego samego zakresu wymaga użycia ich modułów nadrzędnych.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

Jak widać, użycie modułów nadrzędnych rozróżnia dwa typy `Result`.
Gdybyśmy zamiast tego określili `use std::fmt::Result` i `use std::io::Result`, mielibyśmy
dwa typy `Result` w tym samym zakresie, a Rust nie wiedziałby, który
mieliśmy na myśli, gdy użyliśmy `Result`.

### Dostarczanie nowych nazw za pomocą słowa kluczowego `as`

Jest inne rozwiązanie problemu wprowadzenia dwóch typów o tej samej nazwie
do tego samego zakresu za pomocą `use`: Po ścieżce możemy określić `as` i nową
lokalną nazwę, czyli _alias_, dla typu. Listing 7-16 pokazuje inny sposób napisania
kodu w Listingu 7-15 przez zmianę nazwy jednego z dwóch typów `Result` używając `as`.

<Listing number="7-16" file-name="src/lib.rs" caption="Zmiana nazwy typu, gdy jest wprowadzany do zakresu za pomocą słowa kluczowego `as`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

W drugiej instrukcji `use` wybraliśmy nową nazwę `IoResult` dla
typu `std::io::Result`, która nie będzie kolidować z `Result` z `std::fmt`,
który również wprowadziliśmy do zakresu. Listing 7-15 i Listing 7-16 są
uważane za idiomatyczne, więc wybór należy do ciebie!

### Ponowne eksportowanie nazw za pomocą `pub use`

Gdy wprowadzamy nazwę do zakresu za pomocą słowa kluczowego `use`, nazwa jest prywatna dla
zakresu, do którego ją zaimportowaliśmy. Aby umożliwić kodowi poza tym zakresem odwoływanie się
do tej nazwy, jakby była zdefiniowana w tym zakresie, możemy połączyć `pub` i
`use`. Ta technika nazywa się _ponownym eksportowaniem_, ponieważ wprowadzamy element
do zakresu, ale również udostępniamy ten element innym do wprowadzenia do ich
zakresu.

Listing 7-17 pokazuje kod w Listingu 7-11 z `use` w module korzenia
zmienionym na `pub use`.

<Listing number="7-17" file-name="src/lib.rs" caption="Udostępnianie nazwy dla dowolnego kodu do użycia z nowego zakresu za pomocą `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

Przed tą zmianą kod zewnętrzny musiałby wywołać funkcję `add_to_waitlist`
używając ścieżki
`restaurant::front_of_house::hosting::add_to_waitlist()`, co również wymagałoby,
aby moduł `front_of_house` był oznaczony jako `pub`. Teraz, gdy to `pub
use` ponownie wyeksportowało moduł `hosting` z modułu korzenia, kod zewnętrzny
może użyć ścieżki `restaurant::hosting::add_to_waitlist()` zamiast tego.

Ponowne eksportowanie jest użyteczne, gdy wewnętrzna struktura twojego kodu jest inna
od tego, jak programiści wywołujący twój kod myśleliby o domenie. Na
przykład w tej metaforze restauracji ludzie prowadzący restaurację myślą
o "front of house" i "back of house". Ale klienci odwiedzający restaurację
prawdopodobnie nie będą myśleć o częściach restauracji w tych kategoriach. Za pomocą `pub
use` możemy napisać nasz kod z jedną strukturą, ale eksponować inną strukturę.
Czyniąc to, sprawiamy, że nasza biblioteka jest dobrze zorganizowana dla programistów pracujących nad biblioteką
i programistów wywołujących bibliotekę. Przyjrzymy się innemu przykładowi `pub use`
i jak wpływa na dokumentację twojego crate'a w ["Eksportowanie wygodnego publicznego
API"][ch14-pub-use]<!-- ignore --> w Rozdziale 14.

### Używanie pakietów zewnętrznych

W Rozdziale 2 zaprogramowaliśmy projekt gry zgadywania, który używał zewnętrznego
pakietu o nazwie `rand` do uzyskania liczb losowych. Aby użyć `rand` w naszym projekcie,
dodaliśmy tę linię do _Cargo.toml_:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

Dodanie `rand` jako zależności w _Cargo.toml_ mówi Cargo, aby pobrało
pakiet `rand` i wszelkie zależności z [crates.io](https://crates.io/) i
udostępniło `rand` naszemu projektowi.

Następnie, aby wprowadzić definicje `rand` do zakresu naszego pakietu, dodaliśmy
linię `use` zaczynającą się od nazwy crate'a, `rand`, i wylistowaliśmy elementy, które
chcieliśmy wprowadzić do zakresu. Przypomnij sobie, że w ["Generowanie liczby
losowej"][rand]<!-- ignore --> w Rozdziale 2 wprowadziliśmy trait `Rng` do
zakresu i wywołaliśmy funkcję `rand::thread_rng`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

Członkowie społeczności Rusta udostępnili wiele pakietów na
[crates.io](https://crates.io/), a włączenie któregokolwiek z nich do twojego pakietu
obejmuje te same kroki: wylistowanie ich w pliku _Cargo.toml_ twojego pakietu i
użycie `use`, aby wprowadzić elementy z ich crate'ów do zakresu.

Zauważ, że standardowa biblioteka `std` jest również crate'em, który jest zewnętrzny dla naszego
pakietu. Ponieważ biblioteka standardowa jest dostarczana z językiem Rust,
nie musimy zmieniać _Cargo.toml_, aby dołączyć `std`. Ale musimy odwoływać się
do niej za pomocą `use`, aby wprowadzić elementy stamtąd do zakresu naszego pakietu. Na przykład
z `HashMap` użylibyśmy tej linii:

```rust
use std::collections::HashMap;
```

To jest ścieżka bezwzględna zaczynająca się od `std`, nazwy crate'a biblioteki standardowej.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

### Używanie zagnieżdżonych ścieżek do czyszczenia list `use`

Jeśli używamy wielu elementów zdefiniowanych w tym samym crate'ie lub tym samym module, wylistowanie
każdego elementu w osobnej linii może zająć dużo miejsca pionowego w naszych plikach. Na
przykład te dwie instrukcje `use`, które mieliśmy w grze zgadywania w Listingu 2-4,
wprowadzają elementy z `std` do zakresu:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

Zamiast tego możemy użyć zagnieżdżonych ścieżek, aby wprowadzić te same elementy do zakresu w jednej
linii. Robimy to przez określenie wspólnej części ścieżki, po której następują dwa
dwukropki, a następnie nawiasy klamrowe wokół listy części ścieżek, które
się różnią, jak pokazano w Listingu 7-18.

<Listing number="7-18" file-name="src/main.rs" caption="Określanie zagnieżdżonej ścieżki, aby wprowadzić wiele elementów z tym samym prefiksem do zakresu">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

W większych programach wprowadzenie wielu elementów do zakresu z tego samego crate'a lub
modułu używając zagnieżdżonych ścieżek może znacznie zmniejszyć liczbę oddzielnych instrukcji `use`!

Możemy użyć zagnieżdżonej ścieżki na dowolnym poziomie w ścieżce, co jest użyteczne podczas łączenia
dwóch instrukcji `use`, które dzielą podścieżkę. Na przykład Listing 7-19 pokazuje dwie
instrukcje `use`: jedną, która wprowadza `std::io` do zakresu, i jedną, która wprowadza
`std::io::Write` do zakresu.

<Listing number="7-19" file-name="src/lib.rs" caption="Dwie instrukcje `use`, gdzie jedna jest podścieżką drugiej">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

Wspólną częścią tych dwóch ścieżek jest `std::io`, i to jest kompletna pierwsza
ścieżka. Aby połączyć te dwie ścieżki w jedną instrukcję `use`, możemy użyć `self` w
zagnieżdżonej ścieżce, jak pokazano w Listingu 7-20.

<Listing number="7-20" file-name="src/lib.rs" caption="Łączenie ścieżek w Listingu 7-19 w jedną instrukcję `use`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

Ta linia wprowadza `std::io` i `std::io::Write` do zakresu.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

### Importowanie elementów za pomocą operatora glob

Jeśli chcemy wprowadzić _wszystkie_ publiczne elementy zdefiniowane w ścieżce do zakresu, możemy
określić tę ścieżkę, po której następuje operator glob `*`:

```rust
use std::collections::*;
```

Ta instrukcja `use` wprowadza wszystkie publiczne elementy zdefiniowane w `std::collections` do
bieżącego zakresu. Bądź ostrożny podczas używania operatora glob! Glob może utrudnić
określenie, jakie nazwy są w zakresie i gdzie nazwa użyta w twoim programie
została zdefiniowana. Dodatkowo, jeśli zależność zmieni swoje definicje, to, co
zaimportowałeś, również się zmienia, co może prowadzić do błędów kompilatora, gdy
aktualizujesz zależność, jeśli zależność doda definicję o tej samej nazwie
co twoja definicja w tym samym zakresie, na przykład.

Operator glob jest często używany podczas testowania, aby wprowadzić wszystko pod testem do
modułu `tests`; porozmawiamy o tym w ["Jak pisać
testy"][writing-tests]<!-- ignore --> w Rozdziale 11. Operator glob jest również
czasami używany jako część wzorca preludium: Zobacz [dokumentację biblioteki
standardowej](../std/prelude/index.html#other-preludes)<!-- ignore --> po więcej
informacji o tym wzorcu.

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
