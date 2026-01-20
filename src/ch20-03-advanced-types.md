## Zaawansowane typy

System typów Rusta ma pewne funkcje, które do tej pory wspomnieliśmy, ale jeszcze nie
omówiliśmy. Zaczniemy od omówienia newtypes ogólnie, gdy zbadamy, dlaczego
są użyteczne jako typy. Następnie przejdziemy do aliasów typów, funkcji
podobnej do newtypes, ale z nieco inną semantyką. Omówimy również
typ `!` i typy o dynamicznym rozmiarze.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

### Bezpieczeństwo typów i abstrakcja ze wzorcem Newtype

Ta sekcja zakłada, że przeczytałeś wcześniejszą sekcję ["Implementowanie zewnętrznych
cech ze wzorcem Newtype"][newtype]<!-- ignore -->. Wzorzec newtype
jest również użyteczny do zadań wykraczających poza te, które omówiliśmy do tej pory, w tym
statycznego wymuszania, że wartości nigdy nie są mylone, oraz wskazywania jednostek
wartości. Widziałeś przykład użycia newtypes do wskazania jednostek w Listingu
20-16: Przypomnij sobie, że struktury `Millimeters` i `Meters` opakowywały wartości `u32`
w newtype. Gdybyśmy napisali funkcję z parametrem typu `Millimeters`, nie
moglibyśmy skompilować programu, który przypadkowo próbował wywołać tę
funkcję z wartością typu `Meters` lub zwykłym `u32`.

Możemy również użyć wzorca newtype do abstrakcji niektórych szczegółów implementacji
typu: Nowy typ może ujawnić publiczne API, które różni się od
API prywatnego typu wewnętrznego.

Newtypes mogą również ukrywać wewnętrzną implementację. Na przykład moglibyśmy dostarczyć
typ `People` do owinięcia `HashMap<i32, String>`, który przechowuje ID osoby
powiązane z jej imieniem. Kod używający `People` wchodziłby w interakcję tylko z
publicznym API, które dostarczamy, takim jak metoda dodawania ciągu imienia do kolekcji `People`;
ten kod nie musiałby wiedzieć, że wewnętrznie przypisujemy ID `i32` do imion.
Wzorzec newtype to lekki sposób osiągnięcia enkapsulacji
do ukrycia szczegółów implementacji, które omówiliśmy w sekcji ["Enkapsulacja, która
ukrywa szczegóły
implementacji"][encapsulation-that-hides-implementation-details]<!-- ignore -->
w Rozdziale 18.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

### Synonimy typów i aliasy typów

Rust zapewnia możliwość deklarowania _aliasu typu_, aby nadać istniejącemu typowi
inną nazwę. W tym celu używamy słowa kluczowego `type`. Na przykład możemy utworzyć
alias `Kilometers` do `i32` w ten sposób:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

Teraz alias `Kilometers` jest _synonimem_ dla `i32`; w przeciwieństwie do typów `Millimeters`
i `Meters`, które utworzyliśmy w Listingu 20-16, `Kilometers` nie jest oddzielnym,
nowym typem. Wartości, które mają typ `Kilometers`, będą traktowane tak samo jak
wartości typu `i32`:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

Ponieważ `Kilometers` i `i32` są tym samym typem, możemy dodawać wartości obu
typów i możemy przekazywać wartości `Kilometers` do funkcji, które przyjmują parametry `i32`.
Jednak używając tej metody, nie otrzymujemy korzyści ze sprawdzania typów,
które otrzymujemy ze wzorca newtype omówionego wcześniej. Innymi słowy, jeśli
pomylimy wartości `Kilometers` i `i32` gdzieś, kompilator nie da nam
błędu.

Głównym przypadkiem użycia dla synonimów typów jest redukcja powtórzeń. Na przykład
możemy mieć długi typ taki jak ten:

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

Pisanie tego długiego typu w sygnaturach funkcji i jako adnotacje typów w całym
kodzie może być męczące i podatne na błędy. Wyobraź sobie projekt pełen
kodu takiego jak w Listingu 20-25.

<Listing number="20-25" caption="Używanie długiego typu w wielu miejscach">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

Alias typu czyni ten kod bardziej zarządzalnym, redukując powtórzenia. W
Listingu 20-26 wprowadziliśmy alias o nazwie `Thunk` dla rozwlekłego typu i
możemy zastąpić wszystkie użycia typu krótszym aliasem `Thunk`.

<Listing number="20-26" caption="Wprowadzenie aliasu typu, `Thunk`, aby zredukować powtórzenia">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

Ten kod jest znacznie łatwiejszy do odczytania i napisania! Wybór znaczącej nazwy dla
aliasu typu może pomóc w komunikowaniu twojego zamiaru (_thunk_ to słowo dla kodu,
który ma być oceniony później, więc jest to odpowiednia nazwa dla domknięcia, które
jest przechowywane).

Aliasy typów są również powszechnie używane z typem `Result<T, E>` do redukcji
powtórzeń. Rozważ moduł `std::io` w bibliotece standardowej. Operacje I/O
często zwracają `Result<T, E>`, aby obsłużyć sytuacje, gdy operacje
nie działają. Ta biblioteka ma strukturę `std::io::Error`, która reprezentuje wszystkie
możliwe błędy I/O. Wiele funkcji w `std::io` będzie zwracać
`Result<T, E>`, gdzie `E` to `std::io::Error`, takie jak te funkcje w
cesze `Write`:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

`Result<..., Error>` jest powtarzane wiele razy. W związku z tym `std::io` ma tę
deklarację aliasu typu:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

Ponieważ ta deklaracja jest w module `std::io`, możemy użyć w pełni
kwalifikowanego aliasu `std::io::Result<T>`; to znaczy `Result<T, E>` z `E`
wypełnionym jako `std::io::Error`. Sygnatury funkcji cechy `Write` kończą się
wyglądając tak:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

Alias typu pomaga na dwa sposoby: Ułatwia pisanie kodu _i_ daje
nam spójny interfejs w całym `std::io`. Ponieważ jest to alias, jest to
po prostu inny `Result<T, E>`, co oznacza, że możemy używać z nim wszystkich metod, które działają na
`Result<T, E>`, a także specjalnej składni, takiej jak operator `?`.

### Typ Never, który nigdy nie zwraca

Rust ma specjalny typ o nazwie `!`, który jest znany w żargonie teorii typów jako
_typ pusty_, ponieważ nie ma wartości. Wolimy nazywać go _typem never_,
ponieważ stoi w miejscu typu zwracanego, gdy funkcja nigdy nie
zwróci. Oto przykład:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

Ten kod jest czytany jako "funkcja `bar` zwraca never." Funkcje, które zwracają
never, nazywane są _funkcjami rozbieżnymi_. Nie możemy tworzyć wartości typu `!`,
więc `bar` nigdy nie może zwrócić.

Ale do czego jest typ, dla którego nigdy nie możesz utworzyć wartości? Przypomnij sobie kod z
Listingu 2-5, część gry zgadywania liczb; odtworzyliśmy trochę z niego
tutaj w Listingu 20-27.

<Listing number="20-27" caption="`match` z ramieniem, które kończy się na `continue`">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

W tamtym czasie pominęliśmy niektóre szczegóły w tym kodzie. W sekcji ["Konstrukcja przepływu sterowania
`match`"][the-match-control-flow-construct]<!-- ignore -->
w Rozdziale 6 omówiliśmy, że ramiona `match` muszą wszystkie zwracać ten sam
typ. Więc, na przykład, następujący kod nie działa:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

Typ `guess` w tym kodzie musiałby być liczbą całkowitą _i_ ciągiem znaków,
a Rust wymaga, aby `guess` miało tylko jeden typ. Więc co zwraca `continue`?
Jak mogliśmy zwrócić `u32` z jednego ramienia i mieć inne ramię,
które kończy się na `continue` w Listingu 20-27?

Jak mogłeś się domyślić, `continue` ma wartość `!`. To znaczy, gdy Rust
oblicza typ `guess`, patrzy na oba ramiona match, pierwsze z
wartością `u32`, a drugie z wartością `!`. Ponieważ `!` nigdy nie może mieć
wartości, Rust decyduje, że typ `guess` to `u32`.

Formalny sposób opisania tego zachowania jest taki, że wyrażenia typu `!` mogą
być koercjonowane do dowolnego innego typu. Możemy zakończyć to ramię `match`
`continue`, ponieważ `continue` nie zwraca wartości; zamiast tego przenosi kontrolę
z powrotem na początek pętli, więc w przypadku `Err` nigdy nie przypisujemy wartości do
`guess`.

Typ never jest użyteczny również z makrem `panic!`. Przypomnij sobie funkcję `unwrap`,
którą wywołujemy na wartościach `Option<T>`, aby wyprodukować wartość lub wywołać panikę z
tą definicją:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

W tym kodzie dzieje się to samo, co w `match` w Listingu 20-27: Rust
widzi, że `val` ma typ `T`, a `panic!` ma typ `!`, więc wynik
całego wyrażenia `match` to `T`. Ten kod działa, ponieważ `panic!`
nie produkuje wartości; kończy program. W przypadku `None` nie będziemy
zwracać wartości z `unwrap`, więc ten kod jest poprawny.

Jedno ostatnie wyrażenie, które ma typ `!`, to pętla:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

Tutaj pętla nigdy się nie kończy, więc `!` jest wartością wyrażenia. Jednak to
nie byłoby prawdą, gdybyśmy uwzględnili `break`, ponieważ pętla zakończyłaby się,
gdy dotarłaby do `break`.

### Typy o dynamicznym rozmiarze i cecha `Sized`

Rust musi znać pewne szczegóły dotyczące swoich typów, takie jak ile miejsca
przydzielić dla wartości określonego typu. To pozostawia jeden zakątek jego systemu
typów trochę mylący na początku: koncepcję _typów o dynamicznym rozmiarze_.
Czasami określanych jako _DST_ lub _typy bez rozmiaru_, te typy pozwalają nam pisać
kod używający wartości, których rozmiar możemy poznać tylko w czasie wykonywania.

Zagłębmy się w szczegóły typu o dynamicznym rozmiarze o nazwie `str`, którego
używaliśmy przez całą książkę. Zgadza się, nie `&str`, ale `str` sam
w sobie jest DST. W wielu przypadkach, takich jak przechowywanie tekstu wprowadzonego przez użytkownika,
nie możemy wiedzieć, jak długi jest ciąg znaków, dopóki nie nastąpi czas wykonywania. To oznacza, że nie możemy utworzyć
zmiennej typu `str`, ani nie możemy przyjąć argumentu typu `str`. Rozważ
następujący kod, który nie działa:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

Rust musi wiedzieć, ile pamięci przydzielić dla dowolnej wartości określonego
typu, a wszystkie wartości typu muszą używać tej samej ilości pamięci. Gdyby Rust
pozwolił nam napisać ten kod, te dwie wartości `str` musiałyby zajmować
tę samą ilość miejsca. Ale mają różne długości: `s1` potrzebuje 12 bajtów
pamięci, a `s2` potrzebuje 15. Dlatego nie jest możliwe utworzenie zmiennej
przechowującej typ o dynamicznym rozmiarze.

Więc co robimy? W tym przypadku już znasz odpowiedź: Czynimy typ
`s1` i `s2` wycinkiem ciągu znaków (`&str`) zamiast `str`. Przypomnij sobie z
sekcji ["Wycinki ciągów znaków"][string-slices]<!-- ignore --> w Rozdziale 4, że
struktura danych wycinka przechowuje tylko pozycję początkową i długość
wycinka. Więc, chociaż `&T` jest pojedynczą wartością, która przechowuje adres pamięci,
gdzie znajduje się `T`, wycinek ciągu znaków to _dwie_ wartości: adres
`str` i jego długość. W związku z tym możemy znać rozmiar wartości wycinka ciągu znaków w
czasie kompilacji: To dwukrotność długości `usize`. To znaczy, zawsze znamy
rozmiar wycinka ciągu znaków, bez względu na to, jak długi jest ciąg znaków, do którego się odnosi. Ogólnie
rzecz biorąc, w ten sposób typy o dynamicznym rozmiarze są używane w Ruście:
Mają dodatkowy bit metadanych, który przechowuje rozmiar dynamicznych
informacji. Złota zasada typów o dynamicznym rozmiarze jest taka, że zawsze musimy
umieszczać wartości typów o dynamicznym rozmiarze za wskaźnikiem jakiegoś rodzaju.

Możemy łączyć `str` ze wszystkimi rodzajami wskaźników: na przykład `Box<str>` lub
`Rc<str>`. W rzeczywistości widziałeś to wcześniej, ale z innym typem o dynamicznym
rozmiarze: cechami. Każda cecha jest typem o dynamicznym rozmiarze, do którego możemy się odnieść,
używając nazwy cechy. W sekcji ["Używanie obiektów cech do abstrakcji nad
wspólnym zachowaniem"][using-trait-objects-to-abstract-over-shared-behavior]<!--
ignore --> w Rozdziale 18 wspomnieliśmy, że aby używać cech jako obiektów cech,
musimy umieścić je za wskaźnikiem, takim jak `&dyn Trait` lub `Box<dyn
Trait>` (`Rc<dyn Trait>` również by działało).

Aby pracować z DST, Rust dostarcza cechę `Sized`, aby określić, czy
rozmiar typu jest znany w czasie kompilacji. Ta cecha jest automatycznie implementowana
dla wszystkiego, czego rozmiar jest znany w czasie kompilacji. Ponadto Rust
niejawnie dodaje ograniczenie na `Sized` do każdej funkcji generycznej. To znaczy
definicja funkcji generycznej taka jak ta:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

jest faktycznie traktowana tak, jakbyśmy napisali to:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

Domyślnie funkcje generyczne będą działać tylko na typach, które mają znany rozmiar w
czasie kompilacji. Jednak możesz użyć następującej specjalnej składni, aby złagodzić to
ograniczenie:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

Ograniczenie cechy na `?Sized` oznacza "`T` może, ale nie musi być `Sized`", a ta
notacja nadpisuje domyślne, że typy generyczne muszą mieć znany rozmiar w
czasie kompilacji. Składnia `?Trait` z tym znaczeniem jest dostępna tylko dla
`Sized`, a nie dla żadnych innych cech.

Zauważ również, że zmieniliśmy typ parametru `t` z `T` na `&T`.
Ponieważ typ może nie być `Sized`, musimy użyć go za jakimś rodzajem
wskaźnika. W tym przypadku wybraliśmy referencję.

Następnie porozmawiamy o funkcjach i domknięciach!

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-03-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
