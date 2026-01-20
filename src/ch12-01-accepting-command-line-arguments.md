## Akceptowanie argumentów wiersza poleceń

Stwórzmy nowy projekt za pomocą, jak zawsze, `cargo new`. Nazwiemy nasz projekt
`minigrep`, aby odróżnić go od narzędzia `grep`, które możesz już mieć
w swoim systemie:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

Pierwszym zadaniem jest sprawienie, aby `minigrep` akceptował swoje dwa argumenty wiersza poleceń:
ścieżkę do pliku i ciąg do wyszukania. To znaczy, chcemy móc uruchomić nasz
program za pomocą `cargo run`, dwóch myślników wskazujących, że następujące argumenty są
dla naszego programu, a nie dla `cargo`, ciągu do wyszukania i ścieżki do
pliku do przeszukania, w ten sposób:

```console
$ cargo run -- searchstring example-filename.txt
```

Obecnie program wygenerowany przez `cargo new` nie może przetwarzać argumentów, które
mu przekazujemy. Niektóre istniejące biblioteki na [crates.io](https://crates.io/) mogą pomóc
w pisaniu programu, który akceptuje argumenty wiersza poleceń, ale ponieważ dopiero
uczysz się tej koncepcji, zaimplementujmy tę możliwość sami.

### Odczytywanie wartości argumentów

Aby umożliwić `minigrep` odczytywanie wartości argumentów wiersza poleceń, które mu przekazujemy,
będziemy potrzebować funkcji `std::env::args` dostarczonej w bibliotece standardowej
Rusta. Ta funkcja zwraca iterator argumentów wiersza poleceń przekazanych
do `minigrep`. Omówimy iteratory w pełni w [Rozdziale 13][ch13]<!-- ignore
-->. Na razie musisz wiedzieć tylko dwie rzeczy o iteratorach: Iteratory
produkują serię wartości, a możemy wywołać metodę `collect` na iteratorze,
aby zamienić go w kolekcję, taką jak wektor, która zawiera wszystkie elementy
produkowane przez iterator.

Kod w Listingu 12-1 pozwala twojemu programowi `minigrep` odczytać dowolne argumenty
wiersza poleceń przekazane do niego, a następnie zebrać wartości do wektora.

<Listing number="12-1" file-name="src/main.rs" caption="Zbieranie argumentów wiersza poleceń do wektora i ich wypisywanie">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

Najpierw wprowadzamy moduł `std::env` do zakresu za pomocą instrukcji `use`, abyśmy
mogli użyć jego funkcji `args`. Zauważ, że funkcja `std::env::args` jest
zagnieżdżona na dwóch poziomach modułów. Jak omówiliśmy w [Rozdziale
7][ch7-idiomatic-use]<!-- ignore -->, w przypadkach, gdy pożądana funkcja jest
zagnieżdżona w więcej niż jednym module, wybraliśmy wprowadzenie modułu rodzica do
zakresu zamiast funkcji. Dzięki temu możemy łatwo używać innych funkcji
z `std::env`. Jest to również mniej niejednoznaczne niż dodanie `use std::env::args` i
następnie wywołanie funkcji tylko za pomocą `args`, ponieważ `args` można łatwo
pomylić z funkcją zdefiniowaną w bieżącym module.

> ### Funkcja `args` i niepoprawny Unicode
>
> Zauważ, że `std::env::args` spanikuje, jeśli jakikolwiek argument zawiera niepoprawny
> Unicode. Jeśli twój program musi akceptować argumenty zawierające niepoprawny
> Unicode, użyj zamiast tego `std::env::args_os`. Ta funkcja zwraca iterator,
> który produkuje wartości `OsString` zamiast wartości `String`. Wybraliśmy
> użycie `std::env::args` tutaj dla prostoty, ponieważ wartości `OsString` różnią się na
> różnych platformach i są bardziej złożone w obsłudze niż wartości `String`.

W pierwszej linii `main` wywołujemy `env::args` i natychmiast używamy
`collect`, aby zamienić iterator w wektor zawierający wszystkie wartości produkowane
przez iterator. Możemy użyć funkcji `collect` do tworzenia wielu rodzajów
kolekcji, więc jawnie adnotujemy typ `args`, aby określić, że
chcemy wektor ciągów. Chociaż bardzo rzadko musisz adnotować typy w
Rust, `collect` jest jedną funkcją, którą często musisz adnotować, ponieważ Rust
nie jest w stanie wywnioskować rodzaju kolekcji, której chcesz.

Na koniec wypisujemy wektor używając makra debugowania. Spróbujmy uruchomić kod
najpierw bez argumentów, a następnie z dwoma argumentami:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

Zauważ, że pierwsza wartość w wektorze to `"target/debug/minigrep"`, która
jest nazwą naszego pliku binarnego. To odpowiada zachowaniu listy argumentów w
C, pozwalając programom używać nazwy, pod którą zostały wywołane, w ich wykonaniu.
Często wygodnie jest mieć dostęp do nazwy programu na wypadek, gdybyś chciał
wypisać ją w komunikatach lub zmienić zachowanie programu w zależności od tego, jaki
alias wiersza poleceń został użyty do wywołania programu. Ale dla celów tego
rozdziału zignorujemy to i zapiszemy tylko dwa argumenty, których potrzebujemy.

### Zapisywanie wartości argumentów w zmiennych

Program jest obecnie w stanie uzyskać dostęp do wartości określonych jako argumenty
wiersza poleceń. Teraz musimy zapisać wartości dwóch argumentów w zmiennych, aby
móc używać wartości w pozostałej części programu. Robimy to w
Listingu 12-2.

<Listing number="12-2" file-name="src/main.rs" caption="Tworzenie zmiennych do przechowywania argumentu zapytania i argumentu ścieżki pliku">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

Jak widzieliśmy, gdy wypisywaliśmy wektor, nazwa programu zajmuje pierwszą
wartość w wektorze pod `args[0]`, więc zaczynamy argumenty od indeksu 1.
Pierwszy argument, który przyjmuje `minigrep`, to ciąg, którego szukamy, więc umieszczamy
referencję do pierwszego argumentu w zmiennej `query`. Drugi argument
będzie ścieżką do pliku, więc umieszczamy referencję do drugiego argumentu w
zmiennej `file_path`.

Tymczasowo wypisujemy wartości tych zmiennych, aby udowodnić, że kod
działa zgodnie z naszymi zamiarami. Uruchommy ten program ponownie z argumentami `test`
i `sample.txt`:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

Świetnie, program działa! Wartości argumentów, których potrzebujemy, są
zapisywane w odpowiednich zmiennych. Później dodamy obsługę błędów, aby radzić sobie
z pewnymi potencjalnie błędnymi sytuacjami, takimi jak gdy użytkownik nie podaje
argumentów; na razie zignorujemy tę sytuację i popracujemy nad dodaniem możliwości
odczytu plików.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
