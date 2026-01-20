## Refaktoryzacja w celu poprawy modularności i obsługi błędów

Aby ulepszyć nasz program, naprawimy cztery problemy związane ze
strukturą programu i sposobem obsługi potencjalnych błędów. Po pierwsze, nasza funkcja `main`
wykonuje teraz dwa zadania: parsuje argumenty i czyta pliki. W miarę jak nasz
program rośnie, liczba oddzielnych zadań obsługiwanych przez funkcję `main` będzie
rosnąć. W miarę jak funkcja zyskuje odpowiedzialności, staje się trudniejsza do
zrozumienia, trudniejsza do testowania i trudniejsza do zmiany bez zepsucia jednej z jej
części. Najlepiej jest oddzielić funkcjonalność tak, aby każda funkcja była odpowiedzialna
za jedno zadanie.

Ten problem wiąże się również z drugim problemem: Chociaż `query` i `file_path`
są zmiennymi konfiguracyjnymi naszego programu, zmienne takie jak `contents` są używane
do wykonywania logiki programu. Im dłuższa staje się `main`, tym więcej zmiennych
będziemy musieli wprowadzić do zakresu; im więcej zmiennych mamy w zakresie, tym trudniej
będzie śledzić cel każdej z nich. Najlepiej jest zgrupować
zmienne konfiguracyjne w jedną strukturę, aby ich cel był jasny.

Trzeci problem polega na tym, że użyliśmy `expect` do wydrukowania komunikatu o błędzie, gdy
odczyt pliku się nie powiedzie, ale komunikat o błędzie po prostu drukuje `Should have been
able to read the file`. Odczyt pliku może się nie powieść na wiele sposobów: Na
przykład plik może nie istnieć lub możemy nie mieć uprawnień do jego otwarcia.
W tej chwili, niezależnie od sytuacji, wydrukowalibyśmy ten sam komunikat o błędzie dla
wszystkiego, co nie dałoby użytkownikowi żadnych informacji!

Po czwarte, używamy `expect` do obsługi błędu, a jeśli użytkownik uruchomi nasz program
bez określenia wystarczającej liczby argumentów, otrzyma błąd `index out of bounds`
z Rusta, który nie wyjaśnia jasno problemu. Najlepiej byłoby, gdyby cały
kod obsługi błędów był w jednym miejscu, aby przyszli opiekunowie mieli tylko jedno
miejsce do konsultacji kodu, gdyby logika obsługi błędów wymagała zmiany. Posiadanie
całego kodu obsługi błędów w jednym miejscu zapewni również, że drukujemy
komunikaty, które będą znaczące dla naszych użytkowników końcowych.

Zajmijmy się tymi czterema problemami przez refaktoryzację naszego projektu.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

### Rozdzielanie obaw w projektach binarnych

Problem organizacyjny przydzielania odpowiedzialności za wiele zadań
funkcji `main` jest powszechny w wielu projektach binarnych. W rezultacie wielu programistów
Rusta uważa za przydatne rozdzielenie oddzielnych obaw programu binarnego,
gdy funkcja `main` zaczyna się powiększać. Ten proces ma
następujące kroki:

- Podziel swój program na plik _main.rs_ i plik _lib.rs_ i przenieś
  logikę programu do _lib.rs_.
- Dopóki logika parsowania wiersza poleceń jest mała, może pozostać w
  funkcji `main`.
- Gdy logika parsowania wiersza poleceń zaczyna się komplikować, wyodrębnij ją
  z funkcji `main` do innych funkcji lub typów.

Odpowiedzialności, które pozostają w funkcji `main` po tym procesie,
powinny być ograniczone do następujących:

- Wywoływanie logiki parsowania wiersza poleceń z wartościami argumentów
- Konfigurowanie wszelkich innych ustawień
- Wywoływanie funkcji `run` w _lib.rs_
- Obsługa błędu, jeśli `run` zwraca błąd

