## Używanie wątków do jednoczesnego uruchamiania kodu

W większości obecnych systemów operacyjnych kod wykonywanego programu jest uruchamiany w
_procesie_, a system operacyjny będzie zarządzać wieloma procesami jednocześnie.
W programie możesz również mieć niezależne części, które działają równocześnie.
Funkcje, które uruchamiają te niezależne części, nazywane są _wątkami_. Na
przykład serwer internetowy może mieć wiele wątków, aby mógł odpowiadać na
więcej niż jedno żądanie w tym samym czasie.

Dzielenie obliczeń w twoim programie na wiele wątków do uruchamiania wielu
zadań w tym samym czasie może poprawić wydajność, ale również dodaje złożoność.
Ponieważ wątki mogą działać równocześnie, nie ma wrodzonej gwarancji co do
kolejności, w jakiej części twojego kodu w różnych wątkach będą działać. To może prowadzić
do problemów, takich jak:

- Warunki wyścigu, w których wątki uzyskują dostęp do danych lub zasobów w
  niespójnej kolejności
- Zakleszczenia, w których dwa wątki czekają na siebie nawzajem, zapobiegając
  kontynuowaniu obu wątków
- Błędy, które zdarzają się tylko w pewnych sytuacjach i są trudne do odtworzenia i naprawienia
  niezawodnie

Rust próbuje złagodzić negatywne efekty używania wątków, ale
programowanie w kontekście wielowątkowym nadal wymaga starannego myślenia i wymaga
struktury kodu, która różni się od tej w programach działających w pojedynczym
wątku.

Języki programowania implementują wątki na kilka różnych sposobów, a wiele
systemów operacyjnych dostarcza API, które język programowania może wywołać do tworzenia
nowych wątków. Biblioteka standardowa Rusta używa modelu _1:1_ implementacji
wątków, w którym program używa jednego wątku systemu operacyjnego na jeden
wątek języka. Istnieją skrzynie, które implementują inne modele wątków, które
dokonują różnych kompromisów w stosunku do modelu 1:1. (System async Rusta, który zobaczymy
w następnym rozdziale, zapewnia również inne podejście do współbieżności.)

### Tworzenie nowego wątku za pomocą `spawn`

Aby utworzyć nowy wątek, wywołujemy funkcję `thread::spawn` i przekazujemy jej
domknięcie (rozmawialiśmy o domknięciach w Rozdziale 13) zawierające kod, który chcemy
uruchomić w nowym wątku. Przykład w Listingu 16-1 drukuje trochę tekstu z głównego
wątku i inny tekst z nowego wątku.

<Listing number="16-1" file-name="src/main.rs" caption="Tworzenie nowego wątku do drukowania jednej rzeczy, podczas gdy główny wątek drukuje coś innego">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

Zauważ, że gdy główny wątek programu Rusta się kończy, wszystkie utworzone wątki
są zamykane, niezależnie od tego, czy zakończyły działanie. Wyjście z tego
programu może być trochę inne za każdym razem, ale będzie wyglądać podobnie do
następującego:

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

Wywołania `thread::sleep` zmuszają wątek do zatrzymania wykonywania na krótki
czas, pozwalając innemu wątkowi działać. Wątki prawdopodobnie będą się
zmieniać, ale nie jest to gwarantowane: Zależy to od tego, jak twój system operacyjny
planuje wątki. W tym uruchomieniu główny wątek wydrukował pierwszy, mimo że
instrukcja drukowania z utworzonego wątku pojawia się pierwsza w kodzie. I mimo
że powiedzieliśmy utworzonemu wątkowi, aby drukował, aż `i` wyniesie `9`, dotarł tylko do `5`
przed zamknięciem głównego wątku.

Jeśli uruchomisz ten kod i zobaczysz tylko wyjście z głównego wątku lub nie zobaczysz żadnego
nakładania się, spróbuj zwiększyć liczby w zakresach, aby stworzyć więcej możliwości
dla systemu operacyjnego do przełączania między wątkami.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### Czekanie na zakończenie wszystkich wątków

Kod w Listingu 16-1 nie tylko zatrzymuje utworzony wątek przedwcześnie przez większość
czasu z powodu zakończenia głównego wątku, ale ponieważ nie ma gwarancji co do
kolejności, w jakiej wątki działają, również nie możemy zagwarantować, że utworzony wątek
w ogóle zostanie uruchomiony!

Możemy naprawić problem nieurucho­mienia utworzonego wątku lub jego przedwczesnego zakończenia
przez zapisanie wartości zwracanej przez `thread::spawn` w zmiennej.
Typ zwracany przez `thread::spawn` to `JoinHandle<T>`. `JoinHandle<T>` to
posiadana wartość, która, gdy wywołamy na niej metodę `join`, będzie czekać na
zakończenie jej wątku. Listing 16-2 pokazuje, jak użyć `JoinHandle<T>`
wątku, który utworzyliśmy w Listingu 16-1, i jak wywołać `join`, aby upewnić się, że
utworzony wątek zakończy się przed wyjściem z `main`.

<Listing number="16-2" file-name="src/main.rs" caption="Zapisywanie `JoinHandle<T>` z `thread::spawn`, aby zagwarantować, że wątek zostanie uruchomiony do końca">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

Wywołanie `join` na uchwycie blokuje obecnie działający wątek, aż
wątek reprezentowany przez uchwyt się zakończy. _Blokowanie_ wątku oznacza, że
wątek jest powstrzymywany od wykonywania pracy lub wychodzenia. Ponieważ umieściliśmy wywołanie
`join` po pętli `for` głównego wątku, uruchomienie Listingu 16-2 powinno
produkować wyjście podobne do tego:

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

