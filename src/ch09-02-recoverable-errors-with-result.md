## Błędy odwracalne z `Result`

Większość błędów nie jest na tyle poważna, aby wymagać całkowitego zatrzymania programu.
Czasami, gdy funkcja zawodzi, jest to z powodu, który możesz łatwo zinterpretować
i na który możesz zareagować. Na przykład, jeśli próbujesz otworzyć plik, a operacja zawodzi,
ponieważ plik nie istnieje, możesz chcieć utworzyć plik zamiast
zakończyć proces.

Przypomnij sobie z ["Obsługa potencjalnego niepowodzenia z `Result`"][handle_failure]<!--
ignore --> w Rozdziale 2, że enum `Result` jest zdefiniowany jako mający dwa
warianty, `Ok` i `Err`, w następujący sposób:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` i `E` to generyczne parametry typu: Omówimy generyki bardziej
szczegółowo w Rozdziale 10. To, co musisz teraz wiedzieć, to że `T` reprezentuje
typ wartości, która zostanie zwrócona w przypadku sukcesu w wariancie `Ok`,
a `E` reprezentuje typ błędu, który zostanie zwrócony w przypadku
niepowodzenia w wariancie `Err`. Ponieważ `Result` ma te generyczne parametry
typu, możemy używać typu `Result` i funkcji zdefiniowanych na nim w
wielu różnych sytuacjach, gdzie wartość sukcesu i wartość błędu, które chcemy
zwrócić, mogą się różnić.

Wywołajmy funkcję, która zwraca wartość `Result`, ponieważ funkcja może
zawieść. W Listingu 9-3 próbujemy otworzyć plik.

<Listing number="9-3" file-name="src/main.rs" caption="Otwieranie pliku">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

Typem zwracanym przez `File::open` jest `Result<T, E>`. Generyczny parametr `T`
został wypełniony przez implementację `File::open` typem wartości
sukcesu, `std::fs::File`, który jest uchwytem do pliku. Typ `E` używany w
wartości błędu to `std::io::Error`. Ten typ zwracany oznacza, że wywołanie
`File::open` może się powieść i zwrócić uchwyt do pliku, z którego możemy czytać lub
do którego możemy pisać. Wywołanie funkcji może również zawieść: Na przykład plik może nie
istnieć lub możemy nie mieć uprawnień do dostępu do pliku. Funkcja `File::open`
musi mieć sposób, aby powiedzieć nam, czy się powiodła, czy zawiodła, i jednocześnie
dać nam albo uchwyt do pliku, albo informację o błędzie. Ta
informacja to dokładnie to, co przekazuje enum `Result`.

W przypadku, gdy `File::open` się powiedzie, wartość w zmiennej
`greeting_file_result` będzie instancją `Ok`, która zawiera uchwyt do pliku.
W przypadku, gdy zawiedzie, wartość w `greeting_file_result` będzie
instancją `Err`, która zawiera więcej informacji o rodzaju błędu, który
wystąpił.

Musimy dodać do kodu w Listingu 9-3, aby podjąć różne akcje w zależności
od wartości zwracanej przez `File::open`. Listing 9-4 pokazuje jeden sposób obsługi
`Result` przy użyciu podstawowego narzędzia, wyrażenia `match`, które omówiliśmy w
Rozdziale 6.

<Listing number="9-4" file-name="src/main.rs" caption="Używanie wyrażenia `match` do obsługi wariantów `Result`, które mogą zostać zwrócone">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

Zauważ, że podobnie jak enum `Option`, enum `Result` i jego warianty zostały
wprowadzone do zakresu przez preludium, więc nie musimy określać `Result::`
przed wariantami `Ok` i `Err` w ramionach `match`.

Gdy wynik to `Ok`, ten kod zwróci wewnętrzną wartość `file` z
wariantu `Ok`, a następnie przypiszemy tę wartość uchwytu do pliku do zmiennej
`greeting_file`. Po `match` możemy użyć uchwytu do pliku do czytania lub
pisania.

Drugie ramię `match` obsługuje przypadek, gdy otrzymujemy wartość `Err` z
`File::open`. W tym przykładzie wybraliśmy wywołanie makra `panic!`. Jeśli
nie ma pliku o nazwie _hello.txt_ w naszym bieżącym katalogu i uruchomimy ten
kod, zobaczymy następujące wyjście z makra `panic!`:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

Jak zwykle, to wyjście mówi nam dokładnie, co poszło nie tak.

### Dopasowywanie różnych błędów

Kod w Listingu 9-4 wywoła `panic!` bez względu na to, dlaczego `File::open` zawiódł.
Jednak chcemy podjąć różne akcje dla różnych powodów niepowodzenia. Jeśli
`File::open` zawiódł, ponieważ plik nie istnieje, chcemy utworzyć plik
i zwrócić uchwyt do nowego pliku. Jeśli `File::open` zawiódł z jakiegokolwiek innego
powodu—na przykład, ponieważ nie mieliśmy uprawnień do otwarcia pliku—nadal
chcemy, aby kod wywołał `panic!` w taki sam sposób, jak w Listingu 9-4. W tym celu
dodajemy wewnętrzne wyrażenie `match`, pokazane w Listingu 9-5.

<Listing number="9-5" file-name="src/main.rs" caption="Obsługa różnych rodzajów błędów na różne sposoby">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

Typem wartości, którą `File::open` zwraca wewnątrz wariantu `Err`, jest
`io::Error`, która jest strukturą dostarczoną przez bibliotekę standardową. Ta struktura
ma metodę `kind`, którą możemy wywołać, aby uzyskać wartość `io::ErrorKind`.
Enum `io::ErrorKind` jest dostarczany przez bibliotekę standardową i ma warianty
reprezentujące różne rodzaje błędów, które mogą wynikać z operacji `io`.
Wariant, którego chcemy użyć, to `ErrorKind::NotFound`, który wskazuje,
że plik, który próbujemy otworzyć, jeszcze nie istnieje. Więc dopasowujemy
`greeting_file_result`, ale mamy również wewnętrzne dopasowanie na `error.kind()`.

Warunek, który chcemy sprawdzić w wewnętrznym dopasowaniu, to czy wartość zwrócona
przez `error.kind()` jest wariantem `NotFound` enuma `ErrorKind`. Jeśli tak,
próbujemy utworzyć plik za pomocą `File::create`. Jednak ponieważ `File::create`
również może zawieść, potrzebujemy drugiego ramienia w wewnętrznym wyrażeniu `match`. Gdy
plik nie może zostać utworzony, wypisywany jest inny komunikat błędu. Drugie ramię
zewnętrznego `match` pozostaje takie samo, więc program panikuje przy każdym błędzie oprócz
błędu brakującego pliku.

> #### Alternatywy dla używania `match` z `Result<T, E>`
>
> To dużo `match`! Wyrażenie `match` jest bardzo użyteczne, ale również bardzo
> prymitywne. W Rozdziale 13 dowiesz się o domknięciach, które są używane
> z wieloma metodami zdefiniowanymi na `Result<T, E>`. Te metody mogą być bardziej
> zwięzłe niż używanie `match` przy obsłudze wartości `Result<T, E>` w twoim kodzie.
>
> Na przykład, oto inny sposób na napisanie tej samej logiki, co pokazano w Listingu
> 9-5, tym razem używając domknięć i metody `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> Chociaż ten kod ma takie samo zachowanie jak Listing 9-5, nie zawiera
> żadnych wyrażeń `match` i jest czytelniejszy. Wróć do tego przykładu
> po przeczytaniu Rozdziału 13 i poszukaj metody `unwrap_or_else` w
> dokumentacji biblioteki standardowej. Wiele więcej z tych metod może oczyścić ogromne,
> zagnieżdżone wyrażenia `match`, gdy masz do czynienia z błędami.

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

