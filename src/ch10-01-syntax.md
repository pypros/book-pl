## Generyczne typy danych

Używamy generyków do tworzenia definicji dla elementów takich jak sygnatury funkcji lub
struktury, których możemy następnie używać z wieloma różnymi konkretnymi typami danych. Najpierw
przyjrzyjmy się, jak definiować funkcje, struktury, enumy i metody używając
generyków. Następnie omówimy, jak generyki wpływają na wydajność kodu.

### W definicjach funkcji

Podczas definiowania funkcji, która używa generyków, umieszczamy generyki w
sygnaturze funkcji tam, gdzie zwykle określamy typy danych
parametrów i wartości zwracanej. Czyniąc to, sprawiamy, że nasz kod jest bardziej elastyczny i zapewnia
więcej funkcjonalności wywołującym naszą funkcję, jednocześnie zapobiegając duplikacji kodu.

Kontynuując z naszą funkcją `largest`, Listing 10-4 pokazuje dwie funkcje, które
obie znajdują największą wartość w wycinku. Następnie połączymy je w jedną
funkcję, która używa generyków.

<Listing number="10-4" file-name="src/main.rs" caption="Dwie funkcje, które różnią się tylko nazwami i typami w ich sygnaturach">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

Funkcja `largest_i32` to ta, którą wyodrębniliśmy w Listingu 10-3, która znajduje
największe `i32` w wycinku. Funkcja `largest_char` znajduje największy
`char` w wycinku. Ciała funkcji mają ten sam kod, więc wyeliminujmy
duplikację przez wprowadzenie generycznego parametru typu w jednej funkcji.

Aby sparametryzować typy w nowej pojedynczej funkcji, musimy nazwać parametr
typu, tak jak robimy to dla parametrów wartości funkcji. Możesz użyć
dowolnego identyfikatora jako nazwy parametru typu. Ale użyjemy `T`, ponieważ zgodnie z
konwencją nazwy parametrów typu w Rust są krótkie, często tylko jedną literą, a
konwencja nazewnictwa typów w Rust to UpperCamelCase. Skrót od _type_, `T` jest
domyślnym wyborem większości programistów Rusta.

Gdy używamy parametru w ciele funkcji, musimy zadeklarować
nazwę parametru w sygnaturze, aby kompilator wiedział, co ta nazwa
oznacza. Podobnie, gdy używamy nazwy parametru typu w sygnaturze funkcji, musimy
zadeklarować nazwę parametru typu przed jego użyciem. Aby zdefiniować generyczną
funkcję `largest`, umieszczamy deklaracje nazw typów wewnątrz nawiasów kątowych,
`<>`, między nazwą funkcji a listą parametrów, w ten sposób:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

Czytamy tę definicję jako "Funkcja `largest` jest generyczna nad pewnym typem
`T`." Ta funkcja ma jeden parametr o nazwie `list`, który jest wycinkiem wartości
typu `T`. Funkcja `largest` zwróci referencję do wartości tego
samego typu `T`.

Listing 10-5 pokazuje połączoną definicję funkcji `largest` używającą generycznego
typu danych w jej sygnaturze. Listing pokazuje również, jak możemy wywołać funkcję
z wycinkiem wartości `i32` lub wartości `char`. Zauważ, że ten kod jeszcze się nie
skompiluje.

<Listing number="10-5" file-name="src/main.rs" caption="Funkcja `largest` używająca generycznych parametrów typu; to jeszcze się nie kompiluje">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

Jeśli skompilujemy ten kod teraz, otrzymamy ten błąd:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

