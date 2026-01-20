## Hello, World!

Teraz, gdy zainstalowałeś Rusta, czas napisać Twój pierwszy program w Rust.
Tradycyjnie, ucząc się nowego języka, pisze się mały program, który
wypisuje tekst `Hello, world!` na ekran, więc zrobimy to samo tutaj!

> Uwaga: Ta książka zakłada podstawową znajomość wiersza poleceń. Rust nie
> stawia specyficznych wymagań dotyczących edycji, narzędzi lub miejsca, gdzie znajduje się Twój kod, więc
> jeśli wolisz używać IDE zamiast wiersza poleceń, śmiało użyj swojego
> ulubionego IDE. Wiele IDE ma teraz pewien stopień wsparcia dla Rusta; sprawdź
> dokumentację IDE po szczegóły. Zespół Rusta skupia się na umożliwieniu świetnego
> wsparcia IDE przez `rust-analyzer`. Zobacz [Dodatek D][devtools]<!-- ignore -->
> po więcej szczegółów.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### Konfiguracja katalogu projektu

Zaczniesz od stworzenia katalogu do przechowywania kodu Rusta. Dla Rusta nie ma
znaczenia, gdzie znajduje się Twój kod, ale dla ćwiczeń i projektów w tej książce
sugerujemy stworzenie katalogu _projects_ w Twoim katalogu domowym i trzymanie wszystkich
projektów tam.

Otwórz terminal i wprowadź następujące komendy, aby stworzyć katalog _projects_
i katalog dla projektu "Hello, world!" w katalogu _projects_.

Dla Linux, macOS i PowerShell na Windows wprowadź to:

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

Dla Windows CMD wprowadź to:

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### Podstawy programu Rust

Następnie stwórz nowy plik źródłowy i nazwij go _main.rs_. Pliki Rusta zawsze kończą się
rozszerzeniem _.rs_. Jeśli używasz więcej niż jednego słowa w nazwie pliku,
konwencją jest użycie podkreślenia do ich rozdzielenia. Na przykład użyj
_hello_world.rs_ zamiast _helloworld.rs_.

Teraz otwórz plik _main.rs_, który właśnie stworzyłeś i wprowadź kod z Listingu 1-1.

<Listing number="1-1" file-name="main.rs" caption="Program, który wypisuje `Hello, world!`">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

Zapisz plik i wróć do okna terminala w
katalogu _~/projects/hello_world_. Na Linux lub macOS wprowadź następujące
komendy, aby skompilować i uruchomić plik:

```console
$ rustc main.rs
$ ./main
Hello, world!
```

Na Windows wprowadź komendę `.\main` zamiast `./main`:

```powershell
> rustc main.rs
> .\main
Hello, world!
```

Niezależnie od systemu operacyjnego, łańcuch znaków `Hello, world!` powinien wypisać się do
terminala. Jeśli nie widzisz tego wyniku, wróć do
części ["Rozwiązywanie problemów"][troubleshooting]<!-- ignore --> sekcji Instalacja
po sposoby uzyskania pomocy.

Jeśli `Hello, world!` się wypisało, gratulacje! Oficjalnie napisałeś program w
Rust. To czyni Cię programistą Rusta—witaj!

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### Anatomia programu Rust

Przejrzyjmy ten program "Hello, world!" szczegółowo. Oto pierwszy element
układanki:

```rust
fn main() {

}
```

Te linie definiują funkcję o nazwie `main`. Funkcja `main` jest specjalna: Jest
zawsze pierwszym kodem, który uruchamia się w każdym wykonywalnym programie Rust. Tutaj
pierwsza linia deklaruje funkcję o nazwie `main`, która nie ma parametrów i nic nie
zwraca. Gdyby były parametry, znalazłyby się wewnątrz nawiasów (`()`).

Ciało funkcji jest opakowane w `{}`. Rust wymaga nawiasów klamrowych wokół wszystkich
ciał funkcji. Dobrym stylem jest umieszczenie otwierającego nawiasu klamrowego w tej samej
linii co deklaracja funkcji, dodając jedną spację pomiędzy.

> Uwaga: Jeśli chcesz trzymać się standardowego stylu w projektach Rusta, możesz
> użyć automatycznego narzędzia formatującego o nazwie `rustfmt`, aby sformatować kod w
> określonym stylu (więcej o `rustfmt` w
> [Dodatku D][devtools]<!-- ignore -->). Zespół Rusta dołączył to narzędzie
> do standardowej dystrybucji Rusta, tak jak `rustc`, więc powinno być już
> zainstalowane na Twoim komputerze!

