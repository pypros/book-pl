<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

## Domknięcia

Domknięcia w Rust to anonimowe funkcje, które możesz zapisać w zmiennej lub przekazać jako
argumenty do innych funkcji. Możesz utworzyć domknięcie w jednym miejscu, a następnie
wywołać domknięcie gdzie indziej, aby je ocenić w innym kontekście. W przeciwieństwie do
funkcji, domknięcia mogą przechwytywać wartości z zakresu, w którym są zdefiniowane.
Pokażemy, jak te cechy domknięć pozwalają na ponowne użycie kodu i dostosowanie
zachowania.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

### Przechwytywanie środowiska

Najpierw zbadamy, jak możemy używać domknięć do przechwytywania wartości ze
środowiska, w którym są zdefiniowane, do późniejszego użycia. Oto scenariusz: Co jakiś
czas nasza firma produkująca koszulki rozdaje ekskluzywną, limitowaną koszulkę
komuś z naszej listy mailingowej jako promocję. Osoby na liście mailingowej mogą
opcjonalnie dodać swój ulubiony kolor do swojego profilu. Jeśli osoba wybrana na
darmową koszulkę ma ustawiony swój ulubiony kolor, otrzymuje koszulkę w tym kolorze. Jeśli
osoba nie określiła ulubionego koloru, otrzymuje kolor, którego firma
obecnie ma najwięcej.

Istnieje wiele sposobów implementacji tego. W tym przykładzie użyjemy
enuma o nazwie `ShirtColor`, który ma warianty `Red` i `Blue` (ograniczając
liczbę dostępnych kolorów dla uproszczenia). Reprezentujemy inwentarz firmy
za pomocą struktury `Inventory`, która ma pole o nazwie `shirts` zawierające
`Vec<ShirtColor>` reprezentujący kolory koszulek obecnie na stanie.
Metoda `giveaway` zdefiniowana na `Inventory` pobiera opcjonalną preferencję koloru koszulki
zwycięzcy darmowej koszulki i zwraca kolor koszulki, który
osoba otrzyma. Ta konfiguracja jest pokazana w Listingu 13-1.

<Listing number="13-1" file-name="src/main.rs" caption="Sytuacja rozdawania koszulek przez firmę">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

`store` zdefiniowany w `main` ma dwie niebieskie koszulki i jedną czerwoną koszulkę pozostałą
do rozdania w tej limitowanej promocji. Wywołujemy metodę `giveaway`
dla użytkownika z preferencją czerwonej koszulki i użytkownika bez żadnej preferencji.

Ponownie, ten kod mógłby być zaimplementowany na wiele sposobów, a tutaj, aby skupić się na
domknięciach, trzymaliśmy się koncepcji, których już się nauczyłeś, z wyjątkiem ciała
metody `giveaway`, która używa domknięcia. W metodzie `giveaway` pobieramy
preferencję użytkownika jako parametr typu `Option<ShirtColor>` i wywołujemy
metodę `unwrap_or_else` na `user_preference`. [Metoda `unwrap_or_else` na
`Option<T>`][unwrap-or-else]<!-- ignore --> jest zdefiniowana przez bibliotekę standardową.
Przyjmuje jeden argument: domknięcie bez żadnych argumentów, które zwraca wartość `T`
(ten sam typ przechowywany w wariancie `Some` typu `Option<T>`, w tym przypadku
`ShirtColor`). Jeśli `Option<T>` jest wariantem `Some`, `unwrap_or_else`
zwraca wartość z wnętrza `Some`. Jeśli `Option<T>` jest wariantem `None`,
`unwrap_or_else` wywołuje domknięcie i zwraca wartość zwróconą przez
domknięcie.

Określamy wyrażenie domknięcia `|| self.most_stocked()` jako argument dla
`unwrap_or_else`. To jest domknięcie, które samo nie przyjmuje żadnych parametrów (gdyby
domknięcie miało parametry, pojawiłyby się między dwoma pionowymi kreskami).
Ciało domknięcia wywołuje `self.most_stocked()`. Definiujemy domknięcie
tutaj, a implementacja `unwrap_or_else` oceni domknięcie
później, jeśli wynik będzie potrzebny.

Uruchomienie tego kodu drukuje następujące:

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