Ten wzorzec dotyczy rozdzielania obaw: _main.rs_ obsługuje uruchamianie
programu, a _lib.rs_ obsługuje całą logikę wykonywanego zadania. Ponieważ nie
możesz testować funkcji `main` bezpośrednio, ta struktura pozwala testować całą
logikę programu, przenosząc ją z funkcji `main`. Kod, który
pozostaje w funkcji `main`, będzie wystarczająco mały, aby zweryfikować jego poprawność
przez przeczytanie go. Przeróbmy nasz program, postępując zgodnie z tym procesem.

#### Wyodrębnianie parsera argumentów

Wyodrębnimy funkcjonalność parsowania argumentów do funkcji, którą
wywoła `main`. Listing 12-5 pokazuje nowy początek funkcji `main`, która
wywołuje nową funkcję `parse_config`, którą zdefiniujemy w _src/main.rs_.

<Listing number="12-5" file-name="src/main.rs" caption="Wyodrębnianie funkcji `parse_config` z `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

Nadal zbieramy argumenty wiersza poleceń do wektora, ale zamiast
przypisywać wartość argumentu pod indeksem 1 do zmiennej `query` i
wartość argumentu pod indeksem 2 do zmiennej `file_path` w funkcji `main`,
przekazujemy cały wektor do funkcji `parse_config`. Funkcja
`parse_config` następnie przechowuje logikę, która określa, który argument
trafia do której zmiennej i przekazuje wartości z powrotem do `main`. Nadal tworzymy
zmienne `query` i `file_path` w `main`, ale `main` nie ma już
odpowiedzialności za określanie, jak argumenty wiersza poleceń i zmienne
odpowiadają sobie.

Ta przeróbka może wydawać się przesadą dla naszego małego programu, ale refaktoryzujemy
w małych, przyrostowych krokach. Po dokonaniu tej zmiany uruchom program ponownie, aby
zweryfikować, że parsowanie argumentów nadal działa. Dobrze jest często sprawdzać swój postęp,
aby pomóc zidentyfikować przyczynę problemów, gdy się pojawią.

#### Grupowanie wartości konfiguracyjnych

Możemy zrobić kolejny mały krok, aby dalej ulepszyć funkcję `parse_config`.
W tej chwili zwracamy krotkę, ale potem natychmiast rozbijamy tę
krotkę na poszczególne części ponownie. To jest znak, że być może nie mamy
jeszcze odpowiedniej abstrakcji.

Innym wskaźnikiem pokazującym, że jest miejsce na poprawę, jest część `config`
w `parse_config`, która sugeruje, że dwie wartości, które zwracamy, są powiązane i
są częścią jednej wartości konfiguracyjnej. Obecnie nie przekazujemy tego
znaczenia w strukturze danych inaczej niż przez grupowanie dwóch wartości w
krotkę; zamiast tego umieścimy dwie wartości w jednej strukturze i nadamy każdemu z
pól struktury znaczącą nazwę. Dzięki temu przyszłym
opiekunom tego kodu będzie łatwiej zrozumieć, jak różne wartości odnoszą się do siebie
i jaki jest ich cel.

Listing 12-6 pokazuje ulepszenia funkcji `parse_config`.

<Listing number="12-6" file-name="src/main.rs" caption="Refaktoryzacja `parse_config`, aby zwracała instancję struktury `Config`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

Dodaliśmy strukturę o nazwie `Config` zdefiniowaną tak, aby miała pola o nazwach `query` i
`file_path`. Sygnatura `parse_config` teraz wskazuje, że zwraca
wartość `Config`. W ciele `parse_config`, gdzie zwracaliśmy
wycinki ciągów, które odwołują się do wartości `String` w `args`, teraz definiujemy `Config`
tak, aby zawierał posiadane wartości `String`. Zmienna `args` w `main` jest właścicielem
wartości argumentów i tylko pozwala funkcji `parse_config` je pożyczyć,
co oznacza, że naruszylibyśmy zasady pożyczania Rusta, gdyby `Config` próbował przejąć
własność wartości w `args`.

