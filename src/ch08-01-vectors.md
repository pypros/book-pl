## Przechowywanie list wartości za pomocą wektorów

Pierwszym typem kolekcji, który omówimy, jest `Vec<T>`, znany również jako wektor.
Wektory pozwalają ci przechowywać więcej niż jedną wartość w pojedynczej strukturze danych, która
umieszcza wszystkie wartości obok siebie w pamięci. Wektory mogą przechowywać tylko wartości
tego samego typu. Są użyteczne, gdy masz listę elementów, takich jak
linie tekstu w pliku lub ceny przedmiotów w koszyku zakupowym.

### Tworzenie nowego wektora

Aby utworzyć nowy, pusty wektor, wywołujemy funkcję `Vec::new`, jak pokazano w
Listingu 8-1.

<Listing number="8-1" caption="Tworzenie nowego, pustego wektora do przechowywania wartości typu `i32`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

Zauważ, że dodaliśmy tutaj adnotację typu. Ponieważ nie wstawiamy żadnych
wartości do tego wektora, Rust nie wie, jakiego rodzaju elementy zamierzamy
przechowywać. To jest ważny punkt. Wektory są implementowane używając generyków;
omówimy, jak używać generyków z własnymi typami w Rozdziale 10. Na razie
wiedz, że typ `Vec<T>` dostarczony przez bibliotekę standardową może przechowywać dowolny typ.
Gdy tworzymy wektor do przechowywania konkretnego typu, możemy określić typ w
nawiasach kątowych. W Listingu 8-1 powiedzieliśmy Rustowi, że `Vec<T>` w `v` będzie
przechowywać elementy typu `i32`.

