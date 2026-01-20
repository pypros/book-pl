
<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

### Przekazywanie kontroli do środowiska wykonawczego

Przypomnij sobie z sekcji ["Nasz pierwszy program Async"][async-program]<!-- ignore -->,
że w każdym punkcie await Rust daje środowisku wykonawczemu szansę na zatrzymanie
zadania i przełączenie się na inne, jeśli future, na które czekamy, nie jest gotowe.
Odwrotność jest również prawdziwa: Rust _tylko_ zatrzymuje bloki async i przekazuje kontrolę z powrotem do
środowiska wykonawczego w punkcie await. Wszystko między punktami await jest synchroniczne.

To oznacza, że jeśli wykonujesz dużo pracy w bloku async bez punktu await,
to future zablokuje inne futures przed robieniem postępów. Możesz czasami
usłyszeć, że jest to określane jako jedno future _głodzące_ inne futures. W niektórych przypadkach
może to nie być wielką sprawą. Jednak jeśli wykonujesz jakiś rodzaj kosztownej
konfiguracji lub długotrwałej pracy, lub jeśli masz future, które będzie kontynuować wykonywanie jakiegoś
konkretnego zadania w nieskończoność, będziesz musiał pomyśleć o tym, kiedy i gdzie przekazać
kontrolę z powrotem do środowiska wykonawczego.

Zasymulujmy długotrwałą operację, aby zilustrować problem głodzenia,
a następnie zbadajmy, jak go rozwiązać. Listing 17-14 wprowadza funkcję `slow`.

<Listing number="17-14" caption="Używanie `thread::sleep` do symulowania wolnych operacji" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

Ten kod używa `std::thread::sleep` zamiast `trpl::sleep`, aby wywołanie
`slow` blokowało bieżący wątek przez pewną liczbę milisekund. Możemy
użyć `slow`, aby zastąpić rzeczywiste operacje, które są zarówno długotrwałe, jak i
blokujące.

W Listingu 17-15 używamy `slow`, aby emulować wykonywanie tego rodzaju pracy związanej z CPU w
parze futures.

<Listing number="17-15" caption="Wywołanie funkcji `slow` do symulowania wolnych operacji" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

Każde future przekazuje kontrolę z powrotem do środowiska wykonawczego tylko _po_ wykonaniu wielu
wolnych operacji. Jeśli uruchomisz ten kod, zobaczysz to wyjście:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

Jak w Listingu 17-5, gdzie użyliśmy `trpl::select` do wyścigu futures pobierających dwa
URL-e, `select` nadal kończy się, gdy tylko `a` jest gotowe. Nie ma jednak przeplatania
między wywołaniami `slow` w dwóch futures. Future `a` wykonuje całą swoją
pracę, dopóki nie zostanie oczekiwane wywołanie `trpl::sleep`, następnie future `b` wykonuje
całą swoją pracę, dopóki nie zostanie oczekiwane jego własne wywołanie `trpl::sleep`, i na koniec
future `a` się kończy. Aby pozwolić obu futures robić postępy między ich wolnymi
zadaniami, potrzebujemy punktów await, abyśmy mogli przekazać kontrolę z powrotem do środowiska wykonawczego. To
oznacza, że potrzebujemy czegoś, na co możemy czekać!

Możemy już zobaczyć ten rodzaj przekazywania w Listingu 17-15: gdybyśmy
usunęli `trpl::sleep` na końcu future `a`, zakończyłoby się ono
bez uruchomienia future `b` _w ogóle_. Spróbujmy użyć funkcji `trpl::sleep`
jako punktu wyjścia do pozwolenia operacjom przełączać się w robieniu postępów,
jak pokazano w Listingu 17-16.

<Listing number="17-16" caption="Używanie `trpl::sleep`, aby pozwolić operacjom przełączać się w robieniu postępów" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

Dodaliśmy wywołania `trpl::sleep` z punktami await między każdym wywołaniem `slow`.
Teraz praca dwóch futures jest przeplatana:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

Future `a` nadal działa przez chwilę przed przekazaniem kontroli do `b`, ponieważ
wywołuje `slow` przed wywołaniem `trpl::sleep`, ale po tym futures
zamieniają się tam i z powrotem za każdym razem, gdy jeden z nich trafi na punkt await. W tym przypadku
zrobiliśmy to po każdym wywołaniu `slow`, ale moglibyśmy podzielić pracę w
jakikolwiek sposób, który ma dla nas największy sens.

Nie chcemy jednak naprawdę _spać_ tutaj: chcemy robić postępy tak szybko,
jak to możliwe. Musimy tylko przekazać kontrolę z powrotem do środowiska wykonawczego. Możemy to zrobić
bezpośrednio, używając funkcji `trpl::yield_now`. W Listingu 17-17 zastępujemy
wszystkie te wywołania `trpl::sleep` wywołaniami `trpl::yield_now`.

<Listing number="17-17" caption="Używanie `yield_now`, aby pozwolić operacjom przełączać się w robieniu postępów" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

Ten kod jest zarówno jaśniejszy co do rzeczywistego zamiaru, jak i może być znacznie
szybszy niż używanie `sleep`, ponieważ timery, takie jak ten używany przez `sleep`, często
mają limity co do tego, jak szczegółowe mogą być. Wersja `sleep`, której używamy,
na przykład, zawsze będzie spać przez co najmniej milisekundę, nawet jeśli przekażemy jej
`Duration` jednej nanosekundy. Ponownie, nowoczesne komputery są _szybkie_: mogą zrobić wiele
w jednej milisekundzie!

