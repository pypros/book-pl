## Referencje i wypożyczanie

Problem z kodem krotki w Listingu 4-5 polega na tym, że musimy zwrócić
`String` do wywołującej funkcji, abyśmy mogli nadal używać `String` po
wywołaniu `calculate_length`, ponieważ `String` został przeniesiony do
`calculate_length`. Zamiast tego możemy dostarczyć referencję do wartości `String`.
Referencja jest jak wskaźnik w tym, że jest adresem, który możemy śledzić, aby uzyskać dostęp
do danych przechowywanych pod tym adresem; te dane są własnością innej zmiennej.
W przeciwieństwie do wskaźnika, referencja jest gwarantowana, że wskazuje na poprawną wartość
określonego typu przez cały czas życia tej referencji.

Oto jak zdefiniowałbyś i użył funkcji `calculate_length`, która ma
referencję do obiektu jako parametr zamiast przejmowania własności wartości:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

Po pierwsze, zauważ, że cały kod krotki w deklaracji zmiennej i
wartości zwracanej funkcji zniknął. Po drugie, zauważ, że przekazujemy `&s1` do
`calculate_length` i w jej definicji przyjmujemy `&String` zamiast
`String`. Te ampersandy reprezentują referencje i pozwalają ci odwoływać się do
jakiejś wartości bez przejmowania jej własności. Rysunek 4-6 przedstawia tę koncepcję.

<img alt="Trzy tabele: tabela dla s zawiera tylko wskaźnik do tabeli
dla s1. Tabela dla s1 zawiera dane stosu dla s1 i wskazuje na
dane łańcucha na stercie." src="img/trpl04-06.svg" class="center" />

<span class="caption">Rysunek 4-6: Diagram `&String` `s` wskazującego na
`String` `s1`</span>

> Uwaga: Przeciwieństwem referencjonowania za pomocą `&` jest _dereferencjonowanie_, które jest
> realizowane za pomocą operatora dereferencji, `*`. Zobaczymy kilka zastosowań
> operatora dereferencji w Rozdziale 8 i omówimy szczegóły dereferencjonowania w
> Rozdziale 15.

Przyjrzyjmy się bliżej wywołaniu funkcji tutaj:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Składnia `&s1` pozwala nam stworzyć referencję, która _odnosi się_ do wartości `s1`,
ale nie jest jej właścicielem. Ponieważ referencja nie jest jej właścicielem, wartość, na którą wskazuje,
nie zostanie usunięta, gdy referencja przestanie być używana.

Podobnie, sygnatura funkcji używa `&`, aby wskazać, że typ
parametru `s` jest referencją. Dodajmy kilka wyjaśniających adnotacji:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

Zakres, w którym zmienna `s` jest poprawna, jest taki sam jak zakres każdego
parametru funkcji, ale wartość wskazywana przez referencję nie jest usuwana,
gdy `s` przestaje być używane, ponieważ `s` nie ma własności. Gdy funkcje
mają referencje jako parametry zamiast rzeczywistych wartości, nie będziemy musieli
zwracać wartości, aby oddać własność, ponieważ nigdy nie mieliśmy
własności.

Nazywamy akcję tworzenia referencji _wypożyczaniem_. Jak w prawdziwym życiu, jeśli
osoba coś posiada, możesz to od niej pożyczyć. Gdy skończysz, musisz
to oddać. Nie jesteś tego właścicielem.

Więc co się stanie, jeśli spróbujemy zmodyfikować coś, co pożyczamy? Spróbuj kodu w
Listingu 4-6. Uwaga spoilerowa: To nie działa!

<Listing number="4-6" file-name="src/main.rs" caption="Próba modyfikacji wypożyczonej wartości">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

Oto błąd:

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Tak jak zmienne są domyślnie niemutowalne, tak samo są referencje. Nie możemy
modyfikować czegoś, do czego mamy referencję.

### Mutowalne referencje

Możemy naprawić kod z Listingu 4-6, aby pozwolić nam modyfikować wypożyczoną wartość
za pomocą kilku małych poprawek, które używają zamiast tego _mutowalnej referencji_:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

Po pierwsze, zmieniamy `s` na `mut`. Następnie tworzymy mutowalną referencję za pomocą
`&mut s`, gdzie wywołujemy funkcję `change` i aktualizujemy sygnaturę funkcji,
aby akceptowała mutowalną referencję za pomocą `some_string: &mut String`. To sprawia, że
jest bardzo jasne, że funkcja `change` zmutuje wartość, którą pożycza.

Mutowalne referencje mają jedno duże ograniczenie: Jeśli masz mutowalną referencję do
wartości, nie możesz mieć żadnych innych referencji do tej wartości. Ten kod, który
próbuje stworzyć dwie mutowalne referencje do `s`, nie powiedzie się:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

Oto błąd:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Ten błąd mówi, że ten kod jest niepoprawny, ponieważ nie możemy wypożyczyć `s` jako
mutowalnego więcej niż raz w tym samym czasie. Pierwsze mutowalne wypożyczenie jest w `r1` i musi
trwać, dopóki nie zostanie użyte w `println!`, ale między utworzeniem tej
mutowalnej referencji a jej użyciem spróbowaliśmy stworzyć inną mutowalną referencję
w `r2`, która pożycza te same dane co `r1`.