Dwa wątki kontynuują naprzemienne działanie, ale główny wątek czeka z powodu
wywołania `handle.join()` i nie kończy się, dopóki utworzony wątek nie zakończy się.

Ale zobaczmy, co się stanie, gdy zamiast tego przeniesiemy `handle.join()` przed
pętlę `for` w `main`, w ten sposób:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

Główny wątek będzie czekał na zakończenie utworzonego wątku, a następnie uruchomi swoją
pętlę `for`, więc wyjście nie będzie już przeplatane, jak pokazano tutaj:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

Małe szczegóły, takie jak miejsce wywołania `join`, mogą wpływać na to, czy twoje
wątki działają w tym samym czasie.

### Używanie domknięć `move` z wątkami

Często będziemy używać słowa kluczowego `move` z domknięciami przekazywanymi do `thread::spawn`,
ponieważ domknięcie przejmie wtedy własność wartości, których używa ze
środowiska, przenosząc w ten sposób własność tych wartości z jednego wątku do
drugiego. W ["Przechwytywanie referencji lub przenoszenie własności"][capture]<!-- ignore
--> w Rozdziale 13 omawialiśmy `move` w kontekście domknięć. Teraz
skoncentrujemy się bardziej na interakcji między `move` a `thread::spawn`.

Zauważ w Listingu 16-1, że domknięcie, które przekazujemy do `thread::spawn`, nie przyjmuje
argumentów: Nie używamy żadnych danych z głównego wątku w kodzie utworzonego
wątku. Aby użyć danych z głównego wątku w utworzonym wątku,
domknięcie utworzonego wątku musi przechwycić wartości, których potrzebuje. Listing 16-3 pokazuje
próbę utworzenia wektora w głównym wątku i użycia go w utworzonym
wątku. Jednak to jeszcze nie zadziała, jak zobaczysz za chwilę.

<Listing number="16-3" file-name="src/main.rs" caption="Próba użycia wektora utworzonego przez główny wątek w innym wątku">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

Domknięcie używa `v`, więc przechwyci `v` i uczyni go częścią
środowiska domknięcia. Ponieważ `thread::spawn` uruchamia to domknięcie w nowym wątku, powinniśmy
być w stanie uzyskać dostęp do `v` wewnątrz tego nowego wątku. Ale gdy kompilujemy ten
przykład, otrzymujemy następujący błąd:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

Rust _wnioskuje_, jak przechwycić `v`, a ponieważ `println!` potrzebuje tylko referencji
do `v`, domknięcie próbuje pożyczyć `v`. Jednak jest problem: Rust nie może
powiedzieć, jak długo będzie działał utworzony wątek, więc nie wie, czy
referencja do `v` zawsze będzie ważna.

Listing 16-4 przedstawia scenariusz, który jest bardziej prawdopodobny, że będzie miał referencję do `v`,
która nie będzie ważna.

<Listing number="16-4" file-name="src/main.rs" caption="Wątek z domknięciem, które próbuje przechwycić referencję do `v` z głównego wątku, który usuwa `v`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

Gdyby Rust pozwolił nam uruchomić ten kod, istniałaby możliwość, że utworzony
wątek zostałby natychmiast umieszczony w tle bez uruchomienia w ogóle.
Utworzony wątek ma referencję do `v` wewnątrz, ale główny wątek natychmiast
usuwa `v`, używając funkcji `drop`, którą omawialiśmy w Rozdziale 15. Następnie, gdy
utworzony wątek zaczyna się wykonywać, `v` nie jest już ważne, więc referencja do niego
jest również nieważna. O nie!

Aby naprawić błąd kompilatora w Listingu 16-3, możemy użyć porady z komunikatu o błędzie:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

Dodając słowo kluczowe `move` przed domknięciem, zmuszamy domknięcie do przejęcia
własności wartości, których używa, zamiast pozwalać Rustowi wnioskować, że
powinno pożyczyć wartości. Modyfikacja Listingu 16-3 pokazana w Listingu
16-5 skompiluje się i uruchomi zgodnie z naszymi zamiarami.

<Listing number="16-5" file-name="src/main.rs" caption="Używanie słowa kluczowego `move`, aby zmusić domknięcie do przejęcia własności wartości, których używa">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

Moglibyśmy być skłonni spróbować tego samego, aby naprawić kod w Listingu 16-4, gdzie
główny wątek wywołał `drop`, używając domknięcia `move`. Jednak ta poprawka nie
zadziała, ponieważ to, co Listing 16-4 próbuje zrobić, jest niedozwolone z
innego powodu. Gdybyśmy dodali `move` do domknięcia, przenieślibyśmy `v` do
środowiska domknięcia i nie moglibyśmy już wywołać `drop` na nim w głównym
wątku. Otrzymalibyśmy zamiast tego ten błąd kompilatora:

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

Zasady własności Rusta uratowały nas ponownie! Otrzymaliśmy błąd z kodu w
Listingu 16-3, ponieważ Rust był ostrożny i tylko pożyczał `v` dla
wątku, co oznaczało, że główny wątek mógł teoretycznie unieważnić referencję utworzonego
wątku. Mówiąc Rustowi, aby przeniósł własność `v` do utworzonego
wątku, gwarantujemy Rustowi, że główny wątek nie będzie już używał `v`.
Jeśli zmienimy Listing 16-4 w ten sam sposób, wtedy naruszamy zasady własności,
gdy próbujemy użyć `v` w głównym wątku. Słowo kluczowe `move` nadpisuje
domyślne ostrożne pożyczanie Rusta; nie pozwala nam naruszać
zasad własności.

Teraz, gdy omówiliśmy, czym są wątki i metody dostarczane przez API wątków,
przyjrzyjmy się niektórym sytuacjom, w których możemy używać wątków.

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership
