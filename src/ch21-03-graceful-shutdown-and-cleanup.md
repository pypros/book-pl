## Eleganckie zamykanie i czyszczenie

Kod w Listingu 21-20 odpowiada na żądania asynchronicznie przez
użycie puli wątków, jak zamierzaliśmy. Otrzymujemy pewne ostrzeżenia o polach `workers`,
`id` i `thread`, których nie używamy w bezpośredni sposób, co przypomina nam,
że nie czyścimy niczego. Gdy używamy mniej eleganckiej
metody <kbd>ctrl</kbd>-<kbd>C</kbd>, aby zatrzymać główny wątek, wszystkie inne wątki
są również natychmiast zatrzymywane, nawet jeśli są w trakcie obsługi
żądania.

Następnie zaimplementujemy cechę `Drop`, aby wywołać `join` na każdym z
wątków w puli, aby mogły zakończyć żądania, nad którymi pracują,
przed zamknięciem. Następnie zaimplementujemy sposób, aby powiedzieć wątkom, że powinny
przestać akceptować nowe żądania i się zamknąć. Aby zobaczyć ten kod w akcji,
zmodyfikujemy nasz serwer, aby akceptował tylko dwa żądania przed eleganckim zamknięciem
swojej puli wątków.

Jedna rzecz do zauważenia: Nic z tego nie wpływa na części kodu, które
obsługują wykonywanie domknięć, więc wszystko tutaj byłoby takie samo, gdybyśmy
używali puli wątków dla środowiska wykonawczego async.

### Implementowanie cechy `Drop` na `ThreadPool`

Zacznijmy od zaimplementowania `Drop` na naszej puli wątków. Gdy pula jest
usuwana, wszystkie nasze wątki powinny się połączyć, aby upewnić się, że kończą swoją pracę.
Listing 21-22 pokazuje pierwszą próbę implementacji `Drop`; ten kod jeszcze nie
zadziała.

<Listing number="21-22" file-name="src/lib.rs" caption="Łączenie każdego wątku, gdy pula wątków wychodzi poza zakres">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

Najpierw przechodzimy przez każdego z `workers` puli wątków. Używamy `&mut` do tego,
ponieważ `self` jest zmienną referencją, a także musimy być w stanie mutować
`worker`. Dla każdego `worker` drukujemy komunikat mówiący, że ta konkretna
instancja `Worker` się zamyka, a następnie wywołujemy `join` na wątku tej instancji
`Worker`. Jeśli wywołanie `join` się nie powiedzie, używamy `unwrap`, aby Rust
wpadł w panikę i przeszedł do nieeleganckiego zamknięcia.

Oto błąd, który otrzymujemy, gdy kompilujemy ten kod:

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

Błąd mówi nam, że nie możemy wywołać `join`, ponieważ mamy tylko zmienne pożyczenie
każdego `worker`, a `join` przejmuje własność swojego argumentu. Aby rozwiązać ten
problem, musimy przenieść wątek z instancji `Worker`, która posiada
`thread`, aby `join` mógł skonsumować wątek. Jednym ze sposobów, aby to zrobić, jest zastosowanie
tego samego podejścia, które zastosowaliśmy w Listingu 18-15. Gdyby `Worker` przechowywał
`Option<thread::JoinHandle<()>>`, moglibyśmy wywołać metodę `take` na
`Option`, aby przenieść wartość z wariantu `Some` i zostawić wariant `None`
w jego miejscu. Innymi słowy, `Worker`, który działa, miałby wariant `Some`
w `thread`, a gdy chcielibyśmy wyczyścić `Worker`, zastąpilibyśmy
`Some` przez `None`, aby `Worker` nie miał wątku do uruchomienia.

Jednak _jedyny_ czas, gdy by to wystąpiło, to podczas usuwania
`Worker`. W zamian musielibyśmy radzić sobie z
`Option<thread::JoinHandle<()>>` wszędzie tam, gdzie uzyskujemy dostęp do `worker.thread`.
Idiomatyczny Rust używa `Option` dość często, ale gdy znajdziesz się opakowującym
coś, co wiesz, że zawsze będzie obecne, w `Option` jako obejście takie jak
to, dobrym pomysłem jest poszukanie alternatywnych podejść, aby uczynić twój kod
czystszym i mniej podatnym na błędy.

W tym przypadku istnieje lepsza alternatywa: metoda `Vec::drain`. Akceptuje
parametr zakresu, aby określić, które elementy usunąć z wektora i zwraca
iterator tych elementów. Przekazanie składni zakresu `..` usunie *każdą*
wartość z wektora.

Więc musimy zaktualizować implementację `drop` `ThreadPool` w ten sposób:

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

To rozwiązuje błąd kompilatora i nie wymaga żadnych innych zmian w naszym
kodzie. Zauważ, że ponieważ drop może być wywołane podczas paniki, unwrap
może również wywołać panikę i spowodować podwójną panikę, która natychmiast zawiesza
program i kończy wszelkie czyszczenie w toku. Jest to w porządku dla przykładowego programu,
ale nie jest zalecane dla kodu produkcyjnego.

### Sygnalizowanie wątkom, aby przestały nasłuchiwać zadań

Ze wszystkimi zmianami, które wprowadziliśmy, nasz kod kompiluje się bez żadnych ostrzeżeń.
Jednak zła wiadomość jest taka, że ten kod jeszcze nie działa tak, jak chcemy.
Kluczem jest logika w domknięciach uruchamianych przez wątki instancji `Worker`:
W tej chwili wywołujemy `join`, ale to nie zamknie wątków,
ponieważ `loop` w nieskończoność szukając zadań. Jeśli spróbujemy usunąć naszą
`ThreadPool` z naszą obecną implementacją `drop`, główny wątek będzie
blokował w nieskończoność, czekając na zakończenie pierwszego wątku.