Częściej utworzysz `Vec<T>` z początkowymi wartościami, a Rust wywnioskuje
typ wartości, którą chcesz przechować, więc rzadko musisz robić tę adnotację
typu. Rust wygodnie zapewnia makro `vec!`, które utworzy
nowy wektor, który przechowuje wartości, które mu podasz. Listing 8-2 tworzy nowy
`Vec<i32>`, który przechowuje wartości `1`, `2` i `3`. Typ całkowity to `i32`,
ponieważ to jest domyślny typ całkowity, jak omówiliśmy w sekcji ["Typy
danych"][data-types]<!-- ignore --> Rozdziału 3.

<Listing number="8-2" caption="Tworzenie nowego wektora zawierającego wartości">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

Ponieważ podaliśmy początkowe wartości `i32`, Rust może wywnioskować, że typ `v`
to `Vec<i32>`, i adnotacja typu nie jest konieczna. Następnie przyjrzymy się, jak
modyfikować wektor.

### Aktualizowanie wektora

Aby utworzyć wektor, a następnie dodać do niego elementy, możemy użyć metody `push`,
jak pokazano w Listingu 8-3.

<Listing number="8-3" caption="Używanie metody `push` do dodawania wartości do wektora">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

Jak z każdą zmienną, jeśli chcemy móc zmienić jej wartość, musimy
uczynić ją mutowalną używając słowa kluczowego `mut`, jak omówiono w Rozdziale 3. Liczby,
które umieszczamy wewnątrz, są wszystkie typu `i32`, a Rust wywnioskuje to z danych, więc
nie potrzebujemy adnotacji `Vec<i32>`.

### Odczytywanie elementów wektorów

Są dwa sposoby odwoływania się do wartości przechowywanej w wektorze: przez indeksowanie lub przez
użycie metody `get`. W następujących przykładach adnotowaliśmy typy
wartości, które są zwracane z tych funkcji dla dodatkowej jasności.

Listing 8-4 pokazuje obie metody dostępu do wartości w wektorze, ze składnią
indeksowania i metodą `get`.

<Listing number="8-4" caption="Używanie składni indeksowania i metody `get` do dostępu do elementu w wektorze">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

Zauważ kilka szczegółów tutaj. Używamy wartości indeksu `2`, aby uzyskać trzeci element,
ponieważ wektory są indeksowane liczbami, zaczynając od zera. Używanie `&` i `[]`
daje nam referencję do elementu pod wartością indeksu. Gdy używamy metody `get`
z indeksem przekazanym jako argument, otrzymujemy `Option<&T>`, którego możemy
użyć z `match`.

Rust zapewnia te dwa sposoby odwoływania się do elementu, abyś mógł wybrać, jak
program zachowuje się, gdy próbujesz użyć wartości indeksu poza zakresem
istniejących elementów. Jako przykład zobaczmy, co się dzieje, gdy mamy wektor
pięciu elementów, a następnie próbujemy uzyskać dostęp do elementu pod indeksem 100 za pomocą każdej
techniki, jak pokazano w Listingu 8-5.

<Listing number="8-5" caption="Próba dostępu do elementu pod indeksem 100 w wektorze zawierającym pięć elementów">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

Gdy uruchomimy ten kod, pierwsza metoda `[]` spowoduje panikę programu,
ponieważ odnosi się do nieistniejącego elementu. Ta metoda jest najlepiej używana, gdy
chcesz, aby twój program się zawiesił, jeśli jest próba dostępu do elementu poza
końcem wektora.

Gdy metoda `get` otrzyma indeks, który jest poza wektorem, zwraca
`None` bez paniki. Użyłbyś tej metody, jeśli dostęp do elementu
poza zakresem wektora może się zdarzyć okazjonalnie w normalnych
okolicznościach. Twój kod będzie wtedy miał logikę do obsługi posiadania albo
`Some(&element)`, albo `None`, jak omówiono w Rozdziale 6. Na przykład indeks
mógłby pochodzić od osoby wprowadzającej liczbę. Jeśli przypadkowo wprowadzi
liczbę, która jest zbyt duża, a program otrzyma wartość `None`, możesz powiedzieć
użytkownikowi, ile elementów jest w bieżącym wektorze i dać mu kolejną szansę na
wprowadzenie poprawnej wartości. Byłoby to bardziej przyjazne dla użytkownika niż zawieszenie programu
z powodu literówki!

Gdy program ma poprawną referencję, sprawdzacz wypożyczeń wymusza
zasady własności i wypożyczania (omówione w Rozdziale 4), aby zapewnić, że ta
referencja i wszelkie inne referencje do zawartości wektora pozostają poprawne.
Przypomnij sobie zasadę, która mówi, że nie możesz mieć mutowalnych i niemutowalnych referencji w
tym samym zakresie. Ta zasada ma zastosowanie w Listingu 8-6, gdzie trzymamy niemutowalną
referencję do pierwszego elementu w wektorze i próbujemy dodać element na
końcu. Ten program nie zadziała, jeśli również spróbujemy odwołać się do tego elementu później w
funkcji.

<Listing number="8-6" caption="Próba dodania elementu do wektora podczas trzymania referencji do elementu">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

Kompilacja tego kodu spowoduje ten błąd:

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

Kod w Listingu 8-6 może wyglądać, jakby powinien działać: Dlaczego referencja
do pierwszego elementu miałaby dbać o zmiany na końcu wektora? Ten błąd wynika
ze sposobu działania wektorów: Ponieważ wektory umieszczają wartości obok siebie
w pamięci, dodanie nowego elementu na końcu wektora może wymagać
alokacji nowej pamięci i skopiowania starych elementów do nowej przestrzeni, jeśli nie
ma wystarczająco miejsca, aby umieścić wszystkie elementy obok siebie tam, gdzie wektor
jest obecnie przechowywany. W tym przypadku referencja do pierwszego elementu wskazywałaby
na zdealokowaną pamięć. Zasady wypożyczania zapobiegają programom
znalezieniu się w tej sytuacji.

> Uwaga: Po więcej szczegółów implementacji typu `Vec<T>`, zobacz ["The
> Rustonomicon"][nomicon].

### Iterowanie po wartościach w wektorze

Aby uzyskać dostęp do każdego elementu w wektorze po kolei, iterowalibyśmy przez wszystkie
elementy, zamiast używać indeksów do dostępu po jednym na raz. Listing 8-7 pokazuje, jak
użyć pętli `for`, aby uzyskać niemutowalne referencje do każdego elementu w wektorze
wartości `i32` i je wypisać.

<Listing number="8-7" caption="Wypisywanie każdego elementu w wektorze przez iterowanie po elementach używając pętli `for`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

Możemy również iterować po mutowalnych referencjach do każdego elementu w mutowalnym wektorze,
aby wprowadzić zmiany do wszystkich elementów. Pętla `for` w Listingu 8-8
doda `50` do każdego elementu.

<Listing number="8-8" caption="Iterowanie po mutowalnych referencjach do elementów w wektorze">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

Aby zmienić wartość, do której odnosi się mutowalna referencja, musimy użyć
operatora dereferencji `*`, aby dotrzeć do wartości w `i`, zanim będziemy mogli użyć operatora `+=`.
Będziemy rozmawiać więcej o operatorze dereferencji w sekcji ["Podążanie za
referencją do wartości"][deref]<!-- ignore --> Rozdziału 15.

Iterowanie po wektorze, czy to niemutowalnie, czy mutowalnie, jest bezpieczne dzięki
zasadom sprawdzacza wypożyczeń. Gdybyśmy próbowali wstawić lub usunąć elementy w ciałach
pętli `for` w Listingu 8-7 i Listingu 8-8, otrzymalibyśmy błąd kompilatora
podobny do tego, który otrzymaliśmy z kodem w Listingu 8-6. Referencja do
wektora, którą trzyma pętla `for`, zapobiega jednoczesnej modyfikacji
całego wektora.

### Używanie enuma do przechowywania wielu typów

Wektory mogą przechowywać tylko wartości tego samego typu. To może być
niewygodne; zdecydowanie są przypadki użycia wymagające przechowywania listy
elementów różnych typów. Na szczęście warianty enuma są zdefiniowane
pod tym samym typem enuma, więc gdy potrzebujemy jednego typu do reprezentowania elementów
różnych typów, możemy zdefiniować i użyć enuma!

Na przykład powiedzmy, że chcemy uzyskać wartości z wiersza w arkuszu kalkulacyjnym, w którym
niektóre kolumny w wierszu zawierają liczby całkowite, niektóre liczby zmiennoprzecinkowe,
a niektóre łańcuchy. Możemy zdefiniować enum, którego warianty będą przechowywać różne
typy wartości, a wszystkie warianty enuma będą uważane za ten sam typ: typ
enuma. Następnie możemy utworzyć wektor do przechowywania tego enuma, a więc ostatecznie
przechowywać różne typy. Zademonstrowaliśmy to w Listingu 8-9.

<Listing number="8-9" caption="Definiowanie enuma do przechowywania wartości różnych typów w jednym wektorze">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Rust musi wiedzieć, jakie typy będą w wektorze w czasie kompilacji, aby
wiedział dokładnie, ile pamięci na stercie będzie potrzebne do przechowania każdego elementu.
Musimy również być jawni co do tego, jakie typy są dozwolone w tym wektorze. Gdyby Rust
pozwalał wektorowi przechowywać dowolny typ, byłaby szansa, że jeden lub więcej
typów spowodowałoby błędy z operacjami wykonywanymi na elementach
wektora. Używanie enuma plus wyrażenia `match` oznacza, że Rust zapewni
w czasie kompilacji, że każdy możliwy przypadek jest obsłużony, jak omówiono w Rozdziale 6.

Jeśli nie znasz wyczerpującego zestawu typów, które program otrzyma w czasie wykonania do
przechowania w wektorze, technika enuma nie zadziała. Zamiast tego możesz użyć obiektu
traitu, który omówimy w Rozdziale 18.

Teraz, gdy omówiliśmy niektóre z najczęstszych sposobów używania wektorów, upewnij się,
że przejrzysz [dokumentację API][vec-api]<!-- ignore --> dla wszystkich wielu
użytecznych metod zdefiniowanych na `Vec<T>` przez bibliotekę standardową. Na przykład oprócz
`push`, metoda `pop` usuwa i zwraca ostatni element.

### Usuwanie wektora usuwa jego elementy

Jak każda inna `struct`, wektor jest zwalniany, gdy wychodzi poza zakres, jak
adnotowano w Listingu 8-10.

<Listing number="8-10" caption="Pokazywanie, gdzie wektor i jego elementy są usuwane">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

Gdy wektor jest usuwany, cała jego zawartość jest również usuwana, co oznacza, że
liczby całkowite, które przechowuje, zostaną wyczyszczone. Sprawdzacz wypożyczeń zapewnia, że wszelkie
referencje do zawartości wektora są używane tylko wtedy, gdy sam wektor jest
poprawny.

Przejdźmy do następnego typu kolekcji: `String`!

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator
