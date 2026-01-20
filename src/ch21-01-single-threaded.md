## Budowanie Jednowątkowego Serwera WWW

Zaczniemy od uruchomienia jednowątkowego serwera WWW. Zanim zaczniemy,
przyjrzyjmy się krótkiemu przeglądowi protokołów używanych przy budowaniu
serwerów WWW. Szczegóły tych protokołów wykraczają poza zakres tej książki, ale
krótki przegląd dostarczy ci potrzebnych informacji.

Dwa główne protokoły używane w serwerach WWW to _Hypertext Transfer
Protocol_ _(HTTP)_ oraz _Transmission Control Protocol_ _(TCP)_. Oba protokoły
są protokołami typu _żądanie-odpowiedź_, co oznacza, że _klient_ inicjuje
żądania, a _serwer_ nasłuchuje żądań i dostarcza odpowiedź klientowi.
Zawartość tych żądań i odpowiedzi jest definiowana przez protokoły.

TCP jest protokołem niższego poziomu, który opisuje szczegóły dotyczące tego,
jak informacja przechodzi z jednego serwera na drugi, ale nie określa, czym ta
informacja jest. HTTP buduje na TCP, definiując zawartość żądań i odpowiedzi.
Technicznie możliwe jest używanie HTTP z innymi protokołami, ale w ogromnej
większości przypadków HTTP wysyła swoje dane przez TCP. Będziemy pracować z
surowymi bajtami żądań i odpowiedzi TCP oraz HTTP.

### Nasłuchiwanie Połączenia TCP

Nasz serwer WWW musi nasłuchiwać połączenia TCP, więc to jest pierwsza część,
nad którą będziemy pracować. Biblioteka standardowa oferuje moduł `std::net`,
który pozwala nam to zrobić. Stwórzmy nowy projekt w zwykły sposób:

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

Teraz wprowadź kod z Listingu 21-1 w _src/main.rs_, aby zacząć. Ten kod będzie
nasłuchiwał pod lokalnym adresem `127.0.0.1:7878` przychodzących strumieni TCP.
Gdy otrzyma przychodzący strumień, wypisze `Connection established!`.

<Listing number="21-1" file-name="src/main.rs" caption="Nasłuchiwanie przychodzących strumieni i wypisywanie komunikatu, gdy otrzymamy strumień">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

Używając `TcpListener`, możemy nasłuchiwać połączeń TCP pod adresem
`127.0.0.1:7878`. W adresie, sekcja przed dwukropkiem to adres IP
reprezentujący twój komputer (jest taki sam na każdym komputerze i nie
reprezentuje konkretnie komputera autorów), a `7878` to port. Wybraliśmy ten
port z dwóch powodów: HTTP normalnie nie jest akceptowany na tym porcie, więc
nasz serwer raczej nie będzie kolidował z żadnym innym serwerem WWW, który
możesz mieć uruchomiony na swojej maszynie, oraz 7878 to _rust_ wpisany na
telefonie.

Funkcja `bind` w tym scenariuszu działa jak funkcja `new` w tym sensie, że
zwróci nową instancję `TcpListener`. Funkcja nazywa się `bind`, ponieważ w
sieciach łączenie się z portem w celu nasłuchiwania jest znane jako "wiązanie
z portem" (binding to a port).

Funkcja `bind` zwraca `Result<T, E>`, co wskazuje, że wiązanie może się nie
udać, na przykład jeśli uruchomilibyśmy dwie instancje naszego programu i mieli
dwa programy nasłuchujące na tym samym porcie. Ponieważ piszemy podstawowy
serwer tylko w celach edukacyjnych, nie będziemy się martwić obsługą tego typu
błędów; zamiast tego używamy `unwrap`, aby zatrzymać program, jeśli wystąpią
błędy.

