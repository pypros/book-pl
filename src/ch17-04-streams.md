<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

## Strumienie: Futures w sekwencji

Przypomnij sobie, jak użyliśmy odbiornika dla naszego kanału async wcześniej w tym rozdziale
w sekcji ["Przekazywanie komunikatów"][17-02-messages]<!-- ignore -->. Asynchroniczna
metoda `recv` produkuje sekwencję elementów w czasie. Jest to instancja
znacznie bardziej ogólnego wzorca znanego jako _strumień_. Wiele koncepcji jest naturalnie
reprezentowanych jako strumienie: elementy stają się dostępne w kolejce, fragmenty danych
są pobierane przyrostowo z systemu plików, gdy pełny zestaw danych jest zbyt
duży dla pamięci komputera, lub dane przychodzą przez sieć w czasie.
Ponieważ strumienie są futures, możemy ich używać z dowolnym innym rodzajem future i
łączyć je w interesujące sposoby. Na przykład możemy grupować zdarzenia, aby uniknąć
wyzwalania zbyt wielu wywołań sieciowych, ustawiać limity czasu na sekwencje długotrwałych
operacji lub ograniczać zdarzenia interfejsu użytkownika, aby uniknąć wykonywania niepotrzebnej pracy.

Widzieliśmy sekwencję elementów w Rozdziale 13, gdy przyjrzeliśmy się cechie Iterator
w sekcji ["Cecha Iterator i metoda `next`"][iterator-trait]<!--
ignore -->, ale są dwie różnice między iteratorami a asynchronicznym odbiornikiem kanału.
Pierwsza różnica to czas: iteratory są
synchroniczne, podczas gdy odbiornik kanału jest asynchroniczny. Druga różnica
to API. Pracując bezpośrednio z `Iterator`, wywołujemy jego synchroniczną
metodę `next`. Z strumieniem `trpl::Receiver` w szczególności wywołaliśmy
asynchroniczną metodę `recv` zamiast tego. Poza tym te API wydają się bardzo podobne,
a to podobieństwo nie jest przypadkiem. Strumień jest jak asynchroniczna forma
iteracji. Podczas gdy `trpl::Receiver` specjalnie czeka na otrzymanie
komunikatów, ogólne API strumienia jest znacznie szersze: dostarcza
następny element w sposób, w jaki robi to `Iterator`, ale asynchronicznie.

Podobieństwo między iteratorami a strumieniami w Ruście oznacza, że faktycznie możemy
utworzyć strumień z dowolnego iteratora. Jak z iteratorem, możemy pracować ze
strumieniem, wywołując jego metodę `next`, a następnie oczekując na wyjście, jak w Listingu
17-21, który jeszcze się nie skompiluje.

<Listing number="17-21" caption="Tworzenie strumienia z iteratora i drukowanie jego wartości" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

Zaczynamy od tablicy liczb, którą konwertujemy na iterator, a następnie
wywołujemy na nim `map`, aby podwoić wszystkie wartości. Następnie konwertujemy iterator na
strumień, używając funkcji `trpl::stream_from_iter`. Następnie przechodzimy przez
elementy w strumieniu, gdy przychodzą, za pomocą pętli `while let`.

Niestety, gdy próbujemy uruchomić kod, nie kompiluje się, ale zamiast tego
zgłasza, że nie ma dostępnej metody `next`:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

Jak wyjaśnia to wyjście, powodem błędu kompilatora jest to, że potrzebujemy
odpowiedniej cechy w zakresie, aby móc użyć metody `next`. Biorąc pod uwagę naszą dyskusję
do tej pory, możesz rozsądnie oczekiwać, że ta cecha to `Stream`, ale to
faktycznie `StreamExt`. Skrót od _extension_ (rozszerzenie), `Ext` to powszechny wzorzec w
społeczności Rusta do rozszerzania jednej cechy inną.

Cecha `Stream` definiuje interfejs niskiego poziomu, który skutecznie łączy
cechy `Iterator` i `Future`. `StreamExt` dostarcza zestaw API wyższego poziomu
na szczycie `Stream`, w tym metodę `next`, a także inne metody użytkowe
podobne do tych dostarczanych przez cechę `Iterator`. `Stream` i
`StreamExt` nie są jeszcze częścią biblioteki standardowej Rusta, ale większość skrzyń ekosystemu
używa podobnych definicji.

Poprawka błędu kompilatora polega na dodaniu instrukcji `use` dla
`trpl::StreamExt`, jak w Listingu 17-22.

<Listing number="17-22" caption="Pomyślne użycie iteratora jako podstawy dla strumienia" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

Gdy wszystkie te elementy są połączone, ten kod działa tak, jak chcemy! Co więcej,
teraz, gdy mamy `StreamExt` w zakresie, możemy użyć wszystkich jego metod
użytkowych, tak jak z iteratorami.

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