#### Skróty dla paniki przy błędzie

Używanie `match` działa wystarczająco dobrze, ale może być nieco rozwlekłe i nie zawsze
dobrze komunikuje intencję. Typ `Result<T, E>` ma wiele metod pomocniczych
zdefiniowanych na nim do wykonywania różnych, bardziej specyficznych zadań. Metoda `unwrap` to
metoda skrótowa zaimplementowana tak samo jak wyrażenie `match`, które napisaliśmy w
Listingu 9-4. Jeśli wartość `Result` to wariant `Ok`, `unwrap` zwróci
wartość wewnątrz `Ok`. Jeśli `Result` to wariant `Err`, `unwrap` wywoła
makro `panic!` za nas. Oto przykład `unwrap` w akcji:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

Jeśli uruchomimy ten kod bez pliku _hello.txt_, zobaczymy komunikat błędu z
wywołania `panic!`, które wykonuje metoda `unwrap`:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

Podobnie metoda `expect` pozwala nam również wybrać komunikat błędu `panic!`.
Używanie `expect` zamiast `unwrap` i dostarczanie dobrych komunikatów błędów może przekazać
twoją intencję i ułatwić wyśledzenie źródła paniki. Składnia
`expect` wygląda tak:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

Używamy `expect` w taki sam sposób jak `unwrap`: aby zwrócić uchwyt do pliku lub wywołać
makro `panic!`. Komunikat błędu używany przez `expect` w jego wywołaniu `panic!`
będzie parametrem, który przekazujemy do `expect`, a nie domyślnym
komunikatem `panic!`, którego używa `unwrap`. Oto jak to wygląda:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

