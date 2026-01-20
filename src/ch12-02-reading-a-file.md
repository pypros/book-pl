## Odczytywanie pliku

Teraz dodamy funkcjonalność odczytu pliku określonego w argumencie `file_path`.
Najpierw potrzebujemy przykładowego pliku do testowania: Użyjemy pliku z
niewielką ilością tekstu w wielu liniach z kilkoma powtarzającymi się słowami. Listing 12-3
zawiera wiersz Emily Dickinson, który będzie działał dobrze! Utwórz plik o nazwie
_poem.txt_ na głównym poziomie twojego projektu i wprowadź wiersz "I'm Nobody!
Who are you?"

<Listing number="12-3" file-name="poem.txt" caption="Wiersz Emily Dickinson stanowi dobry przypadek testowy.">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

Z tekstem na miejscu edytuj _src/main.rs_ i dodaj kod do odczytu pliku, jak
pokazano w Listingu 12-4.

<Listing number="12-4" file-name="src/main.rs" caption="Odczytywanie zawartości pliku określonego przez drugi argument">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

Najpierw wprowadzamy odpowiednią część biblioteki standardowej za pomocą instrukcji `use`:
Potrzebujemy `std::fs` do obsługi plików.

W `main` nowa instrukcja `fs::read_to_string` przyjmuje `file_path`, otwiera
ten plik i zwraca wartość typu `std::io::Result<String>`, która zawiera
zawartość pliku.

Po tym ponownie dodajemy tymczasową instrukcję `println!`, która wypisuje wartość
`contents` po odczytaniu pliku, abyśmy mogli sprawdzić, czy program
działa do tej pory.

Uruchommy ten kod z dowolnym ciągiem jako pierwszym argumentem wiersza poleceń (ponieważ
nie zaimplementowaliśmy jeszcze części wyszukiwania) i plikiem _poem.txt_ jako
drugim argumentem:

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

Świetnie! Kod odczytał, a następnie wypisał zawartość pliku. Ale kod
ma kilka wad. W tej chwili funkcja `main` ma wiele
odpowiedzialności: Ogólnie funkcje są jaśniejsze i łatwiejsze w utrzymaniu, jeśli
każda funkcja jest odpowiedzialna tylko za jeden pomysł. Innym problemem jest to, że nie
obsługujemy błędów tak dobrze, jak moglibyśmy. Program jest nadal mały, więc te
wady nie są dużym problemem, ale w miarę wzrostu programu będzie trudniej je
naprawić w czysty sposób. Dobrą praktyką jest rozpoczęcie refaktoryzacji wcześnie podczas
rozwijania programu, ponieważ znacznie łatwiej jest refaktoryzować mniejsze ilości
kodu. Zrobimy to następnie.
