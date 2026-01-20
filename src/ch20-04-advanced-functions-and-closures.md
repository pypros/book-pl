## Zaawansowane funkcje i domknięcia

Ta sekcja bada niektóre zaawansowane funkcje związane z funkcjami i domknięciami,
w tym wskaźniki funkcji i zwracanie domknięć.

### Wskaźniki funkcji

Rozmawialiśmy o tym, jak przekazywać domknięcia do funkcji; możesz również przekazywać zwykłe
funkcje do funkcji! Ta technika jest użyteczna, gdy chcesz przekazać
funkcję, którą już zdefiniowałeś, zamiast definiować nowe domknięcie. Funkcje
są koercjonowane do typu `fn` (z małą literą _f_), nie mylić z
cechą domknięcia `Fn`. Typ `fn` nazywa się _wskaźnikiem funkcji_. Przekazywanie
funkcji za pomocą wskaźników funkcji pozwoli ci używać funkcji jako argumentów
do innych funkcji.

Składnia określania, że parametr jest wskaźnikiem funkcji, jest podobna do
tej dla domknięć, jak pokazano w Listingu 20-28, gdzie zdefiniowaliśmy funkcję
`add_one`, która dodaje 1 do swojego parametru. Funkcja `do_twice` przyjmuje dwa
parametry: wskaźnik funkcji do dowolnej funkcji, która przyjmuje parametr `i32`
i zwraca `i32`, oraz jedną wartość `i32`. Funkcja `do_twice` wywołuje
funkcję `f` dwa razy, przekazując jej wartość `arg`, a następnie dodaje dwa wyniki wywołań funkcji
razem. Funkcja `main` wywołuje `do_twice` z argumentami
`add_one` i `5`.

<Listing number="20-28" file-name="src/main.rs" caption="Używanie typu `fn` do akceptowania wskaźnika funkcji jako argumentu">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

Ten kod drukuje `The answer is: 12`. Określamy, że parametr `f` w
`do_twice` jest `fn`, który przyjmuje jeden parametr typu `i32` i zwraca
`i32`. Możemy następnie wywołać `f` w ciele `do_twice`. W `main` możemy przekazać
nazwę funkcji `add_one` jako pierwszy argument do `do_twice`.

W przeciwieństwie do domknięć, `fn` jest typem, a nie cechą, więc określamy `fn` jako
typ parametru bezpośrednio, zamiast deklarować parametr typu generycznego z jedną
z cech `Fn` jako ograniczeniem cechy.

Wskaźniki funkcji implementują wszystkie trzy cechy domknięć (`Fn`, `FnMut` i
`FnOnce`), co oznacza, że zawsze możesz przekazać wskaźnik funkcji jako argument dla
funkcji, która oczekuje domknięcia. Najlepiej jest pisać funkcje używając typu generycznego
i jednej z cech domknięć, aby twoje funkcje mogły akceptować zarówno
funkcje, jak i domknięcia.

To powiedziawszy, jednym z przykładów, gdzie chciałbyś akceptować tylko `fn`, a nie
domknięcia, jest interfejsowanie z zewnętrznym kodem, który nie ma domknięć: funkcje C
mogą akceptować funkcje jako argumenty, ale C nie ma domknięć.

Jako przykład, gdzie możesz użyć albo domknięcia zdefiniowanego inline, albo nazwanej
funkcji, przyjrzyjmy się użyciu metody `map` dostarczonej przez cechę `Iterator`
w bibliotece standardowej. Aby użyć metody `map` do przekształcenia wektora
liczb w wektor ciągów znaków, moglibyśmy użyć domknięcia, jak w Listingu 20-29.

<Listing number="20-29" caption="Używanie domknięcia z metodą `map` do konwersji liczb na ciągi znaków">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

Lub moglibyśmy nazwać funkcję jako argument do `map` zamiast domknięcia.
Listing 20-30 pokazuje, jak by to wyglądało.

<Listing number="20-30" caption="Używanie funkcji `String::to_string` z metodą `map` do konwersji liczb na ciągi znaków">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

Zauważ, że musimy użyć w pełni kwalifikowanej składni, o której rozmawialiśmy w
sekcji ["Zaawansowane cechy"][advanced-traits]<!-- ignore -->, ponieważ jest
wiele funkcji dostępnych o nazwie `to_string`.

Tutaj używamy funkcji `to_string` zdefiniowanej w cesze `ToString`,
którą biblioteka standardowa zaimplementowała dla każdego typu, który implementuje
`Display`.

