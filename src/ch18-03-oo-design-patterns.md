## Implementacja Obiektowo-Zorientowanego Wzorca Projektowego

_Wzorzec stanu_ to obiektowo-zorientowany wzorzec projektowy. Istotą wzorca
jest to, że definiujemy zestaw stanów, które wartość może mieć wewnętrznie.
Stany są reprezentowane przez zestaw _obiektów stanu_, a zachowanie wartości
zmienia się w zależności od jej stanu. Będziemy pracować nad przykładem
struktury wpisu na blogu, która ma pole do przechowywania swojego stanu, który
będzie obiektem stanu z zestawu "szkic", "recenzja" lub "opublikowany".

Obiekty stanu dzielą funkcjonalność: w Rust oczywiście używamy struktur i cech
zamiast obiektów i dziedziczenia. Każdy obiekt stanu jest odpowiedzialny za
swoje własne zachowanie i za zarządzanie, kiedy powinien zmienić się w inny
stan. Wartość, która przechowuje obiekt stanu, nic nie wie o różnym zachowaniu
stanów ani o tym, kiedy przejść między stanami.

Zaletą używania wzorca stanu jest to, że gdy wymagania biznesowe programu się
zmienią, nie będziemy musieli zmieniać kodu wartości przechowującej stan ani
kodu, który używa wartości. Będziemy musieli tylko zaktualizować kod wewnątrz
jednego z obiektów stanu, aby zmienić jego reguły lub być może dodać więcej
obiektów stanu.

Najpierw zaimplementujemy wzorzec stanu w bardziej tradycyjny
obiektowo-zorientowany sposób. Następnie użyjemy podejścia, które jest nieco
bardziej naturalne w Rust. Zagłębmy się w przyrostową implementację przepływu
pracy wpisu na blogu używając wzorca stanu.

Końcowa funkcjonalność będzie wyglądać tak:

1. Wpis na blogu zaczyna się jako pusty szkic.
1. Gdy szkic jest gotowy, żądana jest recenzja wpisu.
1. Gdy wpis jest zatwierdzony, zostaje opublikowany.
1. Tylko opublikowane wpisy na blogu zwracają zawartość do wydruku, aby
   niezatwierdzone wpisy nie mogły być przypadkowo opublikowane.

Wszelkie inne zmiany próbowane na wpisie nie powinny mieć efektu. Na przykład,
jeśli spróbujemy zatwierdzić szkic wpisu na blogu, zanim zażądaliśmy recenzji,
wpis powinien pozostać nieopublikowanym szkicem.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

### Próba Tradycyjnego Stylu Obiektowo-Zorientowanego

Istnieje nieskończenie wiele sposobów strukturyzowania kodu, aby rozwiązać ten
sam problem, każdy z różnymi kompromisami. Implementacja tej sekcji jest bardziej
tradycyjnym stylem obiektowo-zorientowanym, który można napisać w Rust, ale nie
wykorzystuje niektórych mocnych stron Rusta. Później zademonstrujemy inne
rozwiązanie, które nadal używa obiektowo-zorientowanego wzorca projektowego, ale
jest ustrukturyzowane w sposób, który może wyglądać mniej znajomo dla
programistów z doświadczeniem obiektowo-zorientowanym. Porównamy oba rozwiązania,
aby doświadczyć kompromisów projektowania kodu Rust inaczej niż kod w innych
językach.

Listing 18-11 pokazuje ten przepływ pracy w formie kodu: to jest przykładowe
użycie API, które zaimplementujemy w skrzyni bibliotecznej o nazwie `blog`. To
jeszcze się nie skompiluje, ponieważ nie zaimplementowaliśmy jeszcze skrzyni
`blog`.

<Listing number="18-11" file-name="src/main.rs" caption="Kod, który demonstruje pożądane zachowanie, które chcemy, aby nasza skrzynia `blog` miała">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

Chcemy pozwolić użytkownikowi utworzyć nowy szkic wpisu na blogu za pomocą
`Post::new`. Chcemy pozwolić na dodawanie tekstu do wpisu na blogu. Jeśli
spróbujemy uzyskać zawartość wpisu natychmiast, przed zatwierdzeniem, nie
powinniśmy otrzymać żadnego tekstu, ponieważ wpis jest nadal szkicem. Dodaliśmy
`assert_eq!` w kodzie w celach demonstracyjnych. Doskonały test jednostkowy dla
tego byłby asercją, że szkic wpisu na blogu zwraca pusty ciąg z metody
`content`, ale nie będziemy pisać testów dla tego przykładu.

