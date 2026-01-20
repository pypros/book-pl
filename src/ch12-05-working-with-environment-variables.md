## Praca ze zmiennymi środowiskowymi

Ulepszymy plik binarny `minigrep` przez dodanie dodatkowej funkcji: opcji
wyszukiwania bez rozróżniania wielkości liter, którą użytkownik może włączyć za pomocą zmiennej
środowiskowej. Moglibyśmy uczynić tę funkcję opcją wiersza poleceń i wymagać, aby
użytkownicy wprowadzali ją za każdym razem, gdy chcą jej użyć, ale zamiast tego czyniąc ją
zmienną środowiskową, pozwalamy naszym użytkownikom ustawić zmienną środowiskową raz
i mieć wszystkie swoje wyszukiwania bez rozróżniania wielkości liter w tej sesji terminala.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

### Pisanie nieudanego testu dla wyszukiwania bez rozróżniania wielkości liter

Najpierw dodamy nową funkcję `search_case_insensitive` do biblioteki `minigrep`,
która będzie wywoływana, gdy zmienna środowiskowa ma wartość. Będziemy nadal
podążać za procesem TDD, więc pierwszym krokiem jest ponownie napisanie nieudanego testu.
Dodamy nowy test dla nowej funkcji `search_case_insensitive` i zmienimy nazwę
naszego starego testu z `one_result` na `case_sensitive`, aby wyjaśnić różnice
między dwoma testami, jak pokazano w Listingu 12-20.

<Listing number="12-20" file-name="src/lib.rs" caption="Dodawanie nowego nieudanego testu dla funkcji bez rozróżniania wielkości liter, którą zamierzamy dodać">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

Zauważ, że edytowaliśmy również `contents` starego testu. Dodaliśmy nową linię
z tekstem `"Duct tape."` używając wielkiej litery _D_, która nie powinna pasować do zapytania
`"duct"`, gdy wyszukujemy z rozróżnianiem wielkości liter. Zmiana starego testu
w ten sposób pomaga zapewnić, że nie zepsujemy przypadkowo funkcjonalności
wyszukiwania z rozróżnianiem wielkości liter, którą już zaimplementowaliśmy. Ten test powinien teraz przejść
i powinien nadal przechodzić, gdy pracujemy nad wyszukiwaniem bez rozróżniania wielkości liter.

Nowy test dla wyszukiwania bez rozróżniania wielkości liter używa `"rUsT"` jako zapytania. W
funkcji `search_case_insensitive`, którą zamierzamy dodać, zapytanie `"rUsT"`
powinno pasować do linii zawierającej `"Rust:"` z wielką literą _R_ i pasować do
linii `"Trust me."`, mimo że obie mają inną wielkość liter niż zapytanie. To
jest nasz nieudany test i nie skompiluje się, ponieważ jeszcze nie zdefiniowaliśmy
funkcji `search_case_insensitive`. Możesz dodać szkieletową
implementację, która zawsze zwraca pusty wektor, podobnie jak zrobiliśmy
dla funkcji `search` w Listingu 12-16, aby zobaczyć, jak test się kompiluje i nie przechodzi.

### Implementacja funkcji `search_case_insensitive`

Funkcja `search_case_insensitive`, pokazana w Listingu 12-21, będzie prawie
taka sama jak funkcja `search`. Jedyna różnica polega na tym, że zmienimy na małe litery
`query` i każdą `line`, aby bez względu na wielkość liter argumentów wejściowych
były tej samej wielkości, gdy sprawdzamy, czy linia zawiera zapytanie.

<Listing number="12-21" file-name="src/lib.rs" caption="Definiowanie funkcji `search_case_insensitive`, aby zmienić zapytanie i linię na małe litery przed ich porównaniem">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

Najpierw zmieniamy ciąg `query` na małe litery i przechowujemy go w nowej zmiennej o tej
samej nazwie, przesłaniając oryginalny `query`. Wywołanie `to_lowercase` na zapytaniu
jest konieczne, aby bez względu na to, czy zapytanie użytkownika to `"rust"`, `"RUST"`,
`"Rust"` czy `"rUsT"`, traktowaliśmy zapytanie tak, jakby było `"rust"` i nie
rozróżniali wielkości liter. Chociaż `to_lowercase` obsłuży podstawowy Unicode, nie
będzie w 100 procentach dokładny. Gdybyśmy pisali prawdziwą aplikację, chcielibyśmy
wykonać trochę więcej pracy tutaj, ale ta sekcja dotyczy zmiennych środowiskowych,
a nie Unicode, więc zostawimy to tak.

Zauważ, że `query` jest teraz `String`, a nie wycinkiem ciągu, ponieważ wywołanie
`to_lowercase` tworzy nowe dane, a nie odwołuje się do istniejących danych. Powiedzmy, że
zapytanie to `"rUsT"`, jako przykład: Ten wycinek ciągu nie zawiera małej litery
`u` ani `t` do użycia, więc musimy alokować nowy `String` zawierający
`"rust"`. Gdy teraz przekazujemy `query` jako argument do metody `contains`,
musimy dodać ampersand, ponieważ sygnatura `contains` jest zdefiniowana tak, aby przyjmować
wycinek ciągu.

Następnie dodajemy wywołanie `to_lowercase` na każdej `line`, aby zmienić wszystkie
znaki na małe litery. Teraz, gdy przekonwertowaliśmy `line` i `query` na małe litery,
znajdziemy dopasowania bez względu na wielkość liter zapytania.

