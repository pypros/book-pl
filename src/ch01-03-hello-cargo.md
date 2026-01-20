## Hello, Cargo!

Cargo jest systemem budowania i package managerem Rusta. Większość Rustaceanów używa tego narzędzia
do zarządzania projektami Rust, ponieważ Cargo obsługuje wiele zadań za Ciebie,
takich jak budowanie kodu, pobieranie bibliotek, od których zależy Twój kod, i
budowanie tych bibliotek. (Nazywamy biblioteki, których potrzebuje Twój kod
_zależnościami_.)

Najprostsze programy Rust, jak ten, który napisaliśmy do tej pory, nie mają żadnych
zależności. Gdybyśmy zbudowali projekt "Hello, world!" z Cargo, użyłby
tylko części Cargo, która obsługuje budowanie kodu. Gdy piszesz bardziej
złożone programy Rust, dodasz zależności, a jeśli rozpoczniesz projekt
używając Cargo, dodawanie zależności będzie znacznie łatwiejsze.

Ponieważ zdecydowana większość projektów Rust używa Cargo, reszta tej książki
zakłada, że również używasz Cargo. Cargo jest instalowane z Rustem, jeśli
użyłeś oficjalnych instalatorów omówionych w
sekcji ["Instalacja"][installation]<!-- ignore -->. Jeśli zainstalowałeś Rusta
w inny sposób, sprawdź, czy Cargo jest zainstalowane, wprowadzając
następujące w terminalu:

```console
$ cargo --version
```

Jeśli widzisz numer wersji, masz go! Jeśli widzisz błąd, taki jak `command
not found`, sprawdź dokumentację dla Twojej metody instalacji, aby
określić, jak zainstalować Cargo osobno.

### Tworzenie projektu z Cargo

Stwórzmy nowy projekt używając Cargo i zobaczmy, jak różni się od naszego
oryginalnego projektu "Hello, world!". Wróć do katalogu _projects_
(lub gdziekolwiek zdecydowałeś przechowywać kod). Następnie, na dowolnym systemie operacyjnym,
uruchom następujące:

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

Pierwsza komenda tworzy nowy katalog i projekt o nazwie _hello_cargo_.
Nazwaliśmy nasz projekt _hello_cargo_, a Cargo tworzy swoje pliki w
katalogu o tej samej nazwie.

Wejdź do katalogu _hello_cargo_ i wylistuj pliki. Zobaczysz, że Cargo
wygenerowało dwa pliki i jeden katalog dla nas: plik _Cargo.toml_ i
katalog _src_ z plikiem _main.rs_ w środku.

Zainicjalizowało również nowe repozytorium Git wraz z plikiem _.gitignore_.
Pliki Git nie będą generowane, jeśli uruchomisz `cargo new` w istniejącym
repozytorium Git; możesz nadpisać to zachowanie używając `cargo new --vcs=git`.

> Uwaga: Git jest popularnym systemem kontroli wersji. Możesz zmienić `cargo new`, aby
> używać innego systemu kontroli wersji lub żadnego systemu kontroli wersji używając
> flagi `--vcs`. Uruchom `cargo new --help`, aby zobaczyć dostępne opcje.

Otwórz _Cargo.toml_ w wybranym edytorze tekstu. Powinien wyglądać podobnie do
kodu w Listingu 1-2.

<Listing number="1-2" file-name="Cargo.toml" caption="Zawartość *Cargo.toml* wygenerowana przez `cargo new`">

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

</Listing>

Ten plik jest w formacie [_TOML_][toml]<!-- ignore --> (_Tom's Obvious, Minimal
Language_), który jest formatem konfiguracji Cargo.

Pierwsza linia, `[package]`, jest nagłówkiem sekcji, który wskazuje, że
następujące instrukcje konfigurują pakiet. Gdy dodamy więcej informacji do
tego pliku, dodamy inne sekcje.

Następne trzy linie ustawiają informacje konfiguracyjne, których Cargo potrzebuje do skompilowania
Twojego programu: nazwę, wersję i edycję Rusta do użycia. Porozmawiamy
o kluczu `edition` w [Dodatku E][appendix-e]<!-- ignore -->.

