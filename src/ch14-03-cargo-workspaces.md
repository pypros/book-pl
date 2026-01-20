## Przestrzenie robocze Cargo

W Rozdziale 12 zbudowaliśmy pakiet, który zawierał skrzynię binarną i skrzynię biblioteczną.
W miarę rozwoju twojego projektu możesz odkryć, że skrzynia biblioteczna
staje się coraz większa i chcesz podzielić swój pakiet dalej na
wiele skrzyń bibliotecznych. Cargo oferuje funkcję zwaną _przestrzeniami roboczymi_, która może
pomóc zarządzać wieloma powiązanymi pakietami, które są rozwijane równolegle.

### Tworzenie przestrzeni roboczej

_Przestrzeń robocza_ to zestaw pakietów, które dzielą ten sam _Cargo.lock_ i katalog
wyjściowy. Stwórzmy projekt używający przestrzeni roboczej—użyjemy trywialnego kodu, aby
móc skoncentrować się na strukturze przestrzeni roboczej. Istnieje wiele
sposobów strukturyzowania przestrzeni roboczej, więc pokażemy tylko jeden powszechny sposób. Będziemy mieć
przestrzeń roboczą zawierającą plik binarny i dwie biblioteki. Plik binarny, który zapewni
główną funkcjonalność, będzie zależał od dwóch bibliotek. Jedna biblioteka zapewni
funkcję `add_one`, a druga biblioteka funkcję `add_two`.
Te trzy skrzynie będą częścią tej samej przestrzeni roboczej. Zaczniemy od utworzenia
nowego katalogu dla przestrzeni roboczej:

```console
$ mkdir add
$ cd add
```

Następnie w katalogu _add_ tworzymy plik _Cargo.toml_, który będzie
konfigurować całą przestrzeń roboczą. Ten plik nie będzie miał sekcji `[package]`.
Zamiast tego zacznie się od sekcji `[workspace]`, która pozwoli nam dodać
członków do przestrzeni roboczej. Również upewniamy się, że używamy najnowszej wersji
algorytmu rozwiązywania Cargo w naszej przestrzeni roboczej, ustawiając wartość
`resolver` na `"3"`:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-01-workspace/add/Cargo.toml}}
```

Następnie utworzymy skrzynię binarną `adder`, uruchamiając `cargo new` w
katalogu _add_:

```console
$ cargo new adder
     Created binary (application) `adder` package
      Adding `adder` as member of workspace at `file:///projects/add`