Tekst pomocy wspomina `std::cmp::PartialOrd`, która jest cechą, i będziemy
mówić o cechach w następnej sekcji. Na razie wiedz, że ten błąd
stwierdza, że ciało `largest` nie będzie działać dla wszystkich możliwych typów, którymi `T`
mógłby być. Ponieważ chcemy porównywać wartości typu `T` w ciele, możemy
używać tylko typów, których wartości mogą być uporządkowane. Aby umożliwić porównania, biblioteka
standardowa ma cechę `std::cmp::PartialOrd`, którą możesz zaimplementować na typach
(zobacz Dodatek C, aby dowiedzieć się więcej o tej cesze). Aby naprawić Listing 10-5, możemy podążyć za
sugestią tekstu pomocy i ograniczyć typy poprawne dla `T` tylko do tych, które
implementują `PartialOrd`. Listing się wtedy skompiluje, ponieważ biblioteka
standardowa implementuje `PartialOrd` zarówno na `i32`, jak i `char`.

### W definicjach struktur

Możemy również definiować struktury, aby używały generycznego parametru typu w jednym lub więcej
polach używając składni `<>`. Listing 10-6 definiuje strukturę `Point<T>`, aby przechowywać
wartości współrzędnych `x` i `y` dowolnego typu.

<Listing number="10-6" file-name="src/main.rs" caption="Struktura `Point<T>`, która przechowuje wartości `x` i `y` typu `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

Składnia używania generyków w definicjach struktur jest podobna do tej używanej w
definicjach funkcji. Najpierw deklarujemy nazwę parametru typu wewnątrz
nawiasów kątowych zaraz po nazwie struktury. Następnie używamy typu generycznego
w definicji struktury tam, gdzie w przeciwnym razie określilibyśmy konkretne typy danych.

Zauważ, że ponieważ użyliśmy tylko jednego typu generycznego do zdefiniowania `Point<T>`, ta
definicja mówi, że struktura `Point<T>` jest generyczna nad pewnym typem `T`, a
pola `x` i `y` są _oba_ tego samego typu, jakikolwiek by on nie był. Jeśli
utworzymy instancję `Point<T>`, która ma wartości różnych typów, jak w
Listingu 10-7, nasz kod się nie skompiluje.

<Listing number="10-7" file-name="src/main.rs" caption="Pola `x` i `y` muszą być tego samego typu, ponieważ oba mają ten sam generyczny typ danych `T`.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

W tym przykładzie, gdy przypisujemy wartość całkowitą `5` do `x`, dajemy
kompilatorowi znać, że typ generyczny `T` będzie liczbą całkowitą dla tej instancji
`Point<T>`. Następnie, gdy określamy `4.0` dla `y`, które zdefiniowaliśmy jako mające
ten sam typ co `x`, otrzymamy błąd niezgodności typów taki jak ten:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

Aby zdefiniować strukturę `Point`, gdzie `x` i `y` są oba generykami, ale mogą mieć
różne typy, możemy użyć wielu generycznych parametrów typu. Na przykład w
Listingu 10-8 zmieniamy definicję `Point`, aby była generyczna nad typami `T`
i `U`, gdzie `x` jest typu `T`, a `y` jest typu `U`.

<Listing number="10-8" file-name="src/main.rs" caption="`Point<T, U>` generyczny nad dwoma typami, aby `x` i `y` mogły być wartościami różnych typów">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

Teraz wszystkie pokazane instancje `Point` są dozwolone! Możesz użyć tylu generycznych
parametrów typu w definicji, ile chcesz, ale używanie więcej niż kilku sprawia,
że twój kod jest trudny do odczytania. Jeśli stwierdzisz, że potrzebujesz wielu typów generycznych w
swoim kodzie, może to wskazywać, że twój kod wymaga restrukturyzacji na mniejsze
części.

### W definicjach enumów

Tak jak zrobiliśmy ze strukturami, możemy definiować enumy, aby przechowywały generyczne typy danych w swoich
wariantach. Przyjrzyjmy się ponownie enumowi `Option<T>`, który dostarcza biblioteka
standardowa i którego używaliśmy w Rozdziale 6:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Ta definicja powinna teraz mieć dla ciebie więcej sensu. Jak widzisz,
enum `Option<T>` jest generyczny nad typem `T` i ma dwa warianty: `Some`, który
przechowuje jedną wartość typu `T`, i wariant `None`, który nie przechowuje żadnej wartości.
Używając enuma `Option<T>`, możemy wyrazić abstrakcyjną koncepcję
opcjonalnej wartości, a ponieważ `Option<T>` jest generyczny, możemy używać tej abstrakcji
bez względu na to, jaki jest typ opcjonalnej wartości.

