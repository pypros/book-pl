## Jak pisać testy

_Testy_ to funkcje Rusta, które weryfikują, że kod nietestowy działa w
oczekiwany sposób. Ciała funkcji testowych zazwyczaj wykonują te trzy
akcje:

- Konfigurują potrzebne dane lub stan.
- Uruchamiają kod, który chcesz przetestować.
- Sprawdzają, czy wyniki są takie, jakich oczekujesz.

Przyjrzyjmy się funkcjom, które Rust dostarcza specjalnie do pisania testów
wykonujących te akcje, w tym atrybutowi `test`, kilku makrom i
atrybutowi `should_panic`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### Strukturyzowanie funkcji testowych

W najprostszej formie test w Rust to funkcja zaadnotowana atrybutem `test`.
Atrybuty to metadane o fragmentach kodu Rusta; jednym przykładem jest
atrybut `derive`, którego używaliśmy ze strukturami w Rozdziale 5. Aby zmienić funkcję
w funkcję testową, dodaj `#[test]` w linii przed `fn`. Gdy uruchamiasz
testy poleceniem `cargo test`, Rust buduje plik binarny uruchamiający testy, który wykonuje
zaadnotowane funkcje i raportuje, czy każda funkcja testowa przeszła, czy
nie.

Za każdym razem, gdy tworzymy nowy projekt biblioteki z Cargo, moduł testowy z funkcją
testową jest automatycznie generowany dla nas. Ten moduł daje ci
szablon do pisania testów, abyś nie musiał szukać dokładnej
struktury i składni za każdym razem, gdy rozpoczynasz nowy projekt. Możesz dodać tyle
dodatkowych funkcji testowych i modułów testowych, ile chcesz!

Zbadamy niektóre aspekty działania testów, eksperymentując z szablonem
testowym, zanim faktycznie przetestujemy jakikolwiek kod. Następnie napiszemy prawdziwe testy,
które wywołają kod, który napisaliśmy, i sprawdzą, czy jego zachowanie jest poprawne.

Stwórzmy nowy projekt biblioteki o nazwie `adder`, który będzie dodawał dwie liczby:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

Zawartość pliku _src/lib.rs_ w twojej bibliotece `adder` powinna wyglądać jak
Listing 11-1.

<Listing number="11-1" file-name="src/lib.rs" caption="Kod wygenerowany automatycznie przez `cargo new`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

Plik zaczyna się od przykładowej funkcji `add`, abyśmy mieli coś do
testowania.

Na razie skupmy się wyłącznie na funkcji `it_works`. Zauważ adnotację `#[test]`:
Ten atrybut wskazuje, że jest to funkcja testowa, więc program
uruchamiający testy wie, że ma traktować tę funkcję jako test. Możemy również mieć funkcje nietestowe
w module `tests`, aby pomóc w konfiguracji typowych scenariuszy lub wykonywaniu
typowych operacji, więc zawsze musimy wskazać, które funkcje są testami.

Przykładowe ciało funkcji używa makra `assert_eq!`, aby sprawdzić, czy `result`,
który zawiera wynik wywołania `add` z 2 i 2, równa się 4. To
sprawdzenie służy jako przykład formatu typowego testu. Uruchommy go,
aby zobaczyć, że ten test przechodzi.

Polecenie `cargo test` uruchamia wszystkie testy w naszym projekcie, jak pokazano w Listingu
11-2.

<Listing number="11-2" caption="Wyjście z uruchomienia automatycznie wygenerowanego testu">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Cargo skompilowało i uruchomiło test. Widzimy linię `running 1 test`. Następna
linia pokazuje nazwę wygenerowanej funkcji testowej, nazwanej `tests::it_works`,
i że wynik uruchomienia tego testu to `ok`. Ogólne podsumowanie `test
result: ok.` oznacza, że wszystkie testy przeszły, a część, która mówi `1
passed; 0 failed`, sumuje liczbę testów, które przeszły lub nie.

