## Kontrolowanie sposobu uruchamiania testów

Tak jak `cargo run` kompiluje twój kod, a następnie uruchamia wynikowy plik binarny,
`cargo test` kompiluje twój kod w trybie testowym i uruchamia wynikowy plik binarny
testowy. Domyślne zachowanie pliku binarnego wyprodukowanego przez `cargo test` to uruchomienie
wszystkich testów równolegle i przechwycenie wyjścia generowanego podczas uruchamiania testów,
zapobiegając wyświetlaniu wyjścia i ułatwiając odczytanie
wyjścia związanego z wynikami testów. Możesz jednak określić opcje wiersza poleceń,
aby zmienić to domyślne zachowanie.

Niektóre opcje wiersza poleceń trafiają do `cargo test`, a niektóre do wynikowego pliku binarnego
testowego. Aby oddzielić te dwa typy argumentów, wymieniasz argumenty, które
trafiają do `cargo test`, po których następuje separator `--`, a następnie te, które trafiają do
pliku binarnego testowego. Uruchomienie `cargo test --help` wyświetla opcje, których możesz użyć
z `cargo test`, a uruchomienie `cargo test -- --help` wyświetla opcje, których
możesz użyć po separatorze. Te opcje są również udokumentowane w [sekcji "Tests"
_The `rustc` Book_][tests].

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### Uruchamianie testów równolegle lub kolejno

Gdy uruchamiasz wiele testów, domyślnie działają równolegle używając wątków,
co oznacza, że kończą się szybciej i otrzymujesz informację zwrotną wcześniej. Ponieważ
testy działają w tym samym czasie, musisz upewnić się, że twoje testy nie
zależą od siebie nawzajem ani od żadnego wspólnego stanu, w tym wspólnego środowiska,
takiego jak bieżący katalog roboczy lub zmienne środowiskowe.

Na przykład, powiedzmy, że każdy z twoich testów uruchamia kod, który tworzy plik na dysku
o nazwie _test-output.txt_ i zapisuje do niego dane. Następnie każdy test
odczytuje dane z tego pliku i sprawdza, czy plik zawiera określoną
wartość, która jest różna w każdym teście. Ponieważ testy działają w tym samym czasie,
jeden test może nadpisać plik w czasie między zapisem a odczytem pliku przez inny test.
Drugi test wtedy nie przejdzie, nie dlatego, że
kod jest niepoprawny, ale dlatego, że testy zakłóciły się nawzajem podczas
działania równolegle. Jednym rozwiązaniem jest upewnienie się, że każdy test zapisuje do
innego pliku; innym rozwiązaniem jest uruchomienie testów jeden po drugim.

Jeśli nie chcesz uruchamiać testów równolegle lub jeśli chcesz bardziej szczegółowej
kontroli nad liczbą używanych wątków, możesz wysłać flagę `--test-threads`
i liczbę wątków, których chcesz użyć, do pliku binarnego testowego. Spójrz na
następujący przykład:

```console
$ cargo test -- --test-threads=1
```

Ustawiamy liczbę wątków testowych na `1`, mówiąc programowi, aby nie używał
równoległości. Uruchomienie testów używając jednego wątku zajmie więcej czasu niż uruchomienie
ich równolegle, ale testy nie będą zakłócać się nawzajem, jeśli dzielą
stan.

### Pokazywanie wyjścia funkcji

Domyślnie, jeśli test przechodzi, biblioteka testowa Rusta przechwytuje wszystko wypisane na
standardowe wyjście. Na przykład, jeśli wywołamy `println!` w teście i test
przejdzie, nie zobaczymy wyjścia `println!` w terminalu; zobaczymy tylko
linię wskazującą, że test przeszedł. Jeśli test nie przejdzie, zobaczymy wszystko, co zostało
wypisane na standardowe wyjście wraz z resztą komunikatu niepowodzenia.

Jako przykład, Listing 11-10 ma głupią funkcję, która wypisuje wartość swojego
parametru i zwraca 10, a także test, który przechodzi, i test, który nie przechodzi.

<Listing number="11-10" file-name="src/lib.rs" caption="Testy dla funkcji, która wywołuje `println!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

Gdy uruchomimy te testy z `cargo test`, zobaczymy następujące wyjście:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