W kodzie produkcyjnym większość Rustowców wybiera `expect` zamiast
`unwrap` i daje więcej kontekstu o tym, dlaczego oczekuje się, że operacja zawsze
się powiedzie. W ten sposób, jeśli twoje założenia kiedykolwiek okażą się błędne, masz więcej
informacji do użycia w debugowaniu.

### Propagowanie błędów

Gdy implementacja funkcji wywołuje coś, co może zawieść, zamiast
obsługiwać błąd wewnątrz samej funkcji, możesz zwrócić błąd do
kodu wywołującego, aby mógł zdecydować, co zrobić. Jest to znane jako _propagowanie_
błędu i daje więcej kontroli kodowi wywołującemu, gdzie może być więcej
informacji lub logiki, która dyktuje, jak błąd powinien być obsłużony, niż to, co
masz dostępne w kontekście twojego kodu.

Na przykład Listing 9-6 pokazuje funkcję, która odczytuje nazwę użytkownika z pliku. Jeśli
plik nie istnieje lub nie może być odczytany, ta funkcja zwróci te błędy
do kodu, który wywołał funkcję.

<Listing number="9-6" file-name="src/main.rs" caption="Funkcja, która zwraca błędy do kodu wywołującego używając `match`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

Ta funkcja może być napisana w znacznie krótszy sposób, ale zaczniemy od
robienia dużo tego ręcznie, aby zbadać obsługę błędów; na końcu
pokażemy krótszy sposób. Przyjrzyjmy się najpierw typowi zwracanemu funkcji:
`Result<String, io::Error>`. Oznacza to, że funkcja zwraca
wartość typu `Result<T, E>`, gdzie generyczny parametr `T` został
wypełniony konkretnym typem `String`, a generyczny typ `E` został
wypełniony konkretnym typem `io::Error`.