Zobaczmy, czy ta implementacja przechodzi testy:

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

Świetnie! Przeszły. Teraz wywołajmy nową funkcję `search_case_insensitive`
z funkcji `run`. Najpierw dodamy opcję konfiguracji do struktury `Config`,
aby przełączać między wyszukiwaniem z rozróżnianiem wielkości liter a bez. Dodanie
tego pola spowoduje błędy kompilatora, ponieważ nie inicjalizujemy tego pola
nigdzie jeszcze:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

Dodaliśmy pole `ignore_case`, które przechowuje wartość logiczną. Następnie potrzebujemy, aby funkcja `run`
sprawdzała wartość pola `ignore_case` i używała tego do decyzji,
czy wywołać funkcję `search`, czy funkcję `search_case_insensitive`,
jak pokazano w Listingu 12-22. To nadal się nie skompiluje.

<Listing number="12-22" file-name="src/main.rs" caption="Wywoływanie `search` lub `search_case_insensitive` w zależności od wartości w `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

Na koniec musimy sprawdzić zmienną środowiskową. Funkcje do
pracy ze zmiennymi środowiskowymi znajdują się w module `env` w bibliotece
standardowej, który jest już w zakresie na górze _src/main.rs_. Użyjemy
funkcji `var` z modułu `env`, aby sprawdzić, czy jakakolwiek wartość została ustawiona
dla zmiennej środowiskowej o nazwie `IGNORE_CASE`, jak pokazano w Listingu 12-23.

<Listing number="12-23" file-name="src/main.rs" caption="Sprawdzanie dowolnej wartości w zmiennej środowiskowej o nazwie `IGNORE_CASE`">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

Tutaj tworzymy nową zmienną, `ignore_case`. Aby ustawić jej wartość, wywołujemy
funkcję `env::var` i przekazujemy jej nazwę zmiennej środowiskowej `IGNORE_CASE`.
Funkcja `env::var` zwraca `Result`, który będzie
pomyślnym wariantem `Ok` zawierającym wartość zmiennej środowiskowej, jeśli
zmienna środowiskowa jest ustawiona na dowolną wartość. Zwróci wariant `Err`,
jeśli zmienna środowiskowa nie jest ustawiona.

Używamy metody `is_ok` na `Result`, aby sprawdzić, czy zmienna środowiskowa
jest ustawiona, co oznacza, że program powinien wykonać wyszukiwanie bez rozróżniania wielkości liter.
Jeśli zmienna środowiskowa `IGNORE_CASE` nie jest ustawiona na nic, `is_ok` zwróci
`false`, a program wykona wyszukiwanie z rozróżnianiem wielkości liter. Nie
zależy nam na _wartości_ zmiennej środowiskowej, tylko na tym, czy jest ustawiona, czy
nie, więc sprawdzamy `is_ok`, a nie używamy `unwrap`, `expect` ani żadnej
z innych metod, które widzieliśmy na `Result`.

Przekazujemy wartość w zmiennej `ignore_case` do instancji `Config`, aby
funkcja `run` mogła odczytać tę wartość i zdecydować, czy wywołać
`search_case_insensitive`, czy `search`, jak zaimplementowaliśmy w Listingu 12-22.

Spróbujmy! Najpierw uruchomimy nasz program bez ustawionej zmiennej
środowiskowej i z zapytaniem `to`, które powinno pasować do każdej linii zawierającej
słowo _to_ pisane małymi literami:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

Wygląda na to, że nadal działa! Teraz uruchommy program z `IGNORE_CASE` ustawionym
na `1`, ale z tym samym zapytaniem `to`:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

Jeśli używasz PowerShell, będziesz musiał ustawić zmienną środowiskową i
uruchomić program jako oddzielne polecenia:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

To sprawi, że `IGNORE_CASE` będzie trwać przez resztę twojej sesji powłoki.
Można ją usunąć za pomocą polecenia cmdlet `Remove-Item`:

```console
PS> Remove-Item Env:IGNORE_CASE
```

Powinniśmy otrzymać linie zawierające _to_, które mogą mieć wielkie litery:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Doskonale, otrzymaliśmy również linie zawierające _To_! Nasz program `minigrep` może teraz wykonywać
wyszukiwanie bez rozróżniania wielkości liter kontrolowane przez zmienną środowiskową. Teraz wiesz,
jak zarządzać opcjami ustawianymi za pomocą argumentów wiersza poleceń lub zmiennych
środowiskowych.

Niektóre programy pozwalają na argumenty _i_ zmienne środowiskowe dla tej samej
konfiguracji. W tych przypadkach programy decydują, że jedno lub drugie ma
pierwszeństwo. Jako kolejne ćwiczenie na własną rękę spróbuj kontrolować rozróżnianie wielkości liter
przez argument wiersza poleceń lub zmienną środowiskową. Zdecyduj,
czy argument wiersza poleceń, czy zmienna środowiskowa powinny mieć
pierwszeństwo, jeśli program jest uruchamiany z jednym ustawionym na rozróżnianie wielkości liter, a drugim na
ignorowanie wielkości liter.

Moduł `std::env` zawiera wiele bardziej użytecznych funkcji do radzenia sobie ze
zmiennymi środowiskowymi: Sprawdź jego dokumentację, aby zobaczyć, co jest dostępne.