Następnie chcemy umożliwić żądanie recenzji wpisu i chcemy, aby `content`
zwracało pusty ciąg podczas oczekiwania na recenzję. Gdy wpis otrzyma
zatwierdzenie, powinien zostać opublikowany, co oznacza, że tekst wpisu będzie
zwracany, gdy `content` zostanie wywołane.

Zauważ, że jedynym typem, z którym wchodzimy w interakcję ze skrzyni, jest typ
`Post`. Ten typ użyje wzorca stanu i będzie przechowywać wartość, która będzie
jednym z trzech obiektów stanu reprezentujących różne stany, w których może być
wpis — szkic, recenzja lub opublikowany. Zmiana z jednego stanu na drugi będzie
zarządzana wewnętrznie w typie `Post`. Stany zmieniają się w odpowiedzi na
metody wywoływane przez użytkowników naszej biblioteki na instancji `Post`, ale
nie muszą zarządzać zmianami stanu bezpośrednio. Również użytkownicy nie mogą
popełnić błędu ze stanami, takiego jak opublikowanie wpisu przed jego recenzją.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

#### Definiowanie `Post` i Tworzenie Nowej Instancji

Zacznijmy od implementacji biblioteki! Wiemy, że potrzebujemy publicznej
struktury `Post`, która przechowuje pewną zawartość, więc zaczniemy od
definicji struktury i powiązanej publicznej funkcji `new`, aby utworzyć
instancję `Post`, jak pokazano w Listingu 18-12. Stworzymy również prywatną
cechę `State`, która zdefiniuje zachowanie, które wszystkie obiekty stanu dla
`Post` muszą mieć.

Następnie `Post` będzie przechowywać obiekt cechy `Box<dyn State>` wewnątrz
`Option<T>` w prywatnym polu o nazwie `state`, aby przechowywać obiekt stanu.
Za chwilę zobaczysz, dlaczego `Option<T>` jest konieczne.

<Listing number="18-12" file-name="src/lib.rs" caption="Definicja struktury `Post` i funkcji `new`, która tworzy nową instancję `Post`, cechy `State` i struktury `Draft`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

Cecha `State` definiuje zachowanie wspólne dla różnych stanów wpisu. Obiektami
stanu są `Draft`, `PendingReview` i `Published`, i wszystkie zaimplementują
cechę `State`. Na razie cecha nie ma żadnych metod i zaczniemy od zdefiniowania
tylko stanu `Draft`, ponieważ to jest stan, w którym chcemy, aby wpis się
rozpoczynał.

Gdy tworzymy nowy `Post`, ustawiamy jego pole `state` na wartość `Some`, która
przechowuje `Box`. Ten `Box` wskazuje na nową instancję struktury `Draft`. To
zapewnia, że za każdym razem, gdy tworzymy nową instancję `Post`, rozpocznie się
jako szkic. Ponieważ pole `state` `Post` jest prywatne, nie ma sposobu, aby
utworzyć `Post` w jakimkolwiek innym stanie! W funkcji `Post::new` ustawiamy
pole `content` na nowy, pusty `String`.

#### Przechowywanie Tekstu Zawartości Wpisu

Widzieliśmy w Listingu 18-11, że chcemy móc wywołać metodę o nazwie `add_text`
i przekazać jej `&str`, który jest następnie dodawany jako tekstowa zawartość
wpisu na blogu. Implementujemy to jako metodę, zamiast ujawniać pole `content`
jako `pub`, aby później móc zaimplementować metodę, która będzie kontrolować,
jak dane pola `content` są odczytywane. Metoda `add_text` jest dość prosta, więc
dodajmy implementację w Listingu 18-13 do bloku `impl Post`.

<Listing number="18-13" file-name="src/lib.rs" caption="Implementacja metody `add_text` do dodawania tekstu do `content` wpisu">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

Metoda `add_text` przyjmuje mutowalną referencję do `self`, ponieważ zmieniamy
instancję `Post`, na której wywołujemy `add_text`. Następnie wywołujemy
`push_str` na `String` w `content` i przekazujemy argument `text`, aby dodać do
zapisanej `content`. To zachowanie nie zależy od stanu, w którym jest wpis, więc
nie jest częścią wzorca stanu. Metoda `add_text` w ogóle nie wchodzi w
interakcję z polem `state`, ale jest częścią zachowania, które chcemy wspierać.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