Jednym interesującym aspektem tutaj jest to, że przekazaliśmy domknięcie, które wywołuje
`self.most_stocked()` na bieżącej instancji `Inventory`. Biblioteka standardowa
nie musiała wiedzieć nic o typach `Inventory` lub `ShirtColor`, które
zdefiniowaliśmy, ani o logice, którą chcemy użyć w tym scenariuszu. Domknięcie przechwytuje
niemutowalną referencję do instancji `Inventory` `self` i przekazuje ją z
kodem, który określamy, do metody `unwrap_or_else`. Funkcje, z drugiej strony,
nie są w stanie przechwytywać swojego środowiska w ten sposób.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

### Wnioskowanie i adnotowanie typów domknięć

Istnieje więcej różnic między funkcjami a domknięciami. Domknięcia zwykle
nie wymagają adnotowania typów parametrów ani wartości zwracanej
jak robią to funkcje `fn`. Adnotacje typów są wymagane w funkcjach, ponieważ
typy są częścią jawnego interfejsu udostępnianego użytkownikom. Zdefiniowanie tego
interfejsu sztywno jest ważne dla zapewnienia, że wszyscy zgadzają się co do tego, jakie typy
wartości funkcja używa i zwraca. Domknięcia, z drugiej strony, nie są używane
w udostępnionym interfejsie w ten sposób: Są przechowywane w zmiennych i są
używane bez nazywania ich i udostępniania użytkownikom naszej biblioteki.

Domknięcia są zazwyczaj krótkie i istotne tylko w wąskim kontekście, a nie
w dowolnym scenariuszu. W tych ograniczonych kontekstach kompilator może
wywnioskować typy parametrów i typ zwracany, podobnie jak jest w stanie
wywnioskować typy większości zmiennych (są rzadkie przypadki, gdy kompilator
potrzebuje również adnotacji typów domknięć).

Podobnie jak w przypadku zmiennych, możemy dodać adnotacje typów, jeśli chcemy zwiększyć
jawność i przejrzystość kosztem bycia bardziej rozwlekłym niż jest to ściśle
konieczne. Adnotowanie typów dla domknięcia wyglądałoby jak definicja
pokazana w Listingu 13-2. W tym przykładzie definiujemy domknięcie i przechowujemy je
w zmiennej, zamiast definiować domknięcie w miejscu, w którym przekazujemy je jako
argument, jak zrobiliśmy w Listingu 13-1.

<Listing number="13-2" file-name="src/main.rs" caption="Dodawanie opcjonalnych adnotacji typów parametru i typu wartości zwracanej w domknięciu">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

Z dodanymi adnotacjami typów składnia domknięć wygląda bardziej podobnie do
składni funkcji. Tutaj definiujemy funkcję, która dodaje 1 do swojego parametru, i
domknięcie, które ma takie samo zachowanie, dla porównania. Dodaliśmy trochę spacji,
aby wyrównać odpowiednie części. To ilustruje, jak składnia domknięć jest podobna
do składni funkcji, z wyjątkiem użycia kresek pionowych i ilości składni, która jest
opcjonalna:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

Pierwsza linia pokazuje definicję funkcji, a druga linia pokazuje w pełni
adnotowaną definicję domknięcia. W trzeciej linii usuwamy adnotacje typów
z definicji domknięcia. W czwartej linii usuwamy nawiasy klamrowe, które
są opcjonalne, ponieważ ciało domknięcia ma tylko jedno wyrażenie. Wszystkie to
prawidłowe definicje, które będą produkować takie samo zachowanie, gdy zostaną wywołane.
Linie `add_one_v3` i `add_one_v4` wymagają, aby domknięcia zostały ocenione, aby móc
się skompilować, ponieważ typy będą wywnioskowane z ich użycia. Jest to
podobne do `let v = Vec::new();` potrzebującego albo adnotacji typów, albo wartości
jakiegoś typu do wstawienia do `Vec`, aby Rust mógł wywnioskować typ.

Dla definicji domknięć kompilator wywnioskuje jeden konkretny typ dla każdego z
ich parametrów i dla ich wartości zwracanej. Na przykład Listing 13-3 pokazuje
definicję krótkiego domknięcia, które po prostu zwraca wartość, którą otrzymuje jako
parametr. To domknięcie nie jest bardzo użyteczne poza celami tego
przykładu. Zauważ, że nie dodaliśmy żadnych adnotacji typów do definicji.
Ponieważ nie ma adnotacji typów, możemy wywołać domknięcie z dowolnym typem,
co zrobiliśmy tutaj z `String` za pierwszym razem. Jeśli następnie spróbujemy wywołać
`example_closure` z liczbą całkowitą, otrzymamy błąd.

<Listing number="13-3" file-name="src/main.rs" caption="Próba wywołania domknięcia, którego typy są wnioskowane, z dwoma różnymi typami">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

