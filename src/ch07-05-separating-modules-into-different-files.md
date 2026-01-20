## Rozdzielanie modułów na różne pliki

Do tej pory wszystkie przykłady w tym rozdziale definiowały wiele modułów w jednym pliku.
Gdy moduły stają się duże, możesz chcieć przenieść ich definicje do oddzielnego
pliku, aby uczynić kod łatwiejszym do nawigacji.

Na przykład zacznijmy od kodu w Listingu 7-17, który miał wiele
modułów restauracji. Wyodrębnimy moduły do plików zamiast mieć wszystkie
moduły zdefiniowane w pliku korzenia crate'a. W tym przypadku plik korzenia crate'a to
_src/lib.rs_, ale ta procedura działa również z binarnymi crate'ami, których plik korzenia crate'a
to _src/main.rs_.

Najpierw wyodrębnimy moduł `front_of_house` do własnego pliku. Usuń
kod wewnątrz nawiasów klamrowych dla modułu `front_of_house`, zostawiając tylko
deklarację `mod front_of_house;`, tak aby _src/lib.rs_ zawierał kod
pokazany w Listingu 7-21. Zauważ, że to się nie skompiluje, dopóki nie utworzymy
pliku _src/front_of_house.rs_ w Listingu 7-22.

<Listing number="7-21" file-name="src/lib.rs" caption="Deklarowanie modułu `front_of_house`, którego ciało będzie w *src/front_of_house.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

Następnie umieść kod, który był w nawiasach klamrowych, w nowym pliku o nazwie
_src/front_of_house.rs_, jak pokazano w Listingu 7-22. Kompilator wie, że ma szukać
w tym pliku, ponieważ natrafił na deklarację modułu w korzeniu crate'a
o nazwie `front_of_house`.

<Listing number="7-22" file-name="src/front_of_house.rs" caption="Definicje wewnątrz modułu `front_of_house` w *src/front_of_house.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

Zauważ, że musisz załadować plik używając deklaracji `mod` _tylko raz_ w twoim
drzewie modułów. Gdy kompilator wie, że plik jest częścią projektu (i wie,
gdzie w drzewie modułów znajduje się kod, ponieważ umieściłeś instrukcję `mod`),
inne pliki w twoim projekcie powinny odwoływać się do kodu załadowanego pliku
używając ścieżki do miejsca, gdzie został zadeklarowany, jak omówiono w sekcji ["Ścieżki do odwoływania
się do elementu w drzewie modułów"][paths]<!-- ignore -->. Innymi słowy,
`mod` _nie_ jest operacją "include", którą mogłeś widzieć w innych
językach programowania.

Następnie wyodrębnimy moduł `hosting` do własnego pliku. Proces jest trochę
inny, ponieważ `hosting` jest modułem potomnym `front_of_house`, a nie
modułu korzenia. Umieścimy plik dla `hosting` w nowym katalogu, który będzie
nazwany dla jego przodków w drzewie modułów, w tym przypadku _src/front_of_house_.

Aby zacząć przenosić `hosting`, zmieniamy _src/front_of_house.rs_, aby zawierał tylko
deklarację modułu `hosting`:

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

Następnie tworzymy katalog _src/front_of_house_ i plik _hosting.rs_, aby
zawierał definicje wykonane w module `hosting`:

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

Gdybyśmy zamiast tego umieścili _hosting.rs_ w katalogu _src_, kompilator
oczekiwałby, że kod _hosting.rs_ będzie w module `hosting` zadeklarowanym w korzeniu crate'a,
a nie zadeklarowanym jako dziecko modułu `front_of_house`.
Zasady kompilatora dotyczące tego, które pliki sprawdzać dla kodu których modułów, oznaczają, że
katalogi i pliki bardziej odpowiadają drzewu modułów.

> ### Alternatywne ścieżki plików
>
> Do tej pory omówiliśmy najbardziej idiomatyczne ścieżki plików, których używa kompilator Rusta,
> ale Rust obsługuje również starszy styl ścieżki pliku. Dla modułu o nazwie
> `front_of_house` zadeklarowanego w korzeniu crate'a kompilator będzie szukał
> kodu modułu w:
>
> - _src/front_of_house.rs_ (co omówiliśmy)
> - _src/front_of_house/mod.rs_ (starszy styl, nadal obsługiwana ścieżka)
>
> Dla modułu o nazwie `hosting`, który jest submodułem `front_of_house`,
> kompilator będzie szukał kodu modułu w:
>
> - _src/front_of_house/hosting.rs_ (co omówiliśmy)
> - _src/front_of_house/hosting/mod.rs_ (starszy styl, nadal obsługiwana ścieżka)
>
> Jeśli użyjesz obu stylów dla tego samego modułu, otrzymasz błąd kompilatora.
> Używanie mieszanki obu stylów dla różnych modułów w tym samym projekcie jest
> dozwolone, ale może być mylące dla osób nawigujących po twoim projekcie.
>
> Główną wadą stylu, który używa plików o nazwie _mod.rs_, jest to, że twój
> projekt może skończyć z wieloma plikami o nazwie _mod.rs_, co może być mylące,
> gdy masz je otwarte w swoim edytorze w tym samym czasie.

Przenieśliśmy kod każdego modułu do oddzielnego pliku, a drzewo modułów pozostaje
takie samo. Wywołania funkcji w `eat_at_restaurant` będą działać bez żadnych
modyfikacji, mimo że definicje znajdują się w różnych plikach. Ta
technika pozwala ci przenosić moduły do nowych plików, gdy rosną w rozmiarze.

Zauważ, że instrukcja `pub use crate::front_of_house::hosting` w
_src/lib.rs_ również się nie zmieniła, ani `use` nie ma żadnego wpływu na to, które pliki
są kompilowane jako część crate'a. Słowo kluczowe `mod` deklaruje moduły, a Rust
szuka w pliku o tej samej nazwie co moduł kodu, który wchodzi do
tego modułu.

## Podsumowanie

Rust pozwala ci podzielić pakiet na wiele crate'ów, a crate na moduły, aby
móc odwoływać się do elementów zdefiniowanych w jednym module z innego modułu. Możesz
to zrobić przez określenie ścieżek bezwzględnych lub względnych. Te ścieżki mogą być wprowadzone
do zakresu za pomocą instrukcji `use`, abyś mógł użyć krótszej ścieżki dla
wielu użyć elementu w tym zakresie. Kod modułu jest domyślnie prywatny, ale
możesz uczynić definicje publicznymi przez dodanie słowa kluczowego `pub`.

W następnym rozdziale przyjrzymy się niektórym strukturom danych kolekcji w
bibliotece standardowej, których możesz użyć w swoim starannie zorganizowanym kodzie.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