Istnieje wiele sposobów, w jakie moglibyśmy zarządzać danymi `String`; najłatwiejsza,
choć nieco nieefektywna, droga to wywołanie metody `clone` na wartościach.
To stworzy pełną kopię danych dla instancji `Config` do posiadania, co
zajmuje więcej czasu i pamięci niż przechowywanie referencji do danych ciągu.
Jednak klonowanie danych również sprawia, że nasz kod jest bardzo prosty, ponieważ
nie musimy zarządzać czasami życia referencji; w tych okolicznościach
rezygnacja z niewielkiej wydajności w celu uzyskania prostoty jest wartościowym kompromisem.

> ### Kompromisy używania `clone`
>
> Wśród wielu Rustacean istnieje tendencja do unikania używania `clone` do naprawiania
> problemów z własnością ze względu na jego koszt w czasie wykonania. W
> [Rozdziale 13][ch13]<!-- ignore --> dowiesz się, jak używać bardziej efektywnych
> metod w tego typu sytuacji. Ale na razie można skopiować kilka
> ciągów, aby kontynuować postęp, ponieważ wykonasz te kopie tylko
> raz, a twoja ścieżka pliku i ciąg zapytania są bardzo małe. Lepiej mieć
> działający program, który jest trochę nieefektywny, niż próbować hiperoptymalizować kod
> przy pierwszym podejściu. W miarę jak stajesz się bardziej doświadczony w Rust, będzie
> łatwiej zacząć od najbardziej efektywnego rozwiązania, ale na razie jest
> całkowicie akceptowalne wywołanie `clone`.

Zaktualizowaliśmy `main` tak, aby umieszczał instancję `Config` zwróconą przez
`parse_config` w zmiennej o nazwie `config`, i zaktualizowaliśmy kod, który
wcześniej używał oddzielnych zmiennych `query` i `file_path`, aby teraz
używał pól struktury `Config`.

Teraz nasz kod wyraźniej przekazuje, że `query` i `file_path` są powiązane i
że ich celem jest skonfigurowanie sposobu działania programu. Każdy kod, który
używa tych wartości, wie, że ma je znaleźć w instancji `config` w polach
nazwanych zgodnie z ich celem.

#### Tworzenie konstruktora dla `Config`

Do tej pory wyodrębniliśmy logikę odpowiedzialną za parsowanie argumentów wiersza poleceń
z `main` i umieściliśmy ją w funkcji `parse_config`. Dzięki temu
pomogliśmy sobie zobaczyć, że wartości `query` i `file_path` były powiązane, i że
relacja ta powinna być przekazana w naszym kodzie. Następnie dodaliśmy strukturę `Config`, aby
nazwać powiązany cel `query` i `file_path` i móc zwrócić
nazwy wartości jako nazwy pól struktury z funkcji `parse_config`.

Więc teraz, gdy celem funkcji `parse_config` jest utworzenie instancji `Config`,
możemy zmienić `parse_config` z zwykłej funkcji na funkcję
o nazwie `new`, która jest powiązana ze strukturą `Config`. Dokonanie tej zmiany
sprawi, że kod będzie bardziej idiomatyczny. Możemy tworzyć instancje typów w
bibliotece standardowej, takich jak `String`, wywołując `String::new`. Podobnie, przez
zmianę `parse_config` na funkcję `new` powiązaną z `Config`, będziemy
mogli tworzyć instancje `Config` przez wywołanie `Config::new`. Listing 12-7
pokazuje zmiany, które musimy wprowadzić.

<Listing number="12-7" file-name="src/main.rs" caption="Zmiana `parse_config` na `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

Zaktualizowaliśmy `main` tam, gdzie wywoływaliśmy `parse_config`, aby zamiast tego wywołać
`Config::new`. Zmieniliśmy nazwę `parse_config` na `new` i przenieśliśmy ją
w bloku `impl`, który kojarzy funkcję `new` z `Config`. Spróbuj
skompilować ten kod ponownie, aby upewnić się, że działa.

### Naprawianie obsługi błędów

Teraz popracujemy nad naprawieniem naszej obsługi błędów. Przypomnij sobie, że próba dostępu do
wartości w wektorze `args` pod indeksem 1 lub indeksem 2 spowoduje panikę programu,
jeśli wektor zawiera mniej niż trzy elementy. Spróbuj uruchomić program
bez żadnych argumentów; będzie to wyglądać tak:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

Linia `index out of bounds: the len is 1 but the index is 1` jest komunikatem o błędzie
przeznaczonym dla programistów. Nie pomoże naszym użytkownikom końcowym zrozumieć, co
powinni zrobić zamiast tego. Naprawmy to teraz.

#### Poprawa komunikatu o błędzie

W Listingu 12-8 dodajemy sprawdzenie w funkcji `new`, które zweryfikuje, czy
wycinek jest wystarczająco długi przed dostępem do indeksu 1 i indeksu 2. Jeśli wycinek nie jest
wystarczająco długi, program wywołuje panikę i wyświetla lepszy komunikat o błędzie.

<Listing number="12-8" file-name="src/main.rs" caption="Dodawanie sprawdzenia liczby argumentów">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

Ten kod jest podobny do [funkcji `Guess::new`, którą napisaliśmy w Listingu
9-13][ch9-custom-types]<!-- ignore -->, gdzie wywołaliśmy `panic!`, gdy
argument `value` był poza zakresem prawidłowych wartości. Zamiast sprawdzać
zakres wartości tutaj, sprawdzamy, czy długość `args` wynosi co najmniej
`3`, a reszta funkcji może działać przy założeniu, że ten
warunek został spełniony. Jeśli `args` ma mniej niż trzy elementy, ten warunek
będzie `true` i wywołamy makro `panic!`, aby natychmiast zakończyć program.

Z tymi kilkoma dodatkowymi liniami kodu w `new`, uruchommy program ponownie bez żadnych
argumentów, aby zobaczyć, jak wygląda teraz błąd:

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

To wyjście jest lepsze: Teraz mamy rozsądny komunikat o błędzie. Jednak mamy również
zbędne informacje, których nie chcemy dawać naszym użytkownikom. Być może
technika, której użyliśmy w Listingu 9-13, nie jest najlepsza do użycia tutaj: Wywołanie
`panic!` jest bardziej odpowiednie dla problemu programistycznego niż problemu użytkowania,
[jak omówiono w Rozdziale 9][ch9-error-guidelines]<!-- ignore -->. Zamiast tego
użyjemy innej techniki, o której dowiedziałeś się w Rozdziale 9—[zwracania
`Result`][ch9-result]<!-- ignore -->, który wskazuje albo sukces, albo błąd.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### Zwracanie `Result` zamiast wywoływania `panic!`

Możemy zamiast tego zwrócić wartość `Result`, która będzie zawierać instancję `Config` w
przypadku sukcesu i opisze problem w przypadku błędu. Również
zmienimy nazwę funkcji z `new` na `build`, ponieważ wielu
programistów oczekuje, że funkcje `new` nigdy nie zawiodą. Gdy `Config::build`
komunikuje się z `main`, możemy użyć typu `Result`, aby zasygnalizować, że wystąpił
problem. Następnie możemy zmienić `main`, aby przekonwertować wariant `Err` na bardziej
praktyczny błąd dla naszych użytkowników bez otaczającego tekstu o `thread
'main'` i `RUST_BACKTRACE`, który powoduje wywołanie `panic!`.

Listing 12-9 pokazuje zmiany, które musimy wprowadzić do wartości zwracanej
funkcji, którą teraz nazywamy `Config::build`, i ciała funkcji potrzebnego
do zwrócenia `Result`. Zauważ, że to się nie skompiluje, dopóki nie zaktualizujemy również `main`,
co zrobimy w następnym listingu.

<Listing number="12-9" file-name="src/main.rs" caption="Zwracanie `Result` z `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

Nasza funkcja `build` zwraca `Result` z instancją `Config` w przypadku sukcesu
i literałem ciągu w przypadku błędu. Nasze wartości błędów będą zawsze
literałami ciągów, które mają czas życia `'static`.

Wprowadziliśmy dwie zmiany w ciele funkcji: Zamiast wywoływać `panic!`,
gdy użytkownik nie przekaże wystarczającej liczby argumentów, teraz zwracamy wartość `Err`, i
opakowaliśmy wartość zwracaną `Config` w `Ok`. Te zmiany sprawiają, że
funkcja jest zgodna z nową sygnaturą typu.

Zwracanie wartości `Err` z `Config::build` pozwala funkcji `main`
obsłużyć wartość `Result` zwróconą z funkcji `build` i wyjść z
procesu bardziej czysto w przypadku błędu.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### Wywoływanie `Config::build` i obsługa błędów

Aby obsłużyć przypadek błędu i wydrukować przyjazny dla użytkownika komunikat, musimy zaktualizować
`main`, aby obsłużyć `Result` zwracany przez `Config::build`, jak pokazano w
Listingu 12-10. Przejmiemy również odpowiedzialność za wyjście z narzędzia wiersza poleceń
z niezerowym kodem błędu od `panic!` i zamiast tego zaimplementujemy to ręcznie. Niezerowy status wyjścia jest konwencją sygnalizującą procesowi,
który wywołał nasz program, że program zakończył się ze stanem błędu.

<Listing number="12-10" file-name="src/main.rs" caption="Wyjście z kodem błędu, jeśli budowanie `Config` się nie powiedzie">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

W tym listingu użyliśmy metody, której jeszcze nie omówiliśmy szczegółowo:
`unwrap_or_else`, która jest zdefiniowana na `Result<T, E>` przez bibliotekę standardową.
Używanie `unwrap_or_else` pozwala nam zdefiniować niestandardową, nie-`panic!` obsługę
błędów. Jeśli `Result` jest wartością `Ok`, zachowanie tej metody jest podobne
do `unwrap`: Zwraca wewnętrzną wartość, którą `Ok` opakowuje. Jednak jeśli
wartość jest wartością `Err`, ta metoda wywołuje kod w domknięciu, które jest
anonimową funkcją, którą definiujemy i przekazujemy jako argument do `unwrap_or_else`.
Omówimy domknięcia bardziej szczegółowo w [Rozdziale 13][ch13]<!-- ignore -->. Na
razie musisz tylko wiedzieć, że `unwrap_or_else` przekaże wewnętrzną wartość
`Err`, którą w tym przypadku jest statyczny ciąg `"not enough arguments"`,
który dodaliśmy w Listingu 12-9, do naszego domknięcia w argumencie `err`, który
pojawia się między pionowymi kreskami. Kod w domknięciu może następnie użyć
wartości `err`, gdy jest uruchamiany.

Dodaliśmy nową linię `use`, aby wprowadzić `process` z biblioteki standardowej do
zakresu. Kod w domknięciu, który zostanie uruchomiony w przypadku błędu, to tylko dwie
linie: Drukujemy wartość `err`, a następnie wywołujemy `process::exit`.
Funkcja `process::exit` natychmiast zatrzyma program i zwróci
liczbę, która została przekazana jako kod statusu wyjścia. Jest to podobne do
obsługi opartej na `panic!`, której użyliśmy w Listingu 12-8, ale nie otrzymujemy już całego
dodatkowego wyjścia. Spróbujmy:

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

Świetnie! To wyjście jest znacznie bardziej przyjazne dla naszych użytkowników.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

### Wyodrębnianie logiki z `main`

