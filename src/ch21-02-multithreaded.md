<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## Od Jednowątkowego do Wielowątkowego Serwera

W tej chwili serwer będzie przetwarzać każde żądanie po kolei, co oznacza, że
nie przetworzy drugiego połączenia, dopóki pierwsze połączenie nie zakończy
przetwarzania. Jeśli serwer otrzyma coraz więcej żądań, to szeregowe wykonanie
będzie coraz mniej optymalne. Jeśli serwer otrzyma żądanie, którego
przetworzenie zajmuje dużo czasu, kolejne żądania będą musiały czekać, aż długie
żądanie się zakończy, nawet jeśli nowe żądania mogą być przetworzone szybko.
Będziemy musieli to naprawić, ale najpierw przyjrzymy się problemowi w akcji.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### Symulowanie Wolnego Żądania

Przyjrzymy się, jak wolno przetwarzane żądanie może wpłynąć na inne żądania
wykonane do naszej obecnej implementacji serwera. Listing 21-10 implementuje
obsługę żądania do _/sleep_ z symulowaną wolną odpowiedzią, która sprawi, że
serwer będzie spał przez pięć sekund przed odpowiedzią.

<Listing number="21-10" file-name="src/main.rs" caption="Symulowanie wolnego żądania przez spanie przez pięć sekund">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

Przełączyliśmy się z `if` na `match` teraz, gdy mamy trzy przypadki. Musimy
jawnie dopasować do wycinka `request_line`, aby dopasować wzorzec do wartości
literałów ciągu; `match` nie wykonuje automatycznego referencjonowania i
dereferencjonowania, jak robi to metoda równości.

Pierwsze ramię jest takie samo jak blok `if` z Listingu 21-9. Drugie ramię
dopasowuje żądanie do _/sleep_. Gdy to żądanie zostanie odebrane, serwer będzie
spał przez pięć sekund przed wyrenderowaniem udanej strony HTML. Trzecie ramię
jest takie samo jak blok `else` z Listingu 21-9.

Możesz zobaczyć, jak prymitywny jest nasz serwer: prawdziwe biblioteki
obsługiwałyby rozpoznawanie wielu żądań w znacznie mniej rozwlekły sposób!

Uruchom serwer używając `cargo run`. Następnie otwórz dwa okna przeglądarki:
jedno dla _http://127.0.0.1:7878_, a drugie dla _http://127.0.0.1:7878/sleep_.
Jeśli wprowadzisz URI _/_ kilka razy, jak poprzednio, zobaczysz, że odpowiada
szybko. Ale jeśli wprowadzisz _/sleep_, a następnie załadujesz _/_, zobaczysz,
że _/_ czeka, aż `sleep` przespi swoje pełne pięć sekund przed załadowaniem.

Istnieje wiele technik, których moglibyśmy użyć, aby uniknąć gromadzenia się
żądań za wolnym żądaniem, w tym użycie async, jak zrobiliśmy w Rozdziale 17;
tą, którą zaimplementujemy, jest pula wątków.

### Poprawa Przepustowości za Pomocą Puli Wątków

_Pula wątków_ to grupa utworzonych wątków, które są gotowe i czekają na obsługę
zadania. Gdy program otrzymuje nowe zadanie, przypisuje jedno z wątków w puli do
zadania, a ten wątek przetworzy zadanie. Pozostałe wątki w puli są dostępne do
obsługi innych zadań, które przychodzą, gdy pierwszy wątek przetwarza. Gdy
pierwszy wątek zakończy przetwarzanie swojego zadania, jest zwracany do puli
bezczynnych wątków, gotowy do obsługi nowego zadania. Pula wątków pozwala
przetwarzać połączenia współbieżnie, zwiększając przepustowość twojego serwera.

Ograniczymy liczbę wątków w puli do małej liczby, aby chronić się przed atakami
DoS; gdybyśmy mieli nasz program tworzący nowy wątek dla każdego żądania, gdy
przychodzi, ktoś wykonujący 10 milionów żądań do naszego serwera mógłby
spowodować chaos, zużywając wszystkie zasoby naszego serwera i zatrzymując
przetwarzanie żądań.

Zamiast więc tworzyć nieograniczoną liczbę wątków, będziemy mieli stałą liczbę
wątków czekających w puli. Żądania, które przychodzą, są wysyłane do puli do
przetworzenia. Pula będzie utrzymywać kolejkę przychodzących żądań. Każdy z
wątków w puli pobierze żądanie z tej kolejki, obsłuży żądanie, a następnie
zapyta kolejkę o kolejne żądanie. Dzięki temu projektowi możemy przetwarzać do
_`N`_ żądań współbieżnie, gdzie _`N`_ to liczba wątków. Jeśli każdy wątek
odpowiada na długotrwałe żądanie, kolejne żądania mogą nadal gromadzić się w
kolejce, ale zwiększyliśmy liczbę długotrwałych żądań, które możemy obsłużyć
przed osiągnięciem tego punktu.

