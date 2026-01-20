## Makra

Używaliśmy makr takich jak `println!` w całej tej książce, ale nie zbadaliśmy w
pełni, czym jest makro i jak działa. Termin _makro_ odnosi się do rodziny funkcji
w Rust — makr deklaratywnych z `macro_rules!` i trzech rodzajów makr proceduralnych:

- Niestandardowe makra `#[derive]`, które określają kod dodany za pomocą atrybutu
  `derive` używanego na strukturach i enumach
- Makra podobne do atrybutów, które definiują niestandardowe atrybuty używalne na
  dowolnym elemencie
- Makra podobne do funkcji, które wyglądają jak wywołania funkcji, ale operują na
  tokenach określonych jako ich argument

Porozmawiamy o każdym z nich po kolei, ale najpierw przyjrzyjmy się, dlaczego w
ogóle potrzebujemy makr, gdy już mamy funkcje.

### Różnica Między Makrami a Funkcjami

Fundamentalnie makra są sposobem pisania kodu, który pisze inny kod, co jest
znane jako _metaprogramowanie_. W Dodatku C omawiamy atrybut `derive`, który
generuje implementację różnych cech dla ciebie. Używaliśmy również makr
`println!` i `vec!` w całej książce. Wszystkie te makra _rozwijają się_, aby
wyprodukować więcej kodu niż kod, który napisałeś ręcznie.

Metaprogramowanie jest przydatne do zmniejszenia ilości kodu, który musisz
napisać i utrzymywać, co jest również jedną z ról funkcji. Jednak makra mają
pewne dodatkowe moce, których funkcje nie mają.

Sygnatura funkcji musi zadeklarować liczbę i typ parametrów, które ma funkcja.
Makra, z drugiej strony, mogą przyjmować zmienną liczbę parametrów: możemy
wywołać `println!("hello")` z jednym argumentem lub `println!("hello {}",
name)` z dwoma argumentami. Również makra są rozwijane, zanim kompilator
zinterpretuje znaczenie kodu, więc makro może, na przykład, zaimplementować
cechę na danym typie. Funkcja nie może, ponieważ jest wywoływana w czasie
wykonania, a cecha musi być zaimplementowana w czasie kompilacji.

Wadą implementacji makra zamiast funkcji jest to, że definicje makr są bardziej
złożone niż definicje funkcji, ponieważ piszesz kod Rust, który pisze kod Rust.
Ze względu na to pośrednictwo definicje makr są ogólnie trudniejsze do
przeczytania, zrozumienia i utrzymania niż definicje funkcji.

Inną ważną różnicą między makrami a funkcjami jest to, że musisz zdefiniować
makra lub wprowadzić je do zakresu _przed_ ich wywołaniem w pliku, w
przeciwieństwie do funkcji, które możesz zdefiniować gdziekolwiek i wywołać
gdziekolwiek.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

### Makra Deklaratywne dla Ogólnego Metaprogramowania

Najczęściej używaną formą makr w Rust jest _makro deklaratywne_. Są one również
czasami nazywane "makrami przez przykład", "makrami `macro_rules!`" lub po
prostu "makrami". W swojej istocie makra deklaratywne pozwalają ci napisać coś
podobnego do wyrażenia `match` w Rust. Jak omówiono w Rozdziale 6, wyrażenia
`match` to struktury kontrolne, które przyjmują wyrażenie, porównują wynikową
wartość wyrażenia do wzorców, a następnie uruchamiają kod powiązany z pasującym
wzorcem. Makra również porównują wartość do wzorców, które są powiązane z
konkretnym kodem: w tej sytuacji wartością jest literalny kod źródłowy Rust
przekazany do makra; wzorce są porównywane ze strukturą tego kodu źródłowego; a
kod powiązany z każdym wzorcem, gdy pasuje, zastępuje kod przekazany do makra.
To wszystko dzieje się podczas kompilacji.