Ostatnia linia, `[dependencies]`, jest początkiem sekcji, w której wyliścisz
zależności Twojego projektu. W Rust pakiety kodu są nazywane
_crate_. Nie będziemy potrzebować innych crate dla tego projektu, ale będziemy w
pierwszym projekcie w Rozdziale 2, więc użyjemy tej sekcji zależności wtedy.

Teraz otwórz _src/main.rs_ i spójrz:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo wygenerowało program "Hello, world!" dla Ciebie, tak jak ten, który
napisaliśmy w Listingu 1-1! Jak dotąd, różnice między naszym projektem a
projektem wygenerowanym przez Cargo są takie, że Cargo umieściło kod w katalogu _src_,
i mamy plik konfiguracyjny _Cargo.toml_ w katalogu głównym.

Cargo oczekuje, że Twoje pliki źródłowe będą w katalogu _src_. Katalog
projektu najwyższego poziomu jest tylko dla plików README, informacji o licencji,
plików konfiguracyjnych i wszystkiego innego niezwiązanego z kodem. Używanie Cargo
pomaga organizować projekty. Jest miejsce na wszystko, i
wszystko jest na swoim miejscu.

Jeśli rozpocząłeś projekt, który nie używa Cargo, jak zrobiliśmy z projektem "Hello,
world!", możesz przekonwertować go na projekt, który używa Cargo. Przenieś
kod projektu do katalogu _src_ i stwórz odpowiedni plik _Cargo.toml_.
Jednym łatwym sposobem na uzyskanie tego pliku _Cargo.toml_ jest uruchomienie `cargo init`, które
stworzy go dla Ciebie automatycznie.

### Budowanie i uruchamianie projektu Cargo

Teraz zobaczmy, co jest inne, gdy budujemy i uruchamiamy program "Hello, world!"
z Cargo! Z katalogu _hello_cargo_ zbuduj projekt
wprowadzając następującą komendę:

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

Ta komenda tworzy plik wykonywalny w _target/debug/hello_cargo_ (lub
_target\debug\hello_cargo.exe_ na Windows) zamiast w Twoim bieżącym
katalogu. Ponieważ domyślna kompilacja jest kompilacją debug, Cargo umieszcza binarny plik w
katalogu o nazwie _debug_. Możesz uruchomić plik wykonywalny tą komendą:

```console
$ ./target/debug/hello_cargo # lub .\target\debug\hello_cargo.exe na Windows
Hello, world!
```

Jeśli wszystko pójdzie dobrze, `Hello, world!` powinno wypisać się do terminala. Uruchomienie `cargo
build` po raz pierwszy również powoduje, że Cargo tworzy nowy plik na
najwyższym poziomie: _Cargo.lock_. Ten plik śledzi dokładne wersje
zależności w Twoim projekcie. Ten projekt nie ma zależności, więc
plik jest trochę skąpy. Nigdy nie będziesz musiał zmieniać tego pliku ręcznie; Cargo
zarządza jego zawartością za Ciebie.

Właśnie zbudowaliśmy projekt z `cargo build` i uruchomiliśmy go z
`./target/debug/hello_cargo`, ale możemy również użyć `cargo run`, aby skompilować
kod, a następnie uruchomić wynikowy plik wykonywalny w jednej komendzie:

```console
$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Używanie `cargo run` jest wygodniejsze niż konieczność pamiętania o uruchomieniu `cargo
build`, a następnie użyciu całej ścieżki do pliku binarnego, więc większość programistów używa `cargo
run`.

Zauważ, że tym razem nie widzieliśmy wyniku wskazującego, że Cargo kompilowało
`hello_cargo`. Cargo zorientowało się, że pliki się nie zmieniły, więc nie
przebudowało, ale po prostu uruchomiło plik binarny. Gdybyś zmodyfikował kod źródłowy, Cargo
przebudowałoby projekt przed uruchomieniem go, i zobaczyłbyś ten
wynik:

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo również zapewnia komendę o nazwie `cargo check`. Ta komenda szybko sprawdza
Twój kod, aby upewnić się, że się kompiluje, ale nie produkuje pliku wykonywalnego:

```console
$ cargo check
   Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