Ta technika to tylko jeden z wielu sposobów poprawy przepustowości serwera WWW.
Inne opcje, które możesz zbadać, to model fork/join, jednowątkowy model async
I/O oraz wielowątkowy model async I/O. Jeśli jesteś zainteresowany tym tematem,
możesz przeczytać więcej o innych rozwiązaniach i spróbować je zaimplementować;
z językiem niskiego poziomu, takim jak Rust, wszystkie te opcje są możliwe.

Zanim zaczniemy implementować pulę wątków, porozmawiajmy o tym, jak powinno
wyglądać używanie puli. Gdy próbujesz zaprojektować kod, napisanie interfejsu
klienta najpierw może pomóc w kierowaniu twoim projektem. Napisz API kodu tak,
aby było ustrukturyzowane w sposób, w jaki chcesz go wywołać; następnie
zaimplementuj funkcjonalność w tej strukturze, zamiast implementować
funkcjonalność, a następnie projektować publiczne API.

Podobnie jak użyliśmy rozwoju sterowanego testami w projekcie w Rozdziale 12,
użyjemy tutaj rozwoju sterowanego kompilatorem. Napiszemy kod, który wywołuje
funkcje, które chcemy, a następnie przyjrzymy się błędom z kompilatora, aby
określić, co powinniśmy zmienić dalej, aby kod działał. Zanim to zrobimy,
zbadamy technikę, której nie zamierzamy użyć jako punktu wyjścia.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Tworzenie Wątku dla Każdego Żądania

Najpierw zbadajmy, jak mógłby wyglądać nasz kod, gdyby tworzył nowy wątek dla
każdego połączenia. Jak wspomniano wcześniej, to nie jest nasz ostateczny plan
ze względu na problemy z potencjalnym tworzeniem nieograniczonej liczby wątków,
ale jest to punkt wyjścia, aby najpierw uzyskać działający wielowątkowy serwer.
Następnie dodamy pulę wątków jako ulepszenie, a porównanie dwóch rozwiązań
będzie łatwiejsze.

Listing 21-11 pokazuje zmiany do wprowadzenia w `main`, aby utworzyć nowy wątek
do obsługi każdego strumienia w pętli `for`.

<Listing number="21-11" file-name="src/main.rs" caption="Tworzenie nowego wątku dla każdego strumienia">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

Jak nauczyłeś się w Rozdziale 16, `thread::spawn` utworzy nowy wątek, a
następnie uruchomi kod w domknięciu w nowym wątku. Jeśli uruchomisz ten kod i
załadujesz _/sleep_ w swojej przeglądarce, a następnie _/_ w dwóch kolejnych
zakładkach przeglądarki, rzeczywiście zobaczysz, że żądania do _/_ nie muszą
czekać na zakończenie _/sleep_. Jednak, jak wspomnieliśmy, to ostatecznie
przytłoczy system, ponieważ tworzyłbyś nowe wątki bez żadnego limitu.

Możesz również pamiętać z Rozdziału 17, że to jest dokładnie ten rodzaj
sytuacji, w której async i await naprawdę błyszczą! Pamiętaj o tym, gdy
budujemy pulę wątków i zastanów się, jak rzeczy wyglądałyby inaczej lub tak
samo z async.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Tworzenie Skończonej Liczby Wątków

Chcemy, aby nasza pula wątków działała w podobny, znajomy sposób, tak aby
przełączenie z wątków na pulę wątków nie wymagało dużych zmian w kodzie, który
używa naszego API. Listing 21-12 pokazuje hipotetyczny interfejs dla struktury
`ThreadPool`, której chcemy użyć zamiast `thread::spawn`.

<Listing number="21-12" file-name="src/main.rs" caption="Nasz idealny interfejs `ThreadPool`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

Używamy `ThreadPool::new`, aby utworzyć nową pulę wątków z konfigurowalną
liczbą wątków, w tym przypadku cztery. Następnie w pętli `for`, `pool.execute`
ma podobny interfejs jak `thread::spawn` w tym sensie, że przyjmuje domknięcie,
które pula powinna uruchomić dla każdego strumienia. Musimy zaimplementować
`pool.execute` tak, aby przyjmowało domknięcie i przekazywało je do wątku w
puli do uruchomienia. Ten kod jeszcze się nie skompiluje, ale spróbujemy, aby
kompilator mógł nas poprowadzić, jak to naprawić.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Budowanie `ThreadPool` za Pomocą Rozwoju Sterowanego Kompilatorem