Przypomnij sobie z sekcji ["Wartości enum"][enum-values]<!-- ignore --> w Rozdziale
6, że nazwa każdego wariantu enum, który definiujemy, staje się również funkcją inicjalizującą.
Możemy użyć tych funkcji inicjalizujących jako wskaźników funkcji, które
implementują cechy domknięć, co oznacza, że możemy określić funkcje inicjalizujące
jako argumenty dla metod, które przyjmują domknięcia, jak widać w Listingu 20-31.

<Listing number="20-31" caption="Używanie inicjalizatora enum z metodą `map` do utworzenia instancji `Status` z liczb">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

Tutaj tworzymy instancje `Status::Value` używając każdej wartości `u32` w zakresie,
na którym `map` jest wywoływane, używając funkcji inicjalizującej `Status::Value`.
Niektórzy ludzie preferują ten styl, a niektórzy wolą używać domknięć. Kompilują się
do tego samego kodu, więc użyj stylu, który jest dla ciebie jaśniejszy.

### Zwracanie domknięć

Domknięcia są reprezentowane przez cechy, co oznacza, że nie możesz zwracać domknięć
bezpośrednio. W większości przypadków, gdy możesz chcieć zwrócić cechę, możesz zamiast tego
użyć konkretnego typu, który implementuje cechę jako wartości zwracanej
funkcji. Jednak zazwyczaj nie możesz tego zrobić z domknięciami, ponieważ nie
mają konkretnego typu, który można zwrócić; nie możesz użyć wskaźnika
funkcji `fn` jako typu zwracanego, jeśli domknięcie przechwytuje jakiekolwiek wartości ze swojego
zakresu, na przykład.

Zamiast tego normalnie użyjesz składni `impl Trait`, której nauczyliśmy się w
Rozdziale 10. Możesz zwrócić dowolny typ funkcji, używając `Fn`, `FnOnce` i `FnMut`.
Na przykład kod w Listingu 20-32 skompiluje się bez problemu.

<Listing number="20-32" caption="Zwracanie domknięcia z funkcji używając składni `impl Trait`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

Jednak, jak zauważyliśmy w sekcji ["Wnioskowanie i adnotowanie typów
domknięć"][closure-types]<!-- ignore --> w Rozdziale 13, każde domknięcie jest
również swoim własnym odrębnym typem. Jeśli musisz pracować z wieloma funkcjami, które
mają tę samą sygnaturę, ale różne implementacje, będziesz musiał użyć
obiektu cechy dla nich. Rozważ, co się dzieje, gdy piszesz kod taki jak pokazany
w Listingu 20-33.

<Listing file-name="src/main.rs" number="20-33" caption="Tworzenie `Vec<T>` domknięć zdefiniowanych przez funkcje, które zwracają typy `impl Fn`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

Tutaj mamy dwie funkcje, `returns_closure` i `returns_initialized_closure`,
które obie zwracają `impl Fn(i32) -> i32`. Zauważ, że domknięcia, które
zwracają, są różne, mimo że implementują ten sam typ. Jeśli spróbujemy
skompilować to, Rust daje nam znać, że to nie zadziała:

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

Komunikat o błędzie mówi nam, że za każdym razem, gdy zwracamy `impl Trait`, Rust
tworzy unikalny _typ nieprzezroczysty_, typ, w którym nie możemy zajrzeć w szczegóły tego,
co Rust konstruuje dla nas, ani nie możemy odgadnąć typu, który Rust wygeneruje, aby
napisać go sami. Więc, mimo że te funkcje zwracają domknięcia, które implementują
tę samą cechę, `Fn(i32) -> i32`, typy nieprzezroczyste, które Rust generuje dla każdego, są
odrębne. (Jest to podobne do tego, jak Rust produkuje różne konkretne typy dla
odrębnych bloków async, nawet gdy mają ten sam typ wyjściowy, jak widzieliśmy w
["Typ `Pin` i cecha `Unpin`"][future-types]<!-- ignore --> w
Rozdziale 17.) Widzieliśmy rozwiązanie tego problemu kilka razy: Możemy
użyć obiektu cechy, jak w Listingu 20-34.

<Listing number="20-34" caption="Tworzenie `Vec<T>` domknięć zdefiniowanych przez funkcje, które zwracają `Box<dyn Fn>`, aby miały ten sam typ">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

Ten kod skompiluje się bez problemu. Aby dowiedzieć się więcej o obiektach cech, odwołaj się do
sekcji ["Używanie obiektów cech do abstrakcji nad wspólnym
zachowaniem"][trait-objects]<!-- ignore --> w Rozdziale 18.

Następnie przyjrzyjmy się makrom!

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
