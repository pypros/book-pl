## Zwięzły przepływ sterowania z `if let` i `let...else`

Składnia `if let` pozwala ci połączyć `if` i `let` w mniej rozwlekły sposób
obsługi wartości, które pasują do jednego wzorca, ignorując resztę. Rozważ
program w Listingu 6-6, który dopasowuje wartość `Option<u8>` w zmiennej
`config_max`, ale chce tylko wykonać kod, jeśli wartość jest wariantem `Some`.

<Listing number="6-6" caption="`match`, który dba tylko o wykonanie kodu, gdy wartość jest `Some`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

Jeśli wartość jest `Some`, wypisujemy wartość w wariancie `Some` przez związanie
wartości ze zmienną `max` we wzorcu. Nie chcemy nic robić
z wartością `None`. Aby zaspokoić wyrażenie `match`, musimy dodać `_ =>
()` po przetworzeniu tylko jednego wariantu, co jest irytującym kodem szablonowym do
dodania.

Zamiast tego moglibyśmy napisać to w krótszy sposób używając `if let`. Następujący
kod zachowuje się tak samo jak `match` w Listingu 6-6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

Składnia `if let` przyjmuje wzorzec i wyrażenie oddzielone znakiem równości.
Działa w ten sam sposób co `match`, gdzie wyrażenie jest podawane do
`match`, a wzorzec jest jego pierwszym ramieniem. W tym przypadku wzorcem jest
`Some(max)`, a `max` wiąże się z wartością wewnątrz `Some`. Możemy następnie
użyć `max` w ciele bloku `if let` w ten sam sposób, w jaki użyliśmy `max` w
odpowiednim ramieniu `match`. Kod w bloku `if let` uruchamia się tylko, jeśli
wartość pasuje do wzorca.

Używanie `if let` oznacza mniej pisania, mniej wcięć i mniej kodu szablonowego.
Jednak tracisz wyczerpujące sprawdzanie, które wymusza `match`, zapewniając, że
nie zapominasz o obsłudze żadnych przypadków. Wybór między `match` a `if
let` zależy od tego, co robisz w twojej konkretnej sytuacji i czy
zyskanie zwięzłości jest odpowiednim kompromisem za utratę wyczerpującego sprawdzania.

Innymi słowy, możesz myśleć o `if let` jako o cukrze składniowym dla `match`, który
uruchamia kod, gdy wartość pasuje do jednego wzorca, a następnie ignoruje wszystkie inne wartości.

Możemy dołączyć `else` z `if let`. Blok kodu, który idzie z
`else`, jest taki sam jak blok kodu, który poszedłby z przypadkiem `_` w
wyrażeniu `match`, które jest równoważne `if let` i `else`. Przypomnij sobie
definicję enuma `Coin` w Listingu 6-4, gdzie wariant `Quarter` również przechowywał
wartość `UsState`. Gdybyśmy chcieli policzyć wszystkie monety nie będące ćwierćdolarówkami, które widzimy, jednocześnie
ogłaszając stan ćwierćdolarówek, moglibyśmy to zrobić za pomocą wyrażenia `match`,
tak:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

Lub moglibyśmy użyć wyrażenia `if let` i `else`, tak:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

## Pozostawanie na "szczęśliwej ścieżce" z `let...else`

Powszechnym wzorcem jest wykonanie jakiegoś obliczenia, gdy wartość jest obecna, i
zwrócenie wartości domyślnej w przeciwnym razie. Kontynuując nasz przykład monet z
wartością `UsState`, gdybyśmy chcieli powiedzieć coś zabawnego w zależności od tego, jak stary jest
stan na ćwierćdolarówce, moglibyśmy wprowadzić metodę na `UsState` do sprawdzenia
wieku stanu, tak:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

Następnie moglibyśmy użyć `if let` do dopasowania typu monety, wprowadzając zmienną `state`
wewnątrz ciała warunku, jak w Listingu 6-7.

<Listing number="6-7" caption="Sprawdzanie, czy stan istniał w 1900 roku przez użycie warunków zagnieżdżonych wewnątrz `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

To załatwia sprawę, ale przesuwa pracę do ciała instrukcji `if
let`, a jeśli praca do wykonania jest bardziej skomplikowana, może być
trudno śledzić dokładnie, jak odnoszą się gałęzie najwyższego poziomu. Moglibyśmy również wykorzystać
fakt, że wyrażenia produkują wartość albo do wyprodukowania
`state` z `if let`, albo do wczesnego powrotu, jak w Listingu 6-8. (Możesz zrobić
coś podobnego również z `match`.)

<Listing number="6-8" caption="Używanie `if let` do wyprodukowania wartości lub wczesnego powrotu">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

To jest trochę irytujące do śledzenia na swój sposób! Jedna gałąź `if
let` produkuje wartość, a druga całkowicie zwraca z funkcji.

Aby uczynić ten powszechny wzorzec przyjemniejszym do wyrażenia, Rust ma `let...else`.
Składnia `let...else` przyjmuje wzorzec po lewej stronie i wyrażenie po
prawej, bardzo podobnie do `if let`, ale nie ma gałęzi `if`, tylko gałąź
`else`. Jeśli wzorzec pasuje, zwiąże wartość ze wzorca
w zewnętrznym zakresie. Jeśli wzorzec _nie_ pasuje, program przejdzie do
gałęzi `else`, która musi zwrócić z funkcji.

W Listingu 6-9 możesz zobaczyć, jak Listing 6-8 wygląda, gdy używa `let...else` w
miejscu `if let`.

<Listing number="6-9" caption="Używanie `let...else` do wyjaśnienia przepływu przez funkcję">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

Zauważ, że pozostaje na "szczęśliwej ścieżce" w głównym ciele funkcji w ten
sposób, bez znacząco różnego przepływu sterowania dla dwóch gałęzi, jak
robiło to `if let`.

Jeśli masz sytuację, w której twój program ma logikę, która jest zbyt rozwlekła do
wyrażenia używając `match`, pamiętaj, że `if let` i `let...else` są również w twoim
zestawie narzędzi Rusta.

## Podsumowanie

Omówiliśmy teraz, jak używać enumów do tworzenia niestandardowych typów, które mogą być jednym z
zestawu wyliczonych wartości. Pokazaliśmy, jak typ `Option<T>` biblioteki standardowej
pomaga ci używać systemu typów do zapobiegania błędom. Gdy wartości enumów mają
dane wewnątrz nich, możesz użyć `match` lub `if let` do wydobycia i użycia tych
wartości, w zależności od tego, ile przypadków musisz obsłużyć.

Twoje programy Rust mogą teraz wyrażać koncepcje w twojej domenie używając struktur i
enumów. Tworzenie niestandardowych typów do użycia w twoim API zapewnia bezpieczeństwo typów:
Kompilator upewni się, że twoje funkcje otrzymują tylko wartości typu, którego każda
funkcja oczekuje.

Aby zapewnić dobrze zorganizowane API dla twoich użytkowników, które jest proste
w użyciu i eksponuje tylko dokładnie to, czego twoi użytkownicy będą potrzebować, przejdźmy teraz do
modułów Rusta.