Metoda `incoming` na `TcpListener` zwraca iterator, który daje nam sekwencję
strumieni (dokładniej, strumieni typu `TcpStream`). Pojedynczy _strumień_
reprezentuje otwarte połączenie między klientem a serwerem. _Połączenie_ to
nazwa dla pełnego procesu żądania i odpowiedzi, w którym klient łączy się z
serwerem, serwer generuje odpowiedź, a serwer zamyka połączenie. W związku z
tym będziemy czytać z `TcpStream`, aby zobaczyć, co klient wysłał, a następnie
zapiszemy naszą odpowiedź do strumienia, aby wysłać dane z powrotem do klienta.
Ogólnie rzecz biorąc, ta pętla `for` będzie przetwarzać każde połączenie po
kolei i wygeneruje dla nas serię strumieni do obsłużenia.

Na razie nasza obsługa strumienia polega na wywołaniu `unwrap`, aby zakończyć
nasz program, jeśli strumień ma jakieś błędy; jeśli nie ma żadnych błędów,
program wypisuje komunikat. Dodamy więcej funkcjonalności dla przypadku sukcesu
w następnym listingu. Powodem, dla którego możemy otrzymywać błędy z metody
`incoming`, gdy klient łączy się z serwerem, jest to, że tak naprawdę nie
iterujemy po połączeniach. Zamiast tego iterujemy po _próbach połączenia_.
Połączenie może się nie udać z wielu powodów, wiele z nich specyficznych dla
systemu operacyjnego. Na przykład wiele systemów operacyjnych ma limit liczby
jednoczesnych otwartych połączeń, które mogą obsługiwać; nowe próby połączenia
powyżej tej liczby będą generować błąd, dopóki niektóre z otwartych połączeń
nie zostaną zamknięte.

Spróbujmy uruchomić ten kod! Wywołaj `cargo run` w terminalu, a następnie
załaduj _127.0.0.1:7878_ w przeglądarce internetowej. Przeglądarka powinna
pokazać komunikat błędu taki jak "Connection reset", ponieważ serwer obecnie
nie wysyła żadnych danych. Ale gdy spojrzysz na swój terminal, powinieneś
zobaczyć kilka komunikatów, które zostały wypisane, gdy przeglądarka połączyła
się z serwerem!

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Czasami zobaczysz wiele komunikatów wypisanych dla jednego żądania
przeglądarki; powodem może być to, że przeglądarka wykonuje żądanie strony,
a także żądanie innych zasobów, takich jak ikona _favicon.ico_, która pojawia
się w zakładce przeglądarki.

Może być też tak, że przeglądarka próbuje połączyć się z serwerem wiele razy,
ponieważ serwer nie odpowiada żadnymi danymi. Gdy `stream` wychodzi poza zakres
i jest usuwany na końcu pętli, połączenie jest zamykane jako część implementacji
`drop`. Przeglądarki czasami radzą sobie z zamkniętymi połączeniami, ponawiając
próbę, ponieważ problem może być tymczasowy.

Przeglądarki czasami również otwierają wiele połączeń z serwerem bez wysyłania
żadnych żądań, tak aby jeśli *faktycznie* później wyślą żądania, te żądania
mogły się wydarzyć szybciej. Gdy to się dzieje, nasz serwer zobaczy każde
połączenie, niezależnie od tego, czy są jakieś żądania przez to połączenie.
Wiele wersji przeglądarek opartych na Chrome robi to, na przykład; możesz
wyłączyć tę optymalizację, używając trybu prywatnego lub innej przeglądarki.

Ważnym czynnikiem jest to, że pomyślnie uzyskaliśmy uchwyt do połączenia TCP!

Pamiętaj, aby zatrzymać program, naciskając <kbd>ctrl</kbd>-<kbd>C</kbd>, gdy
skończysz uruchamiać konkretną wersję kodu. Następnie uruchom ponownie program,
wywołując polecenie `cargo run` po dokonaniu każdego zestawu zmian w kodzie,
aby upewnić się, że uruchamiasz najnowszy kod.

### Odczytywanie Żądania