Wprowadź zmiany z Listingu 21-12 do _src/main.rs_, a następnie użyjmy błędów
kompilatora z `cargo check`, aby kierować naszym rozwojem. Oto pierwszy błąd,
który otrzymujemy:

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

Świetnie! Ten błąd mówi nam, że potrzebujemy typu lub modułu `ThreadPool`, więc
teraz go zbudujemy. Nasza implementacja `ThreadPool` będzie niezależna od
rodzaju pracy, którą wykonuje nasz serwer WWW. Więc przełączmy skrzynię `hello`
ze skrzyni binarnej na skrzynię biblioteczną, aby przechowywać naszą
implementację `ThreadPool`. Po zmianie na skrzynię biblioteczną moglibyśmy
również użyć oddzielnej biblioteki puli wątków dla każdej pracy, którą chcemy
wykonać za pomocą puli wątków, nie tylko do obsługi żądań WWW.

Utwórz plik _src/lib.rs_, który zawiera następujące, co jest najprostszą
definicją struktury `ThreadPool`, jaką możemy mieć na razie:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>


Następnie edytuj plik _main.rs_, aby wprowadzić `ThreadPool` do zakresu ze
skrzyni bibliotecznej, dodając następujący kod na górze _src/main.rs_:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

Ten kod nadal nie będzie działać, ale sprawdźmy go ponownie, aby uzyskać
kolejny błąd, który musimy rozwiązać:

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

Ten błąd wskazuje, że następnie musimy utworzyć funkcję powiązaną o nazwie
`new` dla `ThreadPool`. Wiemy również, że `new` musi mieć jeden parametr, który
może przyjąć `4` jako argument i powinien zwrócić instancję `ThreadPool`.
Zaimplementujmy najprostszą funkcję `new`, która będzie miała te
charakterystyki:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

