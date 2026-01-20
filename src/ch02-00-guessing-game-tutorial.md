# Programowanie gry zgadywania

Zanurzmy się w Rust, pracując razem nad praktycznym projektem! Ten
rozdział wprowadza Cię do kilku popularnych koncepcji Rusta, pokazując, jak ich używać
w prawdziwym programie. Nauczysz się o `let`, `match`, metodach, funkcjach
powiązanych, zewnętrznych crate i więcej! W następnych rozdziałach zbadamy
te idee bardziej szczegółowo. W tym rozdziale po prostu przećwiczysz
podstawy.

Zaimplementujemy klasyczny problem programistyczny dla początkujących: grę zgadywania. Oto
jak to działa: Program wygeneruje losową liczbę całkowitą między 1 a 100.
Następnie poprosi gracza o wprowadzenie zgadywania. Po wprowadzeniu zgadywania
program wskaże, czy zgadywanie jest za niskie, czy za wysokie. Jeśli zgadywanie jest
poprawne, gra wypisze gratulacyjną wiadomość i zakończy się.

## Konfiguracja nowego projektu

Aby skonfigurować nowy projekt, przejdź do katalogu _projects_, który stworzyłeś w
Rozdziale 1 i stwórz nowy projekt używając Cargo, tak jak to:

```console
$ cargo new guessing_game
$ cd guessing_game
```

Pierwsza komenda, `cargo new`, przyjmuje nazwę projektu (`guessing_game`)
jako pierwszy argument. Druga komenda zmienia na katalog nowego projektu.

Spójrz na wygenerowany plik _Cargo.toml_:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

Jak widziałeś w Rozdziale 1, `cargo new` generuje program "Hello, world!" dla
Ciebie. Sprawdź plik _src/main.rs_:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