Enumy mogą również używać wielu typów generycznych. Definicja enuma `Result`,
którego używaliśmy w Rozdziale 9, jest jednym z przykładów:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Enum `Result` jest generyczny nad dwoma typami, `T` i `E`, i ma dwa warianty:
`Ok`, który przechowuje wartość typu `T`, i `Err`, który przechowuje wartość typu
`E`. Ta definicja sprawia, że wygodnie jest używać enuma `Result` wszędzie tam, gdzie
mamy operację, która może się powieść (zwrócić wartość pewnego typu `T`) lub zawieść
(zwrócić błąd pewnego typu `E`). W rzeczywistości to właśnie użyliśmy do otwarcia
pliku w Listingu 9-3, gdzie `T` został wypełniony typem `std::fs::File`, gdy
plik został pomyślnie otwarty, a `E` został wypełniony typem
`std::io::Error`, gdy były problemy z otwarciem pliku.

Gdy rozpoznasz sytuacje w swoim kodzie z wieloma definicjami struktur lub enumów,
które różnią się tylko typami wartości, które przechowują, możesz
uniknąć duplikacji, używając zamiast tego typów generycznych.

### W definicjach metod

Możemy implementować metody na strukturach i enumach (jak zrobiliśmy w Rozdziale 5) i używać
typów generycznych również w ich definicjach. Listing 10-9 pokazuje strukturę `Point<T>`,
którą zdefiniowaliśmy w Listingu 10-6, z metodą o nazwie `x` zaimplementowaną na niej.

<Listing number="10-9" file-name="src/main.rs" caption="Implementacja metody o nazwie `x` na strukturze `Point<T>`, która zwróci referencję do pola `x` typu `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

Tutaj zdefiniowaliśmy metodę o nazwie `x` na `Point<T>`, która zwraca referencję
do danych w polu `x`.

Zauważ, że musimy zadeklarować `T` zaraz po `impl`, abyśmy mogli użyć `T` do
określenia, że implementujemy metody na typie `Point<T>`. Deklarując
`T` jako typ generyczny po `impl`, Rust może zidentyfikować, że typ w
nawiasach kątowych w `Point` jest typem generycznym, a nie konkretnym typem. Mogliśmy
wybrać inną nazwę dla tego parametru generycznego niż parametr generyczny
zadeklarowany w definicji struktury, ale używanie tej samej nazwy jest
konwencjonalne. Jeśli napiszesz metodę wewnątrz `impl`, która deklaruje typ
generyczny, ta metoda będzie zdefiniowana na każdej instancji typu, bez względu na to, jaki
konkretny typ ostatecznie zastąpi typ generyczny.

Możemy również określić ograniczenia na typy generyczne podczas definiowania metod na
typie. Moglibyśmy, na przykład, zaimplementować metody tylko na instancjach `Point<f32>`,
a nie na instancjach `Point<T>` z dowolnym typem generycznym. W Listingu 10-10
używamy konkretnego typu `f32`, co oznacza, że nie deklarujemy żadnych typów po `impl`.

<Listing number="10-10" file-name="src/main.rs" caption="Blok `impl`, który stosuje się tylko do struktury z określonym konkretnym typem dla generycznego parametru typu `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

Ten kod oznacza, że typ `Point<f32>` będzie miał metodę `distance_from_origin`;
inne instancje `Point<T>`, gdzie `T` nie jest typu `f32`, nie będą
miały tej metody zdefiniowanej. Metoda mierzy, jak daleko nasz punkt jest od
punktu o współrzędnych (0.0, 0.0) i używa operacji matematycznych, które są
dostępne tylko dla typów zmiennoprzecinkowych.