Zaimplementujmy funkcjonalność odczytywania żądania z przeglądarki! Aby
rozdzielić zagadnienia najpierw uzyskania połączenia, a następnie podjęcia
jakiejś akcji z połączeniem, rozpoczniemy nową funkcję do przetwarzania
połączeń. W tej nowej funkcji `handle_connection` odczytamy dane ze strumienia
TCP i wypiszemy je, abyśmy mogli zobaczyć dane wysyłane z przeglądarki. Zmień
kod, aby wyglądał jak Listing 21-2.

<Listing number="21-2" file-name="src/main.rs" caption="Odczytywanie z `TcpStream` i wypisywanie danych">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

Wprowadzamy `std::io::BufReader` i `std::io::prelude` do zakresu, aby uzyskać
dostęp do cech i typów, które pozwalają nam czytać ze strumienia i pisać do
niego. W pętli `for` w funkcji `main`, zamiast wypisywać komunikat mówiący, że
nawiązaliśmy połączenie, teraz wywołujemy nową funkcję `handle_connection` i
przekazujemy do niej `stream`.

W funkcji `handle_connection` tworzymy nową instancję `BufReader`, która
opakowuje referencję do `stream`. `BufReader` dodaje buforowanie, zarządzając
wywołaniami metod cechy `std::io::Read` za nas.

Tworzymy zmienną o nazwie `http_request`, aby zebrać linie żądania, które
przeglądarka wysyła do naszego serwera. Wskazujemy, że chcemy zebrać te linie
w wektorze, dodając adnotację typu `Vec<_>`.

`BufReader` implementuje cechę `std::io::BufRead`, która dostarcza metodę
`lines`. Metoda `lines` zwraca iterator `Result<String, std::io::Error>`,
dzieląc strumień danych za każdym razem, gdy widzi bajt nowej linii. Aby
uzyskać każdy `String`, wykonujemy `map` i `unwrap` na każdym `Result`.
`Result` może być błędem, jeśli dane nie są prawidłowym UTF-8 lub jeśli
wystąpił problem z odczytem ze strumienia. Ponownie, program produkcyjny
powinien obsługiwać te błędy bardziej elegancko, ale wybieramy zatrzymanie
programu w przypadku błędu dla uproszczenia.

Przeglądarka sygnalizuje koniec żądania HTTP, wysyłając dwa znaki nowej linii
pod rząd, więc aby uzyskać jedno żądanie ze strumienia, pobieramy linie, dopóki
nie otrzymamy linii, która jest pustym ciągiem. Po zebraniu linii do wektora
wypisujemy je, używając ładnego formatowania debugowania, abyśmy mogli przyjrzeć
się instrukcjom, które przeglądarka internetowa wysyła do naszego serwera.

Wypróbujmy ten kod! Uruchom program i wykonaj żądanie w przeglądarce
internetowej ponownie. Zauważ, że nadal otrzymamy stronę błędu w przeglądarce,
ale wyjście naszego programu w terminalu będzie teraz wyglądać podobnie do tego:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

W zależności od twojej przeglądarki możesz otrzymać nieco inne wyjście. Teraz,
gdy wypisujemy dane żądania, możemy zobaczyć, dlaczego otrzymujemy wiele
połączeń z jednego żądania przeglądarki, patrząc na ścieżkę po `GET` w
pierwszej linii żądania. Jeśli powtarzające się połączenia wszystkie żądają
_/_, wiemy, że przeglądarka próbuje pobrać _/_ wielokrotnie, ponieważ nie
otrzymuje odpowiedzi z naszego programu.

Rozłóżmy te dane żądania na czynniki, aby zrozumieć, o co przeglądarka prosi
nasz program.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### Bliższe Przyjrzenie się Żądaniu HTTP

HTTP jest protokołem tekstowym, a żądanie ma następujący format:

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

Pierwsza linia to _linia żądania_, która zawiera informacje o tym, o co prosi
klient. Pierwsza część linii żądania wskazuje używaną metodę, taką jak `GET`
lub `POST`, która opisuje, jak klient wykonuje to żądanie. Nasz klient użył
żądania `GET`, co oznacza, że prosi o informacje.

