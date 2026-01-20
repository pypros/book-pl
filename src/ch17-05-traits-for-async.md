<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## Bliższe spojrzenie na cechy dla Async

W całym rozdziale używaliśmy cech `Future`, `Stream` i `StreamExt`
na różne sposoby. Do tej pory jednak unikaliśmy zagłębiania się zbyt daleko w
szczegóły tego, jak działają lub jak pasują do siebie, co jest w porządku przez większość
czasu w codziennej pracy z Rustem. Czasami jednak napotkasz
sytuacje, w których będziesz musiał zrozumieć trochę więcej szczegółów tych cech,
wraz z typem `Pin` i cechą `Unpin`. W tej sekcji zagłębimy się
wystarczająco, aby pomóc w tych scenariuszach, nadal pozostawiając _naprawdę_ głębokie nurkowanie
dla innej dokumentacji.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### Cecha `Future`

Zacznijmy od bliższego spojrzenia na to, jak działa cecha `Future`. Oto jak
Rust ją definiuje:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Ta definicja cechy zawiera wiele nowych typów, a także
składnię, której wcześniej nie widzieliśmy, więc przejdźmy przez definicję kawałek po kawałku.

Po pierwsze, powiązany typ `Output` cechy `Future` mówi, do czego future się rozwiązuje.
Jest to analogiczne do powiązanego typu `Item` dla cechy `Iterator`.
Po drugie, `Future` ma metodę `poll`, która przyjmuje specjalną referencję `Pin`
dla swojego parametru `self` oraz zmienną referencję do typu `Context` i
zwraca `Poll<Self::Output>`. Porozmawiamy więcej o `Pin` i `Context` za
chwilę. Na razie skupmy się na tym, co metoda zwraca, typie `Poll`:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Ten typ `Poll` jest podobny do `Option`. Ma jeden wariant, który ma wartość,
`Ready(T)`, i jeden, który jej nie ma, `Pending`. `Poll` oznacza jednak coś zupełnie
innego niż `Option`! Wariant `Pending` wskazuje, że future
nadal ma pracę do wykonania, więc wywołujący będzie musiał sprawdzić ponownie później. Wariant `Ready`
wskazuje, że `Future` zakończyło swoją pracę i wartość `T` jest
dostępna.

> Uwaga: Rzadko trzeba wywoływać `poll` bezpośrednio, ale jeśli musisz,
> pamiętaj, że w przypadku większości futures wywołujący nie powinien wywoływać `poll` ponownie po tym,
> jak future zwróciło `Ready`. Wiele futures wpadnie w panikę, jeśli zostanie odpytane ponownie po
> staniu się gotowym. Futures, które są bezpieczne do ponownego odpytywania, wyraźnie to powiedzą w
> swojej dokumentacji. Jest to podobne do zachowania `Iterator::next`.