Generyczne parametry typu w definicji struktury nie zawsze są takie same jak te,
których używasz w sygnaturach metod tej samej struktury. Listing 10-11 używa typów
generycznych `X1` i `Y1` dla struktury `Point` oraz `X2` i `Y2` dla sygnatury
metody `mixup`, aby uczynić przykład jaśniejszym. Metoda tworzy nową instancję `Point`
z wartością `x` z `self` `Point` (typu `X1`) i wartością `y`
z przekazanego `Point` (typu `Y2`).

<Listing number="10-11" file-name="src/main.rs" caption="Metoda, która używa typów generycznych różnych od definicji jej struktury">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

W `main` zdefiniowaliśmy `Point`, który ma `i32` dla `x` (z wartością `5`)
i `f64` dla `y` (z wartością `10.4`). Zmienna `p2` jest strukturą `Point`,
która ma wycinek ciągu dla `x` (z wartością `"Hello"`) i `char` dla `y`
(z wartością `c`). Wywołanie `mixup` na `p1` z argumentem `p2` daje nam `p3`,
który będzie miał `i32` dla `x`, ponieważ `x` pochodzi z `p1`. Zmienna `p3`
będzie miała `char` dla `y`, ponieważ `y` pochodzi z `p2`. Wywołanie makra `println!`
wypisze `p3.x = 5, p3.y = c`.

Celem tego przykładu jest zademonstrowanie sytuacji, w której niektóre parametry
generyczne są deklarowane z `impl`, a niektóre są deklarowane z definicją
metody. Tutaj parametry generyczne `X1` i `Y1` są deklarowane po
`impl`, ponieważ idą z definicją struktury. Parametry generyczne `X2`
i `Y2` są deklarowane po `fn mixup`, ponieważ są istotne tylko dla
metody.

### Wydajność kodu używającego generyków

Możesz się zastanawiać, czy jest koszt w czasie wykonania przy używaniu generycznych
parametrów typu. Dobra wiadomość jest taka, że używanie typów generycznych nie sprawi, że twój program
będzie działał wolniej niż z konkretnymi typami.

Rust osiąga to przez wykonywanie monomorfizacji kodu używającego
generyków w czasie kompilacji. _Monomorfizacja_ to proces zamiany kodu generycznego
na konkretny kod przez wypełnienie konkretnych typów, które są używane podczas
kompilacji. W tym procesie kompilator robi odwrotność kroków, których użyliśmy
do stworzenia funkcji generycznej w Listingu 10-5: Kompilator patrzy na wszystkie
miejsca, gdzie kod generyczny jest wywoływany, i generuje kod dla konkretnych typów,
z którymi kod generyczny jest wywoływany.

Przyjrzyjmy się, jak to działa, używając generycznego enuma `Option<T>` z biblioteki
standardowej:

```rust
let integer = Some(5);
let float = Some(5.0);
```

Gdy Rust kompiluje ten kod, wykonuje monomorfizację. Podczas tego
procesu kompilator odczytuje wartości, które zostały użyte w instancjach `Option<T>`,
i identyfikuje dwa rodzaje `Option<T>`: Jeden to `i32`, a drugi
to `f64`. W związku z tym rozszerza generyczną definicję `Option<T>` na dwie
definicje wyspecjalizowane dla `i32` i `f64`, zastępując w ten sposób definicję generyczną
konkretnymi.

Zmonomorfizowana wersja kodu wygląda podobnie do następującej (kompilator
używa innych nazw niż te, których używamy tutaj dla ilustracji):

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

Generyczny `Option<T>` jest zastąpiony konkretnymi definicjami utworzonymi przez
kompilator. Ponieważ Rust kompiluje kod generyczny do kodu, który określa
typ w każdej instancji, nie płacimy żadnego kosztu w czasie wykonania za używanie generyków. Gdy kod
działa, wykonuje się tak samo, jakbyśmy zduplikowali każdą definicję
ręcznie. Proces monomorfizacji sprawia, że generyki Rusta są niezwykle wydajne
w czasie wykonania.