Zauważ, że nigdzie w tym wyjściu nie widzimy `I got the value 4`, które jest
wypisywane, gdy uruchamia się test, który przechodzi. To wyjście zostało przechwycone.
Wyjście z testu, który nie przeszedł, `I got the value 8`, pojawia się w sekcji
wyjścia podsumowania testu, która również pokazuje przyczynę niepowodzenia testu.

Jeśli chcemy zobaczyć wypisane wartości również dla testów, które przechodzą, możemy powiedzieć Rustowi,
aby również pokazał wyjście udanych testów za pomocą `--show-output`:

```console
$ cargo test -- --show-output
```

Gdy uruchomimy testy w Listingu 11-10 ponownie z flagą `--show-output`, zobaczymy
następujące wyjście:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Uruchamianie podzbioru testów według nazwy

Uruchomienie pełnego zestawu testów może czasami zająć dużo czasu. Jeśli pracujesz nad
kodem w określonym obszarze, możesz chcieć uruchomić tylko testy dotyczące
tego kodu. Możesz wybrać, które testy uruchomić, przekazując `cargo test` nazwę
lub nazwy testu(ów), które chcesz uruchomić, jako argument.

Aby zademonstrować, jak uruchomić podzbiór testów, najpierw utworzymy trzy testy dla
naszej funkcji `add_two`, jak pokazano w Listingu 11-11, i wybierzemy, które uruchomić.

<Listing number="11-11" file-name="src/lib.rs" caption="Trzy testy z trzema różnymi nazwami">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

Jeśli uruchomimy testy bez przekazywania żadnych argumentów, jak widzieliśmy wcześniej, wszystkie
testy będą działać równolegle:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Uruchamianie pojedynczych testów

Możemy przekazać nazwę dowolnej funkcji testowej do `cargo test`, aby uruchomić tylko ten test:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Tylko test o nazwie `one_hundred` został uruchomiony; pozostałe dwa testy nie pasowały
do tej nazwy. Wyjście testu informuje nas, że mieliśmy więcej testów, które nie zostały uruchomione, przez
wyświetlenie `2 filtered out` na końcu.

Nie możemy określić nazw wielu testów w ten sposób; tylko pierwsza wartość
przekazana do `cargo test` będzie użyta. Ale jest sposób na uruchomienie wielu testów.

#### Filtrowanie w celu uruchomienia wielu testów

Możemy określić część nazwy testu, a każdy test, którego nazwa pasuje do tej wartości,
zostanie uruchomiony. Na przykład, ponieważ dwa z naszych testów zawierają `add` w nazwie, możemy
uruchomić te dwa, uruchamiając `cargo test add`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

To polecenie uruchomiło wszystkie testy z `add` w nazwie i odfiltrowało test
o nazwie `one_hundred`. Zauważ również, że moduł, w którym pojawia się test, staje się
częścią nazwy testu, więc możemy uruchomić wszystkie testy w module, filtrując
według nazwy modułu.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### Ignorowanie testów, chyba że wyraźnie zażądano

Czasami kilka konkretnych testów może być bardzo czasochłonnych do wykonania, więc możesz
chcieć wykluczyć je podczas większości uruchomień `cargo test`. Zamiast
wymieniać jako argumenty wszystkie testy, które chcesz uruchomić, możesz zamiast tego zaadnotować
czasochłonne testy używając atrybutu `ignore`, aby je wykluczyć, jak pokazano
tutaj:

<span class="filename">Nazwa pliku: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

Po `#[test]` dodajemy linię `#[ignore]` do testu, który chcemy wykluczyć.
Teraz, gdy uruchomimy nasze testy, `it_works` działa, ale `expensive_test` nie:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

Funkcja `expensive_test` jest wymieniona jako `ignored`. Jeśli chcemy uruchomić tylko
ignorowane testy, możemy użyć `cargo test -- --ignored`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

Kontrolując, które testy są uruchamiane, możesz upewnić się, że wyniki `cargo test`
będą zwracane szybko. Gdy jesteś w punkcie, w którym ma sens sprawdzenie
wyników `ignored` testów i masz czas na oczekiwanie na wyniki,
możesz zamiast tego uruchomić `cargo test -- --ignored`. Jeśli chcesz uruchomić wszystkie testy,
niezależnie od tego, czy są ignorowane, czy nie, możesz uruchomić `cargo test -- --include-ignored`.
