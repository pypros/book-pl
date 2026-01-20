## Przepływ sterowania

Możliwość uruchamiania kodu w zależności od tego, czy warunek jest `true` oraz
możliwość wielokrotnego uruchamiania kodu, gdy warunek jest `true`, to podstawowe
elementy budulcowe w większości języków programowania. Najczęstsze konstrukcje, które
pozwalają kontrolować przepływ wykonania kodu Rusta, to wyrażenia `if` i
pętle.

### Wyrażenia `if`

Wyrażenie `if` pozwala rozgałęzić kod w zależności od warunków. Podajesz
warunek, a następnie stwierdzasz: "Jeśli ten warunek jest spełniony, uruchom ten blok
kodu. Jeśli warunek nie jest spełniony, nie uruchamiaj tego bloku kodu."

Stwórz nowy projekt o nazwie _branches_ w swoim katalogu _projects_, aby zbadać
wyrażenie `if`. W pliku _src/main.rs_ wprowadź następujące:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Wszystkie wyrażenia `if` zaczynają się od słowa kluczowego `if`, po którym następuje warunek. W
tym przypadku warunek sprawdza, czy zmienna `number` ma
wartość mniejszą niż 5. Umieszczamy blok kodu do wykonania, jeśli warunek jest
`true`, bezpośrednio po warunku wewnątrz nawiasów klamrowych. Bloki kodu
powiązane z warunkami w wyrażeniach `if` są czasami nazywane _ramionami_,
tak jak ramiona w wyrażeniach `match`, które omówiliśmy w sekcji ["Porównywanie
zgadywania z tajną liczbą"][comparing-the-guess-to-the-secret-number]<!--
ignore --> Rozdziału 2.

Opcjonalnie możemy również dołączyć wyrażenie `else`, co wybraliśmy zrobić
tutaj, aby dać programowi alternatywny blok kodu do wykonania, gdyby
warunek ewaluował do `false`. Jeśli nie podasz wyrażenia `else` i
warunek jest `false`, program po prostu pominie blok `if` i przejdzie
do następnego fragmentu kodu.

Spróbuj uruchomić ten kod; powinieneś zobaczyć następujący wynik:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Spróbujmy zmienić wartość `number` na wartość, która sprawia, że warunek
jest `false`, aby zobaczyć, co się stanie:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Uruchom program ponownie i spójrz na wynik:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Warto również zauważyć, że warunek w tym kodzie _musi_ być `bool`. Jeśli
warunek nie jest `bool`, otrzymamy błąd. Na przykład spróbuj uruchomić
następujący kod:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Warunek `if` ewaluuje do wartości `3` tym razem, a Rust zgłasza
błąd:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Błąd wskazuje, że Rust oczekiwał `bool`, ale otrzymał liczbę całkowitą. W przeciwieństwie do
języków takich jak Ruby i JavaScript, Rust nie będzie automatycznie próbował
konwertować typów nie-logicznych na typ logiczny. Musisz być jawny i zawsze dostarczać
`if` z wartością logiczną jako jego warunkiem. Jeśli chcemy, aby blok kodu `if` uruchamiał się
tylko gdy liczba nie jest równa `0`, na przykład, możemy zmienić wyrażenie `if`
na następujące:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

Uruchomienie tego kodu wypisze `number was something other than zero`.

#### Obsługa wielu warunków za pomocą `else if`

Możesz użyć wielu warunków, łącząc `if` i `else` w wyrażeniu `else if`.
Na przykład:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Ten program ma cztery możliwe ścieżki, którymi może podążać. Po uruchomieniu powinieneś
zobaczyć następujący wynik:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Gdy ten program się wykonuje, sprawdza każde wyrażenie `if` po kolei i wykonuje
pierwsze ciało, dla którego warunek ewaluuje do `true`. Zauważ, że mimo
że 6 jest podzielne przez 2, nie widzimy wyniku `number is divisible by 2`,
ani nie widzimy tekstu `number is not divisible by 4, 3, or 2` z bloku `else`.
To dlatego, że Rust wykonuje tylko blok dla pierwszego warunku `true`,
a gdy go znajdzie, nawet nie sprawdza reszty.

Używanie zbyt wielu wyrażeń `else if` może zaśmiecić kod, więc jeśli masz więcej
niż jedno, możesz chcieć zrefaktoryzować kod. Rozdział 6 opisuje potężną
konstrukcję rozgałęziania Rusta o nazwie `match` dla tych przypadków.

#### Używanie `if` w instrukcji `let`

Ponieważ `if` jest wyrażeniem, możemy użyć go po prawej stronie instrukcji `let`,
aby przypisać wynik do zmiennej, jak w Listingu 3-2.

<Listing number="3-2" file-name="src/main.rs" caption="Przypisywanie wyniku wyrażenia `if` do zmiennej">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

Zmienna `number` będzie związana z wartością na podstawie wyniku wyrażenia `if`.
Uruchom ten kod, aby zobaczyć, co się stanie:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Pamiętaj, że bloki kodu ewaluują do ostatniego wyrażenia w nich, a
liczby same w sobie są również wyrażeniami. W tym przypadku wartość całego
wyrażenia `if` zależy od tego, który blok kodu się wykona. To oznacza, że
wartości, które mogą być wynikami z każdego ramienia `if`, muszą być
tego samego typu; w Listingu 3-2 wyniki zarówno ramienia `if`, jak i ramienia `else`
były liczbami całkowitymi `i32`. Jeśli typy są niedopasowane, jak w następującym
przykładzie, otrzymamy błąd:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

Gdy spróbujemy skompilować ten kod, otrzymamy błąd. Ramiona `if` i `else`
mają typy wartości, które są niekompatybilne, a Rust wskazuje dokładnie, gdzie
znaleźć problem w programie:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

Wyrażenie w bloku `if` ewaluuje do liczby całkowitej, a wyrażenie w
bloku `else` ewaluuje do łańcucha znaków. To nie zadziała, ponieważ zmienne muszą
mieć pojedynczy typ, a Rust musi wiedzieć definitywnie w czasie kompilacji, jaki
typ ma zmienna `number`. Znajomość typu `number` pozwala kompilatorowi
zweryfikować, że typ jest poprawny wszędzie, gdzie używamy `number`. Rust nie byłby w stanie
tego zrobić, gdyby typ `number` był określany tylko w czasie wykonania; kompilator
byłby bardziej złożony i dawałby mniej gwarancji o kodzie, gdyby musiał
śledzić wiele hipotetycznych typów dla każdej zmiennej.

### Powtarzanie za pomocą pętli

Często użyteczne jest wykonanie bloku kodu więcej niż raz. Do tego zadania
Rust zapewnia kilka _pętli_, które przejdą przez kod wewnątrz ciała pętli
do końca, a następnie natychmiast zaczną od początku. Aby eksperymentować
z pętlami, stwórzmy nowy projekt o nazwie _loops_.

Rust ma trzy rodzaje pętli: `loop`, `while` i `for`. Spróbujmy każdej z nich.

#### Powtarzanie kodu za pomocą `loop`

Słowo kluczowe `loop` mówi Rustowi, aby wykonywał blok kodu w kółko
albo na zawsze, albo dopóki jawnie nie powiesz mu, aby przestał.

Jako przykład zmień plik _src/main.rs_ w swoim katalogu _loops_, aby wyglądał
tak:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Gdy uruchomimy ten program, zobaczymy `again!` wypisywane w kółko ciągle,
dopóki nie zatrzymamy programu ręcznie. Większość terminali wspiera skrót klawiszowy
<kbd>ctrl</kbd>-<kbd>C</kbd>, aby przerwać program, który utknął w ciągłej
pętli. Spróbuj:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

Symbol `^C` reprezentuje miejsce, gdzie nacisnąłeś <kbd>ctrl</kbd>-<kbd>C</kbd>.

Możesz lub nie możesz zobaczyć słowa `again!` wypisanego po `^C`, w zależności od
tego, gdzie kod był w pętli, gdy otrzymał sygnał przerwania.

Na szczęście Rust również zapewnia sposób na wyjście z pętli używając kodu. Możesz
umieścić słowo kluczowe `break` wewnątrz pętli, aby powiedzieć programowi, kiedy przestać
wykonywać pętlę. Przypomnij, że zrobiliśmy to w grze zgadywania w
sekcji ["Wychodzenie po poprawnym zgadnięciu"][quitting-after-a-correct-guess]<!-- ignore
--> Rozdziału 2, aby wyjść z programu, gdy użytkownik wygrał grę przez
zgadnięcie poprawnej liczby.

Użyliśmy również `continue` w grze zgadywania, które w pętli mówi programowi,
aby pominął pozostały kod w tej iteracji pętli i przeszedł do
następnej iteracji.

#### Zwracanie wartości z pętli

Jednym z zastosowań `loop` jest ponowienie operacji, o której wiesz, że może się nie udać, takiej
jak sprawdzenie, czy wątek zakończył swoją pracę. Możesz również potrzebować przekazać
wynik tej operacji z pętli do reszty kodu. Aby to
zrobić, możesz dodać wartość, którą chcesz zwrócić, po wyrażeniu `break`, którego
używasz do zatrzymania pętli; ta wartość zostanie zwrócona z pętli, abyś
mógł jej użyć, jak pokazano tutaj:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Przed pętlą deklarujemy zmienną o nazwie `counter` i inicjalizujemy ją na
`0`. Następnie deklarujemy zmienną o nazwie `result`, aby przechowywać wartość zwróconą z
pętli. W każdej iteracji pętli dodajemy `1` do zmiennej `counter`,
a następnie sprawdzamy, czy `counter` jest równy `10`. Gdy jest, używamy
słowa kluczowego `break` z wartością `counter * 2`. Po pętli używamy
średnika, aby zakończyć instrukcję, która przypisuje wartość do `result`. Na koniec
wypisujemy wartość w `result`, która w tym przypadku wynosi `20`.

Możesz również użyć `return` z wewnątrz pętli. Podczas gdy `break` tylko wychodzi z bieżącej
pętli, `return` zawsze wychodzi z bieżącej funkcji.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Rozróżnianie za pomocą etykiet pętli

Jeśli masz pętle wewnątrz pętli, `break` i `continue` stosują się do najbardziej wewnętrznej
pętli w tym punkcie. Możesz opcjonalnie określić _etykietę pętli_ na pętli, którą
możesz następnie użyć z `break` lub `continue`, aby określić, że te słowa kluczowe
stosują się do oznaczonej pętli zamiast najbardziej wewnętrznej pętli. Etykiety pętli muszą zaczynać się
od pojedynczego cudzysłowu. Oto przykład z dwiema zagnieżdżonymi pętlami:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

Zewnętrzna pętla ma etykietę `'counting_up` i będzie liczyć w górę od 0 do 2.
Wewnętrzna pętla bez etykiety liczy w dół od 10 do 9. Pierwszy `break`, który
nie określa etykiety, wyjdzie tylko z wewnętrznej pętli. Instrukcja `break
'counting_up;` wyjdzie z zewnętrznej pętli. Ten kod wypisuje:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Usprawnianie pętli warunkowych za pomocą while

Program często będzie musiał ewaluować warunek wewnątrz pętli. Gdy
warunek jest `true`, pętla działa. Gdy warunek przestaje być `true`,
program wywołuje `break`, zatrzymując pętlę. Możliwe jest zaimplementowanie zachowania
takiego jak to używając kombinacji `loop`, `if`, `else` i `break`; możesz
spróbować tego teraz w programie, jeśli chcesz. Jednak ten wzorzec jest tak powszechny,
że Rust ma wbudowaną konstrukcję językową dla niego, nazywaną pętlą `while`. W
Listingu 3-3 używamy `while`, aby zapętlić program trzy razy, odliczając w dół za każdym
razem, a następnie, po pętli, wypisać wiadomość i wyjść.

<Listing number="3-3" file-name="src/main.rs" caption="Używanie pętli `while` do uruchamiania kodu, gdy warunek ewaluuje do `true`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Ta konstrukcja eliminuje wiele zagnieżdżeń, które byłyby konieczne, gdybyś użył
`loop`, `if`, `else` i `break`, i jest bardziej czytelna. Gdy warunek
ewaluuje do `true`, kod działa; w przeciwnym razie wychodzi z pętli.

#### Iterowanie przez kolekcję za pomocą `for`

Możesz wybrać użycie konstrukcji `while` do iterowania przez elementy
kolekcji, takiej jak tablica. Na przykład pętla w Listingu 3-4 wypisuje każdy
element w tablicy `a`.

<Listing number="3-4" file-name="src/main.rs" caption="Iterowanie przez każdy element kolekcji używając pętli `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Tutaj kod liczy w górę przez elementy w tablicy. Zaczyna od indeksu
`0`, a następnie zapętla się, dopóki nie osiągnie końcowego indeksu w tablicy (to znaczy,
gdy `index < 5` nie jest już `true`). Uruchomienie tego kodu wypisze każdy
element w tablicy:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Wszystkie pięć wartości tablicy pojawia się w terminalu, jak oczekiwano. Mimo że `index`
osiągnie wartość `5` w pewnym momencie, pętla przestaje się wykonywać przed próbą
pobrania szóstej wartości z tablicy.

Jednak to podejście jest podatne na błędy; moglibyśmy spowodować panikę programu, jeśli
wartość indeksu lub warunek testowy jest niepoprawny. Na przykład, jeśli zmieniłbyś
definicję tablicy `a`, aby miała cztery elementy, ale zapomniałbyś zaktualizować
warunku do `while index < 4`, kod wywołałby panikę. Jest również wolny, ponieważ
kompilator dodaje kod czasu wykonania do wykonania warunkowego sprawdzenia, czy
indeks jest w granicach tablicy w każdej iteracji przez pętlę.

Jako bardziej zwięzła alternatywa możesz użyć pętli `for` i wykonać jakiś kod
dla każdego elementu w kolekcji. Pętla `for` wygląda jak kod w Listingu 3-5.

<Listing number="3-5" file-name="src/main.rs" caption="Iterowanie przez każdy element kolekcji używając pętli `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Gdy uruchomimy ten kod, zobaczymy to samo wyjście co w Listingu 3-4. Co
ważniejsze, zwiększyliśmy teraz bezpieczeństwo kodu i wyeliminowaliśmy
szansę na błędy, które mogłyby wynikać z wyjścia poza koniec tablicy lub nie
pójścia wystarczająco daleko i pominięcia niektórych elementów. Kod maszynowy wygenerowany z pętli `for`
może być również bardziej wydajny, ponieważ indeks nie musi być
porównywany z długością tablicy w każdej iteracji.

Używając pętli `for`, nie musiałbyś pamiętać o zmianie żadnego innego kodu, jeśli
zmieniłbyś liczbę wartości w tablicy, jak byłoby to z metodą
użytą w Listingu 3-4.

Bezpieczeństwo i zwięzłość pętli `for` sprawiają, że są one najczęściej używaną konstrukcją
pętli w Rust. Nawet w sytuacjach, w których chcesz uruchomić jakiś kod określoną
liczbę razy, jak w przykładzie odliczania, który użył pętli `while`
w Listingu 3-3, większość Rustowców użyłaby pętli `for`. Sposób, aby to
zrobić, to użycie `Range`, dostarczonego przez bibliotekę standardową, który generuje
wszystkie liczby w sekwencji zaczynając od jednej liczby i kończąc przed inną
liczbą.

Oto jak wyglądałoby odliczanie używając pętli `for` i innej metody,
o której jeszcze nie rozmawialiśmy, `rev`, aby odwrócić zakres:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Ten kod jest trochę ładniejszy, prawda?

## Podsumowanie

Udało ci się! To był spory rozdział: Nauczyłeś się o zmiennych, skalarnych
i złożonych typach danych, funkcjach, komentarzach, wyrażeniach `if` i pętlach! Aby
ćwiczyć z koncepcjami omówionymi w tym rozdziale, spróbuj zbudować programy do
wykonania następujących zadań:

- Konwertuj temperatury między Fahrenheitem a Celsjuszem.
- Wygeneruj *n*-tą liczbę Fibonacciego.
- Wypisz tekst kolędy "The Twelve Days of Christmas",
  wykorzystując powtórzenia w piosence.

Gdy będziesz gotowy, aby przejść dalej, porozmawiamy o koncepcji w Rust, która _nie_
istnieje powszechnie w innych językach programowania: własności.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