Gdy widzisz kod, który używa `await`, Rust kompiluje go pod maską do kodu,
który wywołuje `poll`. Jeśli spojrzysz wstecz na Listing 17-4, gdzie wydrukowaliśmy
tytuł strony dla pojedynczego URL, gdy się rozwiązał, Rust kompiluje to do czegoś
w rodzaju (choć nie dokładnie) tego:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // Ale co tutaj?
    }
}
```

Co powinniśmy zrobić, gdy future jest nadal `Pending`? Potrzebujemy jakiegoś sposobu, aby spróbować
ponownie, i ponownie, i ponownie, dopóki future nie będzie w końcu gotowe. Innymi słowy,
potrzebujemy pętli:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

Gdyby Rust skompilował to dokładnie do tego kodu, każde `await` byłoby
blokujące—dokładnie odwrotnie niż zamierzaliśmy! Zamiast tego Rust zapewnia,
że pętla może przekazać kontrolę czemuś, co może zatrzymać pracę nad tym
future, aby pracować nad innymi futures, a następnie sprawdzić to ponownie później. Jak widzieliśmy,
tym czymś jest środowisko wykonawcze async, a ta praca planowania i koordynacji
jest jednym z jego głównych zadań.

W sekcji ["Wysyłanie danych między dwoma zadaniami za pomocą przekazywania
komunikatów"][message-passing]<!-- ignore --> opisaliśmy czekanie na
`rx.recv`. Wywołanie `recv` zwraca future, a oczekiwanie na future je odpytuje.
Zauważyliśmy, że środowisko wykonawcze zatrzyma future, dopóki nie będzie gotowe z
`Some(message)` lub `None`, gdy kanał się zamknie. Dzięki głębszemu
zrozumieniu cechy `Future`, a konkretnie `Future::poll`, możemy
zobaczyć, jak to działa. Środowisko wykonawcze wie, że future nie jest gotowe, gdy zwraca
`Poll::Pending`. Odwrotnie, środowisko wykonawcze wie, że future _jest_ gotowe i
posuwa je naprzód, gdy `poll` zwraca `Poll::Ready(Some(message))` lub
`Poll::Ready(None)`.

Dokładne szczegóły tego, jak środowisko wykonawcze to robi, wykraczają poza zakres tej książki,
ale kluczem jest zobaczenie podstawowej mechaniki futures: środowisko wykonawcze _odpytuje_ każde
future, za które jest odpowiedzialne, usypiając future z powrotem, gdy nie jest
jeszcze gotowe.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### Typ `Pin` i cecha `Unpin`

W Listingu 17-13 użyliśmy makra `trpl::join!`, aby oczekiwać na trzy
futures. Jednak często mamy kolekcję, taką jak wektor, zawierającą
pewną liczbę futures, która nie będzie znana do czasu wykonania. Zmieńmy Listing
17-13 na kod w Listingu 17-23, który umieszcza trzy futures w wektorze
i wywołuje funkcję `trpl::join_all` zamiast tego, co jeszcze się nie skompiluje.

<Listing number="17-23" caption="Oczekiwanie na futures w kolekcji" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

Umieszczamy każde future w `Box`, aby uczynić je _obiektami cech_, tak jak
zrobiliśmy w sekcji "Zwracanie błędów z `run`" w Rozdziale 12. (Omówimy
obiekty cech szczegółowo w Rozdziale 18.) Używanie obiektów cech pozwala nam traktować każde
z anonimowych futures produkowanych przez te typy jako ten sam typ, ponieważ wszystkie
one implementują cechę `Future`.

To może być zaskakujące. W końcu żaden z bloków async nic nie zwraca,
więc każdy produkuje `Future<Output = ()>`. Pamiętaj jednak, że `Future` to
cecha, a kompilator tworzy unikalny enum dla każdego bloku async,
nawet gdy mają identyczne typy wyjściowe. Tak jak nie możesz umieścić dwóch
różnych ręcznie napisanych struktur w `Vec`, nie możesz mieszać enumów generowanych przez kompilator.

Następnie przekazujemy kolekcję futures do funkcji `trpl::join_all` i
oczekujemy na wynik. Jednak to się nie kompiluje; oto odpowiednia część
komunikatów o błędach.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

Uwaga w tym komunikacie o błędzie mówi nam, że powinniśmy użyć makra `pin!`, aby
_przypiąć_ wartości, co oznacza umieszczenie ich w typie `Pin`, który
gwarantuje, że wartości nie zostaną przeniesione w pamięci. Komunikat o błędzie mówi, że przypinanie
jest wymagane, ponieważ `dyn Future<Output = ()>` musi implementować cechę `Unpin`,
a obecnie tego nie robi.

Funkcja `trpl::join_all` zwraca strukturę o nazwie `JoinAll`. Ta struktura jest
generyczna nad typem `F`, który jest ograniczony do implementowania cechy `Future`.
Bezpośrednie oczekiwanie na future z `await` przypina future niejawnie. Dlatego
nie musimy używać `pin!` wszędzie tam, gdzie chcemy oczekiwać na futures.

Jednak nie oczekujemy tutaj bezpośrednio na future. Zamiast tego konstruujemy nowe
future, JoinAll, przekazując kolekcję futures do funkcji `join_all`.
Sygnatura dla `join_all` wymaga, aby typy elementów w
kolekcji wszystkie implementowały cechę `Future`, a `Box<T>` implementuje `Future`
tylko wtedy, gdy `T`, które opakowuje, jest future, które implementuje cechę `Unpin`.

To dużo do przyswojenia! Aby naprawdę to zrozumieć, zanurzmy się trochę dalej
w to, jak cecha `Future` faktycznie działa, szczególnie wokół przypinania. Spójrz
ponownie na definicję cechy `Future`:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Parametr `cx` i jego typ `Context` są kluczem do tego, jak środowisko wykonawcze faktycznie
wie, kiedy sprawdzić dowolne dane future, będąc nadal leniwym. Ponownie, szczegóły
tego, jak to działa, wykraczają poza zakres tego rozdziału, i zazwyczaj tylko
musisz o tym myśleć, gdy piszesz niestandardową implementację `Future`. Zamiast tego skupimy się
na typie dla `self`, ponieważ jest to pierwszy raz, gdy widzimy
metodę, w której `self` ma adnotację typu. Adnotacja typu dla `self` działa
jak adnotacje typów dla innych parametrów funkcji, ale z dwoma kluczowymi
różnicami:

- Mówi Rustowi, jakiego typu `self` musi być, aby metoda mogła być wywołana.
- Nie może być po prostu dowolnym typem. Jest ograniczony do typu, na którym metoda jest
  zaimplementowana, referencji lub inteligentnego wskaźnika do tego typu, lub `Pin` opakowującego
  referencję do tego typu.

Zobaczymy więcej na temat tej składni w [Rozdziale 18][ch-18]<!-- ignore -->. Na razie
wystarczy wiedzieć, że jeśli chcemy odpytać future, aby sprawdzić, czy jest
`Pending` czy `Ready(Output)`, potrzebujemy zmiennej referencji opakowanej w `Pin` do
typu.

`Pin` to opakowanie dla typów podobnych do wskaźników, takich jak `&`, `&mut`, `Box` i `Rc`.
(Technicznie `Pin` działa z typami, które implementują cechy `Deref` lub `DerefMut`,
ale jest to skutecznie równoważne pracy tylko z referencjami i
inteligentnymi wskaźnikami.) `Pin` nie jest sam w sobie wskaźnikiem i nie ma żadnego zachowania
własnego, jak `Rc` i `Arc` z liczeniem referencji; jest to czysto narzędzie, którego
kompilator może użyć do egzekwowania ograniczeń na użycie wskaźników.

Przypomnienie, że `await` jest implementowane w kategoriach wywołań `poll`, zaczyna
wyjaśniać komunikat o błędzie, który widzieliśmy wcześniej, ale był on w kategoriach `Unpin`, a nie
`Pin`. Więc jak dokładnie `Pin` odnosi się do `Unpin`, i dlaczego `Future` potrzebuje
`self` w typie `Pin`, aby wywołać `poll`?

Pamiętaj z wcześniejszej części tego rozdziału, że seria punktów await w future
jest kompilowana do maszyny stanów, a kompilator upewnia się, że maszyna stanów
przestrzega wszystkich normalnych zasad Rusta dotyczących bezpieczeństwa, w tym pożyczania
i własności. Aby to zadziałało, Rust patrzy na to, jakie dane są potrzebne między jednym
punktem await a albo następnym punktem await, albo końcem bloku async. Następnie
tworzy odpowiedni wariant w skompilowanej maszynie stanów. Każdy
wariant otrzymuje dostęp, którego potrzebuje, do danych, które będą używane w tej sekcji
kodu źródłowego, czy to przez przejęcie własności tych danych, czy przez uzyskanie
zmiennej lub niezmiennej referencji do nich.

Jak dotąd, wszystko dobrze: jeśli coś pomylimy w własności lub referencjach w
danym bloku async, sprawdzanie pożyczania nam powie. Gdy chcemy przenieść
future odpowiadające temu blokowi—jak przeniesienie go do `Vec`, aby
przekazać do `join_all`—sprawy stają się trudniejsze.

Gdy przenosimy future—czy to przez wpchnięcie go do struktury danych, aby użyć jako
iteratora z `join_all`, czy przez zwrócenie go z funkcji—to faktycznie oznacza
przeniesienie maszyny stanów, którą Rust dla nas tworzy. I w przeciwieństwie do większości innych typów w
Ruście, futures, które Rust tworzy dla bloków async, mogą skończyć z referencjami do
siebie w polach dowolnego danego wariantu, jak pokazano na uproszczonej ilustracji na Rysunku 17-4.

<figure>

<img alt="Tabela jednokolumnowa, trzywierszowa reprezentująca future, fut1, która ma wartości danych 0 i 1 w pierwszych dwóch wierszach i strzałkę wskazującą z trzeciego wiersza z powrotem do drugiego wiersza, reprezentującą wewnętrzną referencję w future." src="img/trpl17-04.svg" class="center" />

<figcaption>Rysunek 17-4: Typ danych samo-referencyjny</figcaption>

</figure>

Domyślnie jednak każdy obiekt, który ma referencję do siebie, jest niebezpieczny do przeniesienia,
ponieważ referencje zawsze wskazują na rzeczywisty adres pamięci tego, do czego się
odnoszą (zobacz Rysunek 17-5). Jeśli przeniesiesz samą strukturę danych, te
wewnętrzne referencje pozostaną wskazujące na starą lokalizację. Jednak ta
lokalizacja pamięci jest teraz nieważna. Po pierwsze, jej wartość nie zostanie zaktualizowana,
gdy wprowadzisz zmiany do struktury danych. Po drugie—co ważniejsze—
komputer jest teraz wolny do ponownego użycia tej pamięci do innych celów! Możesz skończyć
czytając całkowicie niepowiązane dane później.

<figure>

<img alt="Dwie tabele, przedstawiające dwa futures, fut1 i fut2, z których każde ma jedną kolumnę i trzy wiersze, reprezentujące wynik przeniesienia future z fut1 do fut2. Pierwsza, fut1, jest wyszarzona, ze znakiem zapytania w każdym indeksie, reprezentującym nieznaną pamięć. Druga, fut2, ma 0 i 1 w pierwszym i drugim wierszu oraz strzałkę wskazującą z jej trzeciego wiersza z powrotem do drugiego wiersza fut1, reprezentującą wskaźnik, który odnosi się do starej lokalizacji w pamięci future przed jej przeniesieniem." src="img/trpl17-05.svg" class="center" />

<figcaption>Rysunek 17-5: Niebezpieczny wynik przeniesienia typu danych samo-referencyjnego</figcaption>

</figure>

Teoretycznie kompilator Rusta mógłby próbować aktualizować każdą referencję do
obiektu za każdym razem, gdy zostanie przeniesiony, ale mogłoby to dodać dużo narzutu wydajności,
szczególnie jeśli cała sieć referencji wymaga aktualizacji. Gdybyśmy zamiast tego mogli upewnić się,
że dana struktura danych _nie przesuwa się w pamięci_, nie musielibyśmy
aktualizować żadnych referencji. To jest dokładnie to, do czego służy sprawdzanie pożyczania Rusta:
w bezpiecznym kodzie zapobiega przenoszeniu dowolnego elementu z aktywną referencją do
niego.

`Pin` opiera się na tym, aby dać nam dokładną gwarancję, której potrzebujemy. Gdy _przypinamy_
wartość, opakowując wskaźnik do tej wartości w `Pin`, nie może się już poruszać. Zatem,
jeśli masz `Pin<Box<SomeType>>`, faktycznie przypinasz wartość `SomeType`, _a nie_
wskaźnik `Box`. Rysunek 17-6 ilustruje ten proces.

<figure>

<img alt="Trzy pudełka ułożone obok siebie. Pierwsze jest oznaczone "Pin", drugie "b1", a trzecie "pinned". W "pinned" jest tabela oznaczona "fut", z jedną kolumną; reprezentuje future z komórkami dla każdej części struktury danych. Jej pierwsza komórka ma wartość "0", jej druga komórka ma strzałkę wychodzącą z niej i wskazującą na czwartą i ostatnią komórkę, która ma wartość "1", a trzecia komórka ma przerywane linie i wielokropek, aby wskazać, że mogą być inne części struktury danych. Razem tabela "fut" reprezentuje future, które jest samo-referencyjne. Strzałka opuszcza pudełko oznaczone "Pin", przechodzi przez pudełko oznaczone "b1" i kończy się wewnątrz pudełka "pinned" w tabeli "fut"." src="img/trpl17-06.svg" class="center" />

<figcaption>Rysunek 17-6: Przypinanie `Box`, który wskazuje na typ future samo-referencyjny</figcaption>

</figure>

W rzeczywistości wskaźnik `Box` może nadal swobodnie się poruszać. Pamiętaj: zależy nam na
upewnieniu się, że dane ostatecznie referencjonowane pozostają na miejscu. Jeśli wskaźnik
się porusza, _ale dane, na które wskazuje_, są w tym samym miejscu, jak na Rysunku
17-7, nie ma potencjalnego problemu. (Jako niezależne ćwiczenie spójrz na dokumentację
typów oraz modułu `std::pin` i spróbuj wymyślić, jak byś to
zrobił z `Pin` opakowującym `Box`.) Kluczem jest to, że sam typ samo-referencyjny
nie może się poruszać, ponieważ jest nadal przypięty.

<figure>

<img alt="Cztery pudełka ułożone w trzech przybliżonych kolumnach, identyczne z poprzednim diagramem ze zmianą w drugiej kolumnie. Teraz są dwa pudełka w drugiej kolumnie, oznaczone "b1" i "b2", "b1" jest wyszarzone, a strzałka z "Pin" przechodzi przez "b2" zamiast "b1", wskazując, że wskaźnik przeniósł się z "b1" do "b2", ale dane w "pinned" nie zostały przeniesione." src="img/trpl17-07.svg" class="center" />

<figcaption>Rysunek 17-7: Przenoszenie `Box`, który wskazuje na typ future samo-referencyjny</figcaption>

</figure>

Jednak większość typów jest całkowicie bezpieczna do przenoszenia, nawet jeśli znajdują się
za wskaźnikiem `Pin`. Musimy myśleć o przypinaniu tylko wtedy, gdy elementy mają
wewnętrzne referencje. Wartości prymitywne, takie jak liczby i wartości logiczne, są bezpieczne,
ponieważ oczywiście nie mają żadnych wewnętrznych referencji.
Większość typów, z którymi normalnie pracujesz w Ruście, również nie ma. Możesz przenosić
`Vec`, na przykład, bez martwienia się. Biorąc pod uwagę to, co widzieliśmy do tej pory, gdybyś
miał `Pin<Vec<String>>`, musiałbyś robić wszystko za pomocą bezpiecznych, ale
restrykcyjnych API dostarczanych przez `Pin`, mimo że `Vec<String>` jest zawsze bezpieczny
do przeniesienia, jeśli nie ma innych referencji do niego. Potrzebujemy sposobu, aby powiedzieć
kompilatorowi, że w porządku jest przenosić elementy w takich przypadkach—i tu wchodzi w grę `Unpin`.

`Unpin` to cecha znacznikowa, podobna do cech `Send` i `Sync`, które widzieliśmy w
Rozdziale 16, i dlatego nie ma własnej funkcjonalności. Cechy znacznikowe istnieją tylko po to,
aby powiedzieć kompilatorowi, że bezpieczne jest używanie typu implementującego daną cechę w
określonym kontekście. `Unpin` informuje kompilator, że dany typ _nie_
musi przestrzegać żadnych gwarancji dotyczących tego, czy wartość w pytaniu może być bezpiecznie
przeniesiona.

Tak jak w przypadku `Send` i `Sync`, kompilator implementuje `Unpin` automatycznie
dla wszystkich typów, dla których może udowodnić, że jest to bezpieczne. Szczególny przypadek, ponownie podobny do
`Send` i `Sync`, to miejsce, gdzie `Unpin` _nie_ jest zaimplementowane dla typu.
Notacja dla tego to <code>impl !Unpin for <em>SomeType</em></code>, gdzie
<code><em>SomeType</em></code> to nazwa typu, który _musi_ przestrzegać
tych gwarancji, aby być bezpiecznym, gdy wskaźnik do tego typu jest używany w `Pin`.

Innymi słowy, są dwie rzeczy do zapamiętania o relacji
między `Pin` i `Unpin`. Po pierwsze, `Unpin` to "normalny" przypadek, a `!Unpin` to
szczególny przypadek. Po drugie, czy typ implementuje `Unpin` czy `!Unpin` _tylko_
ma znaczenie, gdy używasz przypiętego wskaźnika do tego typu, jak <code>Pin<&mut
<em>SomeType</em>></code>.

Aby to uczynić konkretnym, pomyśl o `String`: ma długość i znaki Unicode,
które go tworzą. Możemy owinąć `String` w `Pin`, jak widać na Rysunku
17-8. Jednak `String` automatycznie implementuje `Unpin`, tak jak większość innych typów
w Ruście.

<figure>

<img alt="Pudełko oznaczone "Pin" po lewej ze strzałką idącą od niego do pudełka oznaczonego "String" po prawej. Pudełko "String" zawiera dane 5usize, reprezentujące długość ciągu, oraz litery "h", "e", "l", "l" i "o" reprezentujące znaki ciągu "hello" przechowywane w tej instancji String. Przerywany prostokąt otacza pudełko "String" i jego etykietę, ale nie pudełko "Pin"." src="img/trpl17-08.svg" class="center" />

<figcaption>Rysunek 17-8: Przypinanie `String`; przerywana linia wskazuje, że `String` implementuje cechę `Unpin` i dlatego nie jest przypięty</figcaption>

</figure>

W rezultacie możemy robić rzeczy, które byłyby nielegalne, gdyby `String` implementował
`!Unpin` zamiast tego, takie jak zastąpienie jednego ciągu innym w dokładnie tym samym
miejscu w pamięci, jak na Rysunku 17-9. To nie narusza kontraktu `Pin`,
ponieważ `String` nie ma wewnętrznych referencji, które czynią go niebezpiecznym do przenoszenia.
To jest dokładnie dlatego implementuje `Unpin` zamiast `!Unpin`.

<figure>

<img alt="Te same dane ciągu "hello" z poprzedniego przykładu, teraz oznaczone "s1" i wyszarzone. Pudełko "Pin" z poprzedniego przykładu teraz wskazuje na inną instancję String, która jest oznaczona "s2", jest ważna, ma długość 7usize i zawiera znaki ciągu "goodbye". s2 jest otoczony przerywany prostokątem, ponieważ również implementuje cechę Unpin." src="img/trpl17-09.svg" class="center" />

<figcaption>Rysunek 17-9: Zastąpienie `String` całkowicie innym `String` w pamięci</figcaption>

</figure>

Teraz wiemy wystarczająco, aby zrozumieć błędy zgłoszone dla tego wywołania `join_all`
z Listingu 17-23. Pierwotnie próbowaliśmy przenieść futures produkowane przez
bloki async do `Vec<Box<dyn Future<Output = ()>>>`, ale jak widzieliśmy,
te futures mogą mieć wewnętrzne referencje, więc nie implementują automatycznie
`Unpin`. Gdy je przypniemy, możemy przekazać wynikowy typ `Pin` do
`Vec`, pewni, że podstawowe dane w futures _nie_ zostaną
przeniesione. Listing 17-24 pokazuje, jak naprawić kod, wywołując makro `pin!`
tam, gdzie każde z trzech futures jest zdefiniowane, i dostosowując typ obiektu cechy.

<Listing number="17-24" caption="Przypinanie futures, aby umożliwić przeniesienie ich do wektora">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

Ten przykład teraz się kompiluje i działa, i moglibyśmy dodawać lub usuwać futures z
wektora w czasie wykonywania i łączyć je wszystkie.

`Pin` i `Unpin` są głównie ważne dla budowania bibliotek niższego poziomu lub
gdy budujesz samo środowisko wykonawcze, a nie dla codziennego kodu Rusta.
Gdy jednak zobaczysz te cechy w komunikatach o błędach, teraz będziesz miał lepsze
pojęcie, jak naprawić swój kod!

> Uwaga: Ta kombinacja `Pin` i `Unpin` umożliwia bezpieczne
> implementowanie całej klasy złożonych typów w Ruście, które w przeciwnym razie okazałyby się
> wyzwaniem, ponieważ są samo-referencyjne. Typy, które wymagają `Pin`, pojawiają się
> najczęściej w async Rust dzisiaj, ale co jakiś czas możesz
> je zobaczyć również w innych kontekstach.
>
> Szczegóły tego, jak działają `Pin` i `Unpin`, oraz zasady, których muszą
> przestrzegać, są obszernie omówione w dokumentacji API dla `std::pin`, więc
> jeśli jesteś zainteresowany nauką więcej, to świetne miejsce na start.
>
> Jeśli chcesz zrozumieć, jak rzeczy działają pod maską jeszcze bardziej szczegółowo,
> zobacz Rozdziały [2][under-the-hood]<!-- ignore --> i
> [4][pinning]<!-- ignore --> z
> [_Asynchronous Programming in Rust_][async-book].

### Cecha `Stream`

Teraz, gdy masz głębsze zrozumienie cech `Future`, `Pin` i `Unpin`, możemy
zwrócić naszą uwagę na cechę `Stream`. Jak nauczyłeś się wcześniej w
rozdziale, strumienie są podobne do asynchronicznych iteratorów. W przeciwieństwie do `Iterator` i
`Future`, jednak `Stream` nie ma definicji w bibliotece standardowej w momencie
pisania tego tekstu, ale _jest_ bardzo powszechna definicja ze skrzyni `futures`
używana w całym ekosystemie.

Przejrzyjmy definicje cech `Iterator` i `Future` przed
spojrzeniem na to, jak cecha `Stream` może je połączyć. Z `Iterator` mamy
ideę sekwencji: jego metoda `next` dostarcza
`Option<Self::Item>`. Z `Future` mamy ideę gotowości w czasie:
jego metoda `poll` dostarcza `Poll<Self::Output>`. Aby reprezentować sekwencję
elementów, które stają się gotowe w czasie, definiujemy cechę `Stream`, która łączy te
funkcje:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

Cecha `Stream` definiuje powiązany typ o nazwie `Item` dla typu
elementów produkowanych przez strumień. Jest to podobne do `Iterator`, gdzie może być
od zera do wielu elementów, i w przeciwieństwie do `Future`, gdzie zawsze jest pojedyncze
`Output`, nawet jeśli jest to typ jednostkowy `()`.

`Stream` również definiuje metodę do uzyskania tych elementów. Nazywamy ją `poll_next`, aby
wyjaśnić, że odpytuje w ten sam sposób, co `Future::poll`, i produkuje
sekwencję elementów w ten sam sposób, co `Iterator::next`. Jej typ zwracany
łączy `Poll` z `Option`. Zewnętrzny typ to `Poll`, ponieważ musi być
sprawdzany pod kątem gotowości, tak jak future. Wewnętrzny typ to `Option`,
ponieważ musi sygnalizować, czy jest więcej komunikatów, tak jak iterator.

Coś bardzo podobnego do tej definicji prawdopodobnie skończy jako część
biblioteki standardowej Rusta. W międzyczasie jest to część zestawu narzędzi większości środowisk wykonawczych,
więc możesz na tym polegać, i wszystko, co omówimy dalej, powinno ogólnie mieć zastosowanie!

W przykładach, które widzieliśmy w sekcji ["Strumienie: Futures w sekwencji"][streams]<!--
ignore -->, jednak nie użyliśmy `poll_next` _ani_ `Stream`, ale
zamiast tego użyliśmy `next` i `StreamExt`. _Moglibyśmy_ pracować bezpośrednio w kategoriach
API `poll_next`, ręcznie pisząc nasze własne maszyny stanów `Stream`, oczywiście,
tak jak _moglibyśmy_ pracować z futures bezpośrednio za pomocą ich metody `poll`. Używanie
`await` jest jednak znacznie przyjemniejsze, a cecha `StreamExt` dostarcza metodę `next`,
abyśmy mogli to zrobić:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

> Uwaga: Rzeczywista definicja, której użyliśmy wcześniej w rozdziale, wygląda nieco
> inaczej niż ta, ponieważ obsługuje wersje Rusta, które jeszcze nie
> obsługiwały używania funkcji async w cechach. W rezultacie wygląda tak:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> Ten typ `Next` to `struct`, który implementuje `Future` i pozwala nam nazwać
> czas życia referencji do `self` z `Next<'_, Self>`, aby `await`
> mógł działać z tą metodą.

Cecha `StreamExt` jest również domem wszystkich interesujących metod dostępnych
do użycia ze strumieniami. `StreamExt` jest automatycznie implementowane dla każdego typu,
który implementuje `Stream`, ale te cechy są zdefiniowane oddzielnie, aby umożliwić
społeczności iterowanie nad wygodnymi API bez wpływania na podstawową
cechę.

W wersji `StreamExt` używanej w skrzyni `trpl` cecha nie tylko
definiuje metodę `next`, ale również dostarcza domyślną implementację `next`,
która poprawnie obsługuje szczegóły wywoływania `Stream::poll_next`. To oznacza,
że nawet gdy musisz napisać własny typ danych strumieniowych, _tylko_ musisz
zaimplementować `Stream`, a następnie każdy, kto używa twojego typu danych, może używać
`StreamExt` i jego metod z nim automatycznie.

To wszystko, co zamierzamy omówić dla szczegółów niższego poziomu tych cech. Aby
zakończyć, rozważmy, jak futures (w tym strumienie), zadania i wątki wszystkie
pasują do siebie!

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
