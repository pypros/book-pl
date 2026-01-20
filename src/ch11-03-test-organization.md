## Organizacja testów

Jak wspomniano na początku rozdziału, testowanie to złożona dyscyplina, a
różni ludzie używają różnej terminologii i organizacji. Społeczność Rusta
myśli o testach w kategoriach dwóch głównych kategorii: testy jednostkowe i testy
integracyjne. _Testy jednostkowe_ są małe i bardziej skupione, testują jeden moduł w izolacji
na raz i mogą testować prywatne interfejsy. _Testy integracyjne_ są całkowicie
zewnętrzne względem twojej biblioteki i używają twojego kodu w taki sam sposób, jak każdy inny zewnętrzny
kod, używając tylko publicznego interfejsu i potencjalnie sprawdzając wiele
modułów na test.

Pisanie obu rodzajów testów jest ważne, aby zapewnić, że części twojej
biblioteki robią to, czego oczekujesz, osobno i razem.

### Testy jednostkowe

Celem testów jednostkowych jest testowanie każdej jednostki kodu w izolacji od
reszty kodu, aby szybko wskazać, gdzie kod działa, a gdzie nie działa zgodnie z
oczekiwaniami. Umieścisz testy jednostkowe w katalogu _src_ w każdym pliku z
kodem, który testują. Konwencją jest utworzenie modułu o nazwie `tests`
w każdym pliku, aby zawierał funkcje testowe i zaadnotowanie modułu
`cfg(test)`.

#### Moduł `tests` i `#[cfg(test)]`

Adnotacja `#[cfg(test)]` na module `tests` mówi Rustowi, aby kompilował i
uruchamiał kod testowy tylko wtedy, gdy uruchamiasz `cargo test`, a nie gdy uruchamiasz `cargo
build`. To oszczędza czas kompilacji, gdy chcesz tylko zbudować bibliotekę, i
oszczędza miejsce w wynikowym skompilowanym artefakcie, ponieważ testy nie są
dołączone. Zobaczysz, że ponieważ testy integracyjne znajdują się w innym
katalogu, nie potrzebują adnotacji `#[cfg(test)]`. Jednak ponieważ testy jednostkowe
znajdują się w tych samych plikach co kod, użyjesz `#[cfg(test)]`, aby określić,
że nie powinny być dołączone do skompilowanego wyniku.

Przypomnij sobie, że gdy wygenerowaliśmy nowy projekt `adder` w pierwszej sekcji
tego rozdziału, Cargo wygenerował dla nas ten kod:

<span class="filename">Nazwa pliku: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

Na automatycznie wygenerowanym module `tests` atrybut `cfg` oznacza
_konfigurację_ i mówi Rustowi, że następujący element powinien być dołączony tylko
przy określonej opcji konfiguracji. W tym przypadku opcją konfiguracji jest
`test`, która jest dostarczana przez Rusta do kompilacji i uruchamiania testów. Używając
atrybutu `cfg`, Cargo kompiluje nasz kod testowy tylko wtedy, gdy aktywnie uruchamiamy testy
za pomocą `cargo test`. Obejmuje to wszystkie funkcje pomocnicze, które mogą być w tym
module, oprócz funkcji zaadnotowanych `#[test]`.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### Testy funkcji prywatnych

W społeczności testowej toczy się debata, czy funkcje prywatne
powinny być testowane bezpośrednio, a inne języki utrudniają lub
uniemożliwiają testowanie funkcji prywatnych. Niezależnie od tego, jakiej ideologii testowania się
trzymasz, reguły prywatności Rusta pozwalają ci testować funkcje prywatne.
Rozważ kod w Listingu 11-12 z prywatną funkcją `internal_adder`.

<Listing number="11-12" file-name="src/lib.rs" caption="Testowanie funkcji prywatnej">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

Zauważ, że funkcja `internal_adder` nie jest oznaczona jako `pub`. Testy to po prostu
kod Rusta, a moduł `tests` to po prostu kolejny moduł. Jak omówiliśmy w
["Ścieżki do odwoływania się do elementu w drzewie modułów"][paths]<!-- ignore -->,
elementy w modułach potomnych mogą używać elementów w swoich modułach przodków. W tym
teście wprowadzamy wszystkie elementy należące do rodzica modułu `tests` do
zakresu za pomocą `use super::*`, a następnie test może wywołać `internal_adder`. Jeśli
nie uważasz, że funkcje prywatne powinny być testowane, nie ma nic w Rust, co
zmusiłoby cię do tego.

### Testy integracyjne