Kompilator daje nam ten błąd:

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

Pierwszym razem, gdy wywołujemy `example_closure` z wartością `String`, kompilator
wnioskuje typ `x` i typ zwracany domknięcia jako `String`. Te
typy są następnie zablokowane w domknięciu w `example_closure`, i otrzymujemy błąd
typu, gdy następnie próbujemy użyć innego typu z tym samym domknięciem.

### Przechwytywanie referencji lub przenoszenie własności

Domknięcia mogą przechwytywać wartości ze swojego środowiska na trzy sposoby, które
bezpośrednio mapują się na trzy sposoby, w jakie funkcja może przyjąć parametr: pożyczanie
niemutowalne, pożyczanie mutowalne i przejmowanie własności. Domknięcie zdecyduje,
którego z nich użyć, na podstawie tego, co ciało funkcji robi z
przechwyconymi wartościami.

W Listingu 13-4 definiujemy domknięcie, które przechwytuje niemutowalną referencję do
wektora o nazwie `list`, ponieważ potrzebuje tylko niemutowalnej referencji, aby wydrukować
wartość.

<Listing number="13-4" file-name="src/main.rs" caption="Definiowanie i wywoływanie domknięcia, które przechwytuje niemutowalną referencję">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

Ten przykład również ilustruje, że zmienna może być powiązana z definicją domknięcia,
a później możemy wywołać domknięcie, używając nazwy zmiennej i nawiasów, tak
jakby nazwa zmiennej była nazwą funkcji.

Ponieważ możemy mieć wiele niemutowalnych referencji do `list` w tym samym czasie,
`list` jest nadal dostępna z kodu przed definicją domknięcia, po
definicji domknięcia, ale przed wywołaniem domknięcia, i po wywołaniu domknięcia. Ten kod się kompiluje, uruchamia i drukuje:

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

Następnie, w Listingu 13-5, zmieniamy ciało domknięcia tak, aby dodawało element do
wektora `list`. Domknięcie teraz przechwytuje mutowalną referencję.

<Listing number="13-5" file-name="src/main.rs" caption="Definiowanie i wywoływanie domknięcia, które przechwytuje mutowalną referencję">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

Ten kod się kompiluje, uruchamia i drukuje:

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

Zauważ, że nie ma już `println!` między definicją a wywołaniem
domknięcia `borrows_mutably`: Gdy `borrows_mutably` jest zdefiniowane, przechwytuje
mutowalną referencję do `list`. Nie używamy domknięcia ponownie po wywołaniu domknięcia,
więc mutowalne pożyczenie się kończy. Między definicją domknięcia a
wywołaniem domknięcia niemutowalne pożyczenie do drukowania nie jest dozwolone, ponieważ żadne inne
pożyczenia nie są dozwolone, gdy istnieje mutowalne pożyczenie. Spróbuj dodać `println!`
tam, aby zobaczyć, jaki komunikat o błędzie otrzymasz!

Jeśli chcesz wymusić na domknięciu przejęcie własności wartości, których używa w
środowisku, nawet jeśli ciało domknięcia nie wymaga ściśle
własności, możesz użyć słowa kluczowego `move` przed listą parametrów.

Ta technika jest najbardziej przydatna podczas przekazywania domknięcia do nowego wątku, aby przenieść
dane tak, aby były własnością nowego wątku. Omówimy wątki i dlaczego
chciałbyś ich użyć szczegółowo w Rozdziale 16, gdy będziemy mówić o
współbieżności, ale na razie krótko zbadajmy tworzenie nowego wątku za pomocą
domknięcia, które potrzebuje słowa kluczowego `move`. Listing 13-6 pokazuje Listing 13-4 zmodyfikowany,
aby drukować wektor w nowym wątku, a nie w głównym wątku.

<Listing number="13-6" file-name="src/main.rs" caption="Używanie `move`, aby wymusić na domknięciu dla wątku przejęcie własności `list`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

