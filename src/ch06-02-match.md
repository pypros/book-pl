<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## Konstrukcja przepływu sterowania `match`

Rust ma niezwykle potężną konstrukcję przepływu sterowania o nazwie `match`, która
pozwala ci porównać wartość z serią wzorców, a następnie wykonać
kod na podstawie tego, który wzorzec pasuje. Wzorce mogą składać się z wartości literalnych,
nazw zmiennych, symboli wieloznacznych i wielu innych rzeczy; [Rozdział
19][ch19-00-patterns]<!-- ignore --> omawia wszystkie różne rodzaje wzorców
i co robią. Moc `match` pochodzi z ekspresyjności
wzorców i faktu, że kompilator potwierdza, że wszystkie możliwe przypadki są
obsłużone.

Pomyśl o wyrażeniu `match` jak o maszynie sortującej monety: Monety ślizgają się
w dół toru z otworami o różnych rozmiarach wzdłuż niego, a każda moneta wpada przez
pierwszy otwór, który napotka i do którego pasuje. W ten sam sposób wartości przechodzą
przez każdy wzorzec w `match`, a przy pierwszym wzorcu, do którego wartość "pasuje",
wartość wpada do powiązanego bloku kodu, aby być użyta podczas wykonania.

Mówiąc o monetach, użyjmy ich jako przykładu używając `match`! Możemy napisać
funkcję, która przyjmuje nieznaną monetę amerykańską i, w podobny sposób jak maszyna
licząca, określa, która to moneta i zwraca jej wartość w centach, jak pokazano
w Listingu 6-3.

<Listing number="6-3" caption="Enum i wyrażenie `match`, które ma warianty enuma jako swoje wzorce">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

Rozłóżmy `match` w funkcji `value_in_cents`. Najpierw wymieniamy
słowo kluczowe `match`, po którym następuje wyrażenie, którym w tym przypadku jest wartość
`coin`. To wydaje się bardzo podobne do wyrażenia warunkowego używanego z `if`, ale
jest duża różnica: Z `if` warunek musi ewaluować do
wartości logicznej, ale tutaj może być dowolnym typem. Typ `coin` w tym przykładzie
to enum `Coin`, który zdefiniowaliśmy w pierwszej linii.

Następnie są ramiona `match`. Ramię ma dwie części: wzorzec i jakiś kod.
Pierwsze ramię tutaj ma wzorzec, który jest wartością `Coin::Penny`, a następnie operator `=>`,
który oddziela wzorzec i kod do uruchomienia. Kod w tym przypadku
jest tylko wartością `1`. Każde ramię jest oddzielone od następnego przecinkiem.

Gdy wyrażenie `match` się wykonuje, porównuje wynikową wartość z
wzorcem każdego ramienia, po kolei. Jeśli wzorzec pasuje do wartości, kod
powiązany z tym wzorcem jest wykonywany. Jeśli ten wzorzec nie pasuje do
wartości, wykonanie kontynuuje do następnego ramienia, podobnie jak w maszynie sortującej monety.
Możemy mieć tyle ramion, ile potrzebujemy: W Listingu 6-3 nasz `match` ma cztery ramiona.

Kod powiązany z każdym ramieniem jest wyrażeniem, a wynikowa wartość
wyrażenia w pasującym ramieniu jest wartością, która jest zwracana dla
całego wyrażenia `match`.

Zazwyczaj nie używamy nawiasów klamrowych, jeśli kod ramienia match jest krótki, jak jest
w Listingu 6-3, gdzie każde ramię po prostu zwraca wartość. Jeśli chcesz uruchomić wiele
linii kodu w ramieniu match, musisz użyć nawiasów klamrowych, a przecinek
następujący po ramieniu jest wtedy opcjonalny. Na przykład następujący kod wypisuje
"Lucky penny!" za każdym razem, gdy metoda jest wywoływana z `Coin::Penny`, ale nadal
zwraca ostatnią wartość bloku, `1`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Wzorce, które wiążą się z wartościami

Inną użyteczną cechą ramion match jest to, że mogą wiązać się z częściami
wartości, które pasują do wzorca. W ten sposób możemy wydobyć wartości z
wariantów enuma.

Jako przykład zmieńmy jeden z naszych wariantów enuma, aby przechowywał dane wewnątrz niego.
Od 1999 do 2008 roku Stany Zjednoczone biły ćwierćdolarówki z różnymi
projektami dla każdego z 50 stanów po jednej stronie. Żadne inne monety nie otrzymały projektów
stanowych, więc tylko ćwierćdolarówki mają tę dodatkową wartość. Możemy dodać tę informację do
naszego `enum` przez zmianę wariantu `Quarter`, aby zawierał wartość `UsState`
przechowywaną wewnątrz niego, co zrobiliśmy w Listingu 6-4.

<Listing number="6-4" caption="Enum `Coin`, w którym wariant `Quarter` również przechowuje wartość `UsState`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

Wyobraźmy sobie, że przyjaciel próbuje zebrać wszystkie 50 ćwierćdolarówek stanowych. Podczas gdy
sortujemy naszą drobną resztę według typu monety, będziemy również wywoływać nazwę
stanu powiązanego z każdą ćwierćdolarówką, aby jeśli jest to taka, której nasz przyjaciel nie ma,
mógł dodać ją do swojej kolekcji.

W wyrażeniu match dla tego kodu dodajemy zmienną o nazwie `state` do
wzorca, który pasuje do wartości wariantu `Coin::Quarter`. Gdy
`Coin::Quarter` pasuje, zmienna `state` zwiąże się z wartością
stanu tej ćwierćdolarówki. Następnie możemy użyć `state` w kodzie dla tego ramienia, tak:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

Gdybyśmy wywołali `value_in_cents(Coin::Quarter(UsState::Alaska))`, `coin`
byłby `Coin::Quarter(UsState::Alaska)`. Gdy porównamy tę wartość z każdym
z ramion match, żadne z nich nie pasuje, dopóki nie dotrzemy do `Coin::Quarter(state)`. W
tym momencie wiązanie dla `state` będzie wartością `UsState::Alaska`. Możemy
następnie użyć tego wiązania w wyrażeniu `println!`, uzyskując w ten sposób wewnętrzną
wartość stanu z wariantu enuma `Coin` dla `Quarter`.

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### Wzorzec `match` dla `Option<T>`

W poprzedniej sekcji chcieliśmy uzyskać wewnętrzną wartość `T` z przypadku `Some`
podczas używania `Option<T>`; możemy również obsłużyć `Option<T>` używając `match`, jak
zrobiliśmy z enumem `Coin`! Zamiast porównywać monety, będziemy porównywać
warianty `Option<T>`, ale sposób, w jaki działa wyrażenie `match`, pozostaje taki
sam.

Powiedzmy, że chcemy napisać funkcję, która przyjmuje `Option<i32>` i, jeśli
jest wartość wewnątrz, dodaje 1 do tej wartości. Jeśli nie ma wartości wewnątrz,
funkcja powinna zwrócić wartość `None` i nie próbować wykonywać żadnych
operacji.

Ta funkcja jest bardzo łatwa do napisania dzięki `match` i będzie wyglądać jak
Listing 6-5.

<Listing number="6-5" caption="Funkcja, która używa wyrażenia `match` na `Option<i32>`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

Zbadajmy pierwsze wykonanie `plus_one` bardziej szczegółowo. Gdy wywołujemy
`plus_one(five)`, zmienna `x` w ciele `plus_one` będzie miała
wartość `Some(5)`. Następnie porównujemy to z każdym ramieniem match:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Wartość `Some(5)` nie pasuje do wzorca `None`, więc kontynuujemy do
następnego ramienia:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

Czy `Some(5)` pasuje do `Some(i)`? Tak! Mamy ten sam wariant. `i`
wiąże się z wartością zawartą w `Some`, więc `i` przyjmuje wartość `5`. Kod w
ramieniu match jest następnie wykonywany, więc dodajemy 1 do wartości `i` i tworzymy
nową wartość `Some` z naszą sumą `6` wewnątrz.

Teraz rozważmy drugie wywołanie `plus_one` w Listingu 6-5, gdzie `x` jest
`None`. Wchodzimy do `match` i porównujemy z pierwszym ramieniem:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Pasuje! Nie ma wartości do dodania, więc program zatrzymuje się i zwraca
wartość `None` po prawej stronie `=>`. Ponieważ pierwsze ramię pasowało, żadne inne
ramiona nie są porównywane.

Łączenie `match` i enumów jest użyteczne w wielu sytuacjach. Zobaczysz ten
wzorzec często w kodzie Rusta: `match` przeciwko enumowi, zwiąż zmienną z
danymi wewnątrz, a następnie wykonaj kod na tej podstawie. To jest trochę trudne na początku, ale
gdy się do tego przyzwyczaisz, będziesz żałować, że nie masz tego we wszystkich językach. Jest
konsekwentnie ulubionym przez użytkowników.

### Dopasowania są wyczerpujące

Jest jeszcze jeden aspekt `match`, który musimy omówić: Wzorce ramion muszą
pokrywać wszystkie możliwości. Rozważ tę wersję naszej funkcji `plus_one`,
która ma błąd i się nie skompiluje:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

Nie obsłużyliśmy przypadku `None`, więc ten kod spowoduje błąd. Na szczęście jest to
błąd, który Rust wie, jak wychwycić. Jeśli spróbujemy skompilować ten kod, otrzymamy ten
błąd:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

