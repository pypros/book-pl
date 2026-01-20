## Futures i składnia Async

Kluczowymi elementami programowania asynchronicznego w Ruście są _futures_ oraz
słowa kluczowe `async` i `await` Rusta.

_Future_ to wartość, która może nie być gotowa teraz, ale stanie się gotowa w pewnym
momencie w przyszłości. (Ta sama koncepcja pojawia się w wielu językach, czasami
pod innymi nazwami, takimi jak _task_ lub _promise_.) Rust dostarcza cechę `Future`
jako blok budulcowy, aby różne operacje async mogły być implementowane z
różnymi strukturami danych, ale ze wspólnym interfejsem. W Ruście futures to
typy, które implementują cechę `Future`. Każde future przechowuje własne informacje
o postępie, który został poczyniony, oraz o tym, co oznacza "gotowe".

Możesz zastosować słowo kluczowe `async` do bloków i funkcji, aby określić, że mogą
być przerywane i wznawiane. W bloku async lub funkcji async możesz
użyć słowa kluczowego `await`, aby _oczekiwać na future_ (to znaczy czekać, aż stanie się
gotowe). Każdy punkt, w którym oczekujesz na future w bloku async lub funkcji, jest
potencjalnym miejscem, w którym ten blok lub funkcja może się zatrzymać i wznowić. Proces
sprawdzania z future, czy jego wartość jest już dostępna, nazywa się _polling_.

Niektóre inne języki, takie jak C# i JavaScript, również używają słów kluczowych `async` i `await`
do programowania async. Jeśli znasz te języki, możesz
zauważyć pewne znaczące różnice w sposobie, w jaki Rust obsługuje składnię. To
z dobrego powodu, jak zobaczymy!

Pisząc async Rust, używamy słów kluczowych `async` i `await` przez większość
czasu. Rust kompiluje je do równoważnego kodu używającego cechy `Future`, podobnie jak
kompiluje pętle `for` do równoważnego kodu używającego cechy `Iterator`.
Ponieważ Rust dostarcza cechę `Future`, możesz również zaimplementować ją dla
własnych typów danych, gdy jest to potrzebne. Wiele funkcji, które zobaczymy
w tym rozdziale, zwraca typy z własnymi implementacjami
`Future`. Wrócimy do definicji cechy na końcu rozdziału
i zagłębimy się bardziej w to, jak działa, ale to wystarczająco szczegółów, aby nas posunąć
naprzód.

To wszystko może wydawać się trochę abstrakcyjne, więc napiszmy nasz pierwszy program async: małego
web scrapera. Przekażemy dwa URL-e z linii poleceń, pobierzemy oba
współbieżnie i zwrócimy wynik tego, który zakończy się pierwszy. Ten
przykład będzie miał sporo nowej składni, ale nie martw się—wyjaśnimy
wszystko, co musisz wiedzieć, w miarę postępów.

## Nasz pierwszy program Async

