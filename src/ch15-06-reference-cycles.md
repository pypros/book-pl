## Cykle referencji mogą powodować wycieki pamięci

Gwarancje bezpieczeństwa pamięci Rusta sprawiają, że jest trudno, ale nie niemożliwe,
przypadkowo utworzyć pamięć, która nigdy nie jest czyszczona (znaną jako _wyciek pamięci_).
Całkowite zapobieganie wyciekom pamięci nie jest jedną z gwarancji Rusta, co oznacza,
że wycieki pamięci są bezpieczne dla pamięci w Rust. Możemy zobaczyć, że Rust pozwala na wycieki pamięci
używając `Rc<T>` i `RefCell<T>`: Możliwe jest utworzenie referencji, gdzie
elementy odnoszą się do siebie nawzajem w cyklu. To tworzy wycieki pamięci, ponieważ
liczba referencji każdego elementu w cyklu nigdy nie osiągnie 0, a wartości
nigdy nie zostaną upuszczone.

### Tworzenie cyklu referencji

Spójrzmy, jak może się zdarzyć cykl referencji i jak go zapobiec,
zaczynając od definicji enuma `List` i metody `tail` w Listingu
15-25.

<Listing number="15-25" file-name="src/main.rs" caption="Definicja listy cons, która przechowuje `RefCell<T>`, abyśmy mogli modyfikować, do czego odnosi się wariant `Cons`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-25/src/main.rs:here}}
```

</Listing>

Używamy innej wariacji definicji `List` z Listingu 15-5. Drugi
element w wariancie `Cons` to teraz `RefCell<Rc<List>>`, co oznacza, że
zamiast mieć możliwość modyfikowania wartości `i32`, jak zrobiliśmy w Listingu
15-24, chcemy modyfikować wartość `List`, na którą wskazuje wariant `Cons`.
Dodajemy również metodę `tail`, aby ułatwić nam dostęp do
drugiego elementu, jeśli mamy wariant `Cons`.

W Listingu 15-26 dodajemy funkcję `main`, która używa definicji z
Listingu 15-25. Ten kod tworzy listę w `a` i listę w `b`, która wskazuje na
listę w `a`. Następnie modyfikuje listę w `a`, aby wskazywała na `b`, tworząc
cykl referencji. Są instrukcje `println!` po drodze, aby pokazać, jakie są
liczby referencji w różnych punktach tego procesu.

<Listing number="15-26" file-name="src/main.rs" caption="Tworzenie cyklu referencji dwóch wartości `List` wskazujących na siebie nawzajem">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

</Listing>

Tworzymy instancję `Rc<List>` przechowującą wartość `List` w zmiennej `a`
z początkową listą `5, Nil`. Następnie tworzymy instancję `Rc<List>` przechowującą
inną wartość `List` w zmiennej `b`, która zawiera wartość `10` i
wskazuje na listę w `a`.

Modyfikujemy `a` tak, aby wskazywało na `b` zamiast `Nil`, tworząc cykl.
Robimy to, używając metody `tail`, aby uzyskać referencję do
`RefCell<Rc<List>>` w `a`, którą umieszczamy w zmiennej `link`. Następnie używamy
metody `borrow_mut` na `RefCell<Rc<List>>`, aby zmienić wartość wewnątrz
z `Rc<List>`, który przechowuje wartość `Nil`, na `Rc<List>` w `b`.

Gdy uruchomimy ten kod, zachowując ostatni `println!` zakomentowany na
chwilę, otrzymamy to wyjście:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

Liczba referencji instancji `Rc<List>` zarówno w `a`, jak i `b` wynosi 2 po
tym, jak zmienimy listę w `a`, aby wskazywała na `b`. Na końcu `main` Rust upuszcza
zmienną `b`, co zmniejsza liczbę referencji instancji `b` `Rc<List>`
z 2 do 1. Pamięć, którą `Rc<List>` ma na stercie, nie zostanie
upuszczona w tym momencie, ponieważ jej liczba referencji wynosi 1, a nie 0. Następnie Rust upuszcza
`a`, co zmniejsza liczbę referencji instancji `a` `Rc<List>` z 2
do 1 również. Pamięć tej instancji również nie może być upuszczona, ponieważ inna
instancja `Rc<List>` nadal się do niej odnosi. Pamięć przydzielona do listy
pozostanie niezbierana na zawsze. Aby zwizualizować ten cykl referencji, utworzyliśmy
diagram na Rysunku 15-4.

<img alt="Cykl referencji list a i b" src="img/trpl15-04.svg" class="center" />

<span class="caption">Rysunek 15-4: Cykl referencji list `a` i `b`
wskazujących na siebie nawzajem</span>

Jeśli odkomentujemy ostatni `println!` i uruchomimy program, Rust spróbuje
wydrukować ten cykl z `a` wskazującym na `b` wskazujące na `a` i tak dalej, aż
przepełni stos.

W porównaniu do programu rzeczywistego konsekwencje utworzenia cyklu referencji
w tym przykładzie nie są bardzo poważne: Zaraz po utworzeniu cyklu referencji
program się kończy. Jednak jeśli bardziej złożony program alokował dużo
pamięci w cyklu i trzymał ją przez długi czas, program używałby więcej
pamięci niż potrzebuje i mógłby przytłoczyć system, powodując wyczerpanie
dostępnej pamięci.

Tworzenie cykli referencji nie jest łatwe, ale nie jest też niemożliwe.
Jeśli masz wartości `RefCell<T>`, które zawierają wartości `Rc<T>` lub podobne zagnieżdżone
kombinacje typów z wewnętrzną mutowalnością i zliczaniem referencji, musisz
zapewnić, że nie tworzysz cykli; nie możesz polegać na Rust, aby je wychwycił.
Utworzenie cyklu referencji byłoby błędem logicznym w twoim programie, który powinieneś
minimalizować za pomocą automatycznych testów, przeglądów kodu i innych praktyk rozwoju oprogramowania.

Innym rozwiązaniem unikania cykli referencji jest reorganizacja twoich struktur
danych tak, aby niektóre referencje wyrażały własność, a niektóre nie.
W rezultacie możesz mieć cykle składające się z niektórych relacji własności i
niektórych relacji nie-własności, i tylko relacje własności wpływają na
to, czy wartość może być upuszczona. W Listingu 15-25 zawsze chcemy, aby warianty `Cons`
posiadały swoją listę, więc reorganizacja struktury danych nie jest możliwa.
Spójrzmy na przykład używający grafów składających się z węzłów rodzicielskich i węzłów potomnych,
aby zobaczyć, kiedy relacje nie-własności są odpowiednim sposobem zapobiegania
cyklom referencji.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-reference-cycles-turning-an-rct-into-a-weakt"></a>

### Zapobieganie cyklom referencji za pomocą `Weak<T>`

Do tej pory pokazaliśmy, że wywołanie `Rc::clone` zwiększa
`strong_count` instancji `Rc<T>`, a instancja `Rc<T>` jest czyszczona
tylko jeśli jej `strong_count` wynosi 0. Możesz również utworzyć słabą referencję do
wartości wewnątrz instancji `Rc<T>`, wywołując `Rc::downgrade` i przekazując
referencję do `Rc<T>`. *Silne referencje* to sposób, w jaki możesz dzielić własność
instancji `Rc<T>`. *Słabe referencje* nie wyrażają relacji własności,
i ich liczba nie wpływa na to, kiedy instancja `Rc<T>` jest
czyszczona. Nie spowodują cyklu referencji, ponieważ każdy cykl obejmujący
niektóre słabe referencje zostanie przerwany, gdy liczba silnych referencji zaangażowanych
wartości wyniesie 0.

Gdy wywołujesz `Rc::downgrade`, otrzymujesz inteligentny wskaźnik typu `Weak<T>`.
Zamiast zwiększać `strong_count` w instancji `Rc<T>` o 1, wywołanie
`Rc::downgrade` zwiększa `weak_count` o 1. Typ `Rc<T>` używa
`weak_count`, aby śledzić, ile istnieje referencji `Weak<T>`, podobnie do
`strong_count`. Różnica polega na tym, że `weak_count` nie musi wynosić 0, aby
instancja `Rc<T>` została wyczyszczona.

Ponieważ wartość, do której odnosi się `Weak<T>`, mogła zostać upuszczona, aby zrobić
cokolwiek z wartością, na którą wskazuje `Weak<T>`, musisz upewnić się, że
wartość nadal istnieje. Zrób to, wywołując metodę `upgrade` na instancji `Weak<T>`,
która zwróci `Option<Rc<T>>`. Otrzymasz wynik `Some`,
jeśli wartość `Rc<T>` nie została jeszcze upuszczona, i wynik `None`, jeśli
wartość `Rc<T>` została upuszczona. Ponieważ `upgrade` zwraca `Option<Rc<T>>`,
Rust zapewni, że przypadek `Some` i przypadek `None` są obsługiwane, i
nie będzie nieprawidłowego wskaźnika.

Jako przykład, zamiast używać listy, której elementy znają tylko następny
element, utworzymy drzewo, którego elementy znają swoje elementy potomne _i_ swoje
elementy rodzicielskie.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-tree-data-structure-a-node-with-child-nodes"></a>

#### Tworzenie struktury danych drzewa

Na początek zbudujemy drzewo z węzłami, które znają swoje węzły potomne.
Utworzymy strukturę o nazwie `Node`, która przechowuje własną wartość `i32`, a także
referencje do swoich wartości potomnych `Node`:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

Chcemy, aby `Node` posiadał swoje dzieci, i chcemy dzielić tę własność ze
zmiennymi, abyśmy mogli uzyskać bezpośredni dostęp do każdego `Node` w drzewie. Aby to zrobić,
definiujemy elementy `Vec<T>` jako wartości typu `Rc<Node>`. Chcemy również
modyfikować, które węzły są dziećmi innego węzła, więc mamy `RefCell<T>` w
`children` wokół `Vec<Rc<Node>>`.

Następnie użyjemy naszej definicji struktury i utworzymy jedną instancję `Node` o nazwie
`leaf` z wartością `3` i bez dzieci, oraz inną instancję o nazwie `branch`
z wartością `5` i `leaf` jako jednym z jej dzieci, jak pokazano w Listingu 15-27.

<Listing number="15-27" file-name="src/main.rs" caption="Tworzenie węzła `leaf` bez dzieci i węzła `branch` z `leaf` jako jednym z jego dzieci">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

</Listing>

Klonujemy `Rc<Node>` w `leaf` i przechowujemy to w `branch`, co oznacza, że
`Node` w `leaf` ma teraz dwóch właścicieli: `leaf` i `branch`. Możemy przejść z
`branch` do `leaf` przez `branch.children`, ale nie ma sposobu, aby przejść z
`leaf` do `branch`. Powodem jest to, że `leaf` nie ma referencji do `branch` i
nie wie, że są powiązane. Chcemy, aby `leaf` wiedział, że `branch` jest jego
rodzicem. Zrobimy to dalej.

#### Dodawanie referencji od dziecka do jego rodzica

Aby węzeł potomny był świadomy swojego rodzica, musimy dodać pole `parent` do
naszej definicji struktury `Node`. Problem polega na decyzji, jaki powinien być typ
`parent`. Wiemy, że nie może zawierać `Rc<T>`, ponieważ to stworzyłoby
cykl referencji z `leaf.parent` wskazującym na `branch` i
`branch.children` wskazującym na `leaf`, co spowodowałoby, że ich wartości `strong_count`
nigdy nie byłyby 0.

Myśląc o relacjach w inny sposób, węzeł rodzicielski powinien posiadać swoje
dzieci: Jeśli węzeł rodzicielski jest upuszczany, jego węzły potomne powinny być również upuszczone.
Jednak dziecko nie powinno posiadać swojego rodzica: Jeśli upuścimy węzeł potomny,
rodzic powinien nadal istnieć. To jest przypadek dla słabych referencji!

Więc zamiast `Rc<T>` uczynimy typ `parent` używającym `Weak<T>`,
konkretnie `RefCell<Weak<Node>>`. Teraz nasza definicja struktury `Node` wygląda
tak:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

Węzeł będzie mógł odwoływać się do swojego węzła rodzicielskiego, ale nie posiada swojego rodzica. W
Listingu 15-28 aktualizujemy `main`, aby używać tej nowej definicji, aby węzeł `leaf`
miał sposób odwoływania się do swojego rodzica, `branch`.

<Listing number="15-28" file-name="src/main.rs" caption="Węzeł `leaf` ze słabą referencją do swojego węzła rodzicielskiego, `branch`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

</Listing>

Tworzenie węzła `leaf` wygląda podobnie do Listingu 15-27 z wyjątkiem
pola `parent`: `leaf` zaczyna się bez rodzica, więc tworzymy nową,
pustą instancję referencji `Weak<Node>`.

W tym momencie, gdy próbujemy uzyskać referencję do rodzica `leaf` używając
metody `upgrade`, otrzymujemy wartość `None`. Widzimy to w wyjściu z
pierwszej instrukcji `println!`:

```text
leaf parent = None
```

Gdy tworzymy węzeł `branch`, będzie również miał nową referencję `Weak<Node>`
w polu `parent`, ponieważ `branch` nie ma węzła rodzicielskiego.
Nadal mamy `leaf` jako jedno z dzieci `branch`. Gdy mamy instancję `Node`
w `branch`, możemy zmodyfikować `leaf`, aby dać mu referencję `Weak<Node>`
do jego rodzica. Używamy metody `borrow_mut` na `RefCell<Weak<Node>>` w
polu `parent` `leaf`, a następnie używamy funkcji `Rc::downgrade`, aby
utworzyć referencję `Weak<Node>` do `branch` z `Rc<Node>` w `branch`.

Gdy drukujemy rodzica `leaf` ponownie, tym razem otrzymamy wariant `Some`
przechowujący `branch`: Teraz `leaf` może uzyskać dostęp do swojego rodzica! Gdy drukujemy `leaf`,
również unikamy cyklu, który ostatecznie zakończył się przepełnieniem stosu, jak mieliśmy w
Listingu 15-26; referencje `Weak<Node>` są drukowane jako `(Weak)`:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

Brak nieskończonego wyjścia wskazuje, że ten kod nie utworzył cyklu referencji.
Możemy również to stwierdzić, patrząc na wartości, które otrzymujemy z wywołania
`Rc::strong_count` i `Rc::weak_count`.

#### Wizualizacja zmian `strong_count` i `weak_count`

Spójrzmy, jak wartości `strong_count` i `weak_count` instancji `Rc<Node>`
zmieniają się przez utworzenie nowego wewnętrznego zakresu i przeniesienie utworzenia
`branch` do tego zakresu. Dzięki temu możemy zobaczyć, co się dzieje, gdy `branch` jest
tworzony, a następnie upuszczany, gdy wychodzi poza zakres. Modyfikacje są pokazane
w Listingu 15-29.

<Listing number="15-29" file-name="src/main.rs" caption="Tworzenie `branch` w wewnętrznym zakresie i badanie liczb silnych i słabych referencji">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

</Listing>

Po utworzeniu `leaf` jego `Rc<Node>` ma silną liczbę 1 i słabą
liczbę 0. W wewnętrznym zakresie tworzymy `branch` i kojarzymy go z
`leaf`, w którym to momencie, gdy drukujemy liczby, `Rc<Node>` w `branch`
będzie miał silną liczbę 1 i słabą liczbę 1 (dla `leaf.parent` wskazującego
na `branch` z `Weak<Node>`). Gdy drukujemy liczby w `leaf`, zobaczymy,
że będzie miał silną liczbę 2, ponieważ `branch` ma teraz klon
`Rc<Node>` `leaf` przechowywany w `branch.children`, ale nadal będzie miał słabą
liczbę 0.

Gdy wewnętrzny zakres się kończy, `branch` wychodzi poza zakres, a silna liczba
`Rc<Node>` zmniejsza się do 0, więc jego `Node` jest upuszczany. Słaba liczba 1
z `leaf.parent` nie ma wpływu na to, czy `Node` jest upuszczany, więc
nie otrzymujemy żadnych wycieków pamięci!

Jeśli spróbujemy uzyskać dostęp do rodzica `leaf` po zakończeniu zakresu, otrzymamy
ponownie `None`. Na końcu programu `Rc<Node>` w `leaf` ma silną
liczbę 1 i słabą liczbę 0, ponieważ zmienna `leaf` jest teraz jedyną
referencją do `Rc<Node>` ponownie.

Cała logika, która zarządza licznikami i upuszczaniem wartości, jest wbudowana w
`Rc<T>` i `Weak<T>` oraz ich implementacje cechy `Drop`. Przez
określenie, że relacja od dziecka do jego rodzica powinna być
referencją `Weak<T>` w definicji `Node`, możesz mieć węzły rodzicielskie
wskazujące na węzły potomne i odwrotnie bez tworzenia cyklu referencji
i wycieków pamięci.

## Podsumowanie

Ten rozdział omówił, jak używać inteligentnych wskaźników do tworzenia różnych gwarancji i
kompromisów od tych, które Rust tworzy domyślnie ze zwykłymi referencjami.
Typ `Box<T>` ma znany rozmiar i wskazuje na dane alokowane na stercie.
Typ `Rc<T>` śledzi liczbę referencji do danych na stercie, aby
dane mogły mieć wielu właścicieli. Typ `RefCell<T>` z jego wewnętrzną
mutowalnością daje nam typ, którego możemy użyć, gdy potrzebujemy niemutowalnego typu, ale
musimy zmienić wewnętrzną wartość tego typu; wymusza również zasady
pożyczania w czasie wykonania zamiast w czasie kompilacji.

Omówiliśmy również cechy `Deref` i `Drop`, które umożliwiają wiele
funkcjonalności inteligentnych wskaźników. Zbadaliśmy cykle referencji, które mogą powodować
wycieki pamięci i jak im zapobiegać używając `Weak<T>`.

Jeśli ten rozdział wzbudził twoje zainteresowanie i chcesz zaimplementować własne
inteligentne wskaźniki, sprawdź ["The Rustonomicon"][nomicon] dla bardziej użytecznych
informacji.

Następnie porozmawiamy o współbieżności w Rust. Dowiesz się nawet o kilku nowych
inteligentnych wskaźnikach.

[nomicon]: ../nomicon/index.html