Teraz skompilujmy ten program "Hello, world!" i uruchommy go w tym samym kroku
używając komendy `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

Komenda `run` przydaje się, gdy musisz szybko iterować nad projektem,
jak zrobimy w tej grze, szybko testując każdą iterację przed przejściem do
następnej.

Otwórz ponownie plik _src/main.rs_. Będziesz pisać cały kod w tym pliku.

## Przetwarzanie zgadywania

Pierwsza część programu gry zgadywania zapyta o dane wejściowe użytkownika, przetworzy
te dane i sprawdzi, czy dane są w oczekiwanej formie. Na początek
pozwolimy graczowi wprowadzić zgadywanie. Wprowadź kod z Listingu 2-1 do
_src/main.rs_.

<Listing number="2-1" file-name="src/main.rs" caption="Kod, który pobiera zgadywanie od użytkownika i je wypisuje">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

Ten kod zawiera wiele informacji, więc przejdźmy przez niego linia po linii. Aby
uzyskać dane wejściowe użytkownika, a następnie wypisać wynik jako wyjście, musimy wprowadzić
bibliotekę `io` wejścia/wyjścia do zakresu. Biblioteka `io` pochodzi z biblioteki
standardowej, znanej jako `std`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Domyślnie Rust ma zestaw elementów zdefiniowanych w bibliotece standardowej, które
wprowadza do zakresu każdego programu. Ten zestaw nazywa się _prelude_, i
możesz zobaczyć wszystko w nim [w dokumentacji biblioteki standardowej][prelude].

Jeśli typ, którego chcesz użyć, nie jest w prelude, musisz wprowadzić ten typ
do zakresu jawnie za pomocą instrukcji `use`. Używanie biblioteki `std::io`
zapewnia Ci wiele użytecznych funkcji, włączając możliwość akceptowania
danych wejściowych użytkownika.

Jak widziałeś w Rozdziale 1, funkcja `main` jest punktem wejścia do
programu:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

Składnia `fn` deklaruje nową funkcję; nawiasy, `()`, wskazują, że nie ma
parametrów; a nawias klamrowy, `{`, rozpoczyna ciało funkcji.

Jak również nauczyłeś się w Rozdziale 1, `println!` jest macro, które wypisuje łańcuch znaków na
ekran:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

Ten kod wypisuje prompt informujący, czym jest gra i żądający danych wejściowych
od użytkownika.

### Przechowywanie wartości za pomocą zmiennych

Następnie stworzymy _zmienną_ do przechowywania danych wejściowych użytkownika, tak jak to:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

Teraz program staje się interesujący! Dzieje się wiele w tej małej
linii. Używamy instrukcji `let` do stworzenia zmiennej. Oto inny przykład:

```rust,ignore
let apples = 5;
```

Ta linia tworzy nową zmienną o nazwie `apples` i wiąże ją z wartością `5`.
W Rust zmienne są domyślnie niemodyfikowalne, co oznacza, że gdy damy zmiennej
wartość, wartość się nie zmieni. Omówimy tę koncepcję szczegółowo w
sekcji ["Zmienne i modyfikowalność"][variables-and-mutability]<!-- ignore -->
w Rozdziale 3. Aby uczynić zmienną modyfikowalną, dodajemy `mut` przed
nazwą zmiennej:

```rust,ignore
let apples = 5; // niemodyfikowalna
let mut bananas = 5; // modyfikowalna
```

> Uwaga: Składnia `//` rozpoczyna komentarz, który trwa do końca
> linii. Rust ignoruje wszystko w komentarzach. Omówimy komentarze bardziej
> szczegółowo w [Rozdziale 3][comments]<!-- ignore -->.

Wracając do programu gry zgadywania, teraz wiesz, że `let mut guess`
wprowadzi modyfikowalną zmienną o nazwie `guess`. Znak równości (`=`) mówi Rustowi, że
chcemy związać coś ze zmienną teraz. Po prawej stronie znaku równości jest
wartość, z którą `guess` jest związane, która jest wynikiem wywołania
`String::new`, funkcji, która zwraca nową instancję `String`.
[`String`][string]<!-- ignore --> jest typem łańcucha znaków zapewnianym przez bibliotekę
standardową, który jest rozszerzalnym, zakodowanym w UTF-8 fragmentem tekstu.

Składnia `::` w linii `::new` wskazuje, że `new` jest funkcją
powiązaną typu `String`. _Funkcja powiązana_ jest funkcją, która jest
zaimplementowana na typie, w tym przypadku `String`. Ta funkcja `new` tworzy
nowy, pusty łańcuch znaków. Znajdziesz funkcję `new` na wielu typach, ponieważ jest to
popularna nazwa dla funkcji, która tworzy nową wartość jakiegoś rodzaju.

W całości linia `let mut guess = String::new();` stworzyła modyfikowalną
zmienną, która jest obecnie związana z nową, pustą instancją `String`. Uff!

### Odbieranie danych wejściowych użytkownika

Przypomnij, że dołączyliśmy funkcjonalność wejścia/wyjścia z biblioteki
standardowej za pomocą `use std::io;` w pierwszej linii programu. Teraz wywołamy
funkcję `stdin` z modułu `io`, która pozwoli nam obsłużyć dane wejściowe
użytkownika:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Gdybyśmy nie zaimportowali modułu `io` za pomocą `use std::io;` na początku
programu, moglibyśmy nadal użyć funkcji, pisząc to wywołanie funkcji jako
`std::io::stdin`. Funkcja `stdin` zwraca instancję
[`std::io::Stdin`][iostdin]<!-- ignore -->, która jest typem reprezentującym
uchwyt do standardowego wejścia dla Twojego terminala.

Następnie linia `.read_line(&mut guess)` wywołuje metodę [`read_line`][read_line]<!--
ignore --> na uchwycie standardowego wejścia, aby uzyskać dane wejściowe od użytkownika.
Przekazujemy również `&mut guess` jako argument do `read_line`, aby powiedzieć jej, w jakim
łańcuchu znaków przechowywać dane wejściowe użytkownika. Pełnym zadaniem `read_line` jest wzięcie
tego, co użytkownik wpisze do standardowego wejścia i dołączenie tego do łańcucha znaków
(bez nadpisywania jego zawartości), więc przekazujemy ten łańcuch jako
argument. Argument łańcucha musi być modyfikowalny, aby metoda mogła zmienić
zawartość łańcucha.

`&` wskazuje, że ten argument jest _referencją_, która daje Ci sposób na
pozwolenie wielu częściom kodu na dostęp do jednego fragmentu danych bez potrzeby
kopiowania tych danych do pamięci wiele razy. Referencje są złożoną funkcją,
a jedną z głównych zalet Rusta jest to, jak bezpieczne i łatwe jest używanie
referencji. Nie musisz znać wielu tych szczegółów, aby ukończyć ten
program. Na razie wszystko, co musisz wiedzieć, to że, podobnie jak zmienne, referencje są
domyślnie niemodyfikowalne. Dlatego musisz napisać `&mut guess` zamiast
`&guess`, aby uczynić ją modyfikowalną. (Rozdział 4 wyjaśni referencje bardziej
dokładnie.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Obsługa potencjalnej porażki z `Result`

Nadal pracujemy nad tą linią kodu. Teraz omawiamy trzecią linię
tekstu, ale zauważ, że to nadal część pojedynczej logicznej linii kodu. Następna
część to ta metoda:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

Moglibyśmy napisać ten kod jako:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

Jednak jedna długa linia jest trudna do czytania, więc najlepiej ją podzielić. Często
mądrze jest wprowadzić nową linię i inne białe znaki, aby pomóc podzielić długie
linie, gdy wywołujesz metodę ze składnią `.method_name()`. Teraz omówmy,
co ta linia robi.

Jak wspomniano wcześniej, `read_line` umieszcza to, co użytkownik wprowadzi, w łańcuchu znaków,
który jej przekazujemy, ale również zwraca wartość `Result`. [`Result`][result]<!--
ignore --> jest [_typem wyliczeniowym_][enums]<!-- ignore -->, często nazywanym _enum_,
który jest typem, który może być w jednym z wielu możliwych stanów. Nazywamy każdy
możliwy stan _wariantem_.

[Rozdział 6][enums]<!-- ignore --> omówi typy wyliczeniowe bardziej szczegółowo. Celem
tych typów `Result` jest kodowanie informacji o obsłudze błędów.

Warianty `Result` to `Ok` i `Err`. Wariant `Ok` wskazuje, że
operacja się powiodła i zawiera pomyślnie wygenerowaną wartość.
Wariant `Err` oznacza, że operacja się nie powiodła i zawiera informacje
o tym, jak lub dlaczego operacja się nie powiodła.

Wartości typu `Result`, jak wartości dowolnego typu, mają zdefiniowane na
nich metody. Instancja `Result` ma [metodę `expect`][expect]<!-- ignore -->,
którą możesz wywołać. Jeśli ta instancja `Result` jest wartością `Err`, `expect`
spowoduje awarię programu i wyświetli wiadomość, którą przekazałeś jako
argument do `expect`. Jeśli metoda `read_line` zwróci `Err`, prawdopodobnie
byłby to wynik błędu pochodzącego z podstawowego systemu operacyjnego.
Jeśli ta instancja `Result` jest wartością `Ok`, `expect` weźmie wartość zwracaną,
którą `Ok` przechowuje i zwróci tylko tę wartość, abyś mógł
jej użyć. W tym przypadku ta wartość to liczba bajtów w danych wejściowych użytkownika.

Jeśli nie wywołasz `expect`, program się skompiluje, ale otrzymasz ostrzeżenie:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

Rust ostrzega, że nie użyłeś wartości `Result` zwróconej z `read_line`,
wskazując, że program nie obsłużył możliwego błędu.

Właściwym sposobem na stłumienie ostrzeżenia jest faktyczne napisanie kodu obsługi błędów,
ale w naszym przypadku chcemy po prostu, aby ten program się zawiesił, gdy wystąpi problem, więc
możemy użyć `expect`. Nauczysz się o odzyskiwaniu z błędów w [Rozdziale
9][recover]<!-- ignore -->.

### Wypisywanie wartości za pomocą symboli zastępczych `println!`

Oprócz zamykającego nawiasu klamrowego, jest tylko jedna linia do omówienia w
kodzie do tej pory:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

Ta linia wypisuje łańcuch znaków, który teraz zawiera dane wejściowe użytkownika. Zestaw
nawiasów klamrowych `{}` jest symbolem zastępczym: Pomyśl o `{}` jak o małych szczypce kraba, które trzymają
wartość na miejscu. Podczas wypisywania wartości zmiennej, nazwa zmiennej może
znaleźć się wewnątrz nawiasów klamrowych. Podczas wypisywania wyniku ewaluacji
wyrażenia, umieść puste nawiasy klamrowe w łańcuchu formatującym, następnie podążaj za
łańcuchem formatującym z listą wyrażeń oddzielonych przecinkami do wypisania w każdym pustym
symbolu zastępczym nawiasów klamrowych w tej samej kolejności. Wypisywanie zmiennej i wyniku
wyrażenia w jednym wywołaniu `println!` wyglądałoby tak:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

Ten kod wypisałby `x = 5 and y + 2 = 12`.

### Testowanie pierwszej części

Przetestujmy pierwszą część gry zgadywania. Uruchom ją używając `cargo run`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

W tym momencie pierwsza część gry jest gotowa: Pobieramy dane wejściowe z
klawiatury, a następnie je wypisujemy.

## Generowanie tajnej liczby

Następnie musimy wygenerować tajną liczbę, którą użytkownik będzie próbował zgadnąć.
Tajna liczba powinna być inna za każdym razem, aby gra była zabawna do grania
więcej niż raz. Użyjemy losowej liczby między 1 a 100, aby gra
nie była zbyt trudna. Rust nie zawiera jeszcze funkcjonalności losowych liczb w
swojej bibliotece standardowej. Jednak zespół Rusta zapewnia [crate `rand`][randcrate] z tą funkcjonalnością.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Zwiększanie funkcjonalności za pomocą crate

Pamiętaj, że crate jest kolekcją plików kodu źródłowego Rusta. Projekt,
który budowaliśmy, jest binarnym crate, który jest plikiem wykonywalnym. Crate `rand`
jest biblioteką crate, która zawiera kod przeznaczony do użycia w innych
programach i nie może być wykonana samodzielnie.

Koordynacja zewnętrznych crate przez Cargo jest miejscem, gdzie Cargo naprawdę błyszczy. Zanim
będziemy mogli napisać kod, który używa `rand`, musimy zmodyfikować plik _Cargo.toml_, aby
dołączyć crate `rand` jako zależność. Otwórz ten plik teraz i dodaj
następującą linię na dole, pod nagłówkiem sekcji `[dependencies]`, który
Cargo stworzył dla Ciebie. Upewnij się, że określasz `rand` dokładnie tak, jak mamy tutaj, z
tym numerem wersji, lub przykłady kodu w tym tutorialu mogą nie działać:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

W pliku _Cargo.toml_ wszystko, co następuje po nagłówku, jest częścią tej
sekcji, która trwa do momentu rozpoczęcia innej sekcji. W `[dependencies]`
mówisz Cargo, od których zewnętrznych crate zależy Twój projekt i których wersji
tych crate potrzebujesz. W tym przypadku określamy crate `rand` ze
specyfikatorem wersji semantycznej `0.8.5`. Cargo rozumie [Wersjonowanie
Semantyczne][semver]<!-- ignore --> (czasami nazywane _SemVer_), które jest
standardem pisania numerów wersji. Specyfikator `0.8.5` jest faktycznie
skrótem dla `^0.8.5`, co oznacza dowolną wersję, która jest co najmniej 0.8.5, ale
poniżej 0.9.0.

Cargo uważa, że te wersje mają publiczne API kompatybilne z wersją
0.8.5, a ta specyfikacja zapewnia, że otrzymasz najnowsze wydanie poprawki,
które nadal będzie się kompilować z kodem w tym rozdziale. Każda wersja 0.9.0 lub
większa nie ma gwarancji, że będzie miała to samo API, co używają następujące przykłady.

Teraz, bez zmiany żadnego kodu, zbudujmy projekt, jak pokazano w
Listingu 2-2.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="Wynik uruchomienia `cargo build` po dodaniu crate `rand` jako zależności">

```console
$ cargo build
  Updating crates.io index
   Locking 15 packages to latest Rust 1.85.0 compatible versions
    Adding rand v0.8.5 (available: v0.9.0)
 Compiling proc-macro2 v1.0.93
 Compiling unicode-ident v1.0.17
 Compiling libc v0.2.170
 Compiling cfg-if v1.0.0
 Compiling byteorder v1.5.0
 Compiling getrandom v0.2.15
 Compiling rand_core v0.6.4
 Compiling quote v1.0.38
 Compiling syn v2.0.98
 Compiling zerocopy-derive v0.7.35
 Compiling zerocopy v0.7.35
 Compiling ppv-lite86 v0.2.20
 Compiling rand_chacha v0.3.1
 Compiling rand v0.8.5
 Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
  Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.48s
```

</Listing>

Możesz zobaczyć różne numery wersji (ale wszystkie będą kompatybilne z
kodem, dzięki SemVer!) i różne linie (w zależności od systemu
operacyjnego), a linie mogą być w innej kolejności.

Gdy dołączamy zewnętrzną zależność, Cargo pobiera najnowsze wersje
wszystkiego, czego ta zależność potrzebuje z _rejestru_, który jest kopią danych
z [Crates.io][cratesio]. Crates.io jest miejscem, gdzie ludzie w ekosystemie Rusta
publikują swoje projekty Rusta open source dla innych do użycia.

Po zaktualizowaniu rejestru Cargo sprawdza sekcję `[dependencies]` i
pobiera wszystkie wymienione crate, które nie zostały jeszcze pobrane. W tym przypadku,
chociaż wymieniliśmy tylko `rand` jako zależność, Cargo również pobrało inne crate,
od których `rand` zależy, aby działać. Po pobraniu crate Rust je kompiluje,
a następnie kompiluje projekt z dostępnymi zależnościami.

Jeśli natychmiast uruchomisz `cargo build` ponownie bez wprowadzania żadnych zmian,
nie otrzymasz żadnego wyniku poza linią `Finished`. Cargo wie, że już
pobrało i skompilowało zależności, i nie zmieniłeś niczego
o nich w pliku _Cargo.toml_. Cargo również wie, że nie zmieniłeś
niczego w swoim kodzie, więc również tego nie rekompiluje. Nie mając nic do
zrobienia, po prostu się kończy.

Jeśli otworzysz plik _src/main.rs_, wprowadzisz trywialną zmianę, a następnie zapiszesz go i
zbudujesz ponownie, zobaczysz tylko dwie linie wyniku:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

Te linie pokazują, że Cargo tylko aktualizuje kompilację z Twoją małą zmianą do
pliku _src/main.rs_. Twoje zależności się nie zmieniły, więc Cargo wie, że może
ponownie użyć tego, co już pobrało i skompilowało dla nich.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Zapewnianie powtarzalnych kompilacji

Cargo ma mechanizm, który zapewnia, że możesz przebudować ten sam artefakt za każdym
razem, gdy Ty lub ktokolwiek inny buduje Twój kod: Cargo będzie używać tylko wersji
zależności, które określiłeś, dopóki nie wskażesz inaczej. Na przykład, powiedzmy,
że w przyszłym tygodniu wyjdzie wersja 0.8.6 crate `rand`, i ta wersja
zawiera ważną poprawkę błędu, ale również zawiera regresję, która zepsuje
Twój kod. Aby to obsłużyć, Rust tworzy plik _Cargo.lock_ za pierwszym
razem, gdy uruchamiasz `cargo build`, więc teraz mamy to w katalogu _guessing_game_.

Gdy budujesz projekt po raz pierwszy, Cargo ustala wszystkie wersje
zależności, które pasują do kryteriów, a następnie zapisuje je do
pliku _Cargo.lock_. Gdy budujesz projekt w przyszłości, Cargo zobaczy,
że plik _Cargo.lock_ istnieje i użyje wersji tam określonych
zamiast wykonywać całą pracę ustalania wersji ponownie. To pozwala
mieć powtarzalną kompilację automatycznie. Innymi słowy, Twój projekt pozostanie
na 0.8.5, dopóki jawnie nie zaktualizujesz, dzięki plikowi _Cargo.lock_.
Ponieważ plik _Cargo.lock_ jest ważny dla powtarzalnych kompilacji, często jest
sprawdzany do kontroli źródła z resztą kodu w Twoim projekcie.

#### Aktualizowanie crate, aby uzyskać nową wersję

Gdy _chcesz_ zaktualizować crate, Cargo zapewnia komendę `update`,
która zignoruje plik _Cargo.lock_ i ustali wszystkie najnowsze wersje,
które pasują do Twoich specyfikacji w _Cargo.toml_. Cargo następnie zapisze te
wersje do pliku _Cargo.lock_. W przeciwnym razie, domyślnie, Cargo będzie tylko szukać
wersji większych niż 0.8.5 i mniejszych niż 0.9.0. Jeśli crate `rand` wydał
dwie nowe wersje 0.8.6 i 0.999.0, zobaczyłbyś następujące, gdybyś
uruchomił `cargo update`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new 0.8.x version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.85.0 compatible version
    Updating rand v0.8.5 -> v0.8.6 (available: v0.999.0)
```

Cargo ignoruje wydanie 0.999.0. W tym momencie zauważyłbyś również
zmianę w pliku _Cargo.lock_ notującą, że wersja crate `rand`,
której teraz używasz, to 0.8.6. Aby użyć wersji `rand` 0.999.0 lub dowolnej wersji w
serii 0.999._x_, musiałbyś zaktualizować plik _Cargo.toml_, aby wyglądał tak
zamiast tego (nie rób faktycznie tej zmiany, ponieważ następujące przykłady zakładają,
że używasz `rand` 0.8):

```toml
[dependencies]
rand = "0.999.0"
```

Następnym razem, gdy uruchomisz `cargo build`, Cargo zaktualizuje rejestr dostępnych crate
i ponownie oceni Twoje wymagania `rand` zgodnie z nową wersją,
którą określiłeś.

Jest wiele więcej do powiedzenia o [Cargo][doccargo]<!-- ignore --> i [jego
ekosystemie][doccratesio]<!-- ignore -->, o czym porozmawiamy w Rozdziale 14, ale
na razie to wszystko, co musisz wiedzieć. Cargo bardzo ułatwia ponowne używanie
bibliotek, więc Rustaceanie są w stanie pisać mniejsze projekty, które są złożone
z wielu pakietów.

### Generowanie losowej liczby

Zacznijmy używać `rand` do wygenerowania liczby do zgadnięcia. Następnym krokiem jest
zaktualizowanie _src/main.rs_, jak pokazano w Listingu 2-3.

<Listing number="2-3" file-name="src/main.rs" caption="Dodawanie kodu do generowania losowej liczby">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

Najpierw dodajemy linię `use rand::Rng;`. Trait `Rng` definiuje metody, które
generatory liczb losowych implementują, i ten trait musi być w zakresie, abyśmy mogli
używać tych metod. Rozdział 10 omówi trait szczegółowo.

Następnie dodajemy dwie linie w środku. W pierwszej linii wywołujemy
funkcję `rand::thread_rng`, która daje nam konkretny generator liczb
losowych, którego będziemy używać: taki, który jest lokalny dla bieżącego wątku
wykonania i jest zasilany przez system operacyjny. Następnie wywołujemy metodę `gen_range`
na generatorze liczb losowych. Ta metoda jest zdefiniowana przez trait `Rng`,
który wprowadziliśmy do zakresu za pomocą instrukcji `use rand::Rng;`.
Metoda `gen_range` przyjmuje wyrażenie zakresu jako argument i generuje
losową liczbę w zakresie. Rodzaj wyrażenia zakresu, którego tutaj używamy, przyjmuje
formę `start..=end` i jest włączający na dolnych i górnych granicach, więc
musimy określić `1..=100`, aby zażądać liczby między 1 a 100.

> Uwaga: Nie będziesz po prostu wiedzieć, których trait używać i których metod i funkcji
> wywołać z crate, więc każdy crate ma dokumentację z instrukcjami
> używania go. Inną fajną funkcją Cargo jest to, że uruchomienie komendy `cargo doc
> --open` zbuduje dokumentację dostarczoną przez wszystkie Twoje zależności
> lokalnie i otworzy ją w przeglądarce. Jeśli jesteś zainteresowany inną
> funkcjonalnością w crate `rand`, na przykład, uruchom `cargo doc --open` i
> kliknij `rand` na pasku bocznym po lewej.

Druga nowa linia wypisuje tajną liczbę. Jest to użyteczne, gdy
rozwijamy program, aby móc go przetestować, ale usuniemy to z
ostatecznej wersji. To nie jest zbyt gra, jeśli program wypisuje odpowiedź, jak tylko
się uruchomi!

Spróbuj uruchomić program kilka razy:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Powinieneś otrzymać różne losowe liczby, i wszystkie powinny być liczbami między
1 a 100. Świetna robota!

## Porównywanie zgadywania z tajną liczbą

Teraz, gdy mamy dane wejściowe użytkownika i losową liczbę, możemy je porównać. Ten krok
jest pokazany w Listingu 2-4. Zauważ, że ten kod jeszcze się nie skompiluje, jak
wyjaśnimy.

<Listing number="2-4" file-name="src/main.rs" caption="Obsługa możliwych wartości zwracanych z porównywania dwóch liczb">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Najpierw dodajemy kolejną instrukcję `use`, wprowadzając typ o nazwie
`std::cmp::Ordering` do zakresu z biblioteki standardowej. Typ `Ordering`
jest kolejnym typem wyliczeniowym i ma warianty `Less`, `Greater` i `Equal`. To są
trzy możliwe wyniki, gdy porównujesz dwie wartości.

Następnie dodajemy pięć nowych linii na dole, które używają typu `Ordering`.
Metoda `cmp` porównuje dwie wartości i może być wywołana na wszystkim, co może być
porównane. Przyjmuje referencję do tego, z czym chcesz porównać: Tutaj
porównuje `guess` z `secret_number`. Następnie zwraca wariant
typu wyliczeniowego `Ordering`, który wprowadziliśmy do zakresu za pomocą instrukcji `use`. Używamy
wyrażenia [`match`][match]<!-- ignore -->, aby zdecydować, co zrobić dalej na podstawie
tego, który wariant `Ordering` został zwrócony z wywołania `cmp` z wartościami
w `guess` i `secret_number`.

Wyrażenie `match` składa się z _ramion_. Ramię składa się ze _wzorca_ do
dopasowania i kodu, który powinien być uruchomiony, jeśli wartość podana do `match`
pasuje do wzorca tego ramienia. Rust bierze wartość podaną do `match` i patrzy
przez wzorzec każdego ramienia po kolei. Wzorce i konstrukcja `match` są
potężnymi funkcjami Rusta: Pozwalają wyrazić różnorodność sytuacji, które Twój kod
może napotkać, i upewniają się, że obsługujesz je wszystkie. Te funkcje będą
omówione szczegółowo odpowiednio w Rozdziale 6 i Rozdziale 19.

Przejdźmy przez przykład z wyrażeniem `match`, którego tutaj używamy. Powiedzmy, że
użytkownik zgadł 50, a losowo wygenerowana tajna liczba tym razem to
38.

Gdy kod porównuje 50 z 38, metoda `cmp` zwróci
`Ordering::Greater`, ponieważ 50 jest większe niż 38. Wyrażenie `match` otrzymuje
wartość `Ordering::Greater` i zaczyna sprawdzać wzorzec każdego ramienia. Patrzy
na wzorzec pierwszego ramienia, `Ordering::Less`, i widzi, że wartość
`Ordering::Greater` nie pasuje do `Ordering::Less`, więc ignoruje kod w
tym ramieniu i przechodzi do następnego ramienia. Wzorzec następnego ramienia to
`Ordering::Greater`, który _pasuje_ do `Ordering::Greater`! Powiązany
kod w tym ramieniu zostanie wykonany i wypisze `Too big!` na ekran. Wyrażenie `match`
kończy się po pierwszym udanym dopasowaniu, więc nie spojrzy na ostatnie
ramię w tym scenariuszu.

Jednak kod w Listingu 2-4 jeszcze się nie skompiluje. Spróbujmy:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

Rdzeń błędu stwierdza, że są _niedopasowane typy_. Rust ma
silny, statyczny system typów. Jednak ma również wnioskowanie typów. Gdy napisaliśmy
`let mut guess = String::new()`, Rust był w stanie wywnioskować, że `guess` powinno być
`String` i nie zmusił nas do napisania typu. `secret_number`, z drugiej
strony, jest typem liczbowym. Kilka typów liczbowych Rusta może mieć wartość między 1
a 100: `i32`, 32-bitowa liczba; `u32`, 32-bitowa liczba bez znaku; `i64`,
64-bitowa liczba; jak również inne. O ile nie określono inaczej, Rust domyślnie używa
`i32`, który jest typem `secret_number`, chyba że dodasz informacje o typie
gdzie indziej, które spowodowałyby, że Rust wywnioskuje inny typ numeryczny. Powodem
błędu jest to, że Rust nie może porównać łańcucha znaków i typu liczbowego.

Ostatecznie chcemy przekonwertować `String`, który program czyta jako dane wejściowe, na
typ liczbowy, abyśmy mogli porównać go numerycznie z tajną liczbą. Robimy
to, dodając tę linię do ciała funkcji `main`:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

Linia to:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

Tworzymy zmienną o nazwie `guess`. Ale czekaj, czy program już nie ma
zmiennej o nazwie `guess`? Ma, ale pomocnie Rust pozwala nam przesłonić
poprzednią wartość `guess` nową. _Przesłanianie_ pozwala nam ponownie użyć nazwy
zmiennej `guess` zamiast zmuszać nas do stworzenia dwóch unikalnych zmiennych, takich jak
`guess_str` i `guess`, na przykład. Omówimy to bardziej szczegółowo w
[Rozdziale 3][shadowing]<!-- ignore -->, ale na razie wiedz, że ta funkcja jest
często używana, gdy chcesz przekonwertować wartość z jednego typu na inny typ.

Wiążemy tę nową zmienną z wyrażeniem `guess.trim().parse()`. `guess`
w wyrażeniu odnosi się do oryginalnej zmiennej `guess`, która zawierała
dane wejściowe jako łańcuch znaków. Metoda `trim` na instancji `String` wyeliminuje
białe znaki na początku i końcu, co musimy zrobić, zanim będziemy mogli przekonwertować
łańcuch na `u32`, który może zawierać tylko dane numeryczne. Użytkownik musi nacisnąć
<kbd>enter</kbd>, aby zaspokoić `read_line` i wprowadzić swoje zgadywanie, co dodaje
znak nowej linii do łańcucha. Na przykład, jeśli użytkownik wpisze <kbd>5</kbd> i
naciśnie <kbd>enter</kbd>, `guess` wygląda tak: `5\n`. `\n` reprezentuje
"nową linię." (Na Windows naciśnięcie <kbd>enter</kbd> skutkuje powrotem karetki
i nową linią, `\r\n`.) Metoda `trim` eliminuje `\n` lub `\r\n`, skutkując
tylko `5`.

[Metoda `parse` na łańcuchach znaków][parse]<!-- ignore --> konwertuje łańcuch na
inny typ. Tutaj używamy jej do konwersji z łańcucha na liczbę. Musimy
powiedzieć Rustowi dokładny typ liczbowy, którego chcemy, używając `let guess: u32`. Dwukropek
(`:`) po `guess` mówi Rustowi, że oznaczymy typ zmiennej. Rust ma
kilka wbudowanych typów liczbowych; `u32` widziany tutaj jest liczbą całkowitą bez znaku, 32-bitową.
To dobry domyślny wybór dla małej liczby dodatniej. Nauczysz się o
innych typach liczbowych w [Rozdziale 3][integers]<!-- ignore -->.

Dodatkowo adnotacja `u32` w tym przykładowym programie i porównanie
z `secret_number` oznacza, że Rust wywnioskuje, że `secret_number` powinno być również
`u32`. Więc teraz porównanie będzie między dwiema wartościami tego samego
typu!

Metoda `parse` będzie działać tylko na znakach, które mogą być logicznie przekonwertowane
na liczby, więc może łatwo powodować błędy. Jeśli, na przykład, łańcuch
zawierał `A👍%`, nie byłoby sposobu, aby przekonwertować to na liczbę. Ponieważ
może się nie udać, metoda `parse` zwraca typ `Result`, podobnie jak metoda `read_line`
(omówiona wcześniej w ["Obsługa potencjalnej porażki z
`Result`"](#handling-potential-failure-with-result)<!-- ignore -->). Potraktujemy
ten `Result` w ten sam sposób, używając ponownie metody `expect`. Jeśli `parse`
zwróci wariant `Err` `Result`, ponieważ nie mogło stworzyć liczby z
łańcucha, wywołanie `expect` zawiesi grę i wypisze wiadomość, którą mu dajemy.
Jeśli `parse` może pomyślnie przekonwertować łańcuch na liczbę, zwróci
wariant `Ok` `Result`, a `expect` zwróci liczbę, której chcemy z
wartości `Ok`.

Uruchommy teraz program:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

Świetnie! Mimo że spacje zostały dodane przed zgadywaniem, program nadal zorientował się,
że użytkownik zgadł 76. Uruchom program kilka razy, aby zweryfikować
różne zachowanie z różnymi rodzajami danych wejściowych: Zgadnij liczbę poprawnie,
zgadnij liczbę, która jest za wysoka, i zgadnij liczbę, która jest za niska.

Mamy teraz większość gry działającą, ale użytkownik może zgadnąć tylko raz.
Zmieńmy to, dodając pętlę!

## Pozwalanie na wiele zgadywań za pomocą pętli

Słowo kluczowe `loop` tworzy nieskończoną pętlę. Dodamy pętlę, aby dać użytkownikom
więcej szans na zgadnięcie liczby:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Jak widzisz, przenieśliśmy wszystko od promptu o zgadywanie dalej do
pętli. Upewnij się, że wcięcie linii wewnątrz pętli o kolejne cztery spacje każda
i uruchom program ponownie. Program będzie teraz prosić o kolejne zgadywanie na zawsze,
co faktycznie wprowadza nowy problem. Nie wygląda na to, że użytkownik może wyjść!

Użytkownik zawsze może przerwać program, używając skrótu klawiszowego
<kbd>ctrl</kbd>-<kbd>C</kbd>. Ale jest inny sposób na ucieczkę od tego nienasyconego
potwora, jak wspomniano w dyskusji o `parse` w ["Porównywanie zgadywania z
tajną liczbą"](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: Jeśli
użytkownik wprowadzi odpowiedź nie będącą liczbą, program się zawiesi. Możemy wykorzystać
to, aby pozwolić użytkownikowi wyjść, jak pokazano tutaj:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Wpisanie `quit` zakończy grę, ale jak zauważysz, tak samo zrobi wprowadzenie dowolnych
innych danych wejściowych nie będących liczbą. To jest nieoptymalne, delikatnie mówiąc; chcemy, aby gra
również zatrzymała się, gdy poprawna liczba zostanie zgadnięta.

### Wychodzenie po poprawnym zgadnięciu

Zaprogramujmy grę, aby zakończyła się, gdy użytkownik wygra, dodając instrukcję `break`:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Dodanie linii `break` po `You win!` sprawia, że program wychodzi z pętli, gdy
użytkownik poprawnie zgadnie tajną liczbę. Wyjście z pętli również oznacza
wyjście z programu, ponieważ pętla jest ostatnią częścią `main`.

### Obsługa nieprawidłowych danych wejściowych

Aby dalej udoskonalić zachowanie gry, zamiast zawieszać program, gdy
użytkownik wprowadzi nie-liczbę, sprawmy, aby gra ignorowała nie-liczbę, aby
użytkownik mógł kontynuować zgadywanie. Możemy to zrobić, zmieniając linię, gdzie
`guess` jest konwertowane z `String` na `u32`, jak pokazano w Listingu 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Ignorowanie zgadywania nie będącego liczbą i proszenie o kolejne zgadywanie zamiast zawieszania programu">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Przechodzimy z wywołania `expect` na wyrażenie `match`, aby przejść od zawieszania
przy błędzie do obsługi błędu. Pamiętaj, że `parse` zwraca typ `Result`,
a `Result` jest typem wyliczeniowym, który ma warianty `Ok` i `Err`. Używamy
wyrażenia `match` tutaj, tak jak zrobiliśmy z wynikiem `Ordering` metody `cmp`.

Jeśli `parse` jest w stanie pomyślnie przekształcić łańcuch w liczbę, zwróci
wartość `Ok`, która zawiera wynikową liczbę. Ta wartość `Ok` będzie
pasować do wzorca pierwszego ramienia, a wyrażenie `match` po prostu zwróci
wartość `num`, którą `parse` wytworzyło i umieściło wewnątrz wartości `Ok`. Ta liczba
skończy dokładnie tam, gdzie chcemy, w nowej zmiennej `guess`, którą tworzymy.

Jeśli `parse` _nie_ jest w stanie przekształcić łańcucha w liczbę, zwróci
wartość `Err`, która zawiera więcej informacji o błędzie. Wartość `Err`
nie pasuje do wzorca `Ok(num)` w pierwszym ramieniu `match`, ale pasuje
do wzorca `Err(_)` w drugim ramieniu. Podkreślenie, `_`, jest
wartością przechwytującą wszystko; w tym przykładzie mówimy, że chcemy dopasować wszystkie wartości `Err`,
bez względu na to, jakie informacje mają w środku. Więc program wykona
kod drugiego ramienia, `continue`, który mówi programowi, aby przeszedł do
następnej iteracji `loop` i poprosił o kolejne zgadywanie. Więc, efektywnie, program
ignoruje wszystkie błędy, które `parse` może napotkać!

Teraz wszystko w programie powinno działać zgodnie z oczekiwaniami. Spróbujmy:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

Wspaniale! Z jedną małą ostatnią poprawką ukończymy grę zgadywania. Przypomnij,
że program nadal wypisuje tajną liczbę. To działało dobrze do
testowania, ale psuje grę. Usuńmy `println!`, które wyprowadza
tajną liczbę. Listing 2-6 pokazuje końcowy kod.

<Listing number="2-6" file-name="src/main.rs" caption="Kompletny kod gry zgadywania">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

W tym momencie pomyślnie zbudowałeś grę zgadywania. Gratulacje!

## Podsumowanie

Ten projekt był praktycznym sposobem na wprowadzenie Cię do wielu nowych koncepcji Rusta:
`let`, `match`, funkcji, używania zewnętrznych crate i więcej. W następnych
kilku rozdziałach nauczysz się o tych koncepcjach bardziej szczegółowo. Rozdział 3
omawia koncepcje, które mają większość języków programowania, takie jak zmienne, typy
danych i funkcje, i pokazuje, jak ich używać w Rust. Rozdział 4 bada
własność, funkcję, która czyni Rusta innym od innych języków. Rozdział 5
omawia struktury i składnię metod, a Rozdział 6 wyjaśnia, jak działają typy wyliczeniowe.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
