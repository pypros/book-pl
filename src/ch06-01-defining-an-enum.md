## Definiowanie enuma

Podczas gdy struktury dają ci sposób grupowania powiązanych pól i danych, jak
`Rectangle` z jego `width` i `height`, enumy dają ci sposób powiedzenia, że
wartość jest jedną z możliwego zestawu wartości. Na przykład możemy chcieć powiedzieć, że
`Rectangle` jest jednym z zestawu możliwych kształtów, który również zawiera `Circle` i
`Triangle`. Aby to zrobić, Rust pozwala nam zakodować te możliwości jako enum.

Przyjrzyjmy się sytuacji, którą możemy chcieć wyrazić w kodzie, i zobaczmy, dlaczego enumy
są użyteczne i bardziej odpowiednie niż struktury w tym przypadku. Powiedzmy, że musimy pracować
z adresami IP. Obecnie dwa główne standardy są używane dla adresów IP:
wersja czwarta i wersja szósta. Ponieważ są to jedyne możliwości dla
adresu IP, z którymi nasz program się spotka, możemy _wyliczyć_ wszystkie możliwe
warianty, stąd enumeracja bierze swoją nazwę.

Każdy adres IP może być albo adresem wersji czwartej, albo wersji szóstej, ale nie
obydwoma jednocześnie. Ta właściwość adresów IP sprawia, że struktura danych enum jest
odpowiednia, ponieważ wartość enuma może być tylko jednym z jego wariantów.
Zarówno adresy wersji czwartej, jak i szóstej są nadal fundamentalnie adresami
IP, więc powinny być traktowane jako ten sam typ, gdy kod obsługuje
sytuacje, które dotyczą dowolnego rodzaju adresu IP.

Możemy wyrazić tę koncepcję w kodzie przez zdefiniowanie enumeracji `IpAddrKind` i
wylistowanie możliwych rodzajów, jakimi może być adres IP, `V4` i `V6`. To są
warianty enuma:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

`IpAddrKind` jest teraz niestandardowym typem danych, którego możemy użyć gdzie indziej w naszym kodzie.

### Wartości enuma

Możemy tworzyć instancje każdego z dwóch wariantów `IpAddrKind` tak:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Zauważ, że warianty enuma są przestrzennie nazwane pod jego identyfikatorem i używamy
podwójnego dwukropka, aby rozdzielić te dwa. Jest to użyteczne, ponieważ teraz obie wartości
`IpAddrKind::V4` i `IpAddrKind::V6` są tego samego typu: `IpAddrKind`. Możemy
następnie, na przykład, zdefiniować funkcję, która przyjmuje dowolny `IpAddrKind`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

I możemy wywołać tę funkcję z dowolnym wariantem:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

Używanie enumów ma jeszcze więcej zalet. Myśląc więcej o naszym typie adresu IP,
w tej chwili nie mamy sposobu na przechowanie rzeczywistych _danych_ adresu IP; tylko
wiemy, jakiego _rodzaju_ jest. Biorąc pod uwagę, że właśnie nauczyłeś się o strukturach w
Rozdziale 5, możesz być skłonny rozwiązać ten problem za pomocą struktur, jak pokazano w
Listingu 6-1.

<Listing number="6-1" caption="Przechowywanie danych i wariantu `IpAddrKind` adresu IP używając `struct`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

</Listing>

Tutaj zdefiniowaliśmy strukturę `IpAddr`, która ma dwa pola: pole `kind`, które
jest typu `IpAddrKind` (enum, który zdefiniowaliśmy wcześniej) i pole `address`
typu `String`. Mamy dwie instancje tej struktury. Pierwsza to `home`,
i ma wartość `IpAddrKind::V4` jako swoje `kind` z powiązanymi danymi adresu
`127.0.0.1`. Druga instancja to `loopback`. Ma inny
wariant `IpAddrKind` jako swoją wartość `kind`, `V6`, i ma adres `::1`
powiązany z nią. Użyliśmy struktury, aby połączyć wartości `kind` i `address`
razem, więc teraz wariant jest powiązany z wartością.