To oznacza, że async może być przydatne nawet dla zadań związanych z obliczeniami, w zależności od tego,
co jeszcze robi twój program, ponieważ zapewnia użyteczne narzędzie do
strukturyzowania relacji między różnymi częściami programu (ale kosztem
narzutu maszyny stanów async). Jest to forma
_kooperatywnego wielozadaniowości_, gdzie każde future ma moc określenia, kiedy
przekazuje kontrolę za pomocą punktów await. Każde future ma zatem również
odpowiedzialność za unikanie blokowania przez zbyt długi czas. W niektórych systemach operacyjnych
opartych na Ruście dla urządzeń wbudowanych jest to _jedyny_ rodzaj wielozadaniowości!

W rzeczywistym kodzie nie będziesz zwykle naprzemiennie wywoływać funkcji z punktami await
w każdej pojedynczej linii, oczywiście. Chociaż przekazywanie kontroli w ten sposób jest
stosunkowo tanie, nie jest darmowe. W wielu przypadkach próba podzielenia
zadania związanego z obliczeniami może uczynić je znacznie wolniejszym, więc czasami lepiej
dla _ogólnej_ wydajności pozwolić operacji krótko zablokować. Zawsze
mierz, aby zobaczyć, jakie są rzeczywiste wąskie gardła wydajności twojego kodu. Podstawowa
dynamika jest jednak ważna do zapamiętania, jeśli _widzisz_ dużo pracy
dziejącej się szeregowo, której oczekiwałeś, że będzie się dziać współbieżnie!

### Budowanie własnych abstrakcji Async

Możemy również komponować futures razem, aby tworzyć nowe wzorce. Na przykład możemy
zbudować funkcję `timeout` z bloków budulcowych async, które już mamy. Gdy
skończymy, wynik będzie kolejnym blokiem budulcowym, którego moglibyśmy użyć do stworzenia
jeszcze więcej abstrakcji async.

Listing 17-18 pokazuje, jak oczekiwalibyśmy, że ten `timeout` będzie działał z wolnym
future.

<Listing number="17-18" caption="Używanie naszego wyobrażonego `timeout` do uruchomienia wolnej operacji z limitem czasu" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

Zaimplementujmy to! Na początek pomyślmy o API dla `timeout`:

- Musi być funkcją async, abyśmy mogli na nią czekać.
- Jej pierwszy parametr powinien być future do uruchomienia. Możemy uczynić go generycznym, aby
  działał z dowolnym future.
- Jej drugi parametr będzie maksymalnym czasem oczekiwania. Jeśli użyjemy `Duration`,
  ułatwi to przekazanie go do `trpl::sleep`.
- Powinna zwracać `Result`. Jeśli future zakończy się pomyślnie,
  `Result` będzie `Ok` z wartością wyprodukowaną przez future. Jeśli timeout
  upłynie pierwszy, `Result` będzie `Err` z czasem trwania, na który timeout
  czekał.

Listing 17-19 pokazuje tę deklarację.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="Definiowanie sygnatury `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

To spełnia nasze cele dla typów. Teraz pomyślmy o _zachowaniu_, którego
potrzebujemy: chcemy ścigać przekazane future z czasem trwania. Możemy użyć
`trpl::sleep`, aby utworzyć future timera z czasu trwania, i użyć `trpl::select`,
aby uruchomić ten timer z future, które wywołujący przekazuje.

W Listingu 17-20 implementujemy `timeout`, dopasowując wynik oczekiwania
`trpl::select`.

<Listing number="17-20" caption="Definiowanie `timeout` z `select` i `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

Implementacja `trpl::select` nie jest sprawiedliwa: zawsze odpytuje argumenty w
kolejności, w jakiej są przekazywane (inne implementacje `select` będą
losowo wybierać, który argument odpytać pierwszy). Zatem przekazujemy `future_to_try` do
`select` jako pierwszy, aby miało szansę się zakończyć, nawet jeśli `max_time` jest bardzo
krótkim czasem trwania. Jeśli `future_to_try` zakończy się pierwszy, `select` zwróci `Left`
z wyjściem z `future_to_try`. Jeśli `timer` zakończy się pierwszy, `select` zwróci
`Right` z wyjściem timera `()`.

Jeśli `future_to_try` się powiedzie i otrzymamy `Left(output)`, zwracamy
`Ok(output)`. Jeśli zamiast tego upłynie timer snu i otrzymamy `Right(())`,
ignorujemy `()` z `_` i zwracamy zamiast tego `Err(max_time)`.

Dzięki temu mamy działający `timeout` zbudowany z dwóch innych pomocników async. Jeśli
uruchomimy nasz kod, wydrukuje tryb niepowodzenia po upływie limitu czasu:

```text
Failed after 2 seconds
```

Ponieważ futures komponują się z innymi futures, możesz budować naprawdę potężne narzędzia
używając mniejszych bloków budulcowych async. Na przykład możesz użyć tego samego
podejścia do łączenia limitów czasu z ponownymi próbami, a z kolei użyć ich z
operacjami takimi jak wywołania sieciowe (takimi jak te w Listingu 17-5).

W praktyce zazwyczaj będziesz pracować bezpośrednio z `async` i `await`, a
drugorzędnie z funkcjami takimi jak `select` i makrami takimi jak makro `join!`,
aby kontrolować, jak najbardziej zewnętrzne futures są wykonywane.

Widzieliśmy już wiele sposobów pracy z wieloma futures jednocześnie.
Następnie przyjrzymy się, jak możemy pracować z wieloma futures w sekwencji w czasie
ze _strumieniami_.

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program