Ciało funkcji `main` zawiera następujący kod:

```rust
println!("Hello, world!");
```

Ta linia wykonuje całą pracę w tym małym programie: Wypisuje tekst na
ekran. Jest trzy ważne szczegóły do zauważenia tutaj.

Po pierwsze, `println!` wywołuje macro Rusta. Gdyby wywołało funkcję zamiast tego,
byłoby wprowadzone jako `println` (bez `!`). Makra Rusta są sposobem na pisanie
kodu, który generuje kod, aby rozszerzyć składnię Rusta, i omówimy je bardziej
szczegółowo w [Rozdziale 20][ch20-macros]<!-- ignore -->. Na razie musisz tylko
wiedzieć, że użycie `!` oznacza, że wywołujesz macro zamiast normalnej
funkcji i że makra nie zawsze przestrzegają tych samych zasad co funkcje.

Po drugie, widzisz łańcuch znaków `"Hello, world!"`. Przekazujemy ten łańcuch jako argument
do `println!`, a łańcuch jest wypisywany na ekran.

Po trzecie, kończymy linię średnikiem (`;`), który wskazuje, że to
wyrażenie się skończyło, a następne jest gotowe do rozpoczęcia. Większość linii kodu Rusta
kończy się średnikiem.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### Kompilacja i wykonanie

Właśnie uruchomiłeś nowo stworzony program, więc zbadajmy każdy krok w tym
procesie.

Przed uruchomieniem programu Rust musisz go skompilować używając kompilatora Rusta przez
wprowadzenie komendy `rustc` i przekazanie jej nazwy pliku źródłowego, tak
jak to:

```console
$ rustc main.rs
```

Jeśli masz doświadczenie z C lub C++, zauważysz, że to jest podobne do `gcc`
lub `clang`. Po pomyślnej kompilacji Rust wyprowadza binarny plik wykonywalny.

Na Linux, macOS i PowerShell na Windows możesz zobaczyć plik wykonywalny przez
wprowadzenie komendy `ls` w powłoce:

```console
$ ls
main  main.rs
```

Na Linux i macOS zobaczysz dwa pliki. Z PowerShell na Windows zobaczysz
te same trzy pliki, które zobaczyłbyś używając CMD. Z CMD na Windows
wprowadziłbyś następujące:

```cmd
> dir /B %= opcja /B mówi, aby pokazać tylko nazwy plików =%
main.exe
main.pdb
main.rs
```

To pokazuje plik kodu źródłowego z rozszerzeniem _.rs_, plik wykonywalny
(_main.exe_ na Windows, ale _main_ na wszystkich innych platformach), i, używając
Windows, plik zawierający informacje debugowania z rozszerzeniem _.pdb_.
Stąd uruchamiasz plik _main_ lub _main.exe_, tak jak to:

```console
$ ./main # lub .\main na Windows
```

Jeśli Twój _main.rs_ jest Twoim programem "Hello, world!", ta linia wypisuje `Hello,
world!` do Twojego terminala.

Jeśli jesteś bardziej zaznajomiony z językiem dynamicznym, takim jak Ruby, Python lub
JavaScript, możesz nie być przyzwyczajony do kompilowania i uruchamiania programu jako
oddzielnych kroków. Rust jest językiem _kompilowanym z wyprzedzeniem_, co oznacza, że możesz
skompilować program i dać plik wykonywalny komuś innemu, a może go uruchomić
nawet bez zainstalowanego Rusta. Jeśli dasz komuś plik _.rb_, _.py_ lub
_.js_, musi mieć zainstalowaną implementację Ruby, Python lub JavaScript
(odpowiednio). Ale w tych językach potrzebujesz tylko jednej komendy do
kompilacji i uruchomienia programu. Wszystko jest kompromisem w projektowaniu języków.

Samo kompilowanie z `rustc` jest w porządku dla prostych programów, ale gdy Twój projekt
rośnie, będziesz chciał zarządzać wszystkimi opcjami i ułatwić dzielenie się
kodem. Następnie przedstawimy Ci narzędzie Cargo, które pomoże Ci pisać
rzeczywiste programy Rust.

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html