Wybraliśmy `usize` jako typ parametru `size`, ponieważ wiemy, że ujemna liczba
wątków nie ma sensu. Wiemy również, że użyjemy tego `4` jako liczby elementów w
kolekcji wątków, do czego służy typ `usize`, jak omówiono w sekcji ["Typy
całkowite"][integer-types]<!-- ignore --> w Rozdziale 3.

Sprawdźmy kod ponownie:

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Teraz błąd występuje, ponieważ nie mamy metody `execute` na `ThreadPool`.
Przypomnij sobie z sekcji ["Tworzenie Skończonej Liczby
Wątków"](#creating-a-finite-number-of-threads)<!-- ignore -->, że
zdecydowaliśmy, że nasza pula wątków powinna mieć interfejs podobny do
`thread::spawn`. Ponadto zaimplementujemy funkcję `execute` tak, aby przyjmowała
domknięcie, które jej przekazano, i przekazywała je do bezczynnego wątku w puli
do uruchomienia.

Zdefiniujemy metodę `execute` na `ThreadPool`, aby przyjmowała domknięcie jako
parametr. Przypomnij sobie z sekcji ["Przenoszenie Przechwyconych Wartości z
Domknięć"][moving-out-of-closures]<!-- ignore --> w Rozdziale 13, że możemy
przyjmować domknięcia jako parametry z trzema różnymi cechami: `Fn`, `FnMut` i
`FnOnce`. Musimy zdecydować, jakiego rodzaju domknięcia użyć tutaj. Wiemy, że
ostatecznie zrobimy coś podobnego do implementacji `thread::spawn` z biblioteki
standardowej, więc możemy spojrzeć, jakie ograniczenia ma sygnatura
`thread::spawn` na swoim parametrze. Dokumentacja pokazuje nam następujące:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Parametr typu `F` jest tym, którym się tutaj zajmujemy; parametr typu `T` jest
związany z wartością zwracaną i nie zajmujemy się tym. Możemy zobaczyć, że
`spawn` używa `FnOnce` jako ograniczenia cechy na `F`. To prawdopodobnie jest
to, czego chcemy również, ponieważ ostatecznie przekażemy argument, który
otrzymujemy w `execute`, do `spawn`. Możemy być bardziej pewni, że `FnOnce` to
cecha, której chcemy użyć, ponieważ wątek do uruchamiania żądania wykona
domknięcie tego żądania tylko raz, co pasuje do `Once` w `FnOnce`.

Parametr typu `F` ma również ograniczenie cechy `Send` i ograniczenie czasu
życia `'static`, które są przydatne w naszej sytuacji: potrzebujemy `Send`, aby
przenieść domknięcie z jednego wątku do drugiego, i `'static`, ponieważ nie
wiemy, jak długo wątek będzie wykonywał się. Stwórzmy metodę `execute` na
`ThreadPool`, która przyjmie parametr generyczny typu `F` z tymi ograniczeniami:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

Nadal używamy `()` po `FnOnce`, ponieważ ten `FnOnce` reprezentuje domknięcie,
które nie przyjmuje parametrów i zwraca typ jednostkowy `()`. Tak jak definicje
funkcji, typ zwracany może być pominięty z sygnatury, ale nawet jeśli nie mamy
parametrów, nadal potrzebujemy nawiasów.

Ponownie, to jest najprostsza implementacja metody `execute`: nie robi nic, ale
próbujemy tylko sprawić, aby nasz kod się skompilował. Sprawdźmy go ponownie:

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

Kompiluje się! Ale zauważ, że jeśli spróbujesz `cargo run` i wykonasz żądanie w
przeglądarce, zobaczysz błędy w przeglądarce, które widzieliśmy na początku
rozdziału. Nasza biblioteka faktycznie nie wywołuje jeszcze domknięcia
przekazanego do `execute`!

> Uwaga: Powiedzenie, które możesz usłyszeć o językach ze ścisłymi
> kompilatorami, takimi jak Haskell i Rust, brzmi: "Jeśli kod się kompiluje, to
> działa." Ale to powiedzenie nie jest uniwersalnie prawdziwe. Nasz projekt się
> kompiluje, ale nie robi absolutnie nic! Gdybyśmy budowali prawdziwy, kompletny
> projekt, byłby to dobry moment, aby zacząć pisać testy jednostkowe, aby
> sprawdzić, czy kod się kompiluje _i_ ma zachowanie, którego chcemy.

Zastanów się: Co byłoby inne tutaj, gdybyśmy mieli wykonać future zamiast
domknięcia?

#### Walidacja Liczby Wątków w `new`

Nie robimy nic z parametrami do `new` i `execute`. Zaimplementujmy ciała tych
funkcji z zachowaniem, którego chcemy. Na początek pomyślmy o `new`. Wcześniej
wybraliśmy typ bez znaku dla parametru `size`, ponieważ pula z ujemną liczbą
wątków nie ma sensu. Jednak pula z zerowymi wątkami również nie ma sensu, a
jednak zero jest całkowicie prawidłowym `usize`. Dodamy kod, aby sprawdzić, czy
`size` jest większe od zera, zanim zwrócimy instancję `ThreadPool`, i sprawimy,
że program spanikuje, jeśli otrzyma zero, używając makra `assert!`, jak
pokazano w Listingu 21-13.

<Listing number="21-13" file-name="src/lib.rs" caption="Implementacja `ThreadPool::new`, aby spanikować, jeśli `size` wynosi zero">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

Dodaliśmy również trochę dokumentacji dla naszego `ThreadPool` z komentarzami
doc. Zauważ, że przestrzegaliśmy dobrych praktyk dokumentacji, dodając sekcję,
która wskazuje sytuacje, w których nasza funkcja może spanikować, jak omówiono
w Rozdziale 14. Spróbuj uruchomić `cargo doc --open` i kliknąć strukturę
`ThreadPool`, aby zobaczyć, jak wyglądają wygenerowane dokumenty dla `new`!

Zamiast dodawać makro `assert!`, jak to zrobiliśmy tutaj, moglibyśmy zmienić
`new` na `build` i zwrócić `Result`, jak zrobiliśmy z `Config::build` w
projekcie I/O w Listingu 12-9. Ale zdecydowaliśmy w tym przypadku, że próba
utworzenia puli wątków bez żadnych wątków powinna być błędem nieodwracalnym.
Jeśli czujesz się ambitnie, spróbuj napisać funkcję o nazwie `build` z
następującą sygnaturą, aby porównać z funkcją `new`:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Tworzenie Miejsca do Przechowywania Wątków

Teraz, gdy mamy sposób, aby wiedzieć, że mamy prawidłową liczbę wątków do
przechowania w puli, możemy utworzyć te wątki i przechowywać je w strukturze
`ThreadPool` przed zwróceniem struktury. Ale jak "przechowujemy" wątek?
Przyjrzyjmy się ponownie sygnaturze `thread::spawn`:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Funkcja `spawn` zwraca `JoinHandle<T>`, gdzie `T` to typ, który zwraca
domknięcie. Spróbujmy również użyć `JoinHandle` i zobaczmy, co się stanie. W
naszym przypadku domknięcia, które przekazujemy do puli wątków, będą obsługiwać
połączenie i nie zwrócą nic, więc `T` będzie typem jednostkowym `()`.

Kod w Listingu 21-14 się skompiluje, ale nie tworzy jeszcze żadnych wątków.
Zmieniliśmy definicję `ThreadPool`, aby przechowywać wektor instancji
`thread::JoinHandle<()>`, zainicjalizowaliśmy wektor z pojemnością `size`,
ustawiliśmy pętlę `for`, która uruchomi jakiś kod, aby utworzyć wątki, i
zwróciliśmy instancję `ThreadPool` zawierającą je.

<Listing number="21-14" file-name="src/lib.rs" caption="Tworzenie wektora dla `ThreadPool` do przechowywania wątków">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

Wprowadziliśmy `std::thread` do zakresu w skrzyni bibliotecznej, ponieważ
używamy `thread::JoinHandle` jako typu elementów w wektorze w `ThreadPool`.

Gdy otrzymany zostanie prawidłowy rozmiar, nasz `ThreadPool` tworzy nowy wektor,
który może pomieścić `size` elementów. Funkcja `with_capacity` wykonuje to samo
zadanie co `Vec::new`, ale z ważną różnicą: wstępnie alokuje miejsce w wektorze.
Ponieważ wiemy, że musimy przechować `size` elementów w wektorze, wykonanie tej
alokacji z góry jest nieco bardziej wydajne niż użycie `Vec::new`, który zmienia
swój rozmiar w miarę wstawiania elementów.

Gdy uruchomisz `cargo check` ponownie, powinno się udać.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### Wysyłanie Kodu z `ThreadPool` do Wątku

Zostawiliśmy komentarz w pętli `for` w Listingu 21-14 dotyczący tworzenia
wątków. Tutaj przyjrzymy się, jak faktycznie tworzymy wątki. Biblioteka
standardowa dostarcza `thread::spawn` jako sposób tworzenia wątków, a
`thread::spawn` oczekuje otrzymania jakiegoś kodu, który wątek powinien
uruchomić, jak tylko wątek zostanie utworzony. Jednak w naszym przypadku chcemy
utworzyć wątki i sprawić, aby _czekały_ na kod, który wyślemy później.
Implementacja wątków w bibliotece standardowej nie zawiera żadnego sposobu, aby
to zrobić; musimy to zaimplementować ręcznie.

Zaimplementujemy to zachowanie, wprowadzając nową strukturę danych między
`ThreadPool` a wątkami, która będzie zarządzać tym nowym zachowaniem. Nazwiemy
tę strukturę danych _Worker_, co jest powszechnym terminem w implementacjach
pul. `Worker` pobiera kod, który musi być uruchomiony, i uruchamia kod w swoim
wątku.

Pomyśl o ludziach pracujących w kuchni w restauracji: pracownicy czekają, aż
zamówienia przyjdą od klientów, a następnie są odpowiedzialni za przyjęcie tych
zamówień i ich realizację.

Zamiast przechowywać wektor instancji `JoinHandle<()>` w puli wątków,
będziemy przechowywać instancje struktury `Worker`. Każdy `Worker` będzie
przechowywać pojedynczą instancję `JoinHandle<()>`. Następnie zaimplementujemy
metodę na `Worker`, która przyjmie domknięcie kodu do uruchomienia i wyśle je
do już działającego wątku do wykonania. Damy również każdemu `Worker` `id`, aby
móc rozróżnić między różnymi instancjami `Worker` w puli podczas logowania lub
debugowania.

Oto nowy proces, który się wydarzy, gdy utworzymy `ThreadPool`. Zaimplementujemy
kod, który wysyła domknięcie do wątku po tym, jak skonfigurujemy `Worker` w ten
sposób:

1. Zdefiniuj strukturę `Worker`, która przechowuje `id` i `JoinHandle<()>`.
2. Zmień `ThreadPool`, aby przechowywać wektor instancji `Worker`.
3. Zdefiniuj funkcję `Worker::new`, która przyjmuje numer `id` i zwraca
   instancję `Worker`, która przechowuje `id` i wątek utworzony z pustym
   domknięciem.
4. W `ThreadPool::new` użyj licznika pętli `for`, aby wygenerować `id`, utwórz
   nowy `Worker` z tym `id` i przechowaj `Worker` w wektorze.

Jeśli jesteś gotowy na wyzwanie, spróbuj zaimplementować te zmiany samodzielnie,
zanim spojrzysz na kod w Listingu 21-15.

Gotowy? Oto Listing 21-15 z jednym sposobem na wprowadzenie poprzednich
modyfikacji.

<Listing number="21-15" file-name="src/lib.rs" caption="Modyfikacja `ThreadPool`, aby przechowywać instancje `Worker` zamiast bezpośrednio przechowywać wątki">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

Zmieniliśmy nazwę pola w `ThreadPool` z `threads` na `workers`, ponieważ teraz
przechowuje instancje `Worker` zamiast instancji `JoinHandle<()>`. Używamy
licznika w pętli `for` jako argumentu do `Worker::new` i przechowujemy każdy
nowy `Worker` w wektorze o nazwie `workers`.

Kod zewnętrzny (jak nasz serwer w _src/main.rs_) nie musi znać szczegółów
implementacji dotyczących używania struktury `Worker` w `ThreadPool`, więc
czynimy strukturę `Worker` i jej funkcję `new` prywatnymi. Funkcja `Worker::new`
używa `id`, które jej przekazujemy, i przechowuje instancję `JoinHandle<()>`,
która jest tworzona przez utworzenie nowego wątku za pomocą pustego domknięcia.

> Uwaga: Jeśli system operacyjny nie może utworzyć wątku, ponieważ nie ma
> wystarczających zasobów systemowych, `thread::spawn` spanikuje. To spowoduje,
> że cały nasz serwer spanikuje, nawet jeśli utworzenie niektórych wątków może
> się udać. Dla uproszczenia to zachowanie jest w porządku, ale w produkcyjnej
> implementacji puli wątków prawdopodobnie chciałbyś użyć
> [`std::thread::Builder`][builder]<!-- ignore --> i jego metody
> [`spawn`][builder-spawn]<!-- ignore -->, która zwraca `Result`.

Ten kod się skompiluje i będzie przechowywać liczbę instancji `Worker`, którą
określiliśmy jako argument do `ThreadPool::new`. Ale _nadal_ nie przetwarzamy
domknięcia, które otrzymujemy w `execute`. Przyjrzyjmy się, jak to zrobić
dalej.

#### Wysyłanie Żądań do Wątków przez Kanały

Następny problem, którym się zajmiemy, to to, że domknięcia przekazane do
`thread::spawn` nie robią absolutnie nic. Obecnie otrzymujemy domknięcie, które
chcemy wykonać, w metodzie `execute`. Ale musimy przekazać `thread::spawn`
domknięcie do uruchomienia, gdy tworzymy każdy `Worker` podczas tworzenia
`ThreadPool`.

Chcemy, aby struktury `Worker`, które właśnie utworzyliśmy, pobierały kod do
uruchomienia z kolejki przechowywanej w `ThreadPool` i wysyłały ten kod do
swojego wątku do uruchomienia.

Kanały, o których dowiedzieliśmy się w Rozdziale 16 — prosty sposób komunikacji
między dwoma wątkami — byłyby idealne dla tego przypadku użycia. Użyjemy kanału
jako kolejki zadań, a `execute` wyśle zadanie z `ThreadPool` do instancji
`Worker`, które wyślą zadanie do swojego wątku. Oto plan:

1. `ThreadPool` utworzy kanał i będzie trzymać nadawcę.
2. Każdy `Worker` będzie trzymać odbiorcę.
3. Utworzymy nową strukturę `Job`, która będzie przechowywać domknięcia, które
   chcemy wysłać przez kanał.
4. Metoda `execute` wyśle zadanie, które chce wykonać, przez nadawcę.
5. W swoim wątku `Worker` będzie iterować po swoim odbiorniku i wykonywać
   domknięcia wszelkich zadań, które otrzyma.

Zacznijmy od utworzenia kanału w `ThreadPool::new` i przechowywania nadawcy w
instancji `ThreadPool`, jak pokazano w Listingu 21-16. Struktura `Job` na razie
nic nie przechowuje, ale będzie typem elementu, który wysyłamy przez kanał.

<Listing number="21-16" file-name="src/lib.rs" caption="Modyfikacja `ThreadPool`, aby przechowywać nadawcę kanału, który przesyła instancje `Job`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

W `ThreadPool::new` tworzymy nasz nowy kanał i sprawiamy, że pula przechowuje
nadawcę. To się pomyślnie skompiluje.

Spróbujmy przekazać odbiorcę kanału do każdego `Worker`, gdy pula wątków tworzy
kanał. Wiemy, że chcemy użyć odbiorcy w wątku, który tworzą instancje `Worker`,
więc odwołamy się do parametru `receiver` w domknięciu. Kod w Listingu 21-17
jeszcze się nie skompiluje.

<Listing number="21-17" file-name="src/lib.rs" caption="Przekazywanie odbiorcy do każdego `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

Wprowadziliśmy małe i proste zmiany: przekazujemy odbiorcę do `Worker::new`, a
następnie używamy go wewnątrz domknięcia.

Gdy próbujemy sprawdzić ten kod, otrzymujemy ten błąd:

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

Kod próbuje przekazać `receiver` do wielu instancji `Worker`. To nie zadziała,
jak przypomnisz sobie z Rozdziału 16: implementacja kanału, którą dostarcza
Rust, to wiele _producentów_, jeden _konsument_. Oznacza to, że nie możemy po
prostu sklonować końca konsumującego kanału, aby naprawić ten kod. Nie chcemy
również wysyłać wiadomości wiele razy do wielu konsumentów; chcemy jedną listę
wiadomości z wieloma instancjami `Worker` tak, aby każda wiadomość została
przetworzona raz.

Dodatkowo, pobieranie zadania z kolejki kanału wymaga mutowania `receiver`, więc
wątki potrzebują bezpiecznego sposobu na współdzielenie i modyfikowanie
`receiver`; w przeciwnym razie możemy uzyskać warunki wyścigu (jak omówiono w
Rozdziale 16).

Przypomnij sobie bezpieczne dla wątków inteligentne wskaźniki omówione w
Rozdziale 16: aby współdzielić własność między wieloma wątkami i pozwolić
wątkom mutować wartość, musimy użyć `Arc<Mutex<T>>`. Typ `Arc` pozwoli wielu
instancjom `Worker` posiadać odbiorcę, a `Mutex` zapewni, że tylko jeden
`Worker` otrzyma zadanie z odbiorcy na raz. Listing 21-18 pokazuje zmiany,
które musimy wprowadzić.

<Listing number="21-18" file-name="src/lib.rs" caption="Współdzielenie odbiorcy między instancjami `Worker` za pomocą `Arc` i `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

W `ThreadPool::new` umieszczamy odbiorcę w `Arc` i `Mutex`. Dla każdego nowego
`Worker` klonujemy `Arc`, aby zwiększyć licznik referencji, tak aby instancje
`Worker` mogły współdzielić własność odbiorcy.

Z tymi zmianami kod się kompiluje! Zbliżamy się!

#### Implementacja Metody `execute`

Zaimplementujmy wreszcie metodę `execute` na `ThreadPool`. Zmienimy również
`Job` ze struktury na alias typu dla obiektu cechy, który przechowuje typ
domknięcia, które otrzymuje `execute`. Jak omówiono w sekcji ["Synonimy Typów i
Aliasy Typów"][type-aliases]<!-- ignore --> w Rozdziale 20, aliasy typów
pozwalają nam skrócić długie typy dla łatwości użycia. Spójrz na Listing 21-19.

<Listing number="21-19" file-name="src/lib.rs" caption="Tworzenie aliasu typu `Job` dla `Box`, który przechowuje każde domknięcie, a następnie wysyłanie zadania przez kanał">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

Po utworzeniu nowej instancji `Job` za pomocą domknięcia, które otrzymujemy w
`execute`, wysyłamy to zadanie przez wysyłający koniec kanału. Wywołujemy
`unwrap` na `send` dla przypadku, gdy wysyłanie się nie powiedzie. Może się to
zdarzyć, jeśli na przykład zatrzymamy wszystkie nasze wątki od wykonywania, co
oznacza, że odbierający koniec przestał odbierać nowe wiadomości. W tej chwili
nie możemy zatrzymać naszych wątków od wykonywania: nasze wątki kontynuują
wykonywanie tak długo, jak istnieje pula. Powodem, dla którego używamy
`unwrap`, jest to, że wiemy, że przypadek niepowodzenia nie nastąpi, ale
kompilator tego nie wie.

Ale jeszcze nie skończyliśmy! W `Worker` nasze domknięcie przekazywane do
`thread::spawn` nadal tylko _referencjonuje_ odbierający koniec kanału. Zamiast
tego potrzebujemy, aby domknięcie zapętlało się w nieskończoność, pytając
odbierający koniec kanału o zadanie i uruchamiając zadanie, gdy je otrzyma.
Wprowadźmy zmianę pokazaną w Listingu 21-20 do `Worker::new`.

<Listing number="21-20" file-name="src/lib.rs" caption="Odbieranie i wykonywanie zadań w wątku instancji `Worker`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

Tutaj najpierw wywołujemy `lock` na `receiver`, aby uzyskać mutex, a następnie
wywołujemy `unwrap`, aby spanikować przy jakichkolwiek błędach. Uzyskanie
blokady może się nie udać, jeśli mutex jest w stanie _zatrutym_, co może się
zdarzyć, jeśli jakiś inny wątek spanikował, trzymając blokadę, zamiast zwolnić
blokadę. W tej sytuacji wywołanie `unwrap`, aby ten wątek spanikował, jest
prawidłowym działaniem. Możesz zmienić ten `unwrap` na `expect` z komunikatem
błędu, który jest dla ciebie znaczący.

Jeśli uzyskamy blokadę na mutexie, wywołujemy `recv`, aby otrzymać `Job` z
kanału. Końcowy `unwrap` również omija wszelkie błędy tutaj, które mogą
wystąpić, jeśli wątek trzymający nadawcę został zamknięty, podobnie jak metoda
`send` zwraca `Err`, jeśli odbiorca się zamknie.

Wywołanie `recv` blokuje, więc jeśli nie ma jeszcze zadania, bieżący wątek
będzie czekał, aż zadanie stanie się dostępne. `Mutex<T>` zapewnia, że tylko
jeden wątek `Worker` na raz próbuje zażądać zadania.

Nasza pula wątków jest teraz w stanie roboczym! Daj jej `cargo run` i wykonaj
kilka żądań:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

Sukces! Mamy teraz pulę wątków, która wykonuje połączenia asynchronicznie.
Nigdy nie jest tworzonych więcej niż cztery wątki, więc nasz system nie zostanie
przeciążony, jeśli serwer otrzyma wiele żądań. Jeśli wykonamy żądanie do
_/sleep_, serwer będzie mógł obsługiwać inne żądania, mając inny wątek, który
je uruchomi.

> Uwaga: Jeśli otworzysz _/sleep_ w wielu oknach przeglądarki jednocześnie, mogą
> się ładować po kolei w pięciosekundowych odstępach. Niektóre przeglądarki
> internetowe wykonują wiele instancji tego samego żądania sekwencyjnie ze
> względu na buforowanie. To ograniczenie nie jest spowodowane przez nasz serwer
> WWW.

To dobry moment, aby zatrzymać się i rozważyć, jak kod w Listingach 21-18,
21-19 i 21-20 byłby inny, gdybyśmy używali futures zamiast domknięcia dla pracy
do wykonania. Jakie typy by się zmieniły? Jak sygnatury metod byłyby inne,
jeśli w ogóle? Które części kodu pozostałyby takie same?

Po nauczeniu się o pętli `while let` w Rozdziale 17 i Rozdziale 19, możesz się
zastanawiać, dlaczego nie napisaliśmy kodu wątku `Worker` jak pokazano w
Listingu 21-21.

<Listing number="21-21" file-name="src/lib.rs" caption="Alternatywna implementacja `Worker::new` używająca `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

Ten kod się kompiluje i działa, ale nie skutkuje pożądanym zachowaniem
wątkowym: wolne żądanie nadal spowoduje, że inne żądania będą czekać na
przetworzenie. Powód jest nieco subtelny: struktura `Mutex` nie ma publicznej
metody `unlock`, ponieważ własność blokady opiera się na czasie życia
`MutexGuard<T>` w `LockResult<MutexGuard<T>>`, który zwraca metoda `lock`. W
czasie kompilacji sprawdzacz pożyczek może następnie wymusić regułę, że zasób
chroniony przez `Mutex` nie może być dostępny, chyba że trzymamy blokadę.
Jednak ta implementacja może również skutkować tym, że blokada jest trzymana
dłużej niż zamierzono, jeśli nie jesteśmy świadomi czasu życia `MutexGuard<T>`.

Kod w Listingu 21-20, który używa `let job =
receiver.lock().unwrap().recv().unwrap();`, działa, ponieważ z `let` wszelkie
wartości tymczasowe użyte w wyrażeniu po prawej stronie znaku równości są
natychmiast usuwane, gdy instrukcja `let` się kończy. Jednak `while let` (oraz
`if let` i `match`) nie usuwa wartości tymczasowych do końca powiązanego bloku.
W Listingu 21-21 blokada pozostaje trzymana przez czas trwania wywołania
`job()`, co oznacza, że inne instancje `Worker` nie mogą odbierać zadań.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