Aby skupić się w tym rozdziale na nauce async, a nie żonglowaniu częściami
ekosystemu, stworzyliśmy skrzynię `trpl` (`trpl` to skrót od "The Rust
Programming Language"). Ponownie eksportuje wszystkie typy, cechy i funkcje,
których będziesz potrzebować, głównie ze skrzyń [`futures`][futures-crate]<!-- ignore --> i
[`tokio`][tokio]<!-- ignore -->. Skrzynia `futures` to oficjalny dom
dla eksperymentów Rusta z kodem async, i to właśnie tam cecha `Future`
została pierwotnie zaprojektowana. Tokio to najczęściej używane środowisko wykonawcze async w
Ruście dzisiaj, szczególnie dla aplikacji webowych. Istnieją inne świetne środowiska wykonawcze,
które mogą być bardziej odpowiednie dla twoich celów. Używamy skrzyni `tokio`
pod maską dla `trpl`, ponieważ jest dobrze przetestowana i szeroko używana.

W niektórych przypadkach `trpl` również zmienia nazwę lub opakowuje oryginalne API, aby skupić cię
na szczegółach istotnych dla tego rozdziału. Jeśli chcesz zrozumieć, co
skrzynia robi, zachęcamy do sprawdzenia [jej kodu źródłowego][crate-source].
Będziesz mógł zobaczyć, z której skrzyni pochodzi każdy ponowny eksport, i zostawiliśmy
obszerne komentarze wyjaśniające, co skrzynia robi.

Utwórz nowy projekt binarny o nazwie `hello-async` i dodaj skrzynię `trpl` jako
zależność:

```console
$ cargo new hello-async
$ cd hello-async
$ cargo add trpl
```

Teraz możemy użyć różnych elementów dostarczonych przez `trpl`, aby napisać nasz pierwszy program
async. Zbudujemy małe narzędzie wiersza poleceń, które pobiera dwie strony internetowe,
wyciąga element `<title>` z każdej i drukuje tytuł tej strony,
która zakończy cały proces jako pierwsza.

### Definiowanie funkcji page_title

Zacznijmy od napisania funkcji, która przyjmuje jeden URL strony jako parametr, wykonuje
żądanie do niego i zwraca tekst elementu `<title>` (zobacz Listing
17-1).

<Listing number="17-1" file-name="src/main.rs" caption="Definiowanie funkcji async do pobierania elementu title ze strony HTML">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-01/src/main.rs:all}}
```

</Listing>

Najpierw definiujemy funkcję o nazwie `page_title` i oznaczamy ją słowem kluczowym `async`.
Następnie używamy funkcji `trpl::get`, aby pobrać dowolny URL, który jest przekazany,
i dodajemy słowo kluczowe `await`, aby oczekiwać na odpowiedź. Aby uzyskać tekst
`response`, wywołujemy jego metodę `text` i ponownie oczekujemy na nią ze słowem kluczowym `await`.
Oba te kroki są asynchroniczne. Dla funkcji `get` musimy
czekać, aż serwer wyśle z powrotem pierwszą część swojej odpowiedzi, która będzie
zawierać nagłówki HTTP, ciasteczka i tak dalej i może być dostarczona oddzielnie od
treści odpowiedzi. Szczególnie jeśli treść jest bardzo duża, może zająć trochę czasu,
zanim wszystko dotrze. Ponieważ musimy czekać na _całość_ odpowiedzi,
metoda `text` jest również async.

Musimy jawnie oczekiwać na oba te futures, ponieważ futures w Ruście są
_leniwe_: nie robią nic, dopóki nie poprosisz ich o to słowem kluczowym `await`.
(W rzeczywistości Rust pokaże ostrzeżenie kompilatora, jeśli nie użyjesz future.) To
może przypominać ci dyskusję o iteratorach w sekcji ["Przetwarzanie serii
elementów za pomocą iteratorów"][iterators-lazy]<!-- ignore --> w Rozdziale 13.
Iteratory nie robią nic, chyba że wywołasz ich metodę `next`—czy to bezpośrednio, czy
używając pętli `for` lub metod takich jak `map`, które używają `next` pod maską.
Podobnie futures nie robią nic, chyba że jawnie ich o to poprosisz. Ta leniwa natura
pozwala Rustowi uniknąć uruchamiania kodu async, dopóki nie jest faktycznie potrzebny.

> Uwaga: To różni się od zachowania, które widzieliśmy przy użyciu `thread::spawn`
> w sekcji ["Tworzenie nowego wątku za pomocą spawn"][thread-spawn]<!-- ignore -->
> w Rozdziale 16, gdzie domknięcie, które przekazaliśmy do innego wątku, zaczęło
> działać natychmiast. To również różni się od tego, jak wiele innych języków
> podchodzi do async. Ale to ważne, aby Rust mógł zapewnić swoje
> gwarancje wydajności, tak jak w przypadku iteratorów.

Gdy mamy `response_text`, możemy go sparsować do instancji typu `Html`
używając `Html::parse`. Zamiast surowego ciągu znaków, mamy teraz typ danych, którego możemy
użyć do pracy z HTML jako bogatszą strukturą danych. W szczególności możemy
użyć metody `select_first`, aby znaleźć pierwszą instancję danego selektora CSS.
Przekazując ciąg `"title"`, otrzymamy pierwszy element `<title>`
w dokumencie, jeśli taki istnieje. Ponieważ może nie być żadnego pasującego
elementu, `select_first` zwraca `Option<ElementRef>`. Na koniec używamy
metody `Option::map`, która pozwala nam pracować z elementem w `Option`, jeśli jest
obecny, i nic nie robić, jeśli go nie ma. (Moglibyśmy również użyć wyrażenia `match`
tutaj, ale `map` jest bardziej idiomatyczne.) W ciele funkcji, którą dostarczamy do
`map`, wywołujemy `inner_html` na `title`, aby uzyskać jego zawartość, która jest
`String`. Gdy wszystko jest powiedziane i zrobione, mamy `Option<String>`.

Zauważ, że słowo kluczowe `await` Rusta idzie _po_ wyrażeniu, na które czekasz,
a nie przed nim. To znaczy, jest to słowo kluczowe _postfiksowe_. Może to różnić się od tego, do czego
jesteś przyzwyczajony, jeśli używałeś `async` w innych językach, ale w Ruście sprawia,
że łańcuchy metod są znacznie przyjemniejsze w pracy. W rezultacie moglibyśmy zmienić
ciało `page_title`, aby połączyć w łańcuch wywołania funkcji `trpl::get` i `text`
razem z `await` między nimi, jak pokazano w Listingu 17-2.

<Listing number="17-2" file-name="src/main.rs" caption="Łańcuchowanie ze słowem kluczowym `await`">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-02/src/main.rs:chaining}}
```

