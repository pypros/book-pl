<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

## Stosowanie współbieżności z Async

W tej sekcji zastosujemy async do niektórych z tych samych wyzwań współbieżności,
z którymi zmierzyliśmy się z wątkami w Rozdziale 16. Ponieważ już rozmawialiśmy o wielu
kluczowych ideach tam, w tej sekcji skupimy się na tym, co różni się między
wątkami a futures.

W wielu przypadkach API do pracy ze współbieżnością za pomocą async są bardzo
podobne do tych do używania wątków. W innych przypadkach okazują się być zupełnie
różne. Nawet gdy API _wyglądają_ podobnie między wątkami a async, często
mają różne zachowanie—i prawie zawsze mają różne charakterystyki
wydajności.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

### Tworzenie nowego zadania za pomocą `spawn_task`

Pierwszą operacją, którą podjęliśmy w sekcji ["Tworzenie nowego wątku za pomocą
`spawn`"][thread-spawn]<!-- ignore --> w Rozdziale 16, było liczenie w górę na
dwóch oddzielnych wątkach. Zróbmy to samo używając async. Skrzynia `trpl` dostarcza
funkcję `spawn_task`, która wygląda bardzo podobnie do API `thread::spawn`, oraz
funkcję `sleep`, która jest asynchroniczną wersją API `thread::sleep`. Możemy
użyć ich razem, aby zaimplementować przykład liczenia, jak pokazano w Listingu 17-6.

<Listing number="17-6" caption="Tworzenie nowego zadania do drukowania jednej rzeczy, podczas gdy główne zadanie drukuje coś innego" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

Jako punkt wyjścia konfigurujemy naszą funkcję `main` z `trpl::block_on`, aby
nasza funkcja najwyższego poziomu mogła być async.

> Uwaga: Od tego momentu w rozdziale każdy przykład będzie zawierał dokładnie ten
> sam kod opakowujący z `trpl::block_on` w `main`, więc często będziemy go pomijać,
> tak jak robimy z `main`. Pamiętaj, aby uwzględnić go w swoim kodzie!

Następnie piszemy dwie pętle w tym bloku, każda zawierająca wywołanie `trpl::sleep`,
które czeka pół sekundy (500 milisekund) przed wysłaniem następnej
wiadomości. Umieszczamy jedną pętlę w ciele `trpl::spawn_task`, a drugą w
pętli `for` najwyższego poziomu. Dodajemy również `await` po wywołaniach `sleep`.

Ten kod zachowuje się podobnie do implementacji opartej na wątkach—w tym
fakt, że możesz zobaczyć komunikaty pojawiające się w innej kolejności w swoim własnym
terminalu, gdy go uruchomisz:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

Ta wersja zatrzymuje się, gdy tylko pętla `for` w ciele głównego bloku async
się zakończy, ponieważ zadanie utworzone przez `spawn_task` jest zamykane, gdy
funkcja `main` się kończy. Jeśli chcesz, aby działało aż do zakończenia zadania,
będziesz musiał użyć uchwytu join, aby poczekać na zakończenie pierwszego zadania.
Z wątkami używaliśmy metody `join`, aby "zablokować", dopóki wątek
nie zakończy działania. W Listingu 17-7 możemy użyć `await`, aby zrobić to samo,
ponieważ sam uchwyt zadania jest future. Jego typ `Output` to `Result`, więc
również go rozpakowujemy po oczekiwaniu na niego.

<Listing number="17-7" caption="Używanie `await` z uchwytem join do uruchomienia zadania do zakończenia" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

Ta zaktualizowana wersja działa, dopóki _obie_ pętle się nie zakończą:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Jak dotąd wygląda na to, że async i wątki dają nam podobne wyniki, tylko z
inną składnią: używając `await` zamiast wywoływania `join` na uchwycie join
i oczekując na wywołania `sleep`.

Większa różnica polega na tym, że nie musieliśmy tworzyć innego wątku systemu operacyjnego,
aby to zrobić. W rzeczywistości nie musimy nawet tworzyć zadania tutaj. Ponieważ
bloki async kompilują się do anonimowych futures, możemy umieścić każdą pętlę w bloku async
i pozwolić środowisku wykonawczemu uruchomić je obie do zakończenia, używając funkcji `trpl::join`.

W sekcji ["Czekanie na zakończenie wszystkich wątków"][join-handles]<!-- ignore -->
w Rozdziale 16 pokazaliśmy, jak użyć metody `join` na typie
`JoinHandle` zwracanym, gdy wywołujesz `std::thread::spawn`. Funkcja `trpl::join`
jest podobna, ale dla futures. Gdy dajesz jej dwa futures, produkuje
pojedyncze nowe future, którego wyjście jest krotką zawierającą wyjście każdego
future, które przekazałeś, gdy _oba_ się zakończą. Zatem w Listingu 17-8 używamy
`trpl::join`, aby poczekać na zakończenie zarówno `fut1`, jak i `fut2`. _Nie_ oczekujemy
na `fut1` i `fut2`, ale zamiast tego na nowe future wyprodukowane przez `trpl::join`.
Ignorujemy wyjście, ponieważ jest to tylko krotka zawierająca dwie wartości jednostkowe.

<Listing number="17-8" caption="Używanie `trpl::join` do oczekiwania na dwa anonimowe futures" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

Gdy uruchomimy to, zobaczymy, że oba futures działają do zakończenia:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Teraz zobaczysz dokładnie tę samą kolejność za każdym razem, co bardzo różni się od
tego, co widzieliśmy z wątkami i z `trpl::spawn_task` w Listingu 17-7. To dlatego,
że funkcja `trpl::join` jest _sprawiedliwa_, co oznacza, że sprawdza każde future
równie często, naprzemiennie między nimi i nigdy nie pozwala jednemu wyprzedzić, jeśli
drugie jest gotowe. Z wątkami system operacyjny decyduje, który wątek
sprawdzić i jak długo pozwolić mu działać. Z async Rust środowisko wykonawcze decyduje, które
zadanie sprawdzić. (W praktyce szczegóły stają się skomplikowane, ponieważ środowisko wykonawcze async
może używać wątków systemu operacyjnego pod maską jako część sposobu zarządzania
współbieżnością, więc gwarantowanie sprawiedliwości może być większą pracą dla
środowiska wykonawczego—ale nadal jest możliwe!) Środowiska wykonawcze nie muszą gwarantować sprawiedliwości dla
żadnej danej operacji i często oferują różne API, aby pozwolić ci wybrać,
czy chcesz sprawiedliwości, czy nie.

Wypróbuj niektóre z tych wariantów oczekiwania na futures i zobacz, co robią:

- Usuń blok async z wokół jednej lub obu pętli.
- Oczekuj na każdy blok async natychmiast po jego zdefiniowaniu.
- Opakuj tylko pierwszą pętlę w blok async i oczekuj na wynikowe future
  po ciele drugiej pętli.

Dla dodatkowego wyzwania spróbuj dowiedzieć się, jakie będzie wyjście w
każdym przypadku _przed_ uruchomieniem kodu!

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

### Wysyłanie danych między dwoma zadaniami za pomocą przekazywania komunikatów

Współdzielenie danych między futures będzie również znajome: użyjemy ponownie przekazywania komunikatów,
ale tym razem z asynchronicznymi wersjami typów i funkcji. Pójdziemy
nieco inną ścieżką niż w sekcji ["Przesyłanie danych między wątkami
za pomocą przekazywania komunikatów"][message-passing-threads]<!-- ignore --> w
Rozdziale 16, aby zilustrować niektóre z kluczowych różnic między współbieżnością opartą na wątkach
a opartą na futures. W Listingu 17-9 zaczniemy od tylko jednego
bloku async—_nie_ tworząc oddzielnego zadania, jak tworzyliśmy oddzielny wątek.

<Listing number="17-9" caption="Tworzenie kanału async i przypisywanie dwóch połów do `tx` i `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

Tutaj używamy `trpl::channel`, asynchronicznej wersji API kanału wielu producentów,
jednego konsumenta, którego używaliśmy z wątkami w Rozdziale 16. Asynchroniczna
wersja API różni się tylko trochę od wersji opartej na wątkach: używa
zmiennego, a nie niezmiennego odbiornika `rx`, a jego metoda `recv`
produkuje future, na które musimy czekać, zamiast produkować wartość bezpośrednio.

Teraz możemy wysyłać komunikaty z nadajnika do odbiornika. Zauważ, że nie
musimy tworzyć oddzielnego wątku ani nawet zadania; musimy tylko oczekiwać na
wywołanie `rx.recv`.

Synchroniczna metoda `Receiver::recv` w `std::mpsc::channel` blokuje, dopóki nie
otrzyma komunikatu. Metoda `trpl::Receiver::recv` tego nie robi, ponieważ jest
async. Zamiast blokować, przekazuje kontrolę z powrotem do środowiska wykonawczego, dopóki albo
komunikat nie zostanie otrzymany, albo strona wysyłająca kanału się nie zamknie. W przeciwieństwie do tego nie
oczekujemy na wywołanie `send`, ponieważ nie blokuje. Nie musi,
ponieważ kanał, do którego wysyłamy, jest nieograniczony.

> Uwaga: Ponieważ cały ten kod async działa w bloku async w
> wywołaniu `trpl::block_on`, wszystko w nim może uniknąć blokowania. Jednak
> kod _na zewnątrz_ będzie blokował na zwracaniu funkcji `block_on`. To jest
> cały sens funkcji `trpl::block_on`: pozwala ci _wybrać_, gdzie
> blokować na pewnym zestawie kodu async, a tym samym gdzie przejść między kodem sync
> a async.

Zauważ dwie rzeczy w tym przykładzie. Po pierwsze, komunikat pojawi się od razu.
Po drugie, chociaż używamy tutaj future, nie ma jeszcze współbieżności.
Wszystko w listingu dzieje się sekwencyjnie, tak jak by się działo, gdyby nie było
zaangażowanych futures.

Zajmijmy się pierwszą częścią, wysyłając serię komunikatów i śpiąc między
nimi, jak pokazano w Listingu 17-10.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="Wysyłanie i odbieranie wielu komunikatów przez kanał async i spanie z `await` między każdym komunikatem" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

Oprócz wysyłania komunikatów musimy je odbierać. W tym przypadku,
ponieważ wiemy, ile komunikatów przychodzi, moglibyśmy to zrobić ręcznie, wywołując
`rx.recv().await` cztery razy. W prawdziwym świecie jednak zazwyczaj
będziemy czekać na _nieznaną_ liczbę komunikatów, więc musimy czekać,
dopóki nie ustalimy, że nie ma więcej komunikatów.

W Listingu 16-10 użyliśmy pętli `for` do przetworzenia wszystkich elementów otrzymanych z
synchronicznego kanału. Rust nie ma jeszcze sposobu na użycie pętli `for` z
_asynchronicznie produkowaną_ serią elementów, więc musimy użyć pętli, której
nie widzieliśmy wcześniej: warunkowej pętli `while let`. To jest wersja pętli
konstrukcji `if let`, którą widzieliśmy w sekcji ["Zwięzły przepływ sterowania z `if
let` i `let...else`"][if-let]<!-- ignore --> w Rozdziale 6. Pętla
będzie kontynuować wykonywanie, dopóki wzorzec, który określa, będzie pasował do
wartości.

Wywołanie `rx.recv` produkuje future, na które czekamy. Środowisko wykonawcze zatrzyma
future, dopóki nie będzie gotowe. Gdy komunikat przybędzie, future rozwiąże się
do `Some(message)` tyle razy, ile razy komunikat przybędzie. Gdy kanał się zamknie,
niezależnie od tego, czy _jakiekolwiek_ komunikaty przybyły, future zamiast tego
rozwiąże się do `None`, aby wskazać, że nie ma więcej wartości i dlatego powinniśmy
przestać odpytywać—to znaczy przestać czekać.

Pętla `while let` łączy to wszystko razem. Jeśli wynik wywołania
`rx.recv().await` to `Some(message)`, otrzymujemy dostęp do komunikatu i możemy
go użyć w ciele pętli, tak jak mogliśmy z `if let`. Jeśli wynik to
`None`, pętla się kończy. Za każdym razem, gdy pętla się kończy, trafia ponownie na punkt await,
więc środowisko wykonawcze zatrzymuje ją ponownie, dopóki nie przybędzie kolejny komunikat.

Kod teraz pomyślnie wysyła i odbiera wszystkie komunikaty.
Niestety, nadal są dwa problemy. Po pierwsze, komunikaty
nie przychodzą w odstępach półsekundowych. Przychodzą wszystkie naraz, 2
sekundy (2000 milisekund) po uruchomieniu programu. Po drugie, ten
program również nigdy się nie kończy! Zamiast tego czeka wiecznie na nowe komunikaty. Będziesz
musiał go zamknąć za pomocą <kbd>ctrl</kbd>-<kbd>C</kbd>.

#### Kod w jednym bloku Async wykonuje się liniowo

Zacznijmy od zbadania, dlaczego komunikaty przychodzą wszystkie naraz po pełnym
opóźnieniu, zamiast przychodzić z opóźnieniami między każdym. W danym bloku async
kolejność, w jakiej słowa kluczowe `await` pojawiają się w kodzie, jest również kolejnością,
w jakiej są wykonywane, gdy program działa.

W Listingu 17-10 jest tylko jeden blok async, więc wszystko w nim działa
liniowo. Nadal nie ma współbieżności. Wszystkie wywołania `tx.send` się dzieją,
przeplatane ze wszystkimi wywołaniami `trpl::sleep` i ich powiązanymi punktami await.
Dopiero wtedy pętla `while let` może przejść przez którykolwiek z
punktów `await` na wywołaniach `recv`.

Aby uzyskać zachowanie, którego chcemy, gdzie opóźnienie snu dzieje się między każdym
komunikatem, musimy umieścić operacje `tx` i `rx` w ich własnych blokach async,
jak pokazano w Listingu 17-11. Wtedy środowisko wykonawcze może wykonać każdy z nich oddzielnie,
używając `trpl::join`, tak jak w Listingu 17-8. Ponownie oczekujemy na wynik
wywołania `trpl::join`, a nie na poszczególne futures. Gdybyśmy oczekiwali na poszczególne
futures sekwencyjnie, skończylibyśmy z powrotem w przepływie sekwencyjnym—dokładnie
tego, czego _nie_ chcemy robić.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="Oddzielenie `send` i `recv` do ich własnych bloków `async` i oczekiwanie na futures dla tych bloków" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

Z zaktualizowanym kodem w Listingu 17-11 komunikaty są drukowane w
odstępach 500 milisekund, zamiast wszystkie naraz po 2 sekundach.

#### Przenoszenie własności do bloku Async

Program nadal nigdy się nie kończy, ze względu na sposób, w jaki pętla `while let`
wchodzi w interakcję z `trpl::join`:

- Future zwrócone z `trpl::join` kończy się tylko wtedy, gdy _oba_ futures
  przekazane do niego się zakończą.
- Future `tx_fut` kończy się, gdy zakończy spanie po wysłaniu ostatniego
  komunikatu w `vals`.
- Future `rx_fut` nie zakończy się, dopóki pętla `while let` się nie zakończy.
- Pętla `while let` nie zakończy się, dopóki oczekiwanie na `rx.recv` nie wyprodukuje `None`.
- Oczekiwanie na `rx.recv` zwróci `None` tylko wtedy, gdy drugi koniec kanału
  zostanie zamknięty.
- Kanał zamknie się tylko wtedy, gdy wywołamy `rx.close` lub gdy strona nadawcza,
  `tx`, zostanie usunięta.
- Nie wywołujemy `rx.close` nigdzie, a `tx` nie zostanie usunięte, dopóki
  najbardziej zewnętrzny blok async przekazany do `trpl::block_on` się nie zakończy.
- Blok nie może się zakończyć, ponieważ jest zablokowany na zakończeniu `trpl::join`, co
  prowadzi nas z powrotem na początek tej listy.

Obecnie blok async, w którym wysyłamy komunikaty, tylko _pożycza_ `tx`,
ponieważ wysyłanie komunikatu nie wymaga własności, ale gdybyśmy mogli _przenieść_
`tx` do tego bloku async, zostałby usunięty, gdy ten blok się zakończy. W
sekcji ["Przechwytywanie referencji lub przenoszenie własności"][capture-or-move]<!-- ignore -->
w Rozdziale 13 nauczyłeś się, jak używać słowa kluczowego `move` z domknięciami,
i, jak omówiono w sekcji ["Używanie domknięć `move` z
wątkami"][move-threads]<!-- ignore --> w Rozdziale 16, często musimy
przenosić dane do domknięć podczas pracy z wątkami. Ta sama podstawowa dynamika
ma zastosowanie do bloków async, więc słowo kluczowe `move` działa z blokami async tak samo, jak
z domknięciami.

W Listingu 17-12 zmieniamy blok używany do wysyłania komunikatów z `async` na
`async move`.

<Listing number="17-12" caption="Rewizja kodu z Listingu 17-11, która poprawnie zamyka się po zakończeniu" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

Gdy uruchomimy _tę_ wersję kodu, zamyka się elegancko po wysłaniu i odebraniu ostatniego
komunikatu. Następnie zobaczmy, co musiałoby się zmienić, aby wysłać
dane z więcej niż jednego future.

#### Łączenie wielu Futures za pomocą makra `join!`

Ten kanał async jest również kanałem wielu producentów, więc możemy wywołać `clone`
na `tx`, jeśli chcemy wysyłać komunikaty z wielu futures, jak pokazano w Listingu
17-13.

<Listing number="17-13" caption="Używanie wielu producentów z blokami async" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

Najpierw klonujemy `tx`, tworząc `tx1` poza pierwszym blokiem async. Przenosimy
`tx1` do tego bloku tak samo, jak zrobiliśmy wcześniej z `tx`. Następnie, później, przenosimy
oryginalny `tx` do _nowego_ bloku async, gdzie wysyłamy więcej komunikatów z
nieco wolniejszym opóźnieniem. Umieszczamy ten nowy blok async po bloku async
do odbierania komunikatów, ale mógłby równie dobrze być przed nim. Kluczem jest
kolejność, w jakiej futures są oczekiwane, a nie w jakiej są tworzone.

Oba bloki async do wysyłania komunikatów muszą być blokami `async move`, aby
zarówno `tx`, jak i `tx1` zostały usunięte, gdy te bloki się zakończą. W przeciwnym razie
skończymy z powrotem w tej samej nieskończonej pętli, w której zaczęliśmy.

Na koniec przełączamy się z `trpl::join` na `trpl::join!`, aby obsłużyć dodatkowe
future: makro `join!` oczekuje na dowolną liczbę futures, gdy znamy
liczbę futures w czasie kompilacji. Omówimy oczekiwanie na kolekcję
nieznanej liczby futures później w tym rozdziale.

Teraz widzimy wszystkie komunikaty z obu futures wysyłających, a ponieważ futures wysyłające
używają nieco różnych opóźnień po wysłaniu, komunikaty są również
odbierane w tych różnych odstępach:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

Zbadaliśmy, jak używać przekazywania komunikatów do wysyłania danych między futures, jak
kod w bloku async działa sekwencyjnie, jak przenosić własność do
bloku async i jak łączyć wiele futures. Następnie omówmy, jak i dlaczego
powiedzieć środowisku wykonawczemu, że może przełączyć się na inne zadanie.

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