Następna część linii żądania to _/_, która wskazuje _uniform resource
identifier_ _(URI)_, o który prosi klient: URI jest prawie, ale nie całkiem,
tym samym co _uniform resource locator_ _(URL)_. Różnica między URI a URL nie
jest ważna dla naszych celów w tym rozdziale, ale specyfikacja HTTP używa
terminu _URI_, więc możemy po prostu mentalnie podstawić _URL_ za _URI_ tutaj.

Ostatnia część to wersja HTTP używana przez klienta, a następnie linia żądania
kończy się sekwencją CRLF. (_CRLF_ oznacza _carriage return_ i _line feed_,
które są terminami z czasów maszyn do pisania!) Sekwencja CRLF może być również
zapisana jako `\r\n`, gdzie `\r` to carriage return, a `\n` to line feed.
_Sekwencja CRLF_ oddziela linię żądania od reszty danych żądania. Zauważ, że
gdy CRLF jest wypisywany, widzimy początek nowej linii zamiast `\r\n`.

Patrząc na dane linii żądania, które otrzymaliśmy z uruchomienia naszego
programu do tej pory, widzimy, że `GET` to metoda, _/_ to URI żądania, a
`HTTP/1.1` to wersja.

Po linii żądania pozostałe linie zaczynające się od `Host:` to nagłówki.
Żądania `GET` nie mają ciała.

Spróbuj wykonać żądanie z innej przeglądarki lub poprosić o inny adres, taki
jak _127.0.0.1:7878/test_, aby zobaczyć, jak zmieniają się dane żądania.

Teraz, gdy wiemy, o co przeglądarka prosi, wyślijmy z powrotem jakieś dane!

### Pisanie Odpowiedzi

Zamierzamy zaimplementować wysyłanie danych w odpowiedzi na żądanie klienta.
Odpowiedzi mają następujący format:

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

Pierwsza linia to _linia statusu_, która zawiera wersję HTTP używaną w
odpowiedzi, numeryczny kod statusu, który podsumowuje wynik żądania, oraz frazę
przyczyny, która dostarcza tekstowy opis kodu statusu. Po sekwencji CRLF są
wszelkie nagłówki, kolejna sekwencja CRLF i ciało odpowiedzi.

Oto przykładowa odpowiedź, która używa wersji HTTP 1.1 i ma kod statusu 200,
frazę przyczyny OK, brak nagłówków i brak ciała:

```text
HTTP/1.1 200 OK\r\n\r\n
```

Kod statusu 200 to standardowa odpowiedź sukcesu. Tekst to maleńka udana
odpowiedź HTTP. Zapiszmy to do strumienia jako naszą odpowiedź na udane
żądanie! Z funkcji `handle_connection` usuń `println!`, który wypisywał dane
żądania i zastąp go kodem z Listingu 21-3.

<Listing number="21-3" file-name="src/main.rs" caption="Zapisywanie maleńkiej udanej odpowiedzi HTTP do strumienia">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

Pierwsza nowa linia definiuje zmienną `response`, która przechowuje dane
komunikatu sukcesu. Następnie wywołujemy `as_bytes` na naszym `response`, aby
przekonwertować dane ciągu na bajty. Metoda `write_all` na `stream` przyjmuje
`&[u8]` i wysyła te bajty bezpośrednio przez połączenie. Ponieważ operacja
`write_all` może się nie udać, używamy `unwrap` na każdym wyniku błędu jak
poprzednio. Ponownie, w prawdziwej aplikacji dodałbyś tutaj obsługę błędów.

Z tymi zmianami uruchommy nasz kod i wykonajmy żądanie. Nie wypisujemy już
żadnych danych do terminala, więc nie zobaczymy żadnego wyjścia poza wyjściem
z Cargo. Gdy załadujesz _127.0.0.1:7878_ w przeglądarce internetowej, powinieneś
otrzymać pustą stronę zamiast błędu. Właśnie ręcznie zakodowałeś odbieranie
żądania HTTP i wysyłanie odpowiedzi!

### Zwracanie Prawdziwego HTML

