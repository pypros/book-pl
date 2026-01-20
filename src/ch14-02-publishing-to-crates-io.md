## Publikowanie skrzyni na Crates.io

Używaliśmy pakietów z [crates.io](https://crates.io/)<!-- ignore --> jako
zależności naszego projektu, ale możesz również dzielić się swoim kodem z innymi ludźmi
przez publikowanie własnych pakietów. Rejestr skrzyń na
[crates.io](https://crates.io/)<!-- ignore --> dystrybuuje kod źródłowy
twoich pakietów, więc głównie hostuje kod, który jest open source.

Rust i Cargo mają funkcje, które sprawiają, że twój opublikowany pakiet jest łatwiejszy do znalezienia
i użycia przez ludzi. Porozmawiamy o niektórych z tych funkcji dalej, a następnie wyjaśnimy,
jak opublikować pakiet.

### Tworzenie użytecznych komentarzy dokumentacyjnych

Dokładne dokumentowanie twoich pakietów pomoże innym użytkownikom wiedzieć, jak i kiedy ich
używać, więc warto zainwestować czas w pisanie dokumentacji. W Rozdziale
3 omówiliśmy, jak komentować kod Rusta używając dwóch ukośników, `//`. Rust ma również
szczególny rodzaj komentarza do dokumentacji, wygodnie znany jako
_komentarz dokumentacyjny_, który wygeneruje dokumentację HTML. HTML
wyświetla zawartość komentarzy dokumentacyjnych dla publicznych elementów API przeznaczonych
dla programistów zainteresowanych wiedzą, jak _używać_ twojej skrzyni, w przeciwieństwie do tego, jak
twoja skrzynia jest _zaimplementowana_.

Komentarze dokumentacyjne używają trzech ukośników, `///`, zamiast dwóch i obsługują
notację Markdown do formatowania tekstu. Umieść komentarze dokumentacyjne tuż
przed elementem, który dokumentują. Listing 14-1 pokazuje komentarze dokumentacyjne
dla funkcji `add_one` w skrzyni o nazwie `my_crate`.

<Listing number="14-1" file-name="src/lib.rs" caption="Komentarz dokumentacyjny dla funkcji">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

Tutaj podajemy opis tego, co robi funkcja `add_one`, rozpoczynamy
sekcję z nagłówkiem `Examples`, a następnie dostarczamy kod, który demonstruje,
jak używać funkcji `add_one`. Możemy wygenerować dokumentację HTML z
tego komentarza dokumentacyjnego, uruchamiając `cargo doc`. To polecenie uruchamia
narzędzie `rustdoc` dystrybuowane z Rustem i umieszcza wygenerowaną dokumentację HTML
w katalogu _target/doc_.

Dla wygody uruchomienie `cargo doc --open` zbuduje HTML dla
dokumentacji twojej bieżącej skrzyni (a także dokumentacji dla wszystkich
zależności twojej skrzyni) i otworzy wynik w przeglądarce internetowej. Przejdź do
funkcji `add_one`, a zobaczysz, jak tekst w komentarzach dokumentacyjnych jest
renderowany, jak pokazano na Rysunku 14-1.

<img alt="Renderowana dokumentacja HTML dla funkcji `add_one` z `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Rysunek 14-1: Dokumentacja HTML dla funkcji `add_one`</span>

#### Powszechnie używane sekcje

Użyliśmy nagłówka Markdown `# Examples` w Listingu 14-1, aby utworzyć sekcję
w HTML z tytułem "Examples". Oto kilka innych sekcji, które autorzy skrzyń
powszechnie używają w swojej dokumentacji:

- **Panics**: To są scenariusze, w których dokumentowana funkcja
  może wywołać panikę. Wywołujący funkcję, którzy nie chcą, aby ich programy wywołały panikę,
  powinni upewnić się, że nie wywołują funkcji w tych sytuacjach.
- **Errors**: Jeśli funkcja zwraca `Result`, opisanie rodzajów
  błędów, które mogą wystąpić, i jakie warunki mogą spowodować zwrócenie tych błędów,
  może być pomocne dla wywołujących, aby mogli napisać kod obsługujący
  różne rodzaje błędów na różne sposoby.
- **Safety**: Jeśli funkcja jest `unsafe` do wywołania (omawiamy niebezpieczeństwo w
  Rozdziale 20), powinna być sekcja wyjaśniająca, dlaczego funkcja jest niebezpieczna
  i obejmująca niezmienniki, których funkcja oczekuje od wywołujących.

Większość komentarzy dokumentacyjnych nie potrzebuje wszystkich tych sekcji, ale to jest
dobra lista kontrolna, aby przypomnieć ci o aspektach twojego kodu, o których użytkownicy będą
zainteresowani wiedzieć.

#### Komentarze dokumentacyjne jako testy

Dodawanie przykładowych bloków kodu w komentarzach dokumentacyjnych może pomóc zademonstrować,
jak używać twojej biblioteki i ma dodatkowy bonus: Uruchomienie `cargo test`
uruchomi przykłady kodu w twojej dokumentacji jako testy! Nic nie jest lepsze niż
dokumentacja z przykładami. Ale nic nie jest gorsze niż przykłady, które nie działają,
ponieważ kod się zmienił od czasu napisania dokumentacji. Jeśli uruchomimy
`cargo test` z dokumentacją dla funkcji `add_one` z Listingu
14-1, zobaczymy sekcję w wynikach testów, która wygląda tak:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

Teraz, jeśli zmienimy funkcję lub przykład tak, że `assert_eq!`
w przykładzie wywoła panikę, i uruchomimy `cargo test` ponownie, zobaczymy, że testy dokumentacji
wykrywają, że przykład i kod są ze sobą niezsynchronizowane!

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

#### Komentarze zawartych elementów

Styl komentarza dokumentacyjnego `//!` dodaje dokumentację do elementu, który *zawiera*
komentarze, a nie do elementów *następujących* po komentarzach. Zazwyczaj
używamy tych komentarzy dokumentacyjnych wewnątrz pliku głównego skrzyni (_src/lib.rs_ według konwencji)
lub wewnątrz modułu, aby dokumentować skrzynię lub moduł jako całość.

Na przykład, aby dodać dokumentację opisującą cel skrzyni `my_crate`,
która zawiera funkcję `add_one`, dodajemy komentarze dokumentacyjne, które
zaczynają się od `//!` na początku pliku _src/lib.rs_, jak pokazano w Listingu
14-2.

<Listing number="14-2" file-name="src/lib.rs" caption="Dokumentacja dla całej skrzyni `my_crate`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

Zauważ, że nie ma żadnego kodu po ostatniej linii, która zaczyna się od `//!`. Ponieważ
rozpoczęliśmy komentarze od `//!` zamiast `///`, dokumentujemy element,
który zawiera ten komentarz, a nie element, który następuje po tym komentarzu. W
tym przypadku tym elementem jest plik _src/lib.rs_, który jest głównym plikiem skrzyni. Te
komentarze opisują całą skrzynię.

Gdy uruchomimy `cargo doc --open`, te komentarze będą wyświetlane na stronie głównej
dokumentacji dla `my_crate` powyżej listy publicznych elementów w
skrzyni, jak pokazano na Rysunku 14-2.

Komentarze dokumentacyjne wewnątrz elementów są przydatne do opisywania skrzyń i
modułów w szczególności. Użyj ich, aby wyjaśnić ogólny cel kontenera, aby
pomóc użytkownikom zrozumieć organizację skrzyni.

<img alt="Renderowana dokumentacja HTML z komentarzem dla całej skrzyni" src="img/trpl14-02.png" class="center" />

<span class="caption">Rysunek 14-2: Renderowana dokumentacja dla `my_crate`,
włączając komentarz opisujący skrzynię jako całość</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

### Eksportowanie wygodnego publicznego API

Struktura twojego publicznego API jest głównym czynnikiem przy publikowaniu
skrzyni. Ludzie, którzy używają twojej skrzyni, są mniej zaznajomieni ze strukturą niż ty
i mogą mieć trudności ze znalezieniem elementów, których chcą użyć, jeśli twoja skrzynia
ma dużą hierarchię modułów.

W Rozdziale 7 omówiliśmy, jak uczynić elementy publicznymi używając słowa kluczowego `pub` i
jak wprowadzić elementy do zakresu za pomocą słowa kluczowego `use`. Jednak struktura,
która ma sens dla ciebie podczas rozwijania skrzyni, może nie być bardzo
wygodna dla twoich użytkowników. Możesz chcieć zorganizować swoje struktury w
hierarchii zawierającej wiele poziomów, ale wtedy ludzie, którzy chcą użyć typu,
który zdefiniowałeś głęboko w hierarchii, mogą mieć problem ze znalezieniem, że ten typ
istnieje. Mogą również być zirytowani koniecznością wpisywania `use
my_crate::some_module::another_module::UsefulType;` zamiast `use
my_crate::UsefulType;`.

Dobra wiadomość jest taka, że jeśli struktura _nie jest_ wygodna dla innych do użycia
z innej biblioteki, nie musisz reorganizować swojej wewnętrznej organizacji:
Zamiast tego możesz ponownie wyeksportować elementy, aby stworzyć publiczną strukturę, która różni się
od twojej prywatnej struktury, używając `pub use`. *Ponowne eksportowanie* bierze publiczny
element w jednej lokalizacji i czyni go publicznym w innej lokalizacji, jakby był
zdefiniowany w tej innej lokalizacji.

Na przykład powiedzmy, że stworzyliśmy bibliotekę o nazwie `art` do modelowania koncepcji artystycznych.
W tej bibliotece są dwa moduły: moduł `kinds` zawierający dwa enumy
o nazwach `PrimaryColor` i `SecondaryColor` oraz moduł `utils` zawierający
funkcję o nazwie `mix`, jak pokazano w Listingu 14-3.

<Listing number="14-3" file-name="src/lib.rs" caption="Biblioteka `art` z elementami zorganizowanymi w moduły `kinds` i `utils`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

Rysunek 14-3 pokazuje, jak wyglądałaby strona główna dokumentacji dla tej skrzyni
wygenerowanej przez `cargo doc`.

<img alt="Renderowana dokumentacja dla skrzyni `art`, która wyświetla moduły `kinds` i `utils`" src="img/trpl14-03.png" class="center" />

<span class="caption">Rysunek 14-3: Strona główna dokumentacji dla `art`,
która wyświetla moduły `kinds` i `utils`</span>

Zauważ, że typy `PrimaryColor` i `SecondaryColor` nie są wymienione na
stronie głównej, podobnie jak funkcja `mix`. Musimy kliknąć `kinds` i `utils`, aby
je zobaczyć.

Inna skrzynia, która zależy od tej biblioteki, potrzebowałaby instrukcji `use`, które
wprowadzają elementy z `art` do zakresu, określając strukturę modułu, która jest
obecnie zdefiniowana. Listing 14-4 pokazuje przykład skrzyni, która używa
elementów `PrimaryColor` i `mix` ze skrzyni `art`.

<Listing number="14-4" file-name="src/main.rs" caption="Skrzynia używająca elementów skrzyni `art` z jej wyeksportowaną strukturą wewnętrzną">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

Autor kodu w Listingu 14-4, który używa skrzyni `art`, musiał
dowiedzieć się, że `PrimaryColor` jest w module `kinds`, a `mix` jest w
module `utils`. Struktura modułów skrzyni `art` jest bardziej istotna dla
programistów pracujących nad skrzynią `art` niż dla tych, którzy jej używają. Wewnętrzna
struktura nie zawiera żadnych użytecznych informacji dla kogoś próbującego
zrozumieć, jak używać skrzyni `art`, ale raczej powoduje zamieszanie, ponieważ
programiści, którzy jej używają, muszą dowiedzieć się, gdzie szukać, i muszą określić
nazwy modułów w instrukcjach `use`.

Aby usunąć wewnętrzną organizację z publicznego API, możemy zmodyfikować kod
skrzyni `art` w Listingu 14-3, aby dodać instrukcje `pub use` do ponownego wyeksportowania
elementów na najwyższym poziomie, jak pokazano w Listingu 14-5.

<Listing number="14-5" file-name="src/lib.rs" caption="Dodawanie instrukcji `pub use` do ponownego eksportowania elementów">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

Dokumentacja API, którą `cargo doc` generuje dla tej skrzyni, będzie teraz wyświetlać
i linkować ponowne eksporty na stronie głównej, jak pokazano na Rysunku 14-4, czyniąc
typy `PrimaryColor` i `SecondaryColor` oraz funkcję `mix` łatwiejszymi do znalezienia.

<img alt="Renderowana dokumentacja dla skrzyni `art` z ponownymi eksportami na stronie głównej" src="img/trpl14-04.png" class="center" />

<span class="caption">Rysunek 14-4: Strona główna dokumentacji dla `art`,
która wyświetla ponowne eksporty</span>

Użytkownicy skrzyni `art` mogą nadal widzieć i używać wewnętrznej struktury z Listingu
14-3, jak zademonstrowano w Listingu 14-4, lub mogą użyć wygodniejszej
struktury w Listingu 14-5, jak pokazano w Listingu 14-6.

<Listing number="14-6" file-name="src/main.rs" caption="Program używający ponownie wyeksportowanych elementów ze skrzyni `art`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

W przypadkach, gdy jest wiele zagnieżdżonych modułów, ponowne eksportowanie typów na najwyższym
poziomie za pomocą `pub use` może zrobić znaczącą różnicę w doświadczeniu
ludzi, którzy używają skrzyni. Innym powszechnym użyciem `pub use` jest ponowne eksportowanie
definicji zależności w bieżącej skrzyni, aby uczynić definicje tej skrzyni
częścią publicznego API twojej skrzyni.

Tworzenie użytecznej struktury publicznego API to bardziej sztuka niż nauka, i możesz
iterować, aby znaleźć API, które działa najlepiej dla twoich użytkowników. Wybór `pub use`
daje ci elastyczność w sposobie strukturyzowania twojej skrzyni wewnętrznie i oddziela
tę wewnętrzną strukturę od tego, co prezentujesz swoim użytkownikom. Spójrz na część
kodu skrzyń, które zainstalowałeś, aby zobaczyć, czy ich wewnętrzna struktura różni się
od ich publicznego API.

### Konfigurowanie konta Crates.io

Zanim będziesz mógł opublikować jakiekolwiek skrzynie, musisz utworzyć konto na
[crates.io](https://crates.io/)<!-- ignore --> i uzyskać token API. Aby to zrobić,
odwiedź stronę główną na [crates.io](https://crates.io/)<!-- ignore --> i zaloguj się
przez konto GitHub. (Konto GitHub jest obecnie wymagane, ale
strona może obsługiwać inne sposoby tworzenia konta w przyszłości.) Gdy
jesteś zalogowany, odwiedź ustawienia swojego konta na
[https://crates.io/me/](https://crates.io/me/)<!-- ignore --> i pobierz swój
klucz API. Następnie uruchom polecenie `cargo login` i wklej swój klucz API, gdy zostaniesz o to poproszony, tak:

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

To polecenie poinformuje Cargo o twoim tokenie API i zapisze go lokalnie w
_~/.cargo/credentials.toml_. Zauważ, że ten token jest tajny: Nie udostępniaj
go nikomu innemu. Jeśli udostępnisz go komukolwiek z jakiegokolwiek powodu, powinieneś
go unieważnić i wygenerować nowy token na [crates.io](https://crates.io/)<!-- ignore
-->.

### Dodawanie metadanych do nowej skrzyni

Powiedzmy, że masz skrzynię, którą chcesz opublikować. Przed publikacją będziesz musiał
dodać trochę metadanych w sekcji `[package]` pliku _Cargo.toml_
skrzyni.

Twoja skrzynia będzie potrzebować unikalnej nazwy. Podczas pracy nad skrzynią lokalnie
możesz nazwać skrzynię, jak chcesz. Jednak nazwy skrzyń na
[crates.io](https://crates.io/)<!-- ignore --> są przydzielane na zasadzie
kto pierwszy, ten lepszy. Gdy nazwa skrzyni jest zajęta, nikt inny nie może opublikować skrzyni

z tą nazwą. Przed próbą opublikowania skrzyni wyszukaj nazwę, której
chcesz użyć. Jeśli nazwa została użyta, będziesz musiał znaleźć inną nazwę i
edytować pole `name` w pliku _Cargo.toml_ w sekcji `[package]`, aby
użyć nowej nazwy do publikacji, tak:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Nawet jeśli wybrałeś unikalną nazwę, gdy uruchomisz `cargo publish`, aby opublikować
skrzynię w tym momencie, otrzymasz ostrzeżenie, a następnie błąd:

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
--snip--
error: failed to publish to registry at https://crates.io
```

To powoduje błąd, ponieważ brakuje ci kluczowych informacji. Opis i licencja są wymagane. W _Cargo.toml_ dodaj opis i pole `license`:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

Z unikalną nazwą, wersją, opisem i dodaną licencją plik _Cargo.toml_ dla projektu gotowego do publikacji może wyglądać tak:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

### Publikowanie na Crates.io

Teraz, gdy utworzyłeś konto, zapisałeś swój token API, wybrałeś nazwę i określiłeś wymagane metadane, jesteś gotowy do publikacji! Uruchom `cargo publish`.

### Publikowanie nowej wersji istniejącej skrzyni

Gdy dokonałeś zmian w swojej skrzyni i jesteś gotowy do wydania nowej wersji, zmieniasz wartość `version` w pliku _Cargo.toml_ i publikujesz ponownie. Użyj zasad wersjonowania semantycznego, aby zdecydować, jaki odpowiedni numer następnej wersji jest.

### Wycofywanie wersji z Crates.io

Chociaż nie możesz usunąć poprzednich wersji skrzyni, możesz zapobiec przyszłym projektom dodawania ich jako nowej zależności. Cargo obsługuje wycofywanie wersji skrzyni.

Aby wycofać wersję skrzyni, uruchom `cargo yank` i określ, którą wersję chcesz wycofać:

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

Dodając `--undo` do polecenia, możesz również cofnąć wycofanie:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/