Tworzymy nowy wątek, przekazując wątkowi domknięcie do uruchomienia jako argument.
Ciało domknięcia drukuje listę. W Listingu 13-4 domknięcie tylko przechwyciło
`list` używając niemutowalnej referencji, ponieważ to jest najmniejsza ilość dostępu
do `list` potrzebna do jej wydrukowania. W tym przykładzie, mimo że ciało domknięcia
nadal potrzebuje tylko niemutowalnej referencji, musimy określić, że `list` powinien
być przeniesiony do domknięcia, umieszczając słowo kluczowe `move` na początku
definicji domknięcia. Jeśli główny wątek wykonałby więcej operacji przed wywołaniem
`join` na nowym wątku, nowy wątek mógłby zakończyć się przed resztą
głównego wątku, lub główny wątek mógłby zakończyć się pierwszy. Jeśli główny wątek
utrzymywałby własność `list`, ale zakończyłby się przed nowym wątkiem i upuścił
`list`, niemutowalna referencja w wątku byłaby nieprawidłowa. Dlatego
kompilator wymaga, aby `list` został przeniesiony do domknięcia przekazanego do nowego wątku,
aby referencja była prawidłowa. Spróbuj usunąć słowo kluczowe `move` lub użyć
`list` w głównym wątku po zdefiniowaniu domknięcia, aby zobaczyć, jakie błędy
kompilatora otrzymasz!

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

### Przenoszenie przechwyconych wartości z domknięć

Gdy domknięcie przechwyciło referencję lub przejęło własność wartości ze
środowiska, w którym domknięcie jest zdefiniowane (wpływając tym na to, co, jeśli w ogóle,
jest przenoszone _do_ domknięcia), kod w ciele domknięcia definiuje, co
dzieje się z referencjami lub wartościami, gdy domknięcie jest oceniane później (wpływając tym
na to, co, jeśli w ogóle, jest przenoszone _z_ domknięcia).

Ciało domknięcia może wykonać dowolne z następujących działań: Przenieść przechwyconą wartość z
domknięcia, zmutować przechwyconą wartość, ani nie przenosić, ani nie mutować wartości, lub
w ogóle nic nie przechwytywać ze środowiska.

Sposób, w jaki domknięcie przechwytuje i obsługuje wartości ze środowiska, wpływa na
to, które cechy domknięcie implementuje, a cechy to sposób, w jaki funkcje i struktury
mogą określić, jakich rodzajów domknięć mogą używać. Domknięcia automatycznie
zaimplementują jedną, dwie lub wszystkie trzy z tych cech `Fn`, w sposób addytywny,
w zależności od tego, jak ciało domknięcia obsługuje wartości:

* `FnOnce` dotyczy domknięć, które mogą być wywołane raz. Wszystkie domknięcia implementują
  przynajmniej tę cechę, ponieważ wszystkie domknięcia mogą być wywołane. Domknięcie, które przenosi
  przechwycone wartości z jego ciała, zaimplementuje tylko `FnOnce` i żadną z
  innych cech `Fn`, ponieważ może być wywołane tylko raz.
* `FnMut` dotyczy domknięć, które nie przenoszą przechwyconych wartości z ich ciała,
  ale mogą mutować przechwycone wartości. Te domknięcia mogą być wywołane więcej niż
  raz.
* `Fn` dotyczy domknięć, które nie przenoszą przechwyconych wartości z ich ciała
  i nie mutują przechwyconych wartości, a także domknięć, które nic nie przechwytują
  ze swojego środowiska. Te domknięcia mogą być wywołane więcej niż raz bez
  mutowania swojego środowiska, co jest ważne w przypadkach takich jak wywoływanie domknięcia wiele razy współbieżnie.

Spójrzmy na definicję metody `unwrap_or_else` na `Option<T>`, którą
użyliśmy w Listingu 13-1:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

Przypomnij sobie, że `T` jest typem generycznym reprezentującym typ wartości w
wariancie `Some` typu `Option`. Ten typ `T` jest również typem zwracanym
funkcji `unwrap_or_else`: Kod, który wywołuje `unwrap_or_else` na
`Option<String>`, na przykład, otrzyma `String`.

Następnie zauważ, że funkcja `unwrap_or_else` ma dodatkowy generyczny typ
parametru `F`. Typ `F` jest typem parametru o nazwie `f`, który jest
domknięciem, które przekazujemy podczas wywoływania `unwrap_or_else`.

Ograniczenie cechy określone dla typu generycznego `F` to `FnOnce() -> T`, co
oznacza, że `F` musi móc być wywołane raz, nie przyjmować argumentów i zwracać `T`.
Używanie `FnOnce` w ograniczeniu cechy wyraża ograniczenie, że
`unwrap_or_else` nie wywoła `f` więcej niż raz. W ciele
`unwrap_or_else` możemy zobaczyć, że jeśli `Option` jest `Some`, `f` nie zostanie
wywołane. Jeśli `Option` jest `None`, `f` zostanie wywołane raz. Ponieważ wszystkie
domknięcia implementują `FnOnce`, `unwrap_or_else` akceptuje wszystkie trzy rodzaje
domknięć i jest tak elastyczne, jak to możliwe.