Jednak reprezentowanie tej samej koncepcji używając tylko enuma jest bardziej zwięzłe:
Zamiast enuma wewnątrz struktury, możemy umieścić dane bezpośrednio w każdym wariancie
enuma. Ta nowa definicja enuma `IpAddr` mówi, że zarówno warianty `V4`, jak i `V6`
będą miały powiązane wartości `String`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Dołączamy dane do każdego wariantu enuma bezpośrednio, więc nie ma potrzeby dodatkowej
struktury. Tutaj łatwiej jest również zobaczyć inny szczegół działania enumów:
Nazwa każdego wariantu enuma, który definiujemy, staje się również funkcją, która
konstruuje instancję enuma. To znaczy, `IpAddr::V4()` jest wywołaniem funkcji,
które przyjmuje argument `String` i zwraca instancję typu `IpAddr`. Automatycznie
otrzymujemy tę funkcję konstruktora zdefiniowaną w wyniku zdefiniowania
enuma.

Jest jeszcze jedna zaleta używania enuma zamiast struktury: Każdy wariant
może mieć różne typy i ilości powiązanych danych. Adresy IP wersji czwartej
zawsze będą miały cztery numeryczne komponenty, które będą miały wartości
między 0 a 255. Gdybyśmy chcieli przechować adresy `V4` jako cztery wartości `u8`, ale
nadal wyrażać adresy `V6` jako jedną wartość `String`, nie bylibyśmy w stanie tego zrobić ze
strukturą. Enumy obsługują ten przypadek z łatwością:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

Pokazaliśmy kilka różnych sposobów definiowania struktur danych do przechowywania adresów IP
wersji czwartej i szóstej. Jednak, jak się okazuje, chęć przechowywania
adresów IP i kodowania, jakiego rodzaju są, jest tak powszechna, że [biblioteka
standardowa ma definicję, której możemy użyć!][IpAddr]<!-- ignore --> Przyjrzyjmy się, jak
biblioteka standardowa definiuje `IpAddr`. Ma dokładnie ten enum i warianty, które
zdefiniowaliśmy i użyliśmy, ale osadza dane adresu wewnątrz wariantów w
formie dwóch różnych struktur, które są zdefiniowane inaczej dla każdego
wariantu:

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

Ten kod ilustruje, że możesz umieścić dowolny rodzaj danych wewnątrz wariantu enuma:
łańcuchy, typy numeryczne lub struktury, na przykład. Możesz nawet dołączyć inny
enum! Również typy biblioteki standardowej często nie są znacznie bardziej skomplikowane niż
to, co mógłbyś wymyślić.

Zauważ, że mimo że biblioteka standardowa zawiera definicję dla `IpAddr`,
nadal możemy tworzyć i używać naszej własnej definicji bez konfliktu, ponieważ nie
wprowadziliśmy definicji biblioteki standardowej do naszego zakresu. Będziemy rozmawiać
więcej o wprowadzaniu typów do zakresu w Rozdziale 7.

Przyjrzyjmy się innemu przykładowi enuma w Listingu 6-2: Ten ma szeroką
różnorodność typów osadzonych w swoich wariantach.

<Listing number="6-2" caption="Enum `Message`, którego warianty przechowują różne ilości i typy wartości">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

Ten enum ma cztery warianty z różnymi typami:

- `Quit`: Nie ma żadnych powiązanych danych
- `Move`: Ma nazwane pola, jak robi to struktura
- `Write`: Zawiera pojedynczy `String`
- `ChangeColor`: Zawiera trzy wartości `i32`

Definiowanie enuma z wariantami takimi jak te w Listingu 6-2 jest podobne do
definiowania różnych rodzajów definicji struktur, z wyjątkiem tego, że enum nie używa
słowa kluczowego `struct`, a wszystkie warianty są zgrupowane razem pod typem `Message`.
Następujące struktury mogłyby przechowywać te same dane, które przechowują poprzednie warianty
enuma:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Ale gdybyśmy użyli różnych struktur, z których każda ma swój własny typ, nie
moglibyśmy tak łatwo zdefiniować funkcji, która przyjmuje dowolny z tych rodzajów wiadomości, jak
moglibyśmy z enumem `Message` zdefiniowanym w Listingu 6-2, który jest pojedynczym typem.

Jest jeszcze jedno podobieństwo między enumami a strukturami: Tak jak możemy
definiować metody na strukturach używając `impl`, możemy również definiować metody na
enumach. Oto metoda o nazwie `call`, którą moglibyśmy zdefiniować na naszym enumie `Message`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