Rust wie, że nie pokryliśmy każdego możliwego przypadku i nawet wie, który
wzorzec zapomnieliśmy! Dopasowania w Rust są _wyczerpujące_: Musimy wyczerpać każdą ostatnią
możliwość, aby kod był poprawny. Szczególnie w przypadku
`Option<T>`, gdy Rust zapobiega nam zapomnieniu o jawnej obsłudze przypadku
`None`, chroni nas przed założeniem, że mamy wartość, gdy możemy
mieć null, czyniąc w ten sposób błąd wartości miliarda dolarów omówiony wcześniej niemożliwym.

### Wzorce przechwytujące wszystko i symbol zastępczy `_`

Używając enumów, możemy również podjąć specjalne działania dla kilku konkretnych wartości, ale
dla wszystkich innych wartości podjąć jedną domyślną akcję. Wyobraź sobie, że implementujemy grę,
w której, jeśli wyrzucisz 3 na rzucie kością, twój gracz się nie porusza, ale zamiast tego
dostaje fantazyjny nowy kapelusz. Jeśli wyrzucisz 7, twój gracz traci fantazyjny kapelusz. Dla wszystkich
innych wartości twój gracz przesuwa się o tę liczbę pól na planszy gry. Oto
`match`, który implementuje tę logikę, z wynikiem rzutu kością
zakodowanym na stałe zamiast wartości losowej, a cała inna logika reprezentowana przez
funkcje bez ciał, ponieważ faktyczne ich zaimplementowanie jest poza zakresem
tego przykładu:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

Dla pierwszych dwóch ramion wzorce są wartościami literalnymi `3` i `7`. Dla
ostatniego ramienia, które pokrywa każdą inną możliwą wartość, wzorcem jest
zmienna, którą wybraliśmy nazwać `other`. Kod, który działa dla ramienia `other`,
używa zmiennej przez przekazanie jej do funkcji `move_player`.

Ten kod się kompiluje, mimo że nie wylistowaliśmy wszystkich możliwych wartości, jakie
`u8` może mieć, ponieważ ostatni wzorzec będzie pasował do wszystkich wartości nie wymienionych
konkretnie. Ten wzorzec przechwytujący wszystko spełnia wymaganie, że `match` musi być
wyczerpujący. Zauważ, że musimy umieścić ramię przechwytujące wszystko na końcu, ponieważ
wzorce są ewaluowane po kolei. Gdybyśmy umieścili ramię przechwytujące wszystko wcześniej,
inne ramiona nigdy by się nie uruchomiły, więc Rust ostrzeże nas, jeśli dodamy ramiona po
przechwytującym wszystko!

Rust ma również wzorzec, którego możemy użyć, gdy chcemy przechwytywać wszystko, ale nie chcemy
_używać_ wartości we wzorcu przechwytującym wszystko: `_` jest specjalnym wzorcem, który pasuje
do dowolnej wartości i nie wiąże się z tą wartością. To mówi Rustowi, że nie zamierzamy
używać wartości, więc Rust nie ostrzeże nas o nieużywanej zmiennej.

Zmieńmy zasady gry: Teraz, jeśli wyrzucisz cokolwiek innego niż 3 lub
7, musisz rzucić ponownie. Nie potrzebujemy już używać wartości przechwytującej wszystko, więc
możemy zmienić nasz kod, aby użyć `_` zamiast zmiennej o nazwie `other`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

Ten przykład również spełnia wymaganie wyczerpywalności, ponieważ jawnie
ignorujemy wszystkie inne wartości w ostatnim ramieniu; nie zapomnieliśmy o niczym.

Na koniec zmienimy zasady gry jeszcze raz, tak aby nic innego
nie działo się w twojej turze, jeśli wyrzucisz cokolwiek innego niż 3 lub 7. Możemy wyrazić
to używając wartości jednostkowej (pustego typu krotki, o którym wspomnieliśmy w sekcji ["Typ
krotka"][tuples]<!-- ignore -->) jako kodu, który idzie z ramieniem `_`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

Tutaj mówimy Rustowi jawnie, że nie zamierzamy używać żadnej innej wartości,
która nie pasuje do wzorca we wcześniejszym ramieniu, i nie chcemy uruchamiać żadnego
kodu w tym przypadku.

Jest więcej o wzorcach i dopasowywaniu, które omówimy w [Rozdziale
19][ch19-00-patterns]<!-- ignore -->. Na razie przejdziemy do
składni `if let`, która może być użyteczna w sytuacjach, gdzie wyrażenie `match`
jest trochę rozwlekłe.

[tuples]: ch03-02-data-types.html#the-tuple-type
[ch19-00-patterns]: ch19-00-patterns.html