Dlaczego nie chciałbyś pliku wykonywalnego? Często `cargo check` jest znacznie szybsze niż
`cargo build`, ponieważ pomija krok produkowania pliku wykonywalnego. Jeśli
ciągle sprawdzasz swoją pracę podczas pisania kodu, używanie `cargo check`
przyspieszy proces informowania Cię, czy Twój projekt nadal się kompiluje! Jako
takie, wielu Rustaceanów uruchamia `cargo check` okresowo podczas pisania
programu, aby upewnić się, że się kompiluje. Następnie uruchamiają `cargo build`, gdy są
gotowi użyć pliku wykonywalnego.

Podsumujmy, czego nauczyliśmy się do tej pory o Cargo:

- Możemy stworzyć projekt używając `cargo new`.
- Możemy zbudować projekt używając `cargo build`.
- Możemy zbudować i uruchomić projekt w jednym kroku używając `cargo run`.
- Możemy zbudować projekt bez produkowania pliku binarnego, aby sprawdzić błędy używając
  `cargo check`.
- Zamiast zapisywać wynik kompilacji w tym samym katalogu co nasz kod,
  Cargo przechowuje go w katalogu _target/debug_.

Dodatkową zaletą używania Cargo jest to, że komendy są takie same bez
względu na system operacyjny, na którym pracujesz. Więc w tym momencie nie będziemy już
dostarczać specyficznych instrukcji dla Linux i macOS versus Windows.

### Budowanie dla wydania

Gdy Twój projekt jest w końcu gotowy do wydania, możesz użyć `cargo build
--release`, aby skompilować go z optymalizacjami. Ta komenda stworzy
plik wykonywalny w _target/release_ zamiast _target/debug_. Optymalizacje
sprawiają, że Twój kod Rusta działa szybciej, ale ich włączenie wydłuża czas, jaki zajmuje
kompilacja programu. Dlatego są dwa różne profile: jeden
dla rozwoju, gdy chcesz przebudowywać szybko i często, i drugi dla
budowania końcowego programu, który dasz użytkownikowi, który nie będzie przebudowywany
wielokrotnie i który będzie działał tak szybko, jak to możliwe. Jeśli testujesz
czas działania kodu, upewnij się, że uruchomisz `cargo build --release` i testuj z
plikiem wykonywalnym w _target/release_.

<!-- Old headings. Do not remove or links may break. -->
<a id="cargo-as-convention"></a>

### Wykorzystywanie konwencji Cargo

W prostych projektach Cargo nie zapewnia dużej wartości w porównaniu z używaniem
`rustc`, ale udowodni swoją wartość, gdy Twoje programy staną się bardziej skomplikowane.
Gdy programy rosną do wielu plików lub potrzebują zależności, znacznie łatwiej jest
pozwolić Cargo koordynować kompilację.

Mimo że projekt `hello_cargo` jest prosty, teraz używa większości prawdziwych
narzędzi, których będziesz używać w reszcie swojej kariery z Rustem. W rzeczywistości, aby pracować nad
istniejącymi projektami, możesz użyć następujących komend, aby pobrać kod
używając Git, zmienić na katalog tego projektu i zbudować:

```console
$ git clone example.org/someproject
$ cd someproject
$ cargo build
```

Po więcej informacji o Cargo sprawdź [jego dokumentację][cargo].

## Podsumowanie

Już masz świetny start w swojej podróży z Rustem! W tym rozdziale
nauczyłeś się, jak:

- Zainstalować najnowszą stabilną wersję Rusta używając `rustup`.
- Zaktualizować do nowszej wersji Rusta.
- Otworzyć lokalnie zainstalowaną dokumentację.
- Napisać i uruchomić program "Hello, world!" używając `rustc` bezpośrednio.
- Stworzyć i uruchomić nowy projekt używając konwencji Cargo.

To świetny czas, aby zbudować bardziej znaczący program, aby przyzwyczaić się do czytania
i pisania kodu Rusta. Więc w Rozdziale 2 zbudujemy program zgadywania liczb.
Jeśli wolisz zacząć od nauki, jak działają popularne koncepcje programowania w
Rust, zobacz Rozdział 3, a następnie wróć do Rozdziału 2.

[installation]: ch01-01-installation.html#installation
[toml]: https://toml.io
[appendix-e]: appendix-05-editions.html
[cargo]: https://doc.rust-lang.org/cargo/