```

Uruchomienie `cargo new` wewnątrz przestrzeni roboczej automatycznie dodaje nowo utworzony
pakiet do klucza `members` w definicji `[workspace]` w pliku
_Cargo.toml_ przestrzeni roboczej, tak:

```toml
{{#include ../listings/ch14-more-about-cargo/output-only-01-adder-crate/add/Cargo.toml}}
```

W tym momencie możemy zbudować przestrzeń roboczą, uruchamiając `cargo build`. Pliki
w twoim katalogu _add_ powinny wyglądać tak:

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

Przestrzeń robocza ma jeden katalog _target_ na najwyższym poziomie, w którym będą umieszczane
skompilowane artefakty; pakiet `adder` nie ma własnego
katalogu _target_. Nawet gdybyśmy uruchomili `cargo build` z wnętrza
katalogu _adder_, skompilowane artefakty nadal trafiłyby do _add/target_,
a nie do _add/adder/target_. Cargo strukturyzuje katalog _target_ w
przestrzeni roboczej w ten sposób, ponieważ skrzynie w przestrzeni roboczej mają zależeć od
siebie nawzajem. Gdyby każda skrzynia miała własny katalog _target_, każda skrzynia musiałaby
ponownie kompilować każdą z innych skrzyń w przestrzeni roboczej, aby umieścić artefakty
we własnym katalogu _target_. Dzieląc jeden katalog _target_, skrzynie
mogą uniknąć niepotrzebnego przebudowywania.

### Tworzenie drugiego pakietu w przestrzeni roboczej

Następnie stwórzmy kolejny pakiet członkowski w przestrzeni roboczej i nazwijmy go
`add_one`. Wygeneruj nową skrzynię biblioteczną o nazwie `add_one`:

```console
$ cargo new add_one --lib
     Created library `add_one` package
      Adding `add_one` as member of workspace at `file:///projects/add`
```

Plik _Cargo.toml_ najwyższego poziomu będzie teraz zawierał ścieżkę _add_one_ na liście `members`:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/Cargo.toml}}
```

Twój katalog _add_ powinien teraz mieć te katalogi i pliki:

```text
├── Cargo.lock
├── Cargo.toml
├── add_one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

W pliku _add_one/src/lib.rs_ dodajmy funkcję `add_one`:

<span class="filename">Nazwa pliku: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/add_one/src/lib.rs}}
```

Teraz możemy sprawić, aby pakiet `adder` z naszym plikiem binarnym zależał od pakietu `add_one`,
który ma naszą bibliotekę. Najpierw musimy dodać zależność ścieżki na
`add_one` do _adder/Cargo.toml_.

<span class="filename">Nazwa pliku: adder/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/adder/Cargo.toml:6:7}}
```

Cargo nie zakłada, że skrzynie w przestrzeni roboczej będą od siebie zależeć, więc
musimy być jawni co do relacji zależności.

Następnie użyjmy funkcji `add_one` (ze skrzyni `add_one`) w
skrzyni `adder`. Otwórz plik _adder/src/main.rs_ i zmień funkcję `main`,
aby wywołać funkcję `add_one`, jak w Listingu 14-7.

<Listing number="14-7" file-name="adder/src/main.rs" caption="Używanie skrzyni bibliotecznej `add_one` ze skrzyni `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-07/add/adder/src/main.rs}}
```

</Listing>

Zbudujmy przestrzeń roboczą, uruchamiając `cargo build` w katalogu _add_
najwyższego poziomu!

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.22s
```

Aby uruchomić skrzynię binarną z katalogu _add_, możemy określić, który pakiet
w przestrzeni roboczej chcemy uruchomić, używając argumentu `-p` i nazwy pakietu
z `cargo run`:

```console
$ cargo run -p adder
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

To uruchamia kod w _adder/src/main.rs_, który zależy od skrzyni `add_one`.

<!-- Old headings. Do not remove or links may break. -->

<a id="depending-on-an-external-package-in-a-workspace"></a>

### Zależność od zewnętrznego pakietu

Zauważ, że przestrzeń robocza ma tylko jeden plik _Cargo.lock_ na najwyższym poziomie,
a nie _Cargo.lock_ w katalogu każdej skrzyni. To zapewnia, że
wszystkie skrzynie używają tej samej wersji wszystkich zależności. Jeśli dodamy pakiet `rand`
do plików _adder/Cargo.toml_ i _add_one/Cargo.toml_, Cargo
rozwiąże oba do jednej wersji `rand` i zapisze to w jednym
_Cargo.lock_. Sprawienie, aby wszystkie skrzynie w przestrzeni roboczej używały tych samych zależności,
oznacza, że skrzynie zawsze będą ze sobą kompatybilne. Dodajmy
skrzynię `rand` do sekcji `[dependencies]` w pliku _add_one/Cargo.toml_,
abyśmy mogli użyć skrzyni `rand` w skrzyni `add_one`:

<span class="filename">Nazwa pliku: add_one/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add/add_one/Cargo.toml:6:7}}
```

Możemy teraz dodać `use rand;` do pliku _add_one/src/lib.rs_, a budowanie
całej przestrzeni roboczej przez uruchomienie `cargo build` w katalogu _add_ wprowadzi
i skompiluje skrzynię `rand`. Otrzymamy jedno ostrzeżenie, ponieważ nie
odwołujemy się do `rand`, który wprowadziliśmy do zakresu:

```console
$ cargo build
    Updating crates.io index
  Downloaded rand v0.8.5
   --snip--
   Compiling rand v0.8.5
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: `add_one` (lib) generated 1 warning
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.95s
```