#### Zapewnienie, że Zawartość Szkicu Wpisu Jest Pusta

Nawet po wywołaniu `add_text` i dodaniu pewnej zawartości do naszego wpisu,
nadal chcemy, aby metoda `content` zwracała pusty wycinek ciągu, ponieważ wpis
jest nadal w stanie szkicu, jak pokazano przez pierwsze `assert_eq!` w Listingu
18-11. Na razie zaimplementujmy metodę `content` z najprostszą rzeczą, która
spełni to wymaganie: zawsze zwracając pusty wycinek ciągu. Zmienimy to później,
gdy zaimplementujemy możliwość zmiany stanu wpisu, aby mógł być opublikowany. Do
tej pory wpisy mogą być tylko w stanie szkicu, więc zawartość wpisu powinna
zawsze być pusta. Listing 18-14 pokazuje tę zastępczą implementację.

<Listing number="18-14" file-name="src/lib.rs" caption="Dodanie zastępczej implementacji dla metody `content` na `Post`, która zawsze zwraca pusty wycinek ciągu">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

Z tą dodaną metodą `content` wszystko w Listingu 18-11 do pierwszego
`assert_eq!` działa zgodnie z zamierzeniem.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

#### Żądanie Recenzji, Które Zmienia Stan Wpisu

Następnie musimy dodać funkcjonalność żądania recenzji wpisu, która powinna
zmienić jego stan z `Draft` na `PendingReview`. Listing 18-15 pokazuje ten kod.

<Listing number="18-15" file-name="src/lib.rs" caption="Implementacja metod `request_review` na `Post` i cesze `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

Dajemy `Post` publiczną metodę o nazwie `request_review`, która przyjmie
mutowalną referencję do `self`. Następnie wywołujemy wewnętrzną metodę
`request_review` na bieżącym stanie `Post`, a ta druga metoda `request_review`
konsumuje bieżący stan i zwraca nowy stan.

Dodajemy metodę `request_review` do cechy `State`; wszystkie typy, które
implementują cechę, będą teraz musiały zaimplementować metodę `request_review`.
Zauważ, że zamiast mieć `self`, `&self` lub `&mut self` jako pierwszy parametr
metody, mamy `self: Box<Self>`. Ta składnia oznacza, że metoda jest prawidłowa
tylko wtedy, gdy jest wywoływana na `Box` przechowującym typ. Ta składnia
przejmuje własność `Box<Self>`, unieważniając stary stan, aby wartość stanu
`Post` mogła przekształcić się w nowy stan.

Aby skonsumować stary stan, metoda `request_review` musi przejąć własność
wartości stanu. Tu wchodzi `Option` w polu `state` `Post`: wywołujemy metodę
`take`, aby wyjąć wartość `Some` z pola `state` i zostawić `None` w jej miejscu,
ponieważ Rust nie pozwala nam mieć niewypełnionych pól w strukturach. To
pozwala nam przenieść wartość `state` z `Post` zamiast ją pożyczać. Następnie
ustawimy wartość `state` wpisu na wynik tej operacji.

Musimy ustawić `state` na `None` tymczasowo, zamiast ustawiać to bezpośrednio
kodem takim jak `self.state = self.state.request_review();`, aby uzyskać
własność wartości `state`. To zapewnia, że `Post` nie może użyć starej wartości
`state` po tym, jak przekształciliśmy ją w nowy stan.

Metoda `request_review` na `Draft` zwraca nową, opakowaną instancję nowej
struktury `PendingReview`, która reprezentuje stan, gdy wpis czeka na recenzję.
Struktura `PendingReview` również implementuje metodę `request_review`, ale nie
wykonuje żadnych transformacji. Zamiast tego zwraca siebie, ponieważ gdy
żądamy recenzji wpisu już w stanie `PendingReview`, powinien pozostać w stanie
`PendingReview`.

Teraz możemy zacząć widzieć zalety wzorca stanu: metoda `request_review` na
`Post` jest taka sama bez względu na wartość `state`. Każdy stan jest
odpowiedzialny za swoje własne reguły.

Zostawimy metodę `content` na `Post` taką, jaka jest, zwracając pusty wycinek
ciągu. Możemy teraz mieć `Post` w stanie `PendingReview`, jak również w stanie
`Draft`, ale chcemy tego samego zachowania w stanie `PendingReview`. Listing
18-11 teraz działa do drugiego wywołania `assert_eq!`!

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