W Rust testy integracyjne są całkowicie zewnętrzne względem twojej biblioteki. Używają twojej
biblioteki w taki sam sposób, jak każdy inny kod, co oznacza, że mogą tylko wywoływać
funkcje, które są częścią publicznego API twojej biblioteki. Ich celem jest testowanie,
czy wiele części twojej biblioteki działa razem poprawnie. Jednostki kodu, które
działają poprawnie same, mogą mieć problemy, gdy są zintegrowane, więc pokrycie testowe
zintegrowanego kodu jest również ważne. Aby utworzyć testy
integracyjne, najpierw potrzebujesz katalogu _tests_.

#### Katalog _tests_

Tworzymy katalog _tests_ na najwyższym poziomie katalogu naszego projektu, obok
_src_. Cargo wie, że ma szukać plików testów integracyjnych w tym katalogu. Możemy
następnie stworzyć tyle plików testowych, ile chcemy, a Cargo skompiluje każdy z
plików jako indywidualny crate.

Stwórzmy test integracyjny. Z kodem w Listingu 11-12 nadal w pliku
_src/lib.rs_, stwórz katalog _tests_ i utwórz nowy plik o nazwie
_tests/integration_test.rs_. Twoja struktura katalogów powinna wyglądać tak:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Wprowadź kod z Listingu 11-13 do pliku _tests/integration_test.rs_.

<Listing number="11-13" file-name="tests/integration_test.rs" caption="Test integracyjny funkcji w crate'ie `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

Każdy plik w katalogu _tests_ jest osobnym crate'em, więc musimy wprowadzić naszą
bibliotekę do zakresu każdego crate'a testowego. Z tego powodu dodajemy `use
adder::add_two;` na górze kodu, czego nie potrzebowaliśmy w testach jednostkowych.

Nie musimy adnotować żadnego kodu w _tests/integration_test.rs_ za pomocą
`#[cfg(test)]`. Cargo traktuje katalog _tests_ specjalnie i kompiluje pliki
w tym katalogu tylko wtedy, gdy uruchamiamy `cargo test`. Uruchom `cargo test` teraz:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

Trzy sekcje wyjścia obejmują testy jednostkowe, test integracyjny i
testy dokumentacji. Zauważ, że jeśli jakikolwiek test w sekcji nie przejdzie, następne sekcje
nie będą uruchomione. Na przykład, jeśli test jednostkowy nie przejdzie, nie będzie żadnego wyjścia
dla testów integracyjnych i dokumentacji, ponieważ te testy będą uruchomione tylko wtedy, gdy wszystkie testy jednostkowe
przejdą.

Pierwsza sekcja dla testów jednostkowych jest taka sama, jak widzieliśmy: jedna linia
dla każdego testu jednostkowego (jeden o nazwie `internal`, który dodaliśmy w Listingu 11-12) i
następnie linia podsumowania dla testów jednostkowych.

Sekcja testów integracyjnych zaczyna się od linii `Running
tests/integration_test.rs`. Następnie jest linia dla każdej funkcji testowej w
tym teście integracyjnym i linia podsumowania dla wyników testu
integracyjnego tuż przed rozpoczęciem sekcji `Doc-tests adder`.

Każdy plik testu integracyjnego ma swoją własną sekcję, więc jeśli dodamy więcej plików w
katalogu _tests_, będzie więcej sekcji testów integracyjnych.

Nadal możemy uruchomić określoną funkcję testu integracyjnego, określając
nazwę funkcji testowej jako argument do `cargo test`. Aby uruchomić wszystkie testy w
określonym pliku testu integracyjnego, użyj argumentu `--test` polecenia `cargo test`,
po którym następuje nazwa pliku:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

To polecenie uruchamia tylko testy w pliku _tests/integration_test.rs_.

#### Podmoduły w testach integracyjnych

W miarę dodawania większej liczby testów integracyjnych możesz chcieć stworzyć więcej plików w
katalogu _tests_, aby pomóc je zorganizować; na przykład możesz grupować funkcje
testowe według funkcjonalności, którą testują. Jak wspomniano wcześniej, każdy plik
w katalogu _tests_ jest kompilowany jako własny osobny crate, co jest przydatne
do tworzenia oddzielnych zakresów, aby bardziej dokładnie naśladować sposób, w jaki użytkownicy końcowi będą
używać twojego crate'a. Jednak oznacza to, że pliki w katalogu _tests_ nie
dzielą tego samego zachowania co pliki w _src_, jak nauczyłeś się w Rozdziale 7
dotyczącym tego, jak oddzielić kod na moduły i pliki.