Aby zdefiniować makro, używasz konstrukcji `macro_rules!`. Zbadajmy, jak używać
`macro_rules!`, patrząc na to, jak zdefiniowane jest makro `vec!`. Rozdział 8
omówił, jak możemy użyć makra `vec!`, aby utworzyć nowy wektor z konkretnymi
wartościami. Na przykład następujące makro tworzy nowy wektor zawierający trzy
liczby całkowite:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

Moglibyśmy również użyć makra `vec!`, aby stworzyć wektor dwóch liczb całkowitych
lub wektor pięciu wycinków ciągów. Nie moglibyśmy użyć funkcji, aby zrobić to
samo, ponieważ nie znalibyśmy liczby ani typu wartości z góry.

Listing 20-35 pokazuje nieco uproszczoną definicję makra `vec!`.

<Listing number="20-35" file-name="src/lib.rs" caption="Uproszczona wersja definicji makra `vec!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> Uwaga: Rzeczywista definicja makra `vec!` w bibliotece standardowej zawiera
> kod do wstępnej alokacji odpowiedniej ilości pamięci z góry. Ten kod jest
> optymalizacją, której nie zawieramy tutaj, aby przykład był prostszy.

Adnotacja `#[macro_export]` wskazuje, że to makro powinno być udostępnione za
każdym razem, gdy skrzynia, w której makro jest zdefiniowane, jest wprowadzana
do zakresu. Bez tej adnotacji makro nie może być wprowadzone do zakresu.

Następnie rozpoczynamy definicję makra za pomocą `macro_rules!` i nazwy makra,
które definiujemy _bez_ wykrzyknika. Nazwa, w tym przypadku `vec`, jest
następowana przez nawiasy klamrowe oznaczające ciało definicji makra.

Struktura w ciele `vec!` jest podobna do struktury wyrażenia `match`. Tutaj
mamy jedno ramię ze wzorcem `( $( $x:expr ),* )`, po którym następuje `=>` i
blok kodu powiązany z tym wzorcem. Jeśli wzorzec pasuje, powiązany blok kodu
zostanie wyemitowany. Biorąc pod uwagę, że to jest jedyny wzorzec w tym makrze,
istnieje tylko jeden prawidłowy sposób dopasowania; każdy inny wzorzec
spowoduje błąd. Bardziej złożone makra będą miały więcej niż jedno ramię.

Prawidłowa składnia wzorca w definicjach makr różni się od składni wzorca
omówionej w Rozdziale 19, ponieważ wzorce makr są dopasowywane do struktury
kodu Rust, a nie wartości. Przejdźmy przez to, co oznaczają części wzorca w
Listingu 20-29; pełną składnię wzorca makra można znaleźć w [Rust
Reference][ref].

Najpierw używamy zestawu nawiasów, aby objąć cały wzorzec. Używamy znaku dolara
(`$`), aby zadeklarować zmienną w systemie makr, która będzie zawierać kod Rust
pasujący do wzorca. Znak dolara wyjaśnia, że to jest zmienna makra, a nie
zwykła zmienna Rust. Następnie pojawia się zestaw nawiasów, który przechwytuje
wartości pasujące do wzorca w nawiasach do użycia w kodzie zastępczym. W `$()`
jest `$x:expr`, który pasuje do dowolnego wyrażenia Rust i nadaje wyrażeniu
nazwę `$x`.

Przecinek następujący po `$()` wskazuje, że literalny znak separatora przecinka
musi pojawić się między każdą instancją kodu, który pasuje do kodu w `$()`.
`*` określa, że wzorzec pasuje do zera lub więcej tego, co poprzedza `*`.

Gdy wywołujemy to makro z `vec![1, 2, 3];`, wzorzec `$x` pasuje trzy razy z
trzema wyrażeniami `1`, `2` i `3`.