Jeśli ta funkcja się powiedzie bez żadnych problemów, kod, który wywołuje tę
funkcję, otrzyma wartość `Ok`, która zawiera `String`—`username`, który
ta funkcja odczytała z pliku. Jeśli ta funkcja napotka jakiekolwiek problemy,
kod wywołujący otrzyma wartość `Err`, która zawiera instancję `io::Error`,
która zawiera więcej informacji o tym, jakie były problemy. Wybraliśmy
`io::Error` jako typ zwracany tej funkcji, ponieważ tak się składa, że jest to
typ wartości błędu zwracanej z obu operacji, które wywołujemy w
ciele tej funkcji, które mogą zawieść: funkcja `File::open` i metoda
`read_to_string`.

Ciało funkcji zaczyna się od wywołania funkcji `File::open`. Następnie
obsługujemy wartość `Result` za pomocą `match` podobnego do `match` w Listingu 9-4.
Jeśli `File::open` się powiedzie, uchwyt do pliku w zmiennej wzorca `file`
staje się wartością w zmiennej mutowalnej `username_file` i funkcja
kontynuuje. W przypadku `Err`, zamiast wywoływać `panic!`, używamy słowa kluczowego `return`,
aby wcześnie wyjść z funkcji całkowicie i przekazać wartość błędu
z `File::open`, teraz w zmiennej wzorca `e`, z powrotem do kodu wywołującego jako
wartość błędu tej funkcji.

Więc jeśli mamy uchwyt do pliku w `username_file`, funkcja następnie tworzy nowy
`String` w zmiennej `username` i wywołuje metodę `read_to_string` na
uchwycie do pliku w `username_file`, aby odczytać zawartość pliku do
`username`. Metoda `read_to_string` również zwraca `Result`, ponieważ
może zawieść, nawet jeśli `File::open` się powiódł. Więc potrzebujemy kolejnego `match`, aby
obsłużyć ten `Result`: Jeśli `read_to_string` się powiedzie, to nasza funkcja
się powiodła i zwracamy nazwę użytkownika z pliku, która jest teraz w `username`,
opakowaną w `Ok`. Jeśli `read_to_string` zawiedzie, zwracamy wartość błędu w taki
sam sposób, w jaki zwróciliśmy wartość błędu w `match`, który obsłużył
wartość zwracaną przez `File::open`. Jednak nie musimy jawnie mówić
`return`, ponieważ jest to ostatnie wyrażenie w funkcji.

Kod, który wywołuje ten kod, będzie wtedy obsługiwał otrzymanie albo wartości `Ok`,
która zawiera nazwę użytkownika, albo wartości `Err`, która zawiera `io::Error`. To
zależy od kodu wywołującego, co zrobić z tymi wartościami. Jeśli kod
wywołujący otrzyma wartość `Err`, mógłby wywołać `panic!` i zawiesić program, użyć
domyślnej nazwy użytkownika lub wyszukać nazwę użytkownika z innego miejsca niż plik, na
przykład. Nie mamy wystarczających informacji o tym, co kod wywołujący faktycznie
próbuje zrobić, więc propagujemy wszystkie informacje o sukcesie lub błędzie w górę, aby
mógł je odpowiednio obsłużyć.

Ten wzorzec propagowania błędów jest tak powszechny w Rust, że Rust dostarcza
operator znaku zapytania `?`, aby to ułatwić.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

#### Skrót operatora `?`

Listing 9-7 pokazuje implementację `read_username_from_file`, która ma
taką samą funkcjonalność jak w Listingu 9-6, ale ta implementacja używa operatora `?`.

<Listing number="9-7" file-name="src/main.rs" caption="Funkcja, która zwraca błędy do kodu wywołującego używając operatora `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

`?` umieszczony po wartości `Result` jest zdefiniowany tak, aby działał prawie w taki sam sposób
jak wyrażenia `match`, które zdefiniowaliśmy do obsługi wartości `Result` w
Listingu 9-6. Jeśli wartość `Result` to `Ok`, wartość wewnątrz `Ok`
zostanie zwrócona z tego wyrażenia, a program będzie kontynuował. Jeśli
wartość to `Err`, `Err` zostanie zwrócony z całej funkcji, tak jakbyśmy
użyli słowa kluczowego `return`, tak aby wartość błędu została propagowana do
kodu wywołującego.