Różne zachowanie plików w katalogu _tests_ jest najbardziej zauważalne, gdy
masz zestaw funkcji pomocniczych do użycia w wielu plikach testów integracyjnych i
próbujesz podążać za krokami w sekcji ["Oddzielanie modułów do różnych
plików"][separating-modules-into-files]<!-- ignore --> Rozdziału 7, aby
wyodrębnić je do wspólnego modułu. Na przykład, jeśli utworzymy _tests/common.rs_
i umieścimy w nim funkcję o nazwie `setup`, możemy dodać kod do `setup`, który
chcemy wywołać z wielu funkcji testowych w wielu plikach testowych:

<span class="filename">Nazwa pliku: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

Gdy uruchomimy testy ponownie, zobaczymy nową sekcję w wyjściu testowym dla pliku
_common.rs_, mimo że ten plik nie zawiera żadnych funkcji testowych ani
nie wywołaliśmy funkcji `setup` z żadnego miejsca:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

Pojawienie się `common` w wynikach testów z wyświetlonym `running 0 tests`
nie jest tym, czego chcieliśmy. Chcieliśmy tylko udostępnić kod innym
plikom testów integracyjnych. Aby uniknąć pojawienia się `common` w wyjściu testowym,
zamiast tworzyć _tests/common.rs_, utworzymy _tests/common/mod.rs_. Katalog
projektu wygląda teraz tak:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

To jest starsza konwencja nazewnictwa, którą Rust również rozumie, o której wspomnieliśmy
w ["Alternatywne ścieżki plików"][alt-paths]<!-- ignore --> w Rozdziale 7. Nazwanie
pliku w ten sposób mówi Rustowi, aby nie traktował modułu `common` jako pliku testu
integracyjnego. Gdy przeniesiemy kod funkcji `setup` do _tests/common/mod.rs_ i
usuniemy plik _tests/common.rs_, sekcja w wyjściu testowym nie będzie już
pojawiać się. Pliki w podkatalogach katalogu _tests_ nie są kompilowane jako
osobne crate'y ani nie mają sekcji w wyjściu testowym.

Po utworzeniu _tests/common/mod.rs_ możemy go użyć z dowolnego z
plików testów integracyjnych jako modułu. Oto przykład wywołania funkcji `setup`
z testu `it_adds_two` w _tests/integration_test.rs_:

<span class="filename">Nazwa pliku: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

Zauważ, że deklaracja `mod common;` jest taka sama jak deklaracja modułu,
którą zademonstrował Listing 7-21. Następnie w funkcji testowej możemy wywołać
funkcję `common::setup()`.

#### Testy integracyjne dla crate'ów binarnych

Jeśli nasz projekt jest crate'em binarnym, który zawiera tylko plik _src/main.rs_ i
nie ma pliku _src/lib.rs_, nie możemy utworzyć testów integracyjnych w
katalogu _tests_ i wprowadzić funkcji zdefiniowanych w pliku _src/main.rs_ do
zakresu za pomocą instrukcji `use`. Tylko crate'y bibliotek udostępniają funkcje, których inne
crate'y mogą używać; crate'y binarne są przeznaczone do uruchamiania samodzielnie.

To jest jeden z powodów, dla których projekty Rusta, które dostarczają plik binarny, mają
prosty plik _src/main.rs_, który wywołuje logikę znajdującą się w pliku
_src/lib.rs_. Używając tej struktury, testy integracyjne _mogą_ testować
crate biblioteki za pomocą `use`, aby udostępnić ważną funkcjonalność. Jeśli
ważna funkcjonalność działa, niewielka ilość kodu w pliku _src/main.rs_
również będzie działać, a ta niewielka ilość kodu nie musi być testowana.

## Podsumowanie

Funkcje testowe Rusta zapewniają sposób określenia, jak kod powinien działać, aby
zapewnić, że nadal działa zgodnie z oczekiwaniami, nawet gdy wprowadzasz zmiany. Testy
jednostkowe sprawdzają różne części biblioteki osobno i mogą testować prywatne
szczegóły implementacji. Testy integracyjne sprawdzają, czy wiele części biblioteki
działa razem poprawnie i używają publicznego API biblioteki do testowania kodu
w taki sam sposób, w jaki będzie go używać kod zewnętrzny. Mimo że system typów Rusta i
reguły własności pomagają zapobiegać niektórym rodzajom błędów, testy są nadal ważne, aby
zmniejszyć błędy logiczne związane z tym, jak twój kod ma się zachowywać.

Połączmy wiedzę, której nauczyłeś się w tym rozdziale i w poprzednich
rozdziałach, aby popracować nad projektem!

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