#### Dodanie `approve` do Zmiany Zachowania `content`

Metoda `approve` będzie podobna do metody `request_review`: ustawi `state` na
wartość, którą bieżący stan mówi, że powinien mieć, gdy ten stan jest
zatwierdzony, jak pokazano w Listingu 18-16.

<Listing number="18-16" file-name="src/lib.rs" caption="Implementacja metody `approve` na `Post` i cesze `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

Dodajemy metodę `approve` do cechy `State` i dodajemy nową strukturę, która
implementuje `State`, stan `Published`.

Podobnie jak działa `request_review` na `PendingReview`, jeśli wywołamy metodę
`approve` na `Draft`, nie będzie to miało efektu, ponieważ `approve` zwróci
`self`. Gdy wywołamy `approve` na `PendingReview`, zwraca nową, opakowaną
instancję struktury `Published`. Struktura `Published` implementuje cechę
`State`, a dla obu metod `request_review` i `approve` zwraca siebie, ponieważ
wpis powinien pozostać w stanie `Published` w tych przypadkach.

Teraz musimy zaktualizować metodę `content` na `Post`. Chcemy, aby wartość
zwracana z `content` zależała od bieżącego stanu `Post`, więc będziemy mieli
`Post` delegować do metody `content` zdefiniowanej na jego `state`, jak pokazano
w Listingu 18-17.

<Listing number="18-17" file-name="src/lib.rs" caption="Aktualizacja metody `content` na `Post`, aby delegować do metody `content` na `State`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

Ponieważ celem jest zachowanie wszystkich tych reguł wewnątrz struktur, które
implementują `State`, wywołujemy metodę `content` na wartości w `state` i
przekazujemy instancję wpisu (czyli `self`) jako argument. Następnie zwracamy
wartość, która jest zwracana z użycia metody `content` na wartości `state`.

Wywołujemy metodę `as_ref` na `Option`, ponieważ chcemy referencję do wartości
wewnątrz `Option`, a nie własność wartości. Ponieważ `state` jest
`Option<Box<dyn State>>`, gdy wywołujemy `as_ref`, zwracane jest
`Option<&Box<dyn State>>`. Gdybyśmy nie wywołali `as_ref`, otrzymalibyśmy błąd,
ponieważ nie możemy przenieść `state` z pożyczonego `&self` parametru funkcji.