Plik _Cargo.lock_ najwyższego poziomu zawiera teraz informacje o zależności
`add_one` od `rand`. Jednak mimo że `rand` jest używany gdzieś w
przestrzeni roboczej, nie możemy go użyć w innych skrzyniach w przestrzeni roboczej, chyba że dodamy
`rand` również do ich plików _Cargo.toml_. Na przykład, jeśli dodamy `use rand;`
do pliku _adder/src/main.rs_ dla pakietu `adder`, otrzymamy błąd:

```console
$ cargo build
  --snip--
   Compiling adder v0.1.0 (file:///projects/add/adder)
error[E0432]: unresolved import `rand`
 --> adder/src/main.rs:2:5
  |
2 | use rand;
  |     ^^^^ no external crate `rand`
```

Aby to naprawić, edytuj plik _Cargo.toml_ dla pakietu `adder` i wskaż,
że `rand` jest również dla niego zależnością. Budowanie pakietu `adder` doda
`rand` do listy zależności dla `adder` w _Cargo.lock_, ale żadne
dodatkowe kopie `rand` nie zostaną pobrane. Cargo zapewni, że każda
skrzynia w każdym pakiecie w przestrzeni roboczej używająca pakietu `rand` będzie używać tej
samej wersji, o ile określą kompatybilne wersje `rand`, oszczędzając nam
miejsce i zapewniając, że skrzynie w przestrzeni roboczej będą ze sobą kompatybilne.

Jeśli skrzynie w przestrzeni roboczej określą niekompatybilne wersje tej samej
zależności, Cargo rozwiąże każdą z nich, ale nadal będzie próbować rozwiązać jak
najmniej wersji.

### Dodawanie testu do przestrzeni roboczej

Jako kolejne ulepszenie dodajmy test funkcji `add_one::add_one`
w skrzyni `add_one`:

<span class="filename">Nazwa pliku: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add/add_one/src/lib.rs}}
```

Teraz uruchom `cargo test` w katalogu _add_ najwyższego poziomu. Uruchomienie `cargo test` w
przestrzeni roboczej o takiej strukturze uruchomi testy dla wszystkich skrzyń w
przestrzeni roboczej:

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.20s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-3a47283c568d2b6a)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

Pierwsza sekcja wyjścia pokazuje, że test `it_works` w skrzyni `add_one`
przeszedł. Następna sekcja pokazuje, że zero testów znaleziono w skrzyni `adder`,
a następnie ostatnia sekcja pokazuje, że zero testów dokumentacji znaleziono
w skrzyni `add_one`.

Możemy również uruchomić testy dla jednej konkretnej skrzyni w przestrzeni roboczej z
katalogu najwyższego poziomu, używając flagi `-p` i określając nazwę skrzyni,
którą chcemy przetestować:

```console
$ cargo test -p add_one
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

To wyjście pokazuje, że `cargo test` uruchomił tylko testy dla skrzyni `add_one` i
nie uruchomił testów skrzyni `adder`.

Jeśli opublikujesz skrzynie w przestrzeni roboczej na
[crates.io](https://crates.io/)<!-- ignore -->, każda skrzynia w przestrzeni roboczej
będzie musiała być opublikowana osobno. Podobnie jak `cargo test`, możemy opublikować
konkretną skrzynię w naszej przestrzeni roboczej, używając flagi `-p` i określając
nazwę skrzyni, którą chcemy opublikować.

Jako dodatkową praktykę dodaj skrzynię `add_two` do tej przestrzeni roboczej w podobny
sposób jak skrzynię `add_one`!

W miarę jak twój projekt rośnie, rozważ użycie przestrzeni roboczej: Umożliwia ci pracę z
mniejszymi, łatwiejszymi do zrozumienia komponentami niż jeden duży kawałek kodu.
Ponadto utrzymywanie skrzyń w przestrzeni roboczej może ułatwić koordynację między
skrzyniami, jeśli są często zmieniane w tym samym czasie.