Aby naprawić ten problem, będziemy potrzebować zmiany w implementacji `drop` `ThreadPool`,
a następnie zmiany w pętli `Worker`.

Najpierw zmienimy implementację `drop` `ThreadPool`, aby jawnie usunąć
`sender` przed czekaniem na zakończenie wątków. Listing 21-23 pokazuje
zmiany w `ThreadPool`, aby jawnie usunąć `sender`. W przeciwieństwie do wątku,
tutaj _musimy_ użyć `Option`, aby móc przenieść `sender` z
`ThreadPool` za pomocą `Option::take`.

<Listing number="21-23" file-name="src/lib.rs" caption="Jawne usuwanie `sender` przed łączeniem wątków `Worker`">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

Usunięcie `sender` zamyka kanał, co wskazuje, że nie będzie wysyłanych więcej komunikatów.
Gdy to się stanie, wszystkie wywołania `recv`, które wykonują instancje `Worker`
w nieskończonej pętli, zwrócą błąd. W Listingu 21-24 zmieniamy
pętlę `Worker`, aby elegancko wyjść z pętli w tym przypadku, co oznacza, że wątki
zakończą się, gdy implementacja `drop` `ThreadPool` wywoła `join` na nich.

<Listing number="21-24" file-name="src/lib.rs" caption="Jawne wychodzenie z pętli, gdy `recv` zwraca błąd">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

Aby zobaczyć ten kod w akcji, zmodyfikujmy `main`, aby akceptował tylko dwa żądania
przed eleganckim zamknięciem serwera, jak pokazano w Listingu 21-25.

<Listing number="21-25" file-name="src/main.rs" caption="Zamykanie serwera po obsłużeniu dwóch żądań przez wyjście z pętli">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

Nie chciałbyś, aby prawdziwy serwer WWW zamykał się po obsłużeniu tylko dwóch
żądań. Ten kod tylko demonstruje, że eleganckie zamykanie i czyszczenie jest
w działającym stanie.

Metoda `take` jest zdefiniowana w cechy `Iterator` i ogranicza iterację
do pierwszych dwóch elementów co najwyżej. `ThreadPool` wyjdzie poza zakres na
końcu `main`, a implementacja `drop` zostanie uruchomiona.

Uruchom serwer za pomocą `cargo run` i wykonaj trzy żądania. Trzecie żądanie
powinno zwrócić błąd, a w twoim terminalu powinieneś zobaczyć wyjście podobne do tego:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Możesz zobaczyć inną kolejność ID `Worker` i drukowanych komunikatów. Możemy
zobaczyć, jak ten kod działa z komunikatów: instancje `Worker` 0 i 3 otrzymały
pierwsze dwa żądania. Serwer przestał akceptować połączenia po drugim
połączeniu, a implementacja `Drop` na `ThreadPool` zaczyna się wykonywać
zanim `Worker 3` nawet zacznie swoje zadanie. Usunięcie `sender` rozłącza wszystkie
instancje `Worker` i mówi im, aby się zamknęły. `Worker` instancje każda
drukuje komunikat, gdy się rozłącza, a następnie pula wątków wywołuje `join`, aby
poczekać na zakończenie każdego wątku `Worker`.

Zauważ jeden interesujący aspekt tego konkretnego wykonania: `ThreadPool`
usunął `sender`, a zanim którykolwiek `Worker` otrzymał błąd, próbowaliśmy
połączyć `Worker 0`. `Worker 0` nie otrzymał jeszcze błędu z `recv`, więc główny
wątek zablokował się, czekając na zakończenie `Worker 0`. W międzyczasie `Worker 3`
otrzymał zadanie, a następnie wszystkie wątki otrzymały błąd. Gdy `Worker 0` zakończył,
główny wątek czekał na zakończenie pozostałych instancji `Worker`. W tym
momencie wszystkie wyszły ze swoich pętli i zatrzymały się.

Gratulacje! Ukończyliśmy teraz nasz projekt; mamy podstawowy serwer WWW, który używa
puli wątków do odpowiadania asynchronicznie. Jesteśmy w stanie wykonać eleganckie
zamknięcie serwera, które czyści wszystkie wątki w puli.

Oto pełny kod dla odniesienia:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

Moglibyśmy zrobić więcej tutaj! Jeśli chcesz kontynuować ulepszanie tego projektu, oto
kilka pomysłów:

- Dodaj więcej dokumentacji do `ThreadPool` i jego publicznych metod.
- Dodaj testy funkcjonalności biblioteki.
- Zmień wywołania `unwrap` na bardziej solidną obsługę błędów.
- Użyj `ThreadPool` do wykonania jakiegoś zadania innego niż obsługa żądań WWW.
- Znajdź skrzynię puli wątków na [crates.io](https://crates.io/) i zaimplementuj
  podobny serwer WWW używając skrzyni zamiast tego. Następnie porównaj jej API i
  solidność z pulą wątków, którą zaimplementowaliśmy.

## Podsumowanie

Dobra robota! Dotarłeś do końca książki! Chcemy ci podziękować za
dołączenie do nas w tej podróży po Ruście. Jesteś teraz gotowy do implementowania własnych projektów Rusta
i pomagania w projektach innych ludzi. Pamiętaj, że jest
przyjazna społeczność innych Rustacean, którzy chętnie pomogą ci z wszelkimi
wyzwaniami, które napotkasz w swojej podróży z Rustem.