Możliwe jest oznaczenie testu jako ignorowanego, aby nie był uruchamiany w określonej
instancji; omówimy to w sekcji ["Ignorowanie testów, chyba że wyraźnie
zażądano"][ignoring]<!-- ignore --> później w tym rozdziale. Ponieważ
nie zrobiliśmy tego tutaj, podsumowanie pokazuje `0 ignored`. Możemy również przekazać
argument do polecenia `cargo test`, aby uruchomić tylko testy, których nazwa pasuje do
ciągu; nazywa się to _filtrowaniem_, i omówimy to w sekcji ["Uruchamianie
podzbioru testów według nazwy"][subset]<!-- ignore -->. Tutaj nie
filtrowaliśmy uruchamianych testów, więc koniec podsumowania pokazuje `0 filtered out`.

Statystyka `0 measured` jest dla testów wydajnościowych, które mierzą wydajność.
Testy wydajnościowe są, w momencie pisania tego tekstu, dostępne tylko w nightly Rust. Zobacz
[dokumentację o testach wydajnościowych][bench], aby dowiedzieć się więcej.

Następna część wyjścia testowego zaczynająca się od `Doc-tests adder` jest dla
wyników testów dokumentacji. Nie mamy jeszcze żadnych testów dokumentacji,
ale Rust może kompilować przykłady kodu, które pojawiają się w naszej dokumentacji API.
Ta funkcja pomaga utrzymać dokumentację i kod w synchronizacji! Omówimy, jak
pisać testy dokumentacji w sekcji ["Komentarze dokumentacji jako
testy"][doc-comments]<!-- ignore --> Rozdziału 14. Na razie
zignorujemy wyjście `Doc-tests`.

Zacznijmy dostosowywać test do naszych potrzeb. Najpierw zmień nazwę
funkcji `it_works` na inną nazwę, taką jak `exploration`, w ten sposób:

<span class="filename">Nazwa pliku: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

Następnie uruchom `cargo test` ponownie. Wyjście teraz pokazuje `exploration` zamiast
`it_works`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

Teraz dodamy kolejny test, ale tym razem stworzymy test, który nie przejdzie! Testy
nie przechodzą, gdy coś w funkcji testowej panikuje. Każdy test jest uruchamiany w nowym
wątku, a gdy główny wątek widzi, że wątek testowy umarł, test jest
oznaczany jako nieudany. W Rozdziale 9 rozmawialiśmy o tym, jak najprostszym sposobem na panikę
jest wywołanie makra `panic!`. Wprowadź nowy test jako funkcję o nazwie
`another`, aby twój plik _src/lib.rs_ wyglądał jak Listing 11-3.

<Listing number="11-3" file-name="src/lib.rs" caption="Dodawanie drugiego testu, który nie przejdzie, ponieważ wywołujemy makro `panic!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

Uruchom testy ponownie używając `cargo test`. Wyjście powinno wyglądać jak Listing
11-4, który pokazuje, że nasz test `exploration` przeszedł, a `another` nie.

<Listing number="11-4" caption="Wyniki testów, gdy jeden test przechodzi, a jeden nie">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

Zamiast `ok`, linia `test tests::another` pokazuje `FAILED`. Dwie nowe
sekcje pojawiają się między indywidualnymi wynikami a podsumowaniem: Pierwsza
wyświetla szczegółowy powód każdego niepowodzenia testu. W tym przypadku otrzymujemy
szczegóły, że `tests::another` nie powiódł się, ponieważ spanikował z komunikatem `Make
this test fail` w linii 17 pliku _src/lib.rs_. Następna sekcja wymienia
tylko nazwy wszystkich nieudanych testów, co jest przydatne, gdy jest wiele
testów i wiele szczegółowego wyjścia nieudanych testów. Możemy użyć nazwy
nieudanego testu, aby uruchomić tylko ten test w celu łatwiejszego debugowania; porozmawiamy więcej
o sposobach uruchamiania testów w sekcji ["Kontrolowanie sposobu uruchamiania
testów"][controlling-how-tests-are-run]<!-- ignore -->.

Linia podsumowania wyświetla się na końcu: Ogólnie nasz wynik testu to `FAILED`. Mieliśmy
jeden test, który przeszedł, i jeden test, który nie przeszedł.

Teraz, gdy zobaczyłeś, jak wyglądają wyniki testów w różnych scenariuszach,
przyjrzyjmy się niektórym makrom innym niż `panic!`, które są przydatne w testach.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### Sprawdzanie wyników za pomocą `assert!`

Makro `assert!`, dostarczone przez bibliotekę standardową, jest przydatne, gdy chcesz
upewnić się, że jakiś warunek w teście ewaluuje się do `true`. Przekazujemy
makru `assert!` argument, który ewaluuje się do wartości logicznej. Jeśli wartość to
`true`, nic się nie dzieje i test przechodzi. Jeśli wartość to `false`,
makro `assert!` wywołuje `panic!`, aby spowodować niepowodzenie testu. Używanie makra `assert!`
pomaga nam sprawdzić, czy nasz kod działa w sposób, który zamierzamy.

W Rozdziale 5, Listing 5-15, użyliśmy struktury `Rectangle` i metody `can_hold`,
które są powtórzone tutaj w Listingu 11-5. Umieśćmy ten kod w pliku
_src/lib.rs_, a następnie napiszmy dla niego testy używając makra `assert!`.

<Listing number="11-5" file-name="src/lib.rs" caption="Struktura `Rectangle` i jej metoda `can_hold` z Rozdziału 5">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

Metoda `can_hold` zwraca wartość logiczną, co oznacza, że jest idealnym przypadkiem użycia
dla makra `assert!`. W Listingu 11-6 piszemy test, który sprawdza
metodę `can_hold` przez utworzenie instancji `Rectangle` o szerokości 8 i
wysokości 7 i sprawdzenie, że może pomieścić inną instancję `Rectangle` o
szerokości 5 i wysokości 1.

<Listing number="11-6" file-name="src/lib.rs" caption="Test dla `can_hold`, który sprawdza, czy większy prostokąt może rzeczywiście pomieścić mniejszy prostokąt">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

Zauważ linię `use super::*;` wewnątrz modułu `tests`. Moduł `tests` jest
zwykłym modułem, który podąża za zwykłymi regułami widoczności, które omówiliśmy w Rozdziale
7 w sekcji ["Ścieżki do odwoływania się do elementu w drzewie
modułów"][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore -->.
Ponieważ moduł `tests` jest modułem wewnętrznym, musimy wprowadzić
kod testowany w module zewnętrznym do zakresu modułu wewnętrznego. Używamy
tutaj globu, więc wszystko, co definiujemy w module zewnętrznym, jest dostępne dla tego
modułu `tests`.

Nazwaliśmy nasz test `larger_can_hold_smaller` i utworzyliśmy dwie
instancje `Rectangle`, których potrzebujemy. Następnie wywołaliśmy makro `assert!` i
przekazaliśmy mu wynik wywołania `larger.can_hold(&smaller)`. To wyrażenie
powinno zwrócić `true`, więc nasz test powinien przejść. Przekonajmy się!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Przechodzi! Dodajmy kolejny test, tym razem sprawdzając, że mniejszy
prostokąt nie może pomieścić większego prostokąta:

<span class="filename">Nazwa pliku: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

Ponieważ poprawny wynik funkcji `can_hold` w tym przypadku to `false`,
musimy zanegować ten wynik przed przekazaniem go do makra `assert!`. W
rezultacie nasz test przejdzie, jeśli `can_hold` zwróci `false`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Dwa testy, które przechodzą! Teraz zobaczmy, co się stanie z wynikami naszych testów, gdy
wprowadzimy błąd do naszego kodu. Zmienimy implementację metody `can_hold`
przez zastąpienie znaku większości (`>`) znakiem mniejszości (`<`)
podczas porównywania szerokości:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

Uruchomienie testów teraz produkuje następujące:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

Nasze testy wykryły błąd! Ponieważ `larger.width` to `8`, a `smaller.width` to
`5`, porównanie szerokości w `can_hold` teraz zwraca `false`: 8 nie jest
mniejsze niż 5.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### Testowanie równości za pomocą `assert_eq!` i `assert_ne!`

Powszechnym sposobem weryfikacji funkcjonalności jest testowanie równości między wynikiem
testowanego kodu a wartością, którą oczekujesz, że kod zwróci. Możesz
to zrobić używając makra `assert!` i przekazując mu wyrażenie używające
operatora `==`. Jednak jest to tak powszechny test, że biblioteka standardowa
dostarcza parę makr—`assert_eq!` i `assert_ne!`—aby wykonać ten test
wygodniej. Te makra porównują dwa argumenty pod kątem równości lub
nierówności, odpowiednio. Wypisują również dwie wartości, jeśli asercja
nie powiedzie się, co ułatwia zobaczenie _dlaczego_ test nie powiódł się; odwrotnie,
makro `assert!` tylko wskazuje, że otrzymało wartość `false` dla wyrażenia `==`,
bez wypisywania wartości, które doprowadziły do wartości `false`.

W Listingu 11-7 piszemy funkcję o nazwie `add_two`, która dodaje `2` do swojego
parametru, a następnie testujemy tę funkcję używając makra `assert_eq!`.

<Listing number="11-7" file-name="src/lib.rs" caption="Testowanie funkcji `add_two` używając makra `assert_eq!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

Sprawdźmy, czy przechodzi!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

Tworzymy zmienną o nazwie `result`, która przechowuje wynik wywołania
`add_two(2)`. Następnie przekazujemy `result` i `4` jako argumenty do
makra `assert_eq!`. Linia wyjściowa dla tego testu to `test tests::it_adds_two
... ok`, a tekst `ok` wskazuje, że nasz test przeszedł!

Wprowadźmy błąd do naszego kodu, aby zobaczyć, jak wygląda `assert_eq!`, gdy
nie powiedzie się. Zmień implementację funkcji `add_two`, aby zamiast tego dodawała `3`:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

Uruchom testy ponownie:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

Nasz test wykrył błąd! Test `tests::it_adds_two` nie powiódł się, a komunikat
mówi nam, że asercja, która nie powiodła się, to `left == right` i jakie są wartości `left`
i `right`. Ten komunikat pomaga nam rozpocząć debugowanie: Argument `left`,
gdzie mieliśmy wynik wywołania `add_two(2)`, wynosił `5`, ale
argument `right` wynosił `4`. Możesz sobie wyobrazić, że byłoby to szczególnie pomocne,
gdy mamy wiele testów.

Zauważ, że w niektórych językach i frameworkach testowych parametry funkcji
asercji równości nazywane są `expected` i `actual`, a kolejność, w jakiej
określamy argumenty, ma znaczenie. Jednak w Rust nazywane są `left` i
`right`, a kolejność, w jakiej określamy wartość, której oczekujemy, i wartość,
którą produkuje kod, nie ma znaczenia. Moglibyśmy napisać asercję w tym teście jako
`assert_eq!(4, result)`, co skutkowałoby tym samym komunikatem niepowodzenia, który
wyświetla `` assertion `left == right` failed ``.

Makro `assert_ne!` przejdzie, jeśli dwie wartości, które mu przekażemy, nie są równe, i
nie powiedzie się, jeśli są równe. To makro jest najbardziej przydatne w przypadkach, gdy nie jesteśmy
pewni, jaka wartość _będzie_, ale wiemy, jaka wartość zdecydowanie _nie powinna_
być. Na przykład, jeśli testujemy funkcję, która gwarantuje zmianę swojego
wejścia w jakiś sposób, ale sposób, w jaki wejście jest zmieniane, zależy od dnia
tygodnia, w którym uruchamiamy nasze testy, najlepszą rzeczą do sprawdzenia może być to, że
wyjście funkcji nie jest równe wejściu.

Pod powierzchnią makra `assert_eq!` i `assert_ne!` używają operatorów
`==` i `!=`, odpowiednio. Gdy asercje nie powiodą się, te makra wypisują swoje
argumenty używając formatowania debugowania, co oznacza, że porównywane wartości muszą
implementować cechy `PartialEq` i `Debug`. Wszystkie typy prymitywne i większość
typów biblioteki standardowej implementuje te cechy. Dla struktur i enumów, które
definiujesz sam, będziesz musiał zaimplementować `PartialEq`, aby sprawdzić równość
tych typów. Będziesz również musiał zaimplementować `Debug`, aby wypisać wartości, gdy
asercja nie powiedzie się. Ponieważ obie cechy są cechami pochodnymi, jak wspomniano w
Listingu 5-12 w Rozdziale 5, jest to zwykle tak proste, jak dodanie
adnotacji `#[derive(PartialEq, Debug)]` do definicji struktury lub enuma. Zobacz
Dodatek C, ["Cechy pochodne,"][derivable-traits]<!-- ignore --> aby uzyskać więcej
szczegółów o tych i innych cechach pochodnych.

### Dodawanie niestandardowych komunikatów niepowodzenia

Możesz również dodać niestandardowy komunikat, który będzie wypisany z komunikatem niepowodzenia jako
opcjonalne argumenty do makr `assert!`, `assert_eq!` i `assert_ne!`. Wszystkie
argumenty określone po wymaganych argumentach są przekazywane do
makra `format!` (omówionego w ["Konkatenacja z `+` lub
`format!`"][concatenating]<!--
ignore --> w Rozdziale 8), więc możesz przekazać ciąg formatujący, który zawiera `{}`
symbole zastępcze i wartości do umieszczenia w tych symbolach. Niestandardowe komunikaty są przydatne
do dokumentowania, co oznacza asercja; gdy test nie powiedzie się, będziesz miał lepsze
pojęcie o tym, jaki jest problem z kodem.

Na przykład, powiedzmy, że mamy funkcję, która wita ludzi po imieniu, i chcemy
przetestować, że imię, które przekazujemy do funkcji, pojawia się w wyjściu:

<span class="filename">Nazwa pliku: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

Wymagania dla tego programu nie zostały jeszcze uzgodnione i jesteśmy
całkiem pewni, że tekst `Hello` na początku powitania się zmieni. Zdecydowaliśmy,
że nie chcemy aktualizować testu, gdy wymagania się zmienią,
więc zamiast sprawdzać dokładną równość z wartością zwróconą przez
funkcję `greeting`, po prostu sprawdzimy, że wyjście zawiera tekst
parametru wejściowego.

Teraz wprowadźmy błąd do tego kodu, zmieniając `greeting`, aby wykluczyć
`name`, aby zobaczyć, jak wygląda domyślne niepowodzenie testu:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

Uruchomienie tego testu produkuje następujące:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

Ten wynik tylko wskazuje, że asercja nie powiodła się i w której linii
asercja się znajduje. Bardziej użyteczny komunikat niepowodzenia wypisałby wartość z
funkcji `greeting`. Dodajmy niestandardowy komunikat niepowodzenia złożony z ciągu
formatującego z symbolem zastępczym wypełnionym rzeczywistą wartością, którą otrzymaliśmy z
funkcji `greeting`:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

Teraz, gdy uruchomimy test, otrzymamy bardziej informacyjny komunikat błędu:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

Możemy zobaczyć wartość, którą faktycznie otrzymaliśmy w wyjściu testu, co pomogłoby nam
debugować, co się stało, zamiast tego, czego oczekiwaliśmy.

### Sprawdzanie paniki za pomocą `should_panic`

Oprócz sprawdzania wartości zwracanych ważne jest sprawdzenie, czy nasz kod
obsługuje warunki błędów zgodnie z oczekiwaniami. Na przykład rozważ typ `Guess`,
który utworzyliśmy w Rozdziale 9, Listing 9-13. Inny kod, który używa `Guess`,
zależy od gwarancji, że instancje `Guess` będą zawierać tylko wartości
między 1 a 100. Możemy napisać test, który zapewnia, że próba utworzenia
instancji `Guess` z wartością poza tym zakresem panikuje.

Robimy to, dodając atrybut `should_panic` do naszej funkcji testowej.
Test przechodzi, jeśli kod wewnątrz funkcji panikuje; test nie przechodzi, jeśli kod
wewnątrz funkcji nie panikuje.

Listing 11-8 pokazuje test, który sprawdza, czy warunki błędów `Guess::new`
występują, gdy tego oczekujemy.

<Listing number="11-8" file-name="src/lib.rs" caption="Testowanie, że warunek spowoduje `panic!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

Umieszczamy atrybut `#[should_panic]` po atrybucie `#[test]` i
przed funkcją testową, do której się odnosi. Przyjrzyjmy się wynikowi, gdy ten test
przechodzi:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Wygląda dobrze! Teraz wprowadźmy błąd do naszego kodu, usuwając warunek,
że funkcja `new` będzie panikować, jeśli wartość jest większa niż 100:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

Gdy uruchomimy test w Listingu 11-8, nie powiedzie się:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

Nie otrzymujemy bardzo pomocnego komunikatu w tym przypadku, ale gdy spojrzymy na
funkcję testową, widzimy, że jest zaadnotowana `#[should_panic]`. Niepowodzenie, które otrzymaliśmy,
oznacza, że kod w funkcji testowej nie spowodował paniki.

Testy, które używają `should_panic`, mogą być nieprecyzyjne. Test `should_panic`
przeszedłby nawet jeśli test panikuje z innego powodu niż ten, którego
oczekiwaliśmy. Aby uczynić testy `should_panic` bardziej precyzyjnymi, możemy dodać opcjonalny
parametr `expected` do atrybutu `should_panic`. Narzędzie testowe
upewni się, że komunikat niepowodzenia zawiera dostarczony tekst. Na przykład
rozważ zmodyfikowany kod dla `Guess` w Listingu 11-9, gdzie funkcja `new`
panikuje z różnymi komunikatami w zależności od tego, czy wartość jest za mała, czy
za duża.

<Listing number="11-9" file-name="src/lib.rs" caption="Testowanie `panic!` z komunikatem paniki zawierającym określony podciąg">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

Ten test przejdzie, ponieważ wartość, którą umieściliśmy w parametrze
`expected` atrybutu `should_panic`, jest podciągiem komunikatu, z którym
funkcja `Guess::new` panikuje. Mogliśmy określić cały komunikat paniki, którego
oczekujemy, który w tym przypadku brzmiałby `Guess value must be less than or equal to
100, got 200`. To, co wybierzesz do określenia, zależy od tego, jak dużo komunikatu
paniki jest unikalne lub dynamiczne i jak precyzyjny chcesz, aby był twój test. W tym
przypadku podciąg komunikatu paniki jest wystarczający, aby zapewnić, że kod w
funkcji testowej wykonuje przypadek `else if value > 100`.

Aby zobaczyć, co się dzieje, gdy test `should_panic` z komunikatem `expected`
nie powiedzie się, wprowadźmy ponownie błąd do naszego kodu, zamieniając ciała
bloków `if value < 1` i `else if value > 100`:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

Tym razem, gdy uruchomimy test `should_panic`, nie powiedzie się:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

Komunikat niepowodzenia wskazuje, że ten test rzeczywiście spanikował, jak oczekiwaliśmy,
ale komunikat paniki nie zawierał oczekiwanego ciągu `less than or equal
to 100`. Komunikat paniki, który otrzymaliśmy w tym przypadku, brzmiał `Guess value must
be greater than or equal to 1, got 200`. Teraz możemy zacząć ustalać, gdzie
jest nasz błąd!

### Używanie `Result<T, E>` w testach

Wszystkie nasze testy do tej pory panikują, gdy nie przechodzą. Możemy również pisać testy, które używają
`Result<T, E>`! Oto test z Listingu 11-1, przepisany, aby używał `Result<T,
E>` i zwracał `Err` zamiast panikować:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

Funkcja `it_works` ma teraz typ zwracany `Result<(), String>`. W
ciele funkcji, zamiast wywoływać makro `assert_eq!`, zwracamy
`Ok(())`, gdy test przechodzi, i `Err` z `String` wewnątrz, gdy test
nie przechodzi.

Pisanie testów tak, aby zwracały `Result<T, E>`, umożliwia użycie
operatora znaku zapytania w ciele testów, co może być wygodnym sposobem na
pisanie testów, które powinny nie przejść, jeśli jakakolwiek operacja w nich zwróci wariant `Err`.

Nie możesz używać adnotacji `#[should_panic]` w testach, które używają `Result<T,
E>`. Aby sprawdzić, że operacja zwraca wariant `Err`, _nie_ używaj
operatora znaku zapytania na wartości `Result<T, E>`. Zamiast tego użyj
`assert!(value.is_err())`.

Teraz, gdy znasz kilka sposobów pisania testów, przyjrzyjmy się, co się dzieje,
gdy uruchamiamy nasze testy, i zbadajmy różne opcje, których możemy użyć z `cargo
test`.

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html


