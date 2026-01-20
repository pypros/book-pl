<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## Przekierowywanie błędów do standardowego błędu

W tej chwili wypisujemy całe nasze wyjście do terminala używając
makra `println!`. W większości terminali są dwa rodzaje wyjścia: _standardowe
wyjście_ (`stdout`) dla ogólnych informacji i _standardowy błąd_ (`stderr`) dla
komunikatów błędów. To rozróżnienie umożliwia użytkownikom wybór przekierowania
pomyślnego wyjścia programu do pliku, ale nadal wypisywanie komunikatów błędów na
ekran.

Makro `println!` jest zdolne tylko do wypisywania na standardowe wyjście, więc musimy
użyć czegoś innego do wypisywania na standardowy błąd.

### Sprawdzanie, gdzie błędy są zapisywane

Najpierw zobaczmy, jak zawartość wypisywana przez `minigrep` jest obecnie
zapisywana na standardowe wyjście, w tym wszelkie komunikaty błędów, które chcemy zapisać na
standardowy błąd. Zrobimy to przez przekierowanie strumienia standardowego wyjścia
do pliku, jednocześnie celowo powodując błąd. Nie przekierujemy strumienia
standardowego błędu, więc jakakolwiek zawartość wysłana na standardowy błąd będzie nadal wyświetlana na
ekranie.

Programy wiersza poleceń powinny wysyłać komunikaty błędów do strumienia standardowego błędu,
abyśmy mogli nadal widzieć komunikaty błędów na ekranie, nawet jeśli
przekierujemy strumień standardowego wyjścia do pliku. Nasz program obecnie nie
zachowuje się dobrze: Zaraz zobaczymy, że zapisuje wyjście komunikatu błędu do
pliku!

Aby zademonstrować to zachowanie, uruchomimy program z `>` i ścieżką do pliku,
_output.txt_, do którego chcemy przekierować strumień standardowego wyjścia. Nie
przekażemy żadnych argumentów, co powinno spowodować błąd:

```console
$ cargo run > output.txt
```

Składnia `>` mówi powłoce, aby zapisała zawartość standardowego wyjścia do
_output.txt_ zamiast na ekran. Nie widzieliśmy komunikatu błędu, którego
oczekiwaliśmy, wypisanego na ekranie, więc to oznacza, że musiał trafić do
pliku. Oto co zawiera _output.txt_:

```text
Problem parsing arguments: not enough arguments
```

Tak, nasz komunikat błędu jest wypisywany na standardowe wyjście. Znacznie bardziej
użyteczne jest, aby komunikaty błędów takie jak ten były wypisywane na standardowy błąd, aby
tylko dane z pomyślnego uruchomienia trafiały do pliku. Zmienimy to.

### Wypisywanie błędów na standardowy błąd

Użyjemy kodu w Listingu 12-24, aby zmienić sposób wypisywania komunikatów błędów.
Dzięki refaktoryzacji, którą wykonaliśmy wcześniej w tym rozdziale, cały kod, który
wypisuje komunikaty błędów, znajduje się w jednej funkcji, `main`. Biblioteka standardowa dostarcza
makro `eprintln!`, które wypisuje na strumień standardowego błędu, więc zmieńmy
dwa miejsca, w których wywoływaliśmy `println!` do wypisywania błędów, aby używały `eprintln!`
zamiast tego.

<Listing number="12-24" file-name="src/main.rs" caption="Wypisywanie komunikatów błędów na standardowy błąd zamiast standardowego wyjścia używając `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

Uruchommy teraz program ponownie w ten sam sposób, bez żadnych argumentów i
przekierowując standardowe wyjście za pomocą `>`:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Teraz widzimy błąd na ekranie, a _output.txt_ nie zawiera nic, co jest
zachowaniem, którego oczekujemy od programów wiersza poleceń.

Uruchommy program ponownie z argumentami, które nie powodują błędu, ale nadal
przekierowują standardowe wyjście do pliku, w ten sposób:

```console
$ cargo run -- to poem.txt > output.txt
```

Nie zobaczymy żadnego wyjścia w terminalu, a _output.txt_ będzie zawierał nasze
wyniki:

<span class="filename">Nazwa pliku: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

To pokazuje, że teraz używamy standardowego wyjścia dla pomyślnego wyjścia
i standardowego błędu dla wyjścia błędów, jak należy.

## Podsumowanie

Ten rozdział podsumował niektóre z głównych koncepcji, których nauczyłeś się do tej pory, i
omówił, jak wykonywać typowe operacje I/O w Rust. Używając argumentów
wiersza poleceń, plików, zmiennych środowiskowych i makra `eprintln!` do wypisywania
błędów, jesteś teraz przygotowany do pisania aplikacji wiersza poleceń. W połączeniu z
koncepcjami z poprzednich rozdziałów twój kod będzie dobrze zorganizowany, będzie przechowywał dane
efektywnie w odpowiednich strukturach danych, będzie dobrze obsługiwał błędy i będzie
dobrze przetestowany.

Następnie zbadamy niektóre funkcje Rusta, które zostały zainspirowane przez języki
funkcyjne: domknięcia i iteratory.