Ciało metody użyłoby `self`, aby uzyskać wartość, na której wywołaliśmy
metodę. W tym przykładzie utworzyliśmy zmienną `m`, która ma wartość
`Message::Write(String::from("hello"))`, i to jest tym, czym będzie `self` w
ciele metody `call`, gdy `m.call()` się uruchomi.

Przyjrzyjmy się innemu enumowi w bibliotece standardowej, który jest bardzo powszechny i
użyteczny: `Option`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### Enum `Option`

Ta sekcja bada studium przypadku `Option`, który jest innym enumem zdefiniowanym
przez bibliotekę standardową. Typ `Option` koduje bardzo powszechny scenariusz, w
którym wartość może być czymś lub może być niczym.

Na przykład, jeśli zażądasz pierwszego elementu z niepustej listy, otrzymasz
wartość. Jeśli zażądasz pierwszego elementu z pustej listy, nie otrzymasz niczego.
Wyrażenie tej koncepcji w kategoriach systemu typów oznacza, że kompilator może
sprawdzić, czy obsłużyłeś wszystkie przypadki, które powinieneś obsłużyć; ta
funkcjonalność może zapobiec błędom, które są niezwykle powszechne w innych językach
programowania.

Projektowanie języków programowania jest często myślane w kategoriach tego, które funkcje
uwzględniasz, ale funkcje, które wykluczasz, są również ważne. Rust nie ma
funkcji null, którą mają wiele innych języków. _Null_ jest wartością, która oznacza, że nie ma
tam wartości. W językach z null zmienne mogą zawsze być w jednym z
dwóch stanów: null lub nie-null.

W swojej prezentacji z 2009 roku "Null References: The Billion Dollar Mistake" Tony
Hoare, wynalazca null, powiedział:

> Nazywam to moim błędem wartym miliard dolarów. W tamtym czasie projektowałem pierwszy
> kompleksowy system typów dla referencji w języku obiektowym. Moim
> celem było zapewnienie, że wszystkie użycia referencji będą absolutnie bezpieczne, ze
> sprawdzaniem wykonywanym automatycznie przez kompilator. Ale nie mogłem się oprzeć
> pokusie umieszczenia referencji null, po prostu dlatego, że było to tak łatwe do
> zaimplementowania. To doprowadziło do niezliczonych błędów, luk w zabezpieczeniach i awarii systemów,
> które prawdopodobnie spowodowały miliard dolarów bólu i szkód w
> ciągu ostatnich czterdziestu lat.

Problem z wartościami null polega na tym, że jeśli spróbujesz użyć wartości null jako
wartości nie-null, otrzymasz błąd jakiegoś rodzaju. Ponieważ ta właściwość null lub nie-null
jest wszechobecna, niezwykle łatwo jest popełnić tego rodzaju błąd.

Jednak koncepcja, którą null próbuje wyrazić, jest nadal użyteczna:
Null jest wartością, która jest obecnie niepoprawna lub nieobecna z jakiegoś powodu.

Problem nie leży naprawdę w koncepcji, ale w konkretnej
implementacji. W związku z tym Rust nie ma nulli, ale ma enum,
który może zakodować koncepcję wartości obecnej lub nieobecnej. Ten enum to
`Option<T>` i jest [zdefiniowany przez bibliotekę standardową][option]<!-- ignore -->
następująco:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

Enum `Option<T>` jest tak użyteczny, że jest nawet zawarty w preludium; nie
musisz wprowadzać go do zakresu jawnie. Jego warianty są również zawarte w
preludium: Możesz użyć `Some` i `None` bezpośrednio bez prefiksu `Option::`.
Enum `Option<T>` jest nadal tylko zwykłym enumem, a `Some(T)` i
`None` są nadal wariantami typu `Option<T>`.

Składnia `<T>` jest funkcją Rusta, o której jeszcze nie rozmawialiśmy. To
parametr typu generycznego i omówimy generyki bardziej szczegółowo w Rozdziale 10.
Na razie wszystko, co musisz wiedzieć, to że `<T>` oznacza, że wariant `Some`
enuma `Option` może przechowywać jeden fragment danych dowolnego typu i że każdy
konkretny typ, który jest używany w miejscu `T`, sprawia, że ogólny typ `Option<T>`
jest innym typem. Oto kilka przykładów użycia wartości `Option` do przechowywania
typów liczbowych i znakowych:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