Teraz przyjrzyjmy się wzorcowi w ciele kodu powiązanego z tym ramieniem:
`temp_vec.push()` w `$()*` jest generowane dla każdej części, która pasuje do
`$()` we wzorcu zero lub więcej razy w zależności od tego, ile razy wzorzec
pasuje. `$x` jest zastępowane każdym dopasowanym wyrażeniem. Gdy wywołujemy to
makro z `vec![1, 2, 3];`, kod wygenerowany, który zastępuje to wywołanie makra,
będzie następujący:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

Zdefiniowaliśmy makro, które może przyjąć dowolną liczbę argumentów dowolnego
typu i może wygenerować kod, aby utworzyć wektor zawierający określone elementy.

Aby dowiedzieć się więcej o tym, jak pisać makra, skonsultuj się z dokumentacją
online lub innymi zasobami, takimi jak ["The Little Book of Rust
Macros"][tlborm] rozpoczęta przez Daniela Keepa i kontynuowana przez Lukasa
Wirtha.

### Makra Proceduralne do Generowania Kodu z Atrybutów

Drugą formą makr jest makro proceduralne, które działa bardziej jak funkcja (i
jest typem procedury). _Makra proceduralne_ przyjmują pewien kod jako wejście,
operują na tym kodzie i produkują pewien kod jako wyjście, zamiast dopasowywać
do wzorców i zastępować kod innym kodem, jak robią makra deklaratywne. Trzy
rodzaje makr proceduralnych to niestandardowe `derive`, podobne do atrybutów i
podobne do funkcji, i wszystkie działają w podobny sposób.

Tworząc makra proceduralne, definicje muszą znajdować się we własnej skrzyni ze
specjalnym typem skrzyni. Jest to ze względu na złożone przyczyny techniczne,
które mamy nadzieję wyeliminować w przyszłości. W Listingu 20-36 pokazujemy,
jak zdefiniować makro proceduralne, gdzie `some_attribute` jest symbolem
zastępczym dla użycia konkretnej odmiany makra.

<Listing number="20-36" file-name="src/lib.rs" caption="Przykład definiowania makra proceduralnego">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

Funkcja, która definiuje makro proceduralne, przyjmuje `TokenStream` jako
wejście i produkuje `TokenStream` jako wyjście. Typ `TokenStream` jest
zdefiniowany przez skrzynię `proc_macro`, która jest dołączona do Rusta i
reprezentuje sekwencję tokenów. To jest rdzeń makra: kod źródłowy, na którym
operuje makro, tworzy wejściowy `TokenStream`, a kod, który produkuje makro, to
wyjściowy `TokenStream`. Funkcja ma również dołączony atrybut, który określa,
jaki rodzaj makra proceduralnego tworzymy. Możemy mieć wiele rodzajów makr
proceduralnych w tej samej skrzyni.

Przyjrzyjmy się różnym rodzajom makr proceduralnych. Zaczniemy od niestandardowego
makra `derive`, a następnie wyjaśnimy małe różnice, które czynią inne formy
innymi.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

### Niestandardowe Makra `derive`

Stwórzmy skrzynię o nazwie `hello_macro`, która definiuje cechę o nazwie
`HelloMacro` z jedną powiązaną funkcją o nazwie `hello_macro`. Zamiast zmuszać
naszych użytkowników do implementacji cechy `HelloMacro` dla każdego z ich
typów, dostarczymy makro proceduralne, aby użytkownicy mogli adnotować swój typ
za pomocą `#[derive(HelloMacro)]`, aby uzyskać domyślną implementację funkcji
`hello_macro`. Domyślna implementacja wypisze `Hello, Macro! My name is
TypeName!`, gdzie `TypeName` to nazwa typu, na którym ta cecha została
zdefiniowana. Innymi słowy, napiszemy skrzynię, która umożliwi innemu
programiście napisanie kodu jak Listing 20-37 używając naszej skrzyni.

<Listing number="20-37" file-name="src/main.rs" caption="Kod, który użytkownik naszej skrzyni będzie mógł napisać, używając naszego makra proceduralnego">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

Ten kod wypisze `Hello, Macro! My name is Pancakes!`, gdy skończymy. Pierwszym
krokiem jest utworzenie nowej skrzyni bibliotecznej, w ten sposób:

```console
$ cargo new hello_macro --lib
```

Następnie w Listingu 20-38 zdefiniujemy cechę `HelloMacro` i jej powiązaną
funkcję.

<Listing file-name="src/lib.rs" number="20-38" caption="Prosta cecha, której użyjemy z makrem `derive`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

Mamy cechę i jej funkcję. W tym momencie użytkownik naszej skrzyni mógłby
zaimplementować cechę, aby osiągnąć pożądaną funkcjonalność, jak w Listingu 20-39.

<Listing number="20-39" file-name="src/main.rs" caption="Jak wyglądałoby, gdyby użytkownicy napisali ręczną implementację cechy `HelloMacro`">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

Jednak musieliby napisać blok implementacji dla każdego typu, którego chcieliby
użyć z `hello_macro`; chcemy oszczędzić im tej pracy.

Dodatkowo nie możemy jeszcze dostarczyć funkcji `hello_macro` z domyślną
implementacją, która wypisze nazwę typu, na którym cecha jest zaimplementowana:
Rust nie ma możliwości refleksji, więc nie może wyszukać nazwy typu w czasie
wykonania. Potrzebujemy makra, aby wygenerować kod w czasie kompilacji.

Następnym krokiem jest zdefiniowanie makra proceduralnego. W czasie pisania tego
makra proceduralne muszą być we własnej skrzyni. Ostatecznie to ograniczenie
może zostać zniesione. Konwencja strukturyzowania skrzyń i skrzyń makr jest
następująca: dla skrzyni o nazwie `foo`, niestandardowa skrzynia makra
proceduralnego `derive` nazywa się `foo_derive`. Zacznijmy nową skrzynię o
nazwie `hello_macro_derive` wewnątrz naszego projektu `hello_macro`:

```console
$ cargo new hello_macro_derive --lib
```

Nasze dwie skrzynie są ściśle powiązane, więc tworzymy skrzynię makra
proceduralnego w katalogu naszej skrzyni `hello_macro`. Jeśli zmienimy cechę
w `hello_macro`, będziemy musieli również zmienić implementację makra
proceduralnego w `hello_macro_derive`. Dwie skrzynie będą musiały być
publikowane oddzielnie, a programiści używający tych skrzyń będą musieli dodać
obie jako zależności i wprowadzić obie do zakresu. Moglibyśmy zamiast tego
sprawić, aby skrzynia `hello_macro` używała `hello_macro_derive` jako
zależności i ponownie eksportowała kod makra proceduralnego. Jednak sposób, w
jaki ustrukturyzowaliśmy projekt, umożliwia programistom używanie `hello_macro`,
nawet jeśli nie chcą funkcjonalności `derive`.

Musimy zadeklarować skrzynię `hello_macro_derive` jako skrzynię makra
proceduralnego. Będziemy również potrzebować funkcjonalności ze skrzyń `syn` i
`quote`, jak zobaczysz za chwilę, więc musimy dodać je jako zależności. Dodaj
następujące do pliku _Cargo.toml_ dla `hello_macro_derive`:

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

Aby rozpocząć definiowanie makra proceduralnego, umieść kod z Listingu 20-40 w
swoim pliku _src/lib.rs_ dla skrzyni `hello_macro_derive`. Zauważ, że ten kod
nie skompiluje się, dopóki nie dodamy definicji funkcji `impl_hello_macro`.

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="Kod, którego większość skrzyń makr proceduralnych będzie wymagać, aby przetwarzać kod Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

Zauważ, że podzieliliśmy kod na funkcję `hello_macro_derive`, która jest
odpowiedzialna za parsowanie `TokenStream`, i funkcję `impl_hello_macro`, która
jest odpowiedzialna za przekształcanie drzewa składni: to czyni pisanie makra
proceduralnego wygodniejszym. Kod w funkcji zewnętrznej (`hello_macro_derive` w
tym przypadku) będzie taki sam dla prawie każdej skrzyni makra proceduralnego,
którą zobaczysz lub utworzysz. Kod, który określisz w ciele funkcji wewnętrznej
(`impl_hello_macro` w tym przypadku), będzie inny w zależności od celu twojego
makra proceduralnego.

Wprowadziliśmy trzy nowe skrzynie: `proc_macro`, [`syn`][syn]<!-- ignore --> i
[`quote`][quote]<!-- ignore -->. Skrzynia `proc_macro` jest dostarczana z
Rustem, więc nie musieliśmy dodawać jej do zależności w _Cargo.toml_. Skrzynia
`proc_macro` to API kompilatora, które pozwala nam czytać i manipulować kodem
Rust z naszego kodu.

Skrzynia `syn` parsuje kod Rust z ciągu do struktury danych, na której możemy
wykonywać operacje. Skrzynia `quote` zamienia struktury danych `syn` z powrotem
w kod Rust. Te skrzynie znacznie upraszczają parsowanie dowolnego rodzaju kodu
Rust, który możemy chcieć obsłużyć: pisanie pełnego parsera dla kodu Rust nie
jest prostym zadaniem.

Funkcja `hello_macro_derive` zostanie wywołana, gdy użytkownik naszej biblioteki
określi `#[derive(HelloMacro)]` na typie. Jest to możliwe, ponieważ adnotowaliśmy
funkcję `hello_macro_derive` tutaj za pomocą `proc_macro_derive` i określiliśmy
nazwę `HelloMacro`, która pasuje do nazwy naszej cechy; to jest konwencja, którą
podąża większość makr proceduralnych.

Funkcja `hello_macro_derive` najpierw konwertuje `input` z `TokenStream` na
strukturę danych, którą możemy następnie interpretować i wykonywać na niej
operacje. Tu wchodzi w grę `syn`. Funkcja `parse` w `syn` przyjmuje
`TokenStream` i zwraca strukturę `DeriveInput` reprezentującą sparsowany kod
Rust. Listing 20-41 pokazuje istotne części struktury `DeriveInput`, którą
otrzymujemy z parsowania ciągu `struct Pancakes;`.

<Listing number="20-41" caption="Instancja `DeriveInput`, którą otrzymujemy podczas parsowania kodu, który ma atrybut makra w Listingu 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

Pola tej struktury pokazują, że sparsowany kod Rust to struktura jednostkowa z
`ident` (_identyfikatorem_, oznaczającym nazwę) `Pancakes`. Na tej strukturze
jest więcej pól opisujących wszystkie rodzaje kodu Rust; sprawdź [dokumentację
`syn` dla `DeriveInput`][syn-docs] po więcej informacji.

Wkrótce zdefiniujemy funkcję `impl_hello_macro`, w której zbudujemy nowy kod
Rust, który chcemy dołączyć. Ale zanim to zrobimy, zauważ, że wyjście dla
naszego makra `derive` jest również `TokenStream`. Zwrócony `TokenStream` jest
dodawany do kodu, który piszą użytkownicy naszej skrzyni, więc gdy kompilują
swoją skrzynię, otrzymają dodatkową funkcjonalność, którą dostarczamy w
zmodyfikowanym `TokenStream`.

Mogłeś zauważyć, że wywołujemy `unwrap`, aby spowodować panikę funkcji
`hello_macro_derive`, jeśli wywołanie funkcji `syn::parse` się nie powiedzie.
Konieczne jest, aby nasze makro proceduralne panikowało przy błędach, ponieważ
funkcje `proc_macro_derive` muszą zwracać `TokenStream`, a nie `Result`, aby
być zgodne z API makra proceduralnego. Uprościliśmy ten przykład, używając
`unwrap`; w kodzie produkcyjnym powinieneś dostarczyć bardziej szczegółowe
komunikaty błędów o tym, co poszło nie tak, używając `panic!` lub `expect`.

Teraz, gdy mamy kod do zamiany adnotowanego kodu Rust z `TokenStream` na
instancję `DeriveInput`, wygenerujmy kod, który implementuje cechę `HelloMacro`
na adnotowanym typie, jak pokazano w Listingu 20-42.

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="Implementacja cechy `HelloMacro` używając sparsowanego kodu Rust">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

Otrzymujemy instancję struktury `Ident` zawierającą nazwę (identyfikator)
adnotowanego typu używając `ast.ident`. Struktura w Listingu 20-41 pokazuje, że
gdy uruchamiamy funkcję `impl_hello_macro` na kodzie w Listingu 20-37, `ident`,
który otrzymamy, będzie miał pole `ident` z wartością `"Pancakes"`. Zatem
zmienna `name` w Listingu 20-42 będzie zawierać instancję struktury `Ident`,
która, gdy wypisana, będzie ciągiem `"Pancakes"`, nazwą struktury w Listingu
20-37.

Makro `quote!` pozwala nam zdefiniować kod Rust, który chcemy zwrócić. Kompilator
oczekuje czegoś innego niż bezpośredni wynik wykonania makra `quote!`, więc
musimy przekonwertować to na `TokenStream`. Robimy to, wywołując metodę `into`,
która konsumuje tę pośrednią reprezentację i zwraca wartość wymaganego typu
`TokenStream`.

Makro `quote!` zapewnia również bardzo fajną mechanikę szablonów: możemy
wprowadzić `#name`, a `quote!` zastąpi to wartością w zmiennej `name`. Możesz
nawet wykonać pewne powtórzenia podobne do sposobu, w jaki działają zwykłe makra.
Sprawdź [dokumentację skrzyni `quote`][quote-docs] po dokładne wprowadzenie.

Chcemy, aby nasze makro proceduralne wygenerowało implementację naszej cechy
`HelloMacro` dla typu, który użytkownik adnotował, który możemy uzyskać używając
`#name`. Implementacja cechy ma jedną funkcję `hello_macro`, której ciało
zawiera funkcjonalność, którą chcemy dostarczyć: wypisanie `Hello, Macro! My
name is`, a następnie nazwy adnotowanego typu.

Makro `stringify!` używane tutaj jest wbudowane w Rust. Przyjmuje wyrażenie
Rust, takie jak `1 + 2`, i w czasie kompilacji zamienia wyrażenie w literał
ciągu, taki jak `"1 + 2"`. To różni się od `format!` lub `println!`, które są
makrami, które oceniają wyrażenie, a następnie zamieniają wynik w `String`.
Istnieje możliwość, że wejście `#name` może być wyrażeniem do wypisania
dosłownie, więc używamy `stringify!`. Użycie `stringify!` również oszczędza
alokację, konwertując `#name` na literał ciągu w czasie kompilacji.

W tym momencie `cargo build` powinno zakończyć się pomyślnie zarówno w
`hello_macro`, jak i `hello_macro_derive`. Podłączmy te skrzynie do kodu w
Listingu 20-37, aby zobaczyć makro proceduralne w akcji! Utwórz nowy projekt
binarny w swoim katalogu _projects_ używając `cargo new pancakes`. Musimy dodać
`hello_macro` i `hello_macro_derive` jako zależności w _Cargo.toml_ skrzyni
`pancakes`. Jeśli publikujesz swoje wersje `hello_macro` i `hello_macro_derive`
na [crates.io](https://crates.io/)<!-- ignore -->, byłyby to zwykłe zależności;
jeśli nie, możesz określić je jako zależności `path` w następujący sposób:

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

Umieść kod z Listingu 20-37 w _src/main.rs_ i uruchom `cargo run`: powinno
wypisać `Hello, Macro! My name is Pancakes!`. Implementacja cechy `HelloMacro` z
makra proceduralnego została dołączona bez potrzeby implementacji jej przez
skrzynię `pancakes`; `#[derive(HelloMacro)]` dodało implementację cechy.

Następnie zbadajmy, jak inne rodzaje makr proceduralnych różnią się od
niestandardowych makr `derive`.

### Makra Podobne do Atrybutów

Makra podobne do atrybutów są podobne do niestandardowych makr `derive`, ale
zamiast generować kod dla atrybutu `derive`, pozwalają ci tworzyć nowe atrybuty.
Są również bardziej elastyczne: `derive` działa tylko dla struktur i enumów;
atrybuty mogą być stosowane również do innych elementów, takich jak funkcje. Oto
przykład użycia makra podobnego do atrybutu. Powiedzmy, że masz atrybut o nazwie
`route`, który adnotuje funkcje podczas używania frameworka aplikacji webowej:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

Ten atrybut `#[route]` byłby zdefiniowany przez framework jako makro proceduralne.
Sygnatura funkcji definicji makra wyglądałaby tak:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

Tutaj mamy dwa parametry typu `TokenStream`. Pierwszy jest dla zawartości
atrybutu: część `GET, "/"`. Drugi to ciało elementu, do którego atrybut jest
dołączony: w tym przypadku `fn index() {}` i reszta ciała funkcji.

Poza tym makra podobne do atrybutów działają w ten sam sposób co niestandardowe
makra `derive`: tworzysz skrzynię z typem skrzyni `proc-macro` i implementujesz
funkcję, która generuje kod, który chcesz!

### Makra Podobne do Funkcji

Makra podobne do funkcji definiują makra, które wyglądają jak wywołania funkcji.
Podobnie do makr `macro_rules!`, są bardziej elastyczne niż funkcje; na przykład
mogą przyjmować nieznaną liczbę argumentów. Jednak makra `macro_rules!` mogą być
definiowane tylko za pomocą składni podobnej do match, którą omówiliśmy w sekcji
["Makra Deklaratywne dla Ogólnego Metaprogramowania"][decl]<!-- ignore -->
wcześniej. Makra podobne do funkcji przyjmują parametr `TokenStream`, a ich
definicja manipuluje tym `TokenStream` używając kodu Rust, tak jak robią to dwa
inne typy makr proceduralnych. Przykładem makra podobnego do funkcji jest makro
`sql!`, które może być wywołane w ten sposób:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

To makro parsowałoby instrukcję SQL wewnątrz niego i sprawdzałoby, czy jest
składniowo poprawna, co jest znacznie bardziej złożonym przetwarzaniem niż może
zrobić makro `macro_rules!`. Makro `sql!` byłoby zdefiniowane w ten sposób:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

Ta definicja jest podobna do sygnatury niestandardowego makra `derive`:
otrzymujemy tokeny, które są wewnątrz nawiasów i zwracamy kod, który chcieliśmy
wygenerować.

## Podsumowanie

Uff! Teraz masz w swoim zestawie narzędzi niektóre funkcje Rusta, których
prawdopodobnie nie będziesz często używać, ale będziesz wiedział, że są dostępne
w bardzo konkretnych okolicznościach. Wprowadziliśmy kilka złożonych tematów,
aby gdy napotkasz je w sugestiach komunikatów błędów lub w kodzie innych osób,
będziesz w stanie rozpoznać te koncepcje i składnię. Użyj tego rozdziału jako
odniesienia, które poprowadzi cię do rozwiązań.

Następnie wprowadzimy w praktykę wszystko, co omówiliśmy w całej książce i
zrobimy jeszcze jeden projekt!

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