Ograniczenie zapobiegające wielu mutowalnym referencjom do tych samych danych w tym
samym czasie pozwala na mutację, ale w bardzo kontrolowany sposób. To coś,
z czym nowi Rustowcy mają trudności, ponieważ większość języków pozwala mutować,
kiedy tylko chcesz. Korzyścią z tego ograniczenia jest to, że Rust może
zapobiec wyścigom danych w czasie kompilacji. _Wyścig danych_ jest podobny do warunku
wyścigu i występuje, gdy zachodzą te trzy zachowania:

- Dwa lub więcej wskaźników uzyskuje dostęp do tych samych danych w tym samym czasie.
- Co najmniej jeden ze wskaźników jest używany do zapisu do danych.
- Nie ma mechanizmu używanego do synchronizacji dostępu do danych.

Wyścigi danych powodują niezdefiniowane zachowanie i mogą być trudne do zdiagnozowania i naprawienia,
gdy próbujesz je wyśledzić w czasie wykonania; Rust zapobiega temu problemowi przez
odmowę kompilacji kodu z wyścigami danych!

Jak zawsze, możemy użyć nawiasów klamrowych, aby stworzyć nowy zakres, pozwalając na
wiele mutowalnych referencji, tylko nie _jednoczesnych_:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Rust wymusza podobną regułę dla łączenia mutowalnych i niemutowalnych referencji.
Ten kod skutkuje błędem:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Oto błąd:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Uff! _Również_ nie możemy mieć mutowalnej referencji, gdy mamy niemutowalną
do tej samej wartości.

Użytkownicy niemutowalnej referencji nie oczekują, że wartość nagle się zmieni
spod nich! Jednak wiele niemutowalnych referencji jest dozwolonych, ponieważ nikt,
kto tylko czyta dane, nie ma możliwości wpłynięcia na czytanie danych przez kogoś innego.

Zauważ, że zakres referencji zaczyna się od miejsca, w którym jest wprowadzona, i trwa
przez ostatni raz, gdy ta referencja jest używana. Na przykład ten kod się
skompiluje, ponieważ ostatnie użycie niemutowalnych referencji jest w `println!`,
przed wprowadzeniem mutowalnej referencji:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Zakresy niemutowalnych referencji `r1` i `r2` kończą się po `println!`,
gdzie są ostatnio używane, co jest przed utworzeniem mutowalnej referencji `r3`.
Te zakresy się nie nakładają, więc ten kod jest dozwolony: Kompilator może
stwierdzić, że referencja nie jest już używana w punkcie przed końcem
zakresu.

Mimo że błędy wypożyczania mogą być czasami frustrujące, pamiętaj, że to
kompilator Rusta wskazuje potencjalny błąd wcześnie (w czasie kompilacji, a nie
w czasie wykonania) i pokazuje ci dokładnie, gdzie jest problem. Wtedy nie
musisz wyśledzać, dlaczego twoje dane nie są tym, czym myślałeś, że są.

### Wiszące referencje

W językach ze wskaźnikami łatwo jest błędnie stworzyć _wiszący
wskaźnik_—wskaźnik, który odnosi się do lokalizacji w pamięci, która mogła zostać
przekazana komuś innemu—przez zwolnienie pamięci przy zachowaniu wskaźnika do tej
pamięci. W Rust, w przeciwieństwie, kompilator gwarantuje, że referencje nigdy
nie będą wiszącymi referencjami: Jeśli masz referencję do jakichś danych, kompilator
zapewni, że dane nie wyjdą poza zakres przed
referencją do danych.

Spróbujmy stworzyć wiszącą referencję, aby zobaczyć, jak Rust im zapobiega za pomocą
błędu czasu kompilacji:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

Oto błąd:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Ten komunikat błędu odnosi się do funkcji, której jeszcze nie omówiliśmy: czasów życia. Omówimy
czasy życia szczegółowo w Rozdziale 10. Ale jeśli zignorujesz części
o czasach życia, komunikat zawiera klucz do tego, dlaczego ten kod jest problemem:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

Przyjrzyjmy się bliżej dokładnie temu, co się dzieje na każdym etapie naszego
kodu `dangle`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

Ponieważ `s` jest tworzone wewnątrz `dangle`, gdy kod `dangle` jest zakończony,
`s` zostanie zdealokowane. Ale próbowaliśmy zwrócić do niego referencję. To oznacza,
że ta referencja wskazywałaby na niepoprawny `String`. To nie jest dobre! Rust
nie pozwoli nam tego zrobić.

Rozwiązaniem tutaj jest zwrócenie `String` bezpośrednio:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

To działa bez żadnych problemów. Własność jest przenoszona na zewnątrz i nic nie jest
zdealokowane.

### Zasady referencji

Podsumujmy to, co omówiliśmy o referencjach:

- W dowolnym momencie możesz mieć _albo_ jedną mutowalną referencję _albo_ dowolną
  liczbę niemutowalnych referencji.
- Referencje muszą zawsze być poprawne.

Następnie przyjrzymy się innemu rodzajowi referencji: wycinkom.