Zaimplementujmy funkcjonalność zwracania czegoś więcej niż pusta strona. Utwórz
nowy plik _hello.html_ w katalogu głównym twojego projektu, nie w katalogu
_src_. Możesz wprowadzić dowolny HTML, jaki chcesz; Listing 21-4 pokazuje jedną
możliwość.

<Listing number="21-4" file-name="hello.html" caption="Przykładowy plik HTML do zwrócenia w odpowiedzi">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

To jest minimalny dokument HTML5 z nagłówkiem i pewnym tekstem. Aby zwrócić to
z serwera, gdy żądanie zostanie odebrane, zmodyfikujemy `handle_connection` jak
pokazano w Listingu 21-5, aby odczytać plik HTML, dodać go do odpowiedzi jako
ciało i wysłać.

<Listing number="21-5" file-name="src/main.rs" caption="Wysyłanie zawartości *hello.html* jako ciała odpowiedzi">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

Dodaliśmy `fs` do instrukcji `use`, aby wprowadzić moduł systemu plików
biblioteki standardowej do zakresu. Kod do odczytywania zawartości pliku do
ciągu powinien wyglądać znajomo; używaliśmy go, gdy czytaliśmy zawartość pliku
dla naszego projektu I/O w Listingu 12-4.

Następnie używamy `format!`, aby dodać zawartość pliku jako ciało odpowiedzi
sukcesu. Aby zapewnić prawidłową odpowiedź HTTP, dodajemy nagłówek
`Content-Length`, który jest ustawiony na rozmiar ciała naszej odpowiedzi — w
tym przypadku rozmiar `hello.html`.

Uruchom ten kod za pomocą `cargo run` i załaduj _127.0.0.1:7878_ w swojej
przeglądarce; powinieneś zobaczyć swój HTML wyrenderowany!

Obecnie ignorujemy dane żądania w `http_request` i po prostu wysyłamy z
powrotem zawartość pliku HTML bezwarunkowo. Oznacza to, że jeśli spróbujesz
zażądać _127.0.0.1:7878/something-else_ w swojej przeglądarce, nadal otrzymasz
tę samą odpowiedź HTML. W tej chwili nasz serwer jest bardzo ograniczony i nie
robi tego, co robią większość serwerów WWW. Chcemy dostosować nasze odpowiedzi
w zależności od żądania i wysyłać z powrotem plik HTML tylko dla dobrze
sformułowanego żądania do _/_.

### Walidacja Żądania i Selektywne Odpowiadanie

W tej chwili nasz serwer WWW zwróci HTML w pliku bez względu na to, o co
poprosił klient. Dodajmy funkcjonalność sprawdzania, czy przeglądarka żąda _/_
przed zwróceniem pliku HTML i zwracania błędu, jeśli przeglądarka żąda czegoś
innego. W tym celu musimy zmodyfikować `handle_connection`, jak pokazano w
Listingu 21-6. Ten nowy kod sprawdza zawartość otrzymanego żądania względem
tego, jak wygląda żądanie dla _/_ i dodaje bloki `if` i `else`, aby traktować
żądania inaczej.

<Listing number="21-6" file-name="src/main.rs" caption="Obsługa żądań do */* inaczej niż innych żądań">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

Będziemy patrzeć tylko na pierwszą linię żądania HTTP, więc zamiast czytać
całe żądanie do wektora, wywołujemy `next`, aby uzyskać pierwszy element z
iteratora. Pierwszy `unwrap` zajmuje się `Option` i zatrzymuje program, jeśli
iterator nie ma elementów. Drugi `unwrap` obsługuje `Result` i ma taki sam
efekt jak `unwrap`, który był w `map` dodanym w Listingu 21-2.

Następnie sprawdzamy `request_line`, aby zobaczyć, czy równa się linii żądania
żądania GET do ścieżki _/_. Jeśli tak, blok `if` zwraca zawartość naszego pliku
HTML.

Jeśli `request_line` _nie_ równa się żądaniu GET do ścieżki _/_, oznacza to, że
otrzymaliśmy jakieś inne żądanie. Za chwilę dodamy kod do bloku `else`, aby
odpowiedzieć na wszystkie inne żądania.

