## Typy danych

Każda wartość w Rust jest określonego _typu danych_, który mówi Rustowi, jaki rodzaj
danych jest określany, aby wiedział, jak pracować z tymi danymi. Przyjrzymy się
dwóm podzbiorom typów danych: skalarnym i złożonym.

Pamiętaj, że Rust jest językiem _statycznie typowanym_, co oznacza, że
musi znać typy wszystkich zmiennych w czasie kompilacji. Kompilator zazwyczaj może
wywnioskować, jakiego typu chcemy użyć, na podstawie wartości i sposobu jej użycia. W przypadkach,
gdy możliwych jest wiele typów, takich jak gdy konwertowaliśmy `String` na typ
numeryczny używając `parse` w sekcji ["Porównywanie zgadywania z tajną
liczbą"][comparing-the-guess-to-the-secret-number]<!-- ignore --> w
Rozdziale 2, musimy dodać adnotację typu, tak jak to:

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

Jeśli nie dodamy adnotacji typu `: u32` pokazanej w poprzednim kodzie, Rust
wyświetli następujący błąd, co oznacza, że kompilator potrzebuje więcej
informacji od nas, aby wiedzieć, którego typu chcemy użyć:

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

Zobaczysz różne adnotacje typów dla innych typów danych.

### Typy skalarne

Typ _skalarny_ reprezentuje pojedynczą wartość. Rust ma cztery podstawowe typy skalarne:
liczby całkowite, liczby zmiennoprzecinkowe, wartości logiczne i znaki. Możesz rozpoznać
je z innych języków programowania. Zanurzmy się w to, jak działają w Rust.

#### Typy liczb całkowitych

_Liczba całkowita_ to liczba bez części ułamkowej. Użyliśmy jednego typu
liczby całkowitej w Rozdziale 2, typu `u32`. Ta deklaracja typu wskazuje, że
wartość, z którą jest powiązana, powinna być liczbą całkowitą bez znaku (typy liczb całkowitych ze znakiem
zaczynają się od `i` zamiast `u`), która zajmuje 32 bity przestrzeni. Tabela 3-1 pokazuje
wbudowane typy liczb całkowitych w Rust. Możemy użyć dowolnego z tych wariantów do zadeklarowania
typu wartości liczby całkowitej.

<span class="caption">Tabela 3-1: Typy liczb całkowitych w Rust</span>

| Długość  | Ze znakiem  | Bez znaku |
| ------- | ------- | -------- |
| 8-bit   | `i8`    | `u8`     |
| 16-bit  | `i16`   | `u16`    |
| 32-bit  | `i32`   | `u32`    |
| 64-bit  | `i64`   | `u64`    |
| 128-bit | `i128`  | `u128`   |
| Zależny od architektury | `isize` | `usize`  |

Każdy wariant może być ze znakiem lub bez znaku i ma jawny rozmiar.
_Ze znakiem_ i _bez znaku_ odnoszą się do tego, czy możliwe jest, aby liczba była
ujemna—innymi słowy, czy liczba musi mieć znak
(ze znakiem) czy będzie zawsze dodatnia i dlatego może być
reprezentowana bez znaku (bez znaku). To jak pisanie liczb na papierze: Gdy
znak ma znaczenie, liczba jest pokazana ze znakiem plus lub minus; jednak
gdy bezpiecznie jest założyć, że liczba jest dodatnia, jest pokazana bez znaku.
Liczby ze znakiem są przechowywane używając reprezentacji [uzupełnienia do dwóch][twos-complement]<!-- ignore
-->.

Każdy wariant ze znakiem może przechowywać liczby od −(2<sup>n − 1</sup>) do 2<sup>n −
1</sup> − 1 włącznie, gdzie _n_ to liczba bitów, których używa ten wariant. Więc
`i8` może przechowywać liczby od −(2<sup>7</sup>) do 2<sup>7</sup> − 1, co równa się
−128 do 127. Warianty bez znaku mogą przechowywać liczby od 0 do 2<sup>n</sup> − 1,
więc `u8` może przechowywać liczby od 0 do 2<sup>8</sup> − 1, co równa się 0 do 255.

Dodatkowo typy `isize` i `usize` zależą od architektury
komputera, na którym działa Twój program: 64 bity, jeśli jesteś na architekturze 64-bitowej
i 32 bity, jeśli jesteś na architekturze 32-bitowej.

Możesz pisać literały liczb całkowitych w dowolnej z form pokazanych w Tabeli 3-2. Zauważ,
że literały liczbowe, które mogą być wieloma typami numerycznymi, pozwalają na sufiks typu,
taki jak `57u8`, aby oznaczyć typ. Literały liczbowe mogą również używać `_` jako
separatora wizualnego, aby uczynić liczbę łatwiejszą do odczytania, taką jak `1_000`, która będzie
miała tę samą wartość, jakbyś określił `1000`.

<span class="caption">Tabela 3-2: Literały liczb całkowitych w Rust</span>

| Literały liczbowe  | Przykład       |
| ---------------- | ------------- |
| Dziesiętny          | `98_222`      |
| Szesnastkowy              | `0xff`        |
| Ósemkowy            | `0o77`        |
| Binarny           | `0b1111_0000` |
| Bajt (tylko `u8`) | `b'A'`        |

Więc skąd wiesz, którego typu liczby całkowitej użyć? Jeśli nie jesteś pewien, domyślne
wartości Rusta są generalnie dobrymi miejscami do rozpoczęcia: Typy liczb całkowitych domyślnie to `i32`.
Główna sytuacja, w której użyłbyś `isize` lub `usize`, to podczas indeksowania
jakiegoś rodzaju kolekcji.

> ##### Przepełnienie liczby całkowitej
>
> Powiedzmy, że masz zmienną typu `u8`, która może przechowywać wartości między 0 a
> 255. Jeśli spróbujesz zmienić zmienną na wartość poza tym zakresem, taką jak
> 256, wystąpi _przepełnienie liczby całkowitej_, które może skutkować jednym z dwóch zachowań.
> Gdy kompilujesz w trybie debug, Rust zawiera sprawdzenia przepełnienia liczby całkowitej,
> które powodują, że Twój program _panikuje_ w czasie wykonania, jeśli to zachowanie wystąpi. Rust
> używa terminu _panikowanie_, gdy program kończy się z błędem; omówimy
> paniki bardziej szczegółowo w sekcji ["Nieodwracalne błędy z
> `panic!`"][unrecoverable-errors-with-panic]<!-- ignore --> w Rozdziale
> 9.
>
> Gdy kompilujesz w trybie release z flagą `--release`, Rust _nie_
> zawiera sprawdzeń przepełnienia liczby całkowitej, które powodują paniki. Zamiast tego, jeśli
> wystąpi przepełnienie, Rust wykonuje _zawijanie uzupełnienia do dwóch_. Krótko mówiąc, wartości
> większe niż maksymalna wartość, którą typ może przechowywać, "zawijają się" do minimum
> wartości, które typ może przechowywać. W przypadku `u8` wartość 256 staje się
> 0, wartość 257 staje się 1 i tak dalej. Program nie będzie panikował, ale
> zmienna będzie miała wartość, która prawdopodobnie nie jest tym, czego oczekiwałeś.
> Poleganie na zachowaniu zawijania przepełnienia liczby całkowitej jest uważane za błąd.
>
> Aby jawnie obsłużyć możliwość przepełnienia, możesz użyć tych rodzin
> metod dostarczanych przez bibliotekę standardową dla prymitywnych typów numerycznych:
>
> - Zawijaj we wszystkich trybach za pomocą metod `wrapping_*`, takich jak `wrapping_add`.
> - Zwróć wartość `None`, jeśli jest przepełnienie za pomocą metod `checked_*`.
> - Zwróć wartość i wartość logiczną wskazującą, czy było przepełnienie za pomocą
>   metod `overflowing_*`.
> - Nasycaj przy minimalnych lub maksymalnych wartościach za pomocą metod `saturating_*`.

#### Typy zmiennoprzecinkowe

Rust ma również dwa prymitywne typy dla _liczb zmiennoprzecinkowych_, które są
liczbami z punktami dziesiętnymi. Typy zmiennoprzecinkowe Rusta to `f32` i `f64`,
które mają odpowiednio 32 bity i 64 bity rozmiaru. Domyślny typ to `f64`,
ponieważ na nowoczesnych procesorach jest mniej więcej tak samo szybki jak `f32`, ale jest zdolny do
większej precyzji. Wszystkie typy zmiennoprzecinkowe są ze znakiem.

Oto przykład, który pokazuje liczby zmiennoprzecinkowe w akcji:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

Liczby zmiennoprzecinkowe są reprezentowane zgodnie ze standardem IEEE-754.

#### Operacje numeryczne

Rust wspiera podstawowe operacje matematyczne, których oczekujesz dla wszystkich typów
liczbowych: dodawanie, odejmowanie, mnożenie, dzielenie i resztę. Dzielenie
liczb całkowitych obcina w kierunku zera do najbliższej liczby całkowitej. Następujący kod pokazuje,
jak użyłbyś każdej operacji numerycznej w instrukcji `let`:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

Każde wyrażenie w tych instrukcjach używa operatora matematycznego i ewaluuje
do pojedynczej wartości, która jest następnie związana ze zmienną. [Dodatek
B][appendix_b]<!-- ignore --> zawiera listę wszystkich operatorów, które Rust
zapewnia.

#### Typ logiczny

Jak w większości innych języków programowania, typ logiczny w Rust ma dwie możliwe
wartości: `true` i `false`. Wartości logiczne mają jeden bajt rozmiaru. Typ logiczny w
Rust jest określany używając `bool`. Na przykład:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

Głównym sposobem używania wartości logicznych jest przez warunki, takie jak wyrażenie `if`.
Omówimy, jak działają wyrażenia `if` w Rust w sekcji ["Przepływ
sterowania"][control-flow]<!-- ignore -->.

#### Typ znakowy

Typ `char` Rusta jest najbardziej prymitywnym typem alfabetycznym języka. Oto
kilka przykładów deklarowania wartości `char`:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

Zauważ, że określamy literały `char` pojedynczymi cudzysłowami, w przeciwieństwie do
literałów łańcuchów znaków, które używają podwójnych cudzysłowów. Typ `char` Rusta ma 4
bajty rozmiaru i reprezentuje wartość skalarną Unicode, co oznacza, że może
reprezentować znacznie więcej niż tylko ASCII. Litery z akcentami; znaki chińskie, japońskie i
koreańskie; emoji; i spacje o zerowej szerokości są wszystkie poprawnymi wartościami `char` w
Rust. Wartości skalarne Unicode mieszczą się w zakresie od `U+0000` do `U+D7FF` i `U+E000` do
`U+10FFFF` włącznie. Jednak "znak" nie jest naprawdę koncepcją w Unicode,
więc Twoja ludzka intuicja dotycząca tego, czym jest "znak", może nie pasować do tego, czym jest
`char` w Rust. Omówimy ten temat szczegółowo w ["Przechowywanie tekstu zakodowanego w UTF-8
za pomocą łańcuchów znaków"][strings]<!-- ignore --> w Rozdziale 8.

### Typy złożone

_Typy złożone_ mogą grupować wiele wartości w jeden typ. Rust ma dwa
prymitywne typy złożone: krotki i tablice.

#### Typ krotki

_Krotka_ jest ogólnym sposobem grupowania razem liczby wartości z
różnorodnością typów w jeden typ złożony. Krotki mają stałą długość: Gdy
są zadeklarowane, nie mogą rosnąć ani kurczyć się w rozmiarze.

Tworzymy krotkę, pisząc listę wartości oddzielonych przecinkami wewnątrz
nawiasów. Każda pozycja w krotce ma typ, a typy
różnych wartości w krotce nie muszą być takie same. Dodaliśmy opcjonalne
adnotacje typów w tym przykładzie:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

Zmienna `tup` wiąże się z całą krotką, ponieważ krotka jest uważana za
pojedynczy element złożony. Aby uzyskać poszczególne wartości z krotki, możemy
użyć dopasowywania wzorców do destrukturyzacji wartości krotki, tak jak to:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

Ten program najpierw tworzy krotkę i wiąże ją ze zmienną `tup`. Następnie
używa wzorca z `let`, aby wziąć `tup` i przekształcić ją w trzy oddzielne
zmienne, `x`, `y` i `z`. To nazywa się _destrukturyzacją_, ponieważ rozbija
pojedynczą krotkę na trzy części. Na koniec program wypisuje wartość
`y`, która wynosi `6.4`.

Możemy również uzyskać dostęp do elementu krotki bezpośrednio, używając kropki (`.`), po której następuje
indeks wartości, do której chcemy uzyskać dostęp. Na przykład:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

Ten program tworzy krotkę `x`, a następnie uzyskuje dostęp do każdego elementu krotki
używając ich odpowiednich indeksów. Jak w większości języków programowania, pierwszy
indeks w krotce to 0.

Krotka bez żadnych wartości ma specjalną nazwę, _unit_. Ta wartość i jej
odpowiadający typ są oba zapisane jako `()` i reprezentują pustą wartość lub
pusty typ zwracany. Wyrażenia niejawnie zwracają wartość unit, jeśli nie
zwracają żadnej innej wartości.

#### Typ tablicy

Innym sposobem na posiadanie kolekcji wielu wartości jest _tablica_. W przeciwieństwie do
krotki, każdy element tablicy musi mieć ten sam typ. W przeciwieństwie do tablic w
niektórych innych językach, tablice w Rust mają stałą długość.

Piszemy wartości w tablicy jako listę oddzieloną przecinkami wewnątrz nawiasów
kwadratowych:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

Tablice są użyteczne, gdy chcesz, aby Twoje dane były alokowane na stosie, tak samo jak
inne typy, które widzieliśmy do tej pory, zamiast na stercie (omówimy
stos i stertę bardziej w [Rozdziale 4][stack-and-heap]<!-- ignore -->) lub gdy
chcesz zapewnić, że zawsze masz stałą liczbę elementów. Tablica
nie jest tak elastyczna jak typ wektora. Wektor jest podobnym typem
kolekcji zapewnianym przez bibliotekę standardową, który _może_ rosnąć lub kurczyć się w
rozmiarze, ponieważ jego zawartość żyje na stercie. Jeśli nie jesteś pewien, czy użyć
tablicy czy wektora, prawdopodobnie powinieneś użyć wektora. [Rozdział
8][vectors]<!-- ignore --> omawia wektory bardziej szczegółowo.

Jednak tablice są bardziej użyteczne, gdy wiesz, że liczba elementów nie będzie
musiała się zmieniać. Na przykład, gdybyś używał nazw miesięcy w
programie, prawdopodobnie użyłbyś tablicy zamiast wektora, ponieważ wiesz,
że zawsze będzie zawierała 12 elementów:

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

Piszesz typ tablicy używając nawiasów kwadratowych z typem każdego elementu,
średnikiem, a następnie liczbą elementów w tablicy, tak jak to:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Tutaj `i32` jest typem każdego elementu. Po średniku liczba `5`
wskazuje, że tablica zawiera pięć elementów.

Możesz również zainicjalizować tablicę, aby zawierała tę samą wartość dla każdego elementu przez
określenie wartości początkowej, po której następuje średnik, a następnie długość
tablicy w nawiasach kwadratowych, jak pokazano tutaj:

```rust
let a = [3; 5];
```

Tablica o nazwie `a` będzie zawierała `5` elementów, które wszystkie będą ustawione na wartość
`3` początkowo. To jest to samo co pisanie `let a = [3, 3, 3, 3, 3];`, ale w
bardziej zwięzły sposób.

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### Dostęp do elementów tablicy

Tablica jest pojedynczym kawałkiem pamięci o znanym, stałym rozmiarze, który może być
alokowany na stosie. Możesz uzyskać dostęp do elementów tablicy używając indeksowania,
tak jak to:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

W tym przykładzie zmienna o nazwie `first` otrzyma wartość `1`, ponieważ to
jest wartość pod indeksem `[0]` w tablicy. Zmienna o nazwie `second` otrzyma
wartość `2` z indeksu `[1]` w tablicy.

#### Nieprawidłowy dostęp do elementu tablicy

Zobaczmy, co się stanie, jeśli spróbujesz uzyskać dostęp do elementu tablicy, który jest poza
końcem tablicy. Powiedzmy, że uruchamiasz ten kod, podobny do gry zgadywania w
Rozdziale 2, aby uzyskać indeks tablicy od użytkownika:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

Ten kod kompiluje się pomyślnie. Jeśli uruchomisz ten kod używając `cargo run` i
wprowadzisz `0`, `1`, `2`, `3` lub `4`, program wypisze odpowiednią
wartość pod tym indeksem w tablicy. Jeśli zamiast tego wprowadzisz liczbę poza końcem
tablicy, taką jak `10`, zobaczysz wynik taki jak ten:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access
cargo run
10
-->

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Program spowodował błąd czasu wykonania w momencie użycia nieprawidłowej
wartości w operacji indeksowania. Program zakończył się z komunikatem błędu i
nie wykonał końcowej instrukcji `println!`. Gdy próbujesz uzyskać dostęp do
elementu używając indeksowania, Rust sprawdzi, czy indeks, który określiłeś, jest mniejszy
niż długość tablicy. Jeśli indeks jest większy lub równy długości,
Rust będzie panikował. To sprawdzenie musi nastąpić w czasie wykonania, szczególnie w tym przypadku,
ponieważ kompilator nie może wiedzieć, jaką wartość użytkownik wprowadzi, gdy
uruchomi kod później.

To jest przykład zasad bezpieczeństwa pamięci Rusta w akcji. W wielu
językach niskopoziomowych tego rodzaju sprawdzenie nie jest wykonywane, a gdy podasz
nieprawidłowy indeks, nieprawidłowa pamięć może być dostępna. Rust chroni Cię przed tym
rodzajem błędu przez natychmiastowe wyjście zamiast pozwalania na dostęp do pamięci i
kontynuowanie. Rozdział 9 omawia więcej o obsłudze błędów Rusta i jak możesz
pisać czytelny, bezpieczny kod, który ani nie panikuje, ani nie pozwala na nieprawidłowy dostęp do pamięci.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html#the-stack-and-the-heap
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[appendix_b]: appendix-02-operators.md