</Listing>

Dzięki temu pomyślnie napisaliśmy naszą pierwszą funkcję async! Zanim dodamy
trochę kodu w `main`, aby ją wywołać, porozmawiajmy trochę więcej o tym, co napisaliśmy
i co to oznacza.

Gdy Rust widzi _blok_ oznaczony słowem kluczowym `async`, kompiluje go do
unikalnego, anonimowego typu danych, który implementuje cechę `Future`. Gdy Rust widzi
_funkcję_ oznaczoną `async`, kompiluje ją do funkcji nie-async,
której ciało jest blokiem async. Typ zwracany funkcji async to typ
anonimowego typu danych, który kompilator tworzy dla tego bloku async.

Zatem pisanie `async fn` jest równoważne pisaniu funkcji, która zwraca
_future_ typu zwracanego. Dla kompilatora definicja funkcji taka jak
`async fn page_title` w Listingu 17-1 jest mniej więcej równoważna funkcji nie-async
zdefiniowanej w ten sposób:

```rust
# extern crate trpl; // required for mdbook test
use std::future::Future;
use trpl::Html;

fn page_title(url: &str) -> impl Future<Output = Option<String>> {
    async move {
        let text = trpl::get(url).await.text().await;
        Html::parse(&text)
            .select_first("title")
            .map(|title| title.inner_html())
    }
}
```

Przejdźmy przez każdą część przekształconej wersji:

- Używa składni `impl Trait`, którą omawialiśmy w Rozdziale 10 w sekcji
  ["Cechy jako parametry"][impl-trait]<!-- ignore -->.
- Zwracana wartość implementuje cechę `Future` z powiązanym typem
  `Output`. Zauważ, że typ `Output` to `Option<String>`, który jest taki sam
  jak oryginalny typ zwracany z wersji `async fn` `page_title`.
- Cały kod wywoływany w ciele oryginalnej funkcji jest opakowany w
  blok `async move`. Pamiętaj, że bloki są wyrażeniami. Ten cały blok
  jest wyrażeniem zwracanym z funkcji.
- Ten blok async produkuje wartość typu `Option<String>`, jak właśnie
  opisano. Ta wartość pasuje do typu `Output` w typie zwracanym. To jest
  tak jak inne bloki, które widziałeś.
- Nowe ciało funkcji to blok `async move` ze względu na to, jak używa
  parametru `url`. (Porozmawiamy znacznie więcej o `async` versus `async move`
  później w rozdziale.)

Teraz możemy wywołać `page_title` w `main`.

<!-- Old headings. Do not remove or links may break. -->

<a id ="determining-a-single-pages-title"></a>

### Wykonywanie funkcji Async ze środowiskiem wykonawczym

Na początek pobierzemy tytuł dla pojedynczej strony, pokazany w Listingu 17-3.
Niestety, ten kod jeszcze się nie kompiluje.

<Listing number="17-3" file-name="src/main.rs" caption="Wywołanie funkcji `page_title` z `main` z argumentem dostarczonym przez użytkownika">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-03/src/main.rs:main}}
```

</Listing>

Postępujemy według tego samego wzorca, którego użyliśmy do pobierania argumentów wiersza poleceń w
sekcji ["Akceptowanie argumentów wiersza poleceń"][cli-args]<!-- ignore --> w
Rozdziale 12. Następnie przekazujemy argument URL do `page_title` i oczekujemy na wynik.
Ponieważ wartość produkowana przez future to `Option<String>`, używamy
wyrażenia `match`, aby wydrukować różne komunikaty w zależności od tego, czy strona
miała `<title>`.

Jedynym miejscem, w którym możemy użyć słowa kluczowego `await`, są funkcje async lub bloki,
a Rust nie pozwoli nam oznaczyć specjalnej funkcji `main` jako `async`.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-03
cargo build
copy just the compiler error
-->

```text
error[E0752]: `main` function is not allowed to be `async`
 --> src/main.rs:6:1
  |
6 | async fn main() {
  | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
```

Powodem, dla którego `main` nie może być oznaczona jako `async`, jest to, że kod async potrzebuje _środowiska wykonawczego_:
skrzyni Rusta, która zarządza szczegółami wykonywania kodu asynchronicznego.
Funkcja `main` programu może _zainicjalizować_ środowisko wykonawcze, ale nie jest środowiskiem wykonawczym
_sama w sobie_. (Zobaczymy więcej o tym, dlaczego tak jest, za chwilę.) Każdy program Rusta,
który wykonuje kod async, ma co najmniej jedno miejsce, w którym konfiguruje
środowisko wykonawcze, które wykonuje futures.

Większość języków, które obsługują async, dołącza środowisko wykonawcze, ale Rust nie. Zamiast tego
istnieje wiele różnych środowisk wykonawczych async, z których każde dokonuje różnych
kompromisów odpowiednich dla przypadku użycia, na który jest ukierunkowane. Na przykład serwer internetowy o wysokiej przepustowości
z wieloma rdzeniami CPU i dużą ilością RAM ma bardzo różne
potrzeby od mikrokontrolera z jednym rdzeniem, małą ilością RAM i bez
możliwości alokacji sterty. Skrzynie, które dostarczają te środowiska wykonawcze, często również
dostarczają asynchroniczne wersje wspólnej funkcjonalności, takiej jak I/O plików lub sieci.

Tutaj i w pozostałej części tego rozdziału użyjemy funkcji `block_on`
ze skrzyni `trpl`, która przyjmuje future jako argument i blokuje
bieżący wątek, dopóki to future nie zakończy działania. Za kulisami
wywołanie `block_on` konfiguruje środowisko wykonawcze używające skrzyni `tokio`, które jest używane do uruchomienia
przekazanego future (zachowanie `block_on` skrzyni `trpl` jest podobne do
funkcji `block_on` innych skrzyń środowisk wykonawczych). Gdy future się zakończy,
`block_on` zwraca wartość, którą future wytworzyło.

Moglibyśmy przekazać future zwrócone przez `page_title` bezpośrednio do `block_on` i,
gdy się zakończy, moglibyśmy dopasować wynikowe `Option<String>`, jak próbowaliśmy
zrobić w Listingu 17-3. Jednak dla większości przykładów w rozdziale (i
większości kodu async w prawdziwym świecie) będziemy robić więcej niż tylko jedno wywołanie funkcji async,
więc zamiast tego przekażemy blok `async` i jawnie oczekamy na
wynik wywołania `page_title`, jak w Listingu 17-4.

<Listing number="17-4" caption="Oczekiwanie na blok async z `trpl::block_on`" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook test does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-04/src/main.rs:run}}
```

</Listing>

Gdy uruchomimy ten kod, otrzymamy zachowanie, którego początkowo oczekiwaliśmy:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-04
cargo build # skip all the build noise
cargo run -- "https://www.rust-lang.org"
# copy the output here
-->

```console
$ cargo run -- "https://www.rust-lang.org"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/async_await 'https://www.rust-lang.org'`
The title for https://www.rust-lang.org was
            Rust Programming Language
```

Uff—w końcu mamy działający kod async! Ale zanim dodamy kod do
wyścigu dwóch stron ze sobą, zwróćmy na chwilę uwagę na to, jak
działają futures.

Każdy _punkt await_—to znaczy każde miejsce, w którym kod używa słowa kluczowego `await`—
reprezentuje miejsce, w którym kontrola jest przekazywana z powrotem do środowiska wykonawczego. Aby to
zadziałało, Rust musi śledzić stan zaangażowany w blok async, aby
środowisko wykonawcze mogło rozpocząć inną pracę, a następnie wrócić, gdy będzie
gotowe, aby spróbować ponownie posunąć pierwszy. To jest niewidoczna maszyna stanów,
jakbyś napisał enum w ten sposób, aby zapisać bieżący stan w każdym punkcie await:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-state-machine/src/lib.rs:enum}}
```

Pisanie kodu do przejścia między każdym stanem ręcznie byłoby żmudne i
podatne na błędy, szczególnie gdy musisz dodać więcej funkcjonalności i
więcej stanów do kodu później. Na szczęście kompilator Rusta tworzy i
zarządza strukturami danych maszyny stanów dla kodu async automatycznie.
Normalne zasady pożyczania i własności wokół struktur danych nadal obowiązują,
i na szczęście kompilator również obsługuje ich sprawdzanie za nas i dostarcza
użytecznych komunikatów o błędach. Przejdziemy przez kilka z nich później w rozdziale.

Ostatecznie coś musi wykonać tę maszynę stanów, a tym czymś jest
środowisko wykonawcze. (Dlatego możesz natknąć się na wzmianki o _executorach_, gdy
patrzysz na środowiska wykonawcze: executor to część środowiska wykonawczego odpowiedzialna za
wykonywanie kodu async.)

Teraz możesz zobaczyć, dlaczego kompilator powstrzymał nas przed uczynieniem `main` samej funkcją async
w Listingu 17-3. Gdyby `main` była funkcją async, coś innego
musiałoby zarządzać maszyną stanów dla dowolnego future, które `main` zwróciło, ale
`main` jest punktem startowym programu! Zamiast tego wywołaliśmy
funkcję `trpl::block_on` w `main`, aby skonfigurować środowisko wykonawcze i uruchomić future
zwrócone przez blok `async`, dopóki się nie zakończy.

> Uwaga: Niektóre środowiska wykonawcze dostarczają makra, dzięki którym _możesz_ napisać async `main`
> funkcję. Te makra przepisują `async fn main() { ... }` na normalną `fn
> main`, która robi to samo, co zrobiliśmy ręcznie w Listingu 17-4: wywołuje
> funkcję, która uruchamia future do zakończenia w sposób, w jaki robi to `trpl::block_on`.

Teraz połączmy te elementy i zobaczmy, jak możemy pisać kod współbieżny.

<!-- Old headings. Do not remove or links may break. -->

<a id="racing-our-two-urls-against-each-other"></a>

### Wyścig dwóch URL-i ze sobą współbieżnie

W Listingu 17-5 wywołujemy `page_title` z dwoma różnymi URL-ami przekazanymi z
wiersza poleceń i ścigamy je, wybierając to future, które zakończy się pierwsze.

<Listing number="17-5" caption="Wywołanie `page_title` dla dwóch URL-i, aby zobaczyć, który zwróci pierwszy" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-05/src/main.rs:all}}
```

</Listing>

Zaczynamy od wywołania `page_title` dla każdego z URL-i dostarczonych przez użytkownika. Zapisujemy
wynikowe futures jako `title_fut_1` i `title_fut_2`. Pamiętaj, że te jeszcze nic
nie robią, ponieważ futures są leniwe i jeszcze na nie nie czekaliśmy. Następnie
przekazujemy futures do `trpl::select`, która zwraca wartość wskazującą, które
z przekazanych do niej futures zakończy się pierwsze.

> Uwaga: Pod maską `trpl::select` jest zbudowane na bardziej ogólnej funkcji `select`
> zdefiniowanej w skrzyni `futures`. Funkcja `select` skrzyni `futures`
> może robić wiele rzeczy, których funkcja `trpl::select` nie może, ale
> ma również pewną dodatkową złożoność, którą możemy teraz pominąć.

Każde future może legalnie "wygrać", więc nie ma sensu zwracać
`Result`. Zamiast tego `trpl::select` zwraca typ, którego wcześniej nie widzieliśmy,
`trpl::Either`. Typ `Either` jest nieco podobny do `Result` w tym, że
ma dwa przypadki. W przeciwieństwie do `Result`, nie ma jednak pojęcia sukcesu lub
porażki wbudowanego w `Either`. Zamiast tego używa `Left` i `Right`, aby wskazać
"jedno lub drugie":

```rust
enum Either<A, B> {
    Left(A),
    Right(B),
}
```

Funkcja `select` zwraca `Left` z wyjściem tego future, jeśli pierwszy
argument wygra, i `Right` z wyjściem drugiego argumentu future, jeśli _to_
wygra. To pasuje do kolejności, w jakiej argumenty pojawiają się podczas wywoływania
funkcji: pierwszy argument jest po lewej stronie drugiego argumentu.

Aktualizujemy również `page_title`, aby zwracał ten sam URL przekazany. W ten sposób, jeśli
strona, która zwraca pierwsza, nie ma `<title>`, który możemy rozwiązać, nadal możemy
wydrukować znaczący komunikat. Mając te informacje dostępne, kończymy,
aktualizując nasze wyjście `println!`, aby wskazać zarówno, który URL zakończył się pierwszy, jak i
jaki, jeśli w ogóle, jest `<title>` dla strony internetowej pod tym URL-em.

Zbudowałeś teraz mały działający web scraper! Wybierz kilka URL-i i uruchom
narzędzie wiersza poleceń. Możesz odkryć, że niektóre strony są konsekwentnie szybsze
niż inne, podczas gdy w innych przypadkach szybsza strona różni się od uruchomienia do uruchomienia. Co
ważniejsze, nauczyłeś się podstaw pracy z futures, więc teraz możemy
zagłębić się w to, co możemy zrobić z async.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
[iterators-lazy]: ch13-02-iterators.html
[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[cli-args]: ch12-01-accepting-command-line-arguments.html

<!-- TODO: map source link version to version of Rust? -->

[crate-source]: https://github.com/rust-lang/book/tree/main/packages/trpl
[futures-crate]: https://crates.io/crates/futures
[tokio]: https://tokio.rs