Uruchom ten kod teraz i zażądaj _127.0.0.1:7878_; powinieneś otrzymać HTML w
_hello.html_. Jeśli wykonasz jakiekolwiek inne żądanie, takie jak
_127.0.0.1:7878/something-else_, otrzymasz błąd połączenia taki jak te, które
widziałeś podczas uruchamiania kodu w Listingu 21-1 i Listingu 21-2.

Teraz dodajmy kod z Listingu 21-7 do bloku `else`, aby zwrócić odpowiedź z
kodem statusu 404, który sygnalizuje, że zawartość dla żądania nie została
znaleziona. Zwrócimy również trochę HTML dla strony do wyrenderowania w
przeglądarce wskazującej odpowiedź użytkownikowi końcowemu.

<Listing number="21-7" file-name="src/main.rs" caption="Odpowiadanie kodem statusu 404 i stroną błędu, jeśli zażądano czegokolwiek innego niż */*">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

Tutaj nasza odpowiedź ma linię statusu z kodem statusu 404 i frazą przyczyny
`NOT FOUND`. Ciało odpowiedzi będzie HTML w pliku _404.html_. Będziesz musiał
utworzyć plik _404.html_ obok _hello.html_ dla strony błędu; ponownie, możesz
użyć dowolnego HTML, jaki chcesz, lub użyć przykładowego HTML z Listingu 21-8.

<Listing number="21-8" file-name="404.html" caption="Przykładowa zawartość strony do wysłania z powrotem z każdą odpowiedzią 404">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

Z tymi zmianami uruchom swój serwer ponownie. Żądanie _127.0.0.1:7878_ powinno
zwrócić zawartość _hello.html_, a każde inne żądanie, takie jak
_127.0.0.1:7878/foo_, powinno zwrócić HTML błędu z _404.html_.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### Refaktoryzacja

W tej chwili bloki `if` i `else` mają dużo powtórzeń: oba czytają pliki i
zapisują zawartość plików do strumienia. Jedyne różnice to linia statusu i nazwa
pliku. Uczyńmy kod bardziej zwięzłym, wyciągając te różnice do oddzielnych
linii `if` i `else`, które przypiszą wartości linii statusu i nazwy pliku do
zmiennych; możemy następnie użyć tych zmiennych bezwarunkowo w kodzie do
odczytania pliku i zapisania odpowiedzi. Listing 21-9 pokazuje wynikowy kod po
zastąpieniu dużych bloków `if` i `else`.

<Listing number="21-9" file-name="src/main.rs" caption="Refaktoryzacja bloków `if` i `else`, aby zawierały tylko kod, który różni się między dwoma przypadkami">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

Teraz bloki `if` i `else` zwracają tylko odpowiednie wartości dla linii statusu
i nazwy pliku w krotce; następnie używamy destrukturyzacji, aby przypisać te
dwie wartości do `status_line` i `filename`, używając wzorca w instrukcji `let`,
jak omówiono w Rozdziale 19.

Wcześniej zduplikowany kod jest teraz poza blokami `if` i `else` i używa
zmiennych `status_line` i `filename`. To ułatwia zobaczenie różnicy między
dwoma przypadkami i oznacza, że mamy tylko jedno miejsce do aktualizacji kodu,
jeśli chcemy zmienić sposób działania odczytu pliku i zapisywania odpowiedzi.
Zachowanie kodu w Listingu 21-9 będzie takie samo jak w Listingu 21-7.

Wspaniale! Mamy teraz prosty serwer WWW w około 40 liniach kodu Rust, który
odpowiada na jedno żądanie stroną z zawartością i odpowiada na wszystkie inne
żądania odpowiedzią 404.

Obecnie nasz serwer działa w jednym wątku, co oznacza, że może obsługiwać tylko
jedno żądanie na raz. Przyjrzyjmy się, jak może to być problemem, symulując
kilka wolnych żądań. Następnie naprawimy to, aby nasz serwer mógł obsługiwać
wiele żądań jednocześnie.