> Uwaga: Jeśli to, co chcemy zrobić, nie wymaga przechwycenia wartości ze
> środowiska, możemy użyć nazwy funkcji zamiast domknięcia tam, gdzie
> potrzebujemy czegoś, co implementuje jedną z cech `Fn`. Na przykład na
> wartości `Option<Vec<T>>` moglibyśmy wywołać `unwrap_or_else(Vec::new)`, aby otrzymać
> nowy, pusty wektor, jeśli wartość to `None`. Kompilator automatycznie
> implementuje którąkolwiek z cech `Fn` jest odpowiednia dla definicji funkcji.

Teraz spójrzmy na metodę biblioteki standardowej `sort_by_key`, zdefiniowaną na wycinkach,
aby zobaczyć, jak różni się od `unwrap_or_else` i dlaczego `sort_by_key` używa
`FnMut` zamiast `FnOnce` dla ograniczenia cechy. Domknięcie otrzymuje jeden argument
w postaci referencji do bieżącego elementu w rozważanym wycinku,
i zwraca wartość typu `K`, która może być uporządkowana. Ta funkcja jest przydatna,
gdy chcesz posortować wycinek według określonego atrybutu każdego elementu. W
Listingu 13-7 mamy listę instancji `Rectangle` i używamy `sort_by_key`,
aby uporządkować je według ich atrybutu `width` od niskiego do wysokiego.

<Listing number="13-7" file-name="src/main.rs" caption="Używanie `sort_by_key` do uporządkowania prostokątów według szerokości">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

Ten kod drukuje:

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

Powodem, dla którego `sort_by_key` jest zdefiniowane tak, aby przyjmować domknięcie `FnMut`, jest to, że wywołuje
domknięcie wiele razy: raz dla każdego elementu w wycinku. Domknięcie `|r|
r.width` nie przechwytuje, nie mutuje ani nie przenosi niczego ze swojego środowiska, więc
spełnia wymagania ograniczenia cechy.

W przeciwieństwie do tego, Listing 13-8 pokazuje przykład domknięcia, które implementuje tylko
cechę `FnOnce`, ponieważ przenosi wartość ze środowiska.
Kompilator nie pozwoli nam użyć tego domknięcia z `sort_by_key`.

<Listing number="13-8" file-name="src/main.rs" caption="Próba użycia domknięcia `FnOnce` z `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

To jest wymyślony, zawiły sposób (który nie działa), aby spróbować policzyć
liczbę razy, gdy `sort_by_key` wywołuje domknięcie podczas sortowania `list`. Ten kod
próbuje to zrobić, dodając `value`—`String` ze środowiska domknięcia—do
wektora `sort_operations`. Domknięcie przechwytuje `value` i
następnie przenosi `value` z domknięcia przez przeniesienie własności `value` do
wektora `sort_operations`. To domknięcie może być wywołane raz; próba wywołania
go po raz drugi nie zadziałałaby, ponieważ `value` nie byłoby już w
środowisku, aby zostać dodane do `sort_operations` ponownie! Dlatego to domknięcie
implementuje tylko `FnOnce`. Gdy próbujemy skompilować ten kod, otrzymujemy ten błąd,
że `value` nie może być przeniesione z domknięcia, ponieważ domknięcie musi
implementować `FnMut`:

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

Błąd wskazuje na linię w ciele domknięcia, która przenosi `value` ze
środowiska. Aby to naprawić, musimy zmienić ciało domknięcia tak, aby nie
przenosiło wartości ze środowiska. Utrzymywanie licznika w środowisku i
zwiększanie jego wartości w ciele domknięcia jest bardziej prostym sposobem na
policzenie liczby razy, gdy domknięcie jest wywoływane. Domknięcie w Listingu 13-9
działa z `sort_by_key`, ponieważ przechwytuje tylko mutowalną referencję do
licznika `num_sort_operations` i dlatego może być wywołane więcej niż raz.

<Listing number="13-9" file-name="src/main.rs" caption="Używanie domknięcia `FnMut` z `sort_by_key` jest dozwolone.">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

Cechy `Fn` są ważne podczas definiowania lub używania funkcji lub typów, które
wykorzystują domknięcia. W następnej sekcji omówimy iteratory. Wiele
metod iteratorów przyjmuje argumenty domknięć, więc pamiętaj o tych szczegółach domknięć,
gdy będziemy kontynuować!

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else