Teraz, gdy zakończyliśmy refaktoryzację parsowania konfiguracji, zwróćmy się do
logiki programu. Jak stwierdziliśmy w ["Rozdzielaniu obaw w projektach
binarnych"](#separation-of-concerns-for-binary-projects)<!-- ignore -->, wyodrębnimy
funkcję o nazwie `run`, która będzie przechowywać całą logikę obecnie w
funkcji `main`, która nie jest związana z konfiguracją lub obsługą
błędów. Gdy skończymy, funkcja `main` będzie zwięzła i łatwa do zweryfikowania
przez inspekcję, i będziemy mogli pisać testy dla całej pozostałej logiki.

Listing 12-11 pokazuje małe, przyrostowe ulepszenie wyodrębnienia funkcji `run`.

<Listing number="12-11" file-name="src/main.rs" caption="Wyodrębnianie funkcji `run` zawierającej resztę logiki programu">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

Funkcja `run` teraz zawiera całą pozostałą logikę z `main`, zaczynając
od odczytu pliku. Funkcja `run` przyjmuje instancję `Config` jako
argument.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

#### Zwracanie błędów z `run`

Z pozostałą logiką programu oddzieloną do funkcji `run`, możemy
poprawić obsługę błędów, jak zrobiliśmy z `Config::build` w Listingu 12-9.
Zamiast pozwalać programowi wywołać panikę przez wywołanie `expect`, funkcja `run`
zwróci `Result<T, E>`, gdy coś pójdzie nie tak. To pozwoli
nam dalej skonsolidować logikę wokół obsługi błędów w `main` w
przyjazny dla użytkownika sposób. Listing 12-12 pokazuje zmiany, które musimy wprowadzić do
sygnatury i ciała `run`.

<Listing number="12-12" file-name="src/main.rs" caption="Zmiana funkcji `run`, aby zwracała `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

Wprowadziliśmy tutaj trzy znaczące zmiany. Po pierwsze, zmieniliśmy typ zwracany
funkcji `run` na `Result<(), Box<dyn Error>>`. Ta funkcja wcześniej
zwracała typ jednostkowy, `()`, i zachowujemy to jako wartość zwracaną w
przypadku `Ok`.

Dla typu błędu użyliśmy obiektu cechy `Box<dyn Error>` (i wprowadziliśmy
`std::error::Error` do zakresu za pomocą instrukcji `use` na górze). Omówimy
obiekty cech w [Rozdziale 18][ch18]<!-- ignore -->. Na razie po prostu wiedz, że
`Box<dyn Error>` oznacza, że funkcja zwróci typ, który implementuje cechę
`Error`, ale nie musimy określać, jaki konkretny typ będzie wartością zwracaną. To daje nam elastyczność, aby zwracać wartości błędów, które mogą być
różnych typów w różnych przypadkach błędów. Słowo kluczowe `dyn` jest skrótem od
_dynamic_ (dynamiczny).

Po drugie, usunęliśmy wywołanie `expect` na rzecz operatora `?`, jak
rozmawialiśmy w [Rozdziale 9][ch9-question-mark]<!-- ignore -->. Zamiast
`panic!` przy błędzie, `?` zwróci wartość błędu z bieżącej funkcji
dla wywołującego do obsłużenia.

Po trzecie, funkcja `run` teraz zwraca wartość `Ok` w przypadku sukcesu.
Zadeklarowaliśmy typ sukcesu funkcji `run` jako `()` w sygnaturze,
co oznacza, że musimy opakować wartość typu jednostkowego w wartość `Ok`. Ta
składnia `Ok(())` może wyglądać trochę dziwnie na początku. Ale używanie `()` w ten sposób jest
idiomatycznym sposobem wskazania, że wywołujemy `run` tylko dla jego efektów ubocznych;
nie zwraca wartości, której potrzebujemy.

Gdy uruchomisz ten kod, skompiluje się, ale wyświetli ostrzeżenie:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

Rust mówi nam, że nasz kod zignorował wartość `Result`, a wartość `Result`
może wskazywać, że wystąpił błąd. Ale nie sprawdzamy, czy
wystąpił błąd, czy nie, a kompilator przypomina nam, że prawdopodobnie mieliśmy na myśli
jakiś kod obsługi błędów tutaj! Naprawmy ten problem teraz.

#### Obsługa błędów zwróconych z `run` w `main`

Sprawdzimy błędy i obsłużymy je za pomocą techniki podobnej do tej, której użyliśmy
z `Config::build` w Listingu 12-10, ale z niewielką różnicą:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

Używamy `if let` zamiast `unwrap_or_else`, aby sprawdzić, czy `run` zwraca
wartość `Err` i wywołać `process::exit(1)`, jeśli tak. Funkcja `run`
nie zwraca wartości, którą chcemy `unwrap` w taki sam sposób, w jaki
`Config::build` zwraca instancję `Config`. Ponieważ `run` zwraca `()` w
przypadku sukcesu, zależy nam tylko na wykryciu błędu, więc nie potrzebujemy
`unwrap_or_else`, aby zwrócić rozpakowaną wartość, która byłaby tylko `()`.

Ciała `if let` i funkcji `unwrap_or_else` są takie same w
obu przypadkach: Drukujemy błąd i wychodzimy.

### Dzielenie kodu na skrzynię biblioteczną

Nasz projekt `minigrep` wygląda dobrze jak dotąd! Teraz podzielimy plik
_src/main.rs_ i umieścimy część kodu w pliku _src/lib.rs_. W ten sposób
możemy testować kod i mieć plik _src/main.rs_ z mniejszą liczbą odpowiedzialności.

Zdefiniujmy kod odpowiedzialny za wyszukiwanie tekstu w _src/lib.rs_ zamiast
w _src/main.rs_, co pozwoli nam (lub komukolwiek innemu używającemu naszej
biblioteki `minigrep`) wywołać funkcję wyszukiwania z większej liczby kontekstów niż nasz
plik binarny `minigrep`.

Najpierw zdefiniujmy sygnaturę funkcji `search` w _src/lib.rs_, jak pokazano w
Listingu 12-13, z ciałem, które wywołuje makro `unimplemented!`. Wyjaśnimy
sygnaturę bardziej szczegółowo, gdy wypełnimy implementację.

<Listing number="12-13" file-name="src/lib.rs" caption="Definiowanie funkcji `search` w *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

Użyliśmy słowa kluczowego `pub` w definicji funkcji, aby wyznaczyć `search`
jako część publicznego API naszej skrzyni bibliotecznej. Teraz mamy skrzynię biblioteczną, której
możemy użyć z naszej skrzyni binarnej i którą możemy testować!

Teraz musimy wprowadzić kod zdefiniowany w _src/lib.rs_ do zakresu
skrzyni binarnej w _src/main.rs_ i go wywołać, jak pokazano w Listingu 12-14.

<Listing number="12-14" file-name="src/main.rs" caption="Używanie funkcji `search` skrzyni bibliotecznej `minigrep` w *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

Dodajemy linię `use minigrep::search`, aby wprowadzić funkcję `search` z
skrzyni bibliotecznej do zakresu skrzyni binarnej. Następnie w funkcji `run`,
zamiast drukować zawartość pliku, wywołujemy funkcję `search`
i przekazujemy wartość `config.query` i `contents` jako argumenty. Następnie
`run` użyje pętli `for`, aby wydrukować każdą linię zwróconą z `search`, która
pasowała do zapytania. To również dobry moment, aby usunąć wywołania `println!` w
funkcji `main`, które wyświetlały zapytanie i ścieżkę pliku, aby nasz
program drukował tylko wyniki wyszukiwania (jeśli nie wystąpią błędy).

Zauważ, że funkcja wyszukiwania będzie zbierać wszystkie wyniki do wektora,
który zwraca, zanim nastąpi jakiekolwiek drukowanie. Ta implementacja może być wolna w
wyświetlaniu wyników podczas wyszukiwania dużych plików, ponieważ wyniki nie są drukowane w miarę
ich znajdowania; omówimy możliwy sposób naprawienia tego za pomocą iteratorów w
Rozdziale 13.

Uff! To było dużo pracy, ale przygotowaliśmy się na sukces w
przyszłości. Teraz znacznie łatwiej jest obsługiwać błędy, a kod jest bardziej
modularny. Prawie cała nasza praca będzie wykonywana w _src/lib.rs_ od teraz.

Wykorzystajmy tę nowo odkrytą modularność, robiąc coś, co byłoby
trudne ze starym kodem, ale jest łatwe z nowym kodem: Napiszemy
kilka testów!

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