Jest różnica między tym, co robi wyrażenie `match` z Listingu 9-6,
a tym, co robi operator `?`: Wartości błędów, na których wywołano operator `?`,
przechodzą przez funkcję `from`, zdefiniowaną w cesze `From` w
bibliotece standardowej, która jest używana do konwersji wartości z jednego typu na inny.
Gdy operator `?` wywołuje funkcję `from`, otrzymany typ błędu jest
konwertowany na typ błędu zdefiniowany w typie zwracanym bieżącej
funkcji. Jest to przydatne, gdy funkcja zwraca jeden typ błędu, aby reprezentować
wszystkie sposoby, w jakie funkcja może zawieść, nawet jeśli części mogą zawieść z wielu różnych
powodów.

Na przykład moglibyśmy zmienić funkcję `read_username_from_file` w Listingu
9-7, aby zwracała niestandardowy typ błędu o nazwie `OurError`, który definiujemy. Jeśli również
zdefiniujemy `impl From<io::Error> for OurError`, aby skonstruować instancję
`OurError` z `io::Error`, to wywołania operatora `?` w ciele
`read_username_from_file` wywołają `from` i skonwertują typy błędów bez
potrzeby dodawania więcej kodu do funkcji.

W kontekście Listingu 9-7 `?` na końcu wywołania `File::open` zwróci
wartość wewnątrz `Ok` do zmiennej `username_file`. Jeśli wystąpi błąd,
operator `?` wyjdzie wcześnie z całej funkcji i przekaże
każdą wartość `Err` do kodu wywołującego. To samo dotyczy `?` na
końcu wywołania `read_to_string`.

Operator `?` eliminuje dużo kodu szablonowego i sprawia, że implementacja tej funkcji
jest prostsza. Moglibyśmy nawet skrócić ten kod dalej przez łańcuchowanie
wywołań metod bezpośrednio po `?`, jak pokazano w Listingu 9-8.

<Listing number="9-8" file-name="src/main.rs" caption="Łańcuchowanie wywołań metod po operatorze `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

Przenieśliśmy utworzenie nowego `String` w `username` na początek
funkcji; ta część się nie zmieniła. Zamiast tworzyć zmienną
`username_file`, połączyliśmy wywołanie `read_to_string` bezpośrednio z
wynikiem `File::open("hello.txt")?`. Nadal mamy `?` na końcu
wywołania `read_to_string` i nadal zwracamy wartość `Ok` zawierającą `username`,
gdy zarówno `File::open`, jak i `read_to_string` się powiodą, zamiast zwracać
błędy. Funkcjonalność jest znowu taka sama jak w Listingu 9-6 i Listingu 9-7;
to tylko inny, bardziej ergonomiczny sposób na jej napisanie.

Listing 9-9 pokazuje sposób, aby uczynić to jeszcze krótszym używając `fs::read_to_string`.

<Listing number="9-9" file-name="src/main.rs" caption="Używanie `fs::read_to_string` zamiast otwierania, a następnie czytania pliku">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

Odczytywanie pliku do ciągu znaków jest dość powszechną operacją, więc biblioteka
standardowa dostarcza wygodną funkcję `fs::read_to_string`, która otwiera
plik, tworzy nowy `String`, odczytuje zawartość pliku, umieszcza zawartość
w tym `String` i go zwraca. Oczywiście używanie `fs::read_to_string`
nie daje nam możliwości wyjaśnienia całej obsługi błędów, więc zrobiliśmy to
dłuższym sposobem najpierw.

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

#### Gdzie używać operatora `?`