Następnie wywołujemy metodę `unwrap`, o której wiemy, że nigdy nie spanikuje,
ponieważ wiemy, że metody na `Post` zapewniają, że `state` zawsze będzie
zawierać wartość `Some`, gdy te metody się zakończą. To jest jeden z przypadków,
o których mówiliśmy w sekcji ["Gdy Masz Więcej Informacji Niż
Kompilator"][more-info-than-rustc]<!-- ignore --> w Rozdziale 9, gdy wiemy, że
wartość `None` nigdy nie jest możliwa, nawet jeśli kompilator nie jest w stanie
tego zrozumieć.

W tym momencie, gdy wywołujemy `content` na `&Box<dyn State>`, koercja deref
zadziała na `&` i `Box`, tak że metoda `content` będzie ostatecznie wywołana na
typie, który implementuje cechę `State`. Oznacza to, że musimy dodać `content`
do definicji cechy `State`, i tam umieścimy logikę, jaką zawartość zwrócić w
zależności od tego, jaki stan mamy, jak pokazano w Listingu 18-18.

<Listing number="18-18" file-name="src/lib.rs" caption="Dodanie metody `content` do cechy `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

Dodajemy domyślną implementację dla metody `content`, która zwraca pusty wycinek
ciągu. Oznacza to, że nie musimy implementować `content` na strukturach `Draft`
i `PendingReview`. Struktura `Published` nadpisze metodę `content` i zwróci
wartość w `post.content`. Choć wygodne, posiadanie metody `content` na `State`
określającej zawartość `Post` rozmywa granice między odpowiedzialnością `State`
a odpowiedzialnością `Post`.

Zauważ, że potrzebujemy adnotacji czasu życia na tej metodzie, jak omówiliśmy w
Rozdziale 10. Przyjmujemy referencję do `post` jako argument i zwracamy
referencję do części tego `post`, więc czas życia zwracanej referencji jest
powiązany z czasem życia argumentu `post`.

I skończyliśmy — cały Listing 18-11 teraz działa! Zaimplementowaliśmy wzorzec
stanu z regułami przepływu pracy wpisu na blogu. Logika związana z regułami
żyje w obiektach stanu, a nie jest rozproszona po całym `Post`.

> ### Dlaczego Nie Enum?
>
> Możesz się zastanawiać, dlaczego nie użyliśmy enuma z różnymi możliwymi
> stanami wpisu jako wariantami. To z pewnością możliwe rozwiązanie; spróbuj go
> i porównaj końcowe rezultaty, aby zobaczyć, które wolisz! Jedną wadą użycia
> enuma jest to, że każde miejsce, które sprawdza wartość enuma, będzie
> potrzebować wyrażenia `match` lub podobnego, aby obsłużyć każdy możliwy
> wariant. Może to być bardziej powtarzalne niż to rozwiązanie z obiektem cechy.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

#### Ocena Wzorca Stanu

Pokazaliśmy, że Rust jest w stanie zaimplementować obiektowo-zorientowany
wzorzec stanu, aby enkapsulować różne rodzaje zachowania, które wpis powinien
mieć w każdym stanie. Metody na `Post` nic nie wiedzą o różnych zachowaniach.
Ze względu na sposób, w jaki zorganizowaliśmy kod, musimy spojrzeć tylko w jedno
miejsce, aby poznać różne sposoby, w jakie opublikowany wpis może się zachowywać:
implementację cechy `State` na strukturze `Published`.

Gdybyśmy mieli utworzyć alternatywną implementację, która nie używa wzorca
stanu, moglibyśmy zamiast tego użyć wyrażeń `match` w metodach na `Post` lub
nawet w kodzie `main`, który sprawdza stan wpisu i zmienia zachowanie w tych
miejscach. Oznaczałoby to, że musielibyśmy spojrzeć w kilka miejsc, aby
zrozumieć wszystkie implikacje wpisu będącego w stanie opublikowanym.

Z wzorcem stanu metody `Post` i miejsca, w których używamy `Post`, nie
potrzebują wyrażeń `match`, a aby dodać nowy stan, musielibyśmy tylko dodać
nową strukturę i zaimplementować metody cechy na tej jednej strukturze w jednym
miejscu.

Implementacja używająca wzorca stanu jest łatwa do rozszerzenia, aby dodać
więcej funkcjonalności. Aby zobaczyć prostotę utrzymywania kodu, który używa
wzorca stanu, spróbuj kilku z tych sugestii:

- Dodaj metodę `reject`, która zmienia stan wpisu z `PendingReview` z powrotem
  na `Draft`.
- Wymagaj dwóch wywołań `approve`, zanim stan może być zmieniony na `Published`.
- Pozwól użytkownikom dodawać zawartość tekstową tylko wtedy, gdy wpis jest w
  stanie `Draft`. Wskazówka: niech obiekt stanu będzie odpowiedzialny za to, co
  może się zmienić w zawartości, ale nie za modyfikowanie `Post`.

Jedną wadą wzorca stanu jest to, że ponieważ stany implementują przejścia między
stanami, niektóre ze stanów są ze sobą sprzężone. Jeśli dodamy inny stan między
`PendingReview` a `Published`, taki jak `Scheduled`, musielibyśmy zmienić kod w
`PendingReview`, aby przejść do `Scheduled` zamiast tego. Byłoby mniej pracy,
gdyby `PendingReview` nie musiał się zmieniać z dodaniem nowego stanu, ale
oznaczałoby to przełączenie się na inny wzorzec projektowy.

Inną wadą jest to, że zduplikowaliśmy pewną logikę. Aby wyeliminować część
duplikacji, moglibyśmy spróbować stworzyć domyślne implementacje dla metod
`request_review` i `approve` na cesze `State`, które zwracają `self`. Jednak to
nie zadziałałoby: gdy używamy `State` jako obiektu cechy, cecha nie wie, czym
dokładnie będzie konkretne `self`, więc typ zwracany nie jest znany w czasie
kompilacji. (To jedna z reguł kompatybilności dyn wspomnianych wcześniej.)

Inna duplikacja obejmuje podobne implementacje metod `request_review` i
`approve` na `Post`. Obie metody używają `Option::take` z polem `state` `Post`,
i jeśli `state` jest `Some`, delegują do implementacji tej samej metody
opakowanej wartości i ustawiają nową wartość pola `state` na wynik. Gdybyśmy
mieli wiele metod na `Post`, które podążają za tym wzorcem, moglibyśmy rozważyć
zdefiniowanie makra, aby wyeliminować powtórzenie (zobacz sekcję
["Makra"][macros]<!-- ignore --> w Rozdziale 20).

Implementując wzorzec stanu dokładnie tak, jak jest zdefiniowany dla języków
obiektowo-zorientowanych, nie wykorzystujemy w pełni mocnych stron Rusta, jak
moglibyśmy. Przyjrzyjmy się niektórym zmianom, które możemy wprowadzić do
skrzyni `blog`, które mogą uczynić nieprawidłowe stany i przejścia błędami czasu
kompilacji.

### Kodowanie Stanów i Zachowania jako Typów

Pokażemy ci, jak przemyśleć wzorzec stanu, aby uzyskać inny zestaw kompromisów.
Zamiast enkapsulować stany i przejścia całkowicie, tak aby kod zewnętrzny nie
miał o nich wiedzy, zakodujemy stany w różne typy. W konsekwencji system
sprawdzania typów Rusta zapobiegnie próbom użycia szkiców wpisów tam, gdzie
dozwolone są tylko opublikowane wpisy, wydając błąd kompilatora.

Rozważmy pierwszą część `main` w Listingu 18-11:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

Nadal umożliwiamy tworzenie nowych wpisów w stanie szkicu używając `Post::new`
i możliwość dodawania tekstu do zawartości wpisu. Ale zamiast mieć metodę
`content` na szkicu wpisu, która zwraca pusty ciąg, sprawimy, że szkice wpisów
w ogóle nie będą miały metody `content`. W ten sposób, jeśli spróbujemy uzyskać
zawartość szkicu wpisu, otrzymamy błąd kompilatora mówiący, że metoda nie
istnieje. W rezultacie będzie niemożliwe przypadkowe wyświetlenie zawartości
szkicu wpisu w produkcji, ponieważ ten kod nawet się nie skompiluje. Listing
18-19 pokazuje definicję struktury `Post` i struktury `DraftPost`, a także
metody na każdej z nich.

<Listing number="18-19" file-name="src/lib.rs" caption="`Post` z metodą `content` i `DraftPost` bez metody `content`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

Zarówno struktury `Post`, jak i `DraftPost` mają prywatne pole `content`, które
przechowuje tekst wpisu na blogu. Struktury nie mają już pola `state`, ponieważ
przenosimy kodowanie stanu do typów struktur. Struktura `Post` będzie
reprezentować opublikowany wpis i ma metodę `content`, która zwraca `content`.

Nadal mamy funkcję `Post::new`, ale zamiast zwracać instancję `Post`, zwraca
instancję `DraftPost`. Ponieważ `content` jest prywatne i nie ma żadnych funkcji,
które zwracają `Post`, nie jest możliwe utworzenie instancji `Post` w tej chwili.

Struktura `DraftPost` ma metodę `add_text`, więc możemy dodawać tekst do
`content` jak poprzednio, ale zauważ, że `DraftPost` nie ma zdefiniowanej metody
`content`! Więc teraz program zapewnia, że wszystkie wpisy zaczynają się jako
szkice wpisów, a szkice wpisów nie mają swojej zawartości dostępnej do
wyświetlenia. Każda próba obejścia tych ograniczeń spowoduje błąd kompilatora.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

Więc jak otrzymujemy opublikowany wpis? Chcemy wymusić regułę, że szkic wpisu
musi być zrecenzowany i zatwierdzony, zanim może być opublikowany. Wpis w stanie
oczekującej recenzji nadal nie powinien wyświetlać żadnej zawartości.
Zaimplementujmy te ograniczenia, dodając kolejną strukturę, `PendingReviewPost`,
definiując metodę `request_review` na `DraftPost`, aby zwracała
`PendingReviewPost`, i definiując metodę `approve` na `PendingReviewPost`, aby
zwracała `Post`, jak pokazano w Listingu 18-20.

<Listing number="18-20" file-name="src/lib.rs" caption="`PendingReviewPost`, który jest tworzony przez wywołanie `request_review` na `DraftPost` i metoda `approve`, która zamienia `PendingReviewPost` w opublikowany `Post`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

Metody `request_review` i `approve` przejmują własność `self`, tym samym
konsumując instancje `DraftPost` i `PendingReviewPost` i przekształcając je w
`PendingReviewPost` i opublikowany `Post`, odpowiednio. W ten sposób nie będziemy
mieli żadnych pozostałych instancji `DraftPost` po wywołaniu na nich
`request_review` i tak dalej. Struktura `PendingReviewPost` nie ma zdefiniowanej
na niej metody `content`, więc próba odczytania jej zawartości skutkuje błędem
kompilatora, jak w przypadku `DraftPost`. Ponieważ jedynym sposobem na uzyskanie
opublikowanej instancji `Post`, która ma zdefiniowaną metodę `content`, jest
wywołanie metody `approve` na `PendingReviewPost`, a jedynym sposobem na
uzyskanie `PendingReviewPost` jest wywołanie metody `request_review` na
`DraftPost`, zakodowaliśmy teraz przepływ pracy wpisu na blogu w system typów.

Ale musimy również wprowadzić małe zmiany do `main`. Metody `request_review` i
`approve` zwracają nowe instancje zamiast modyfikować strukturę, na której są
wywoływane, więc musimy dodać więcej przypisań przesłaniających `let post =`,
aby zapisać zwrócone instancje. Nie możemy również mieć asercji o tym, że
zawartość szkiców i wpisów oczekujących na recenzję to puste ciągi, ani nie
potrzebujemy ich: nie możemy skompilować kodu, który próbuje użyć zawartości
wpisów w tych stanach. Zaktualizowany kod w `main` pokazano w Listingu 18-21.

<Listing number="18-21" file-name="src/main.rs" caption="Modyfikacje do `main`, aby użyć nowej implementacji przepływu pracy wpisu na blogu">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

Zmiany, które musieliśmy wprowadzić do `main`, aby ponownie przypisać `post`,
oznaczają, że ta implementacja nie podąża już całkowicie za obiektowo-zorientowanym
wzorcem stanu: transformacje między stanami nie są już całkowicie enkapsulowane
w implementacji `Post`. Jednak naszym zyskiem jest to, że nieprawidłowe stany są
teraz niemożliwe ze względu na system typów i sprawdzanie typów, które dzieje się
w czasie kompilacji! To zapewnia, że pewne błędy, takie jak wyświetlenie
zawartości nieopublikowanego wpisu, zostaną odkryte, zanim trafią do produkcji.

Spróbuj zadań zasugerowanych na początku tej sekcji na skrzyni `blog` takiej,
jaka jest po Listingu 18-21, aby zobaczyć, co myślisz o projekcie tej wersji
kodu. Zauważ, że niektóre z zadań mogą być już ukończone w tym projekcie.

Widzieliśmy, że chociaż Rust jest w stanie zaimplementować obiektowo-zorientowane
wzorce projektowe, inne wzorce, takie jak kodowanie stanu w system typów, są
również dostępne w Rust. Te wzorce mają różne kompromisy. Chociaż możesz być
bardzo zaznajomiony z wzorcami obiektowo-zorientowanymi, przemyślenie problemu,
aby wykorzystać funkcje Rusta, może zapewnić korzyści, takie jak zapobieganie
niektórym błędom w czasie kompilacji. Wzorce obiektowo-zorientowane nie zawsze
będą najlepszym rozwiązaniem w Rust ze względu na pewne funkcje, takie jak
własność, których języki obiektowo-zorientowane nie mają.

## Podsumowanie

Niezależnie od tego, czy uważasz, że Rust jest językiem obiektowo-zorientowanym
po przeczytaniu tego rozdziału, teraz wiesz, że możesz użyć obiektów cech, aby
uzyskać niektóre funkcje obiektowo-zorientowane w Rust. Dynamiczne wysyłanie
może dać twojemu kodowi pewną elastyczność w zamian za odrobinę wydajności
wykonania. Możesz użyć tej elastyczności do zaimplementowania wzorców
obiektowo-zorientowanych, które mogą pomóc w utrzymaniu twojego kodu. Rust ma
również inne funkcje, takie jak własność, których języki obiektowo-zorientowane
nie mają. Wzorzec obiektowo-zorientowany nie zawsze będzie najlepszym sposobem
na wykorzystanie mocnych stron Rusta, ale jest dostępną opcją.

Następnie przyjrzymy się wzorcom, które są kolejną funkcją Rusta, która umożliwia
wiele elastyczności. Spojrzeliśmy na nie krótko w całej książce, ale jeszcze nie
widzieliśmy ich pełnej możliwości. Zaczynajmy!

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
