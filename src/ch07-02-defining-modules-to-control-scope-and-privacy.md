<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## Kontrola zakresu i prywatności za pomocą modułów

W tej sekcji porozmawiamy o modułach i innych częściach systemu modułów,
mianowicie _ścieżkach_, które pozwalają ci nazywać elementy; słowie kluczowym `use`, które wprowadza
ścieżkę do zakresu; i słowie kluczowym `pub`, aby uczynić elementy publicznymi. Omówimy również
słowo kluczowe `as`, pakiety zewnętrzne i operator glob.

### Ściągawka modułów

Zanim przejdziemy do szczegółów modułów i ścieżek, tutaj zapewniamy szybkie
odniesienie do tego, jak moduły, ścieżki, słowo kluczowe `use` i słowo kluczowe `pub` działają
w kompilatorze i jak większość programistów organizuje swój kod. Będziemy przechodzić
przez przykłady każdej z tych zasad w tym rozdziale, ale to jest
świetne miejsce, aby odnieść się jako przypomnienie, jak działają moduły.

- **Zacznij od korzenia crate'a**: Podczas kompilowania crate'a kompilator najpierw
  patrzy w pliku korzenia crate'a (zwykle _src/lib.rs_ dla crate'a biblioteki i
  _src/main.rs_ dla binarnego crate'a) w poszukiwaniu kodu do skompilowania.
- **Deklarowanie modułów**: W pliku korzenia crate'a możesz deklarować nowe moduły;
  powiedzmy, że deklarujesz moduł "garden" za pomocą `mod garden;`. Kompilator będzie szukał
  kodu modułu w tych miejscach:
  - Inline, w nawiasach klamrowych, które zastępują średnik następujący po `mod
    garden`
  - W pliku _src/garden.rs_
  - W pliku _src/garden/mod.rs_
- **Deklarowanie submodułów**: W dowolnym pliku innym niż korzeń crate'a możesz
  deklarować submoduły. Na przykład możesz zadeklarować `mod vegetables;` w
  _src/garden.rs_. Kompilator będzie szukał kodu submodułu w katalogu
  nazwanym dla modułu nadrzędnego w tych miejscach:
  - Inline, bezpośrednio po `mod vegetables`, w nawiasach klamrowych zamiast
    średnika
  - W pliku _src/garden/vegetables.rs_
  - W pliku _src/garden/vegetables/mod.rs_
- **Ścieżki do kodu w modułach**: Gdy moduł jest częścią twojego crate'a, możesz
  odwoływać się do kodu w tym module z dowolnego innego miejsca w tym samym crate'ie, o ile
  zasady prywatności na to pozwalają, używając ścieżki do kodu. Na przykład typ
  `Asparagus` w module warzyw ogrodu zostałby znaleziony pod
  `crate::garden::vegetables::Asparagus`.
- **Prywatne vs. publiczne**: Kod w module jest domyślnie prywatny od swoich modułów
  nadrzędnych. Aby uczynić moduł publicznym, zadeklaruj go za pomocą `pub mod`
  zamiast `mod`. Aby uczynić elementy w publicznym module również publicznymi, użyj
  `pub` przed ich deklaracjami.
- **Słowo kluczowe `use`**: W zakresie słowo kluczowe `use` tworzy skróty do
  elementów, aby zmniejszyć powtarzanie długich ścieżek. W dowolnym zakresie, który może odwoływać się do
  `crate::garden::vegetables::Asparagus`, możesz utworzyć skrót za pomocą `use
  crate::garden::vegetables::Asparagus;`, a od tego momentu musisz tylko
  napisać `Asparagus`, aby użyć tego typu w zakresie.

Tutaj tworzymy binarny crate o nazwie `backyard`, który ilustruje te zasady.
Katalog crate'a, również nazwany _backyard_, zawiera te pliki i
katalogi:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

Plik korzenia crate'a w tym przypadku to _src/main.rs_ i zawiera:

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

Linia `pub mod garden;` mówi kompilatorowi, aby dołączył kod, który znajdzie w
_src/garden.rs_, który jest:

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

Tutaj `pub mod vegetables;` oznacza, że kod w _src/garden/vegetables.rs_ jest
również dołączony. Ten kod to:

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

Teraz przejdźmy do szczegółów tych zasad i zademonstrujmy je w akcji!

### Grupowanie powiązanego kodu w modułach

_Moduły_ pozwalają nam organizować kod w crate'ie dla czytelności i łatwego ponownego użycia.
Moduły pozwalają nam również kontrolować _prywatność_ elementów, ponieważ kod w
module jest domyślnie prywatny. Prywatne elementy to wewnętrzne szczegóły implementacji
niedostępne do użytku zewnętrznego. Możemy wybrać, aby uczynić moduły i elementy
w nich publicznymi, co je eksponuje, aby pozwolić zewnętrznemu kodowi ich używać i od nich zależeć.

Jako przykład napiszmy crate biblioteki, który zapewnia funkcjonalność
restauracji. Zdefiniujemy sygnatury funkcji, ale zostawimy ich ciała
puste, aby skoncentrować się na organizacji kodu, a nie na
implementacji restauracji.

W branży restauracyjnej niektóre części restauracji są określane jako front
of house, a inne jako back of house. _Front of house_ to miejsce, gdzie są klienci;
obejmuje to miejsce, gdzie gospodarze sadzają klientów, kelnerzy przyjmują zamówienia i
płatności, a barmani robią drinki. _Back of house_ to miejsce, gdzie szefowie kuchni i
kucharze pracują w kuchni, zmywarki sprzątają, a menedżerowie wykonują pracę
administracyjną.

Aby ustrukturyzować nasz crate w ten sposób, możemy zorganizować jego funkcje w zagnieżdżone
moduły. Utwórz nową bibliotekę o nazwie `restaurant`, uruchamiając `cargo new
restaurant --lib`. Następnie wprowadź kod z Listingu 7-1 do _src/lib.rs_, aby
zdefiniować niektóre moduły i sygnatury funkcji; ten kod to sekcja front of house.

<Listing number="7-1" file-name="src/lib.rs" caption="Moduł `front_of_house` zawierający inne moduły, które następnie zawierają funkcje">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

Definiujemy moduł za pomocą słowa kluczowego `mod`, po którym następuje nazwa modułu
(w tym przypadku `front_of_house`). Ciało modułu następnie znajduje się w nawiasach
klamrowych. Wewnątrz modułów możemy umieszczać inne moduły, jak w tym przypadku z
modułami `hosting` i `serving`. Moduły mogą również przechowywać definicje innych
elementów, takich jak struktury, enumy, stałe, traity i, jak w Listingu 7-1,
funkcje.

Używając modułów, możemy grupować powiązane definicje razem i nazywać, dlaczego
są powiązane. Programiści używający tego kodu mogą nawigować po kodzie na podstawie
grup, zamiast czytać wszystkie definicje, co ułatwia
znalezienie definicji istotnych dla nich. Programiści dodający nową funkcjonalność
do tego kodu wiedzieliby, gdzie umieścić kod, aby utrzymać program zorganizowany.

Wcześniej wspomnieliśmy, że _src/main.rs_ i _src/lib.rs_ są nazywane _korzeniami
crate'a_. Powodem ich nazwy jest to, że zawartość któregokolwiek z tych dwóch
plików tworzy moduł o nazwie `crate` w korzeniu struktury modułów crate'a,
znanej jako _drzewo modułów_.

Listing 7-2 pokazuje drzewo modułów dla struktury w Listingu 7-1.

<Listing number="7-2" caption="Drzewo modułów dla kodu w Listingu 7-1">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

To drzewo pokazuje, jak niektóre moduły są zagnieżdżone w innych modułach; na przykład
`hosting` jest zagnieżdżony w `front_of_house`. Drzewo pokazuje również, że niektóre moduły
są _rodzeństwem_, co oznacza, że są zdefiniowane w tym samym module; `hosting` i
`serving` są rodzeństwem zdefiniowanym w `front_of_house`. Jeśli moduł A jest
zawarty w module B, mówimy, że moduł A jest _dzieckiem_ modułu B, a
moduł B jest _rodzicem_ modułu A. Zauważ, że całe drzewo modułów
jest zakorzenione pod niejawnym modułem o nazwie `crate`.

Drzewo modułów może ci przypominać drzewo katalogów systemu plików na twoim
komputerze; to bardzo trafne porównanie! Tak jak katalogi w systemie plików,
używasz modułów do organizowania swojego kodu. I tak jak pliki w katalogu,
potrzebujemy sposobu na znalezienie naszych modułów.