Operator `?` może być używany tylko w funkcjach, których typ zwracany jest kompatybilny
z wartością, na której używany jest `?`. Dzieje się tak, ponieważ operator `?` jest zdefiniowany
tak, aby wykonać wczesny zwrot wartości z funkcji, w taki sam sposób
jak wyrażenie `match`, które zdefiniowaliśmy w Listingu 9-6. W Listingu 9-6
`match` używał wartości `Result`, a ramię wczesnego zwrotu zwracało wartość
`Err(e)`. Typ zwracany funkcji musi być `Result`, aby
był kompatybilny z tym `return`.

W Listingu 9-10 przyjrzyjmy się błędowi, który otrzymamy, jeśli użyjemy operatora `?`
w funkcji `main` z typem zwracanym, który jest niekompatybilny z typem
wartości, na której używamy `?`.

<Listing number="9-10" file-name="src/main.rs" caption="Próba użycia `?` w funkcji `main`, która zwraca `()`, nie skompiluje się.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

Ten kod otwiera plik, co może zawieść. Operator `?` następuje po wartości `Result`
zwróconej przez `File::open`, ale ta funkcja `main` ma typ zwracany
`()`, a nie `Result`. Gdy kompilujemy ten kod, otrzymujemy następujący komunikat
błędu:

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

Ten błąd wskazuje, że możemy używać operatora `?` tylko w
funkcji, która zwraca `Result`, `Option` lub inny typ, który implementuje
`FromResidual`.

Aby naprawić błąd, masz dwa wybory. Jeden wybór to zmiana typu zwracanego
twojej funkcji, aby był kompatybilny z wartością, na której używasz operatora `?`,
o ile nie masz ograniczeń, które temu zapobiegają. Drugi wybór to
użycie `match` lub jednej z metod `Result<T, E>` do obsługi `Result<T, E>`
w jakikolwiek odpowiedni sposób.

Komunikat błędu wspomniał również, że `?` może być używany z wartościami `Option<T>`
również. Podobnie jak przy używaniu `?` na `Result`, możesz używać `?` tylko na `Option` w
funkcji, która zwraca `Option`. Zachowanie operatora `?`, gdy jest wywoływany
na `Option<T>`, jest podobne do jego zachowania, gdy jest wywoływany na `Result<T, E>`:
Jeśli wartość to `None`, `None` zostanie zwrócony wcześnie z funkcji w
tym momencie. Jeśli wartość to `Some`, wartość wewnątrz `Some` jest
wynikową wartością wyrażenia, a funkcja kontynuuje. Listing 9-11 ma
przykład funkcji, która znajduje ostatni znak pierwszej linii w
podanym tekście.

<Listing number="9-11" caption="Używanie operatora `?` na wartości `Option<T>`">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

Ta funkcja zwraca `Option<char>`, ponieważ możliwe jest, że tam jest
znak, ale możliwe jest również, że go nie ma. Ten kod przyjmuje
argument wycinka ciągu `text` i wywołuje na nim metodę `lines`, która zwraca
iterator po liniach w ciągu. Ponieważ ta funkcja chce
zbadać pierwszą linię, wywołuje `next` na iteratorze, aby uzyskać pierwszą wartość
z iteratora. Jeśli `text` jest pustym ciągiem, to wywołanie `next` zwróci
`None`, w którym to przypadku używamy `?`, aby zatrzymać i zwrócić `None` z
`last_char_of_first_line`. Jeśli `text` nie jest pustym ciągiem, `next` zwróci
wartość `Some` zawierającą wycinek ciągu pierwszej linii w `text`.

`?` wyodrębnia wycinek ciągu i możemy wywołać `chars` na tym wycinku ciągu,
aby uzyskać iterator jego znaków. Interesuje nas ostatni znak w
tej pierwszej linii, więc wywołujemy `last`, aby zwrócić ostatni element w iteratorze.
To jest `Option`, ponieważ możliwe jest, że pierwsza linia jest pustym
ciągiem; na przykład, jeśli `text` zaczyna się od pustej linii, ale ma znaki na
innych liniach, jak w `"\nhi"`. Jednak jeśli jest ostatni znak w pierwszej
linii, zostanie zwrócony w wariancie `Some`. Operator `?` w środku
daje nam zwięzły sposób na wyrażenie tej logiki, pozwalając nam zaimplementować
funkcję w jednej linii. Gdybyśmy nie mogli użyć operatora `?` na `Option`, musielibyśmy
zaimplementować tę logikę używając więcej wywołań metod lub wyrażenia `match`.