Typ `some_number` to `Option<i32>`. Typ `some_char` to
`Option<char>`, który jest innym typem. Rust może wywnioskować te typy, ponieważ
określiliśmy wartość wewnątrz wariantu `Some`. Dla `absent_number` Rust
wymaga od nas adnotacji ogólnego typu `Option`: Kompilator nie może wywnioskować
typu, który będzie przechowywał odpowiedni wariant `Some`, patrząc tylko na
wartość `None`. Tutaj mówimy Rustowi, że mamy na myśli, aby `absent_number` był typu
`Option<i32>`.

Gdy mamy wartość `Some`, wiemy, że wartość jest obecna, a wartość jest
przechowywana wewnątrz `Some`. Gdy mamy wartość `None`, w pewnym sensie oznacza to
to samo co null: Nie mamy poprawnej wartości. Więc dlaczego posiadanie `Option<T>`
jest lepsze niż posiadanie null?

Krótko mówiąc, ponieważ `Option<T>` i `T` (gdzie `T` może być dowolnym typem) są różnymi
typami, kompilator nie pozwoli nam użyć wartości `Option<T>`, jakby była
definitywnie poprawną wartością. Na przykład ten kod się nie skompiluje, ponieważ
próbuje dodać `i8` do `Option<i8>`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

Jeśli uruchomimy ten kod, otrzymamy komunikat błędu taki jak ten:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

Intensywne! W efekcie ten komunikat błędu oznacza, że Rust nie rozumie, jak
dodać `i8` i `Option<i8>`, ponieważ są różnymi typami. Gdy
mamy wartość typu takiego jak `i8` w Rust, kompilator zapewni, że
zawsze mamy poprawną wartość. Możemy postępować pewnie bez konieczności sprawdzania
null przed użyciem tej wartości. Tylko gdy mamy `Option<i8>` (lub
jakikolwiek typ wartości, z którym pracujemy), musimy martwić się o możliwe
nieposiadanie wartości, a kompilator upewni się, że obsłużymy ten przypadek przed
użyciem wartości.

Innymi słowy, musisz przekonwertować `Option<T>` na `T`, zanim będziesz mógł
wykonać operacje `T` na nim. Ogólnie to pomaga wychwycić jeden z najbardziej
powszechnych problemów z null: zakładanie, że coś nie jest null, gdy faktycznie jest.

Eliminowanie ryzyka niepoprawnego założenia wartości nie-null pomaga ci być bardziej
pewnym swojego kodu. Aby mieć wartość, która może być null, musisz
jawnie wyrazić zgodę, czyniąc typ tej wartości `Option<T>`. Następnie, gdy
używasz tej wartości, musisz jawnie obsłużyć przypadek, gdy
wartość jest null. Wszędzie tam, gdzie wartość ma typ, który nie jest `Option<T>`,
_możesz_ bezpiecznie założyć, że wartość nie jest null. To była celowa decyzja
projektowa dla Rusta, aby ograniczyć wszechobecność null i zwiększyć bezpieczeństwo kodu
Rusta.

Więc jak wydobyć wartość `T` z wariantu `Some`, gdy masz wartość
typu `Option<T>`, abyś mógł użyć tej wartości? Enum `Option<T>` ma
dużą liczbę metod, które są użyteczne w różnych sytuacjach; możesz
sprawdzić je w [jego dokumentacji][docs]<!-- ignore -->. Zapoznanie się
z metodami na `Option<T>` będzie niezwykle użyteczne w twojej podróży z
Rustem.

Ogólnie, aby użyć wartości `Option<T>`, chcesz mieć kod, który
obsłuży każdy wariant. Chcesz jakiś kod, który uruchomi się tylko, gdy masz
wartość `Some(T)`, i ten kod może użyć wewnętrznego `T`. Chcesz jakiś
inny kod, który uruchomi się tylko, jeśli masz wartość `None`, i ten kod nie ma
dostępnej wartości `T`. Wyrażenie `match` jest konstrukcją przepływu sterowania, która
robi dokładnie to, gdy jest używane z enumami: Uruchomi różny kod w zależności od
tego, który wariant enuma ma, a ten kod może użyć danych wewnątrz
dopasowanej wartości.

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html