Zauważ, że możesz użyć operatora `?` na `Result` w funkcji, która zwraca
`Result`, i możesz użyć operatora `?` na `Option` w funkcji, która
zwraca `Option`, ale nie możesz mieszać i dopasowywać. Operator `?` nie
skonwertuje automatycznie `Result` na `Option` lub odwrotnie; w tych przypadkach
możesz użyć metod takich jak metoda `ok` na `Result` lub metoda `ok_or` na
`Option`, aby wykonać konwersję jawnie.

Do tej pory wszystkie funkcje `main`, których używaliśmy, zwracają `()`. Funkcja `main` jest
specjalna, ponieważ jest punktem wejścia i wyjścia programu wykonywalnego,
i są ograniczenia co do tego, jaki może być jej typ zwracany, aby program
zachowywał się zgodnie z oczekiwaniami.

Na szczęście `main` może również zwracać `Result<(), E>`. Listing 9-12 ma kod
z Listingu 9-10, ale zmieniliśmy typ zwracany `main` na
`Result<(), Box<dyn Error>>` i dodaliśmy wartość zwracaną `Ok(())` na końcu. Ten
kod teraz się skompiluje.

<Listing number="9-12" file-name="src/main.rs" caption="Zmiana `main`, aby zwracał `Result<(), E>`, pozwala na użycie operatora `?` na wartościach `Result`.">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

Typ `Box<dyn Error>` jest obiektem cechy, o którym porozmawiamy w ["Używanie
obiektów cech do abstrakcji nad wspólnym zachowaniem"][trait-objects]<!-- ignore -->
w Rozdziale 18. Na razie możesz odczytać `Box<dyn Error>` jako "dowolny rodzaj
błędu". Używanie `?` na wartości `Result` w funkcji `main` z typem błędu
`Box<dyn Error>` jest dozwolone, ponieważ pozwala na wczesne zwrócenie dowolnej wartości `Err`.
Nawet jeśli ciało tej funkcji `main` będzie kiedykolwiek zwracać tylko
błędy typu `std::io::Error`, przez określenie `Box<dyn Error>`, ta sygnatura
będzie nadal poprawna, nawet jeśli więcej kodu, który zwraca inne błędy, zostanie
dodane do ciała `main`.

Gdy funkcja `main` zwraca `Result<(), E>`, program wykonywalny zakończy się z
wartością `0`, jeśli `main` zwróci `Ok(())`, i zakończy się z wartością niezerową, jeśli
`main` zwróci wartość `Err`. Programy wykonywalne napisane w C zwracają liczby całkowite, gdy
się kończą: Programy, które kończą się pomyślnie, zwracają liczbę całkowitą `0`, a programy,
które kończą się błędem, zwracają jakąś liczbę całkowitą inną niż `0`. Rust również zwraca liczby całkowite z
programów wykonywalnych, aby być kompatybilnym z tą konwencją.

Funkcja `main` może zwracać dowolne typy, które implementują [cechę
`std::process::Termination`][termination]<!-- ignore -->, która zawiera
funkcję `report`, która zwraca `ExitCode`. Zapoznaj się z dokumentacją biblioteki
standardowej, aby uzyskać więcej informacji o implementacji cechy `Termination` dla
twoich własnych typów.

Teraz, gdy omówiliśmy szczegóły wywoływania `panic!` lub zwracania `Result`,
wróćmy do tematu, jak zdecydować, który jest odpowiedni do użycia w których
przypadkach.

[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: ../std/process/trait.Termination.html
