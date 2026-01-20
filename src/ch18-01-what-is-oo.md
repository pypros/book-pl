## Cechy języków obiektowych

Nie ma konsensusu w społeczności programistycznej co do tego, jakie funkcje
język musi mieć, aby być uważanym za obiektowy. Rust jest pod wpływem wielu
paradygmatów programowania, w tym OOP; na przykład zbadaliśmy funkcje,
które pochodzą z programowania funkcyjnego w Rozdziale 13. Można argumentować, że języki OOP
dzielą pewne wspólne cechy—mianowicie obiekty, enkapsulację i
dziedziczenie. Przyjrzyjmy się, co oznacza każda z tych cech i czy
Rust ją obsługuje.

### Obiekty zawierają dane i zachowanie

Książka _Design Patterns: Elements of Reusable Object-Oriented Software_ autorstwa
Ericha Gammy, Richarda Helma, Ralpha Johnsona i Johna Vlissidesa (Addison-Wesley,
1994), potocznie nazywana książką _Gang of Four_, jest katalogiem
obiektowych wzorców projektowych. Definiuje OOP w ten sposób:

> Programy obiektowe składają się z obiektów. **Obiekt** pakuje zarówno
> dane, jak i procedury, które operują na tych danych. Procedury są
> zazwyczaj nazywane **metodami** lub **operacjami**.

Używając tej definicji, Rust jest obiektowy: Struktury i enumy mają dane,
a bloki `impl` dostarczają metody na strukturach i enumach. Mimo że struktury i
enumy z metodami nie są _nazywane_ obiektami, zapewniają tę samą
funkcjonalność, zgodnie z definicją obiektów Gang of Four.

### Enkapsulacja, która ukrywa szczegóły implementacji

Innym aspektem powszechnie kojarzonym z OOP jest idea _enkapsulacji_,
co oznacza, że szczegóły implementacji obiektu nie są dostępne dla
kodu używającego tego obiektu. Dlatego jedynym sposobem interakcji z obiektem jest
przez jego publiczne API; kod używający obiektu nie powinien być w stanie sięgnąć do
wnętrza obiektu i bezpośrednio zmieniać danych lub zachowania. To umożliwia
programiście zmianę i refaktoryzację wnętrza obiektu bez konieczności
zmiany kodu, który używa obiektu.

Omówiliśmy, jak kontrolować enkapsulację w Rozdziale 7: Możemy użyć słowa kluczowego `pub`,
aby zdecydować, które moduły, typy, funkcje i metody w naszym kodzie
powinny być publiczne, a domyślnie wszystko inne jest prywatne. Na przykład możemy
zdefiniować strukturę `AveragedCollection`, która ma pole zawierające wektor
wartości `i32`. Struktura może również mieć pole zawierające średnią
wartości w wektorze, co oznacza, że średnia nie musi być obliczana na
żądanie za każdym razem, gdy ktoś jej potrzebuje. Innymi słowy, `AveragedCollection` będzie
buforować obliczoną średnią dla nas. Listing 18-1 ma definicję struktury
`AveragedCollection`.

<Listing number="18-1" file-name="src/lib.rs" caption="Struktura `AveragedCollection`, która utrzymuje listę liczb całkowitych i średnią elementów w kolekcji">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

Struktura jest oznaczona jako `pub`, aby inny kod mógł jej używać, ale pola wewnątrz
struktury pozostają prywatne. Jest to ważne w tym przypadku, ponieważ chcemy
zapewnić, że za każdym razem, gdy wartość jest dodawana lub usuwana z listy, średnia jest
również aktualizowana. Robimy to, implementując metody `add`, `remove` i `average`
na strukturze, jak pokazano w Listingu 18-2.

<Listing number="18-2" file-name="src/lib.rs" caption="Implementacje publicznych metod `add`, `remove` i `average` na `AveragedCollection`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

Publiczne metody `add`, `remove` i `average` to jedyne sposoby dostępu
lub modyfikacji danych w instancji `AveragedCollection`. Gdy element jest dodawany do
`list` za pomocą metody `add` lub usuwany za pomocą metody `remove`,
implementacje każdej wywołują prywatną metodę `update_average`, która obsługuje
aktualizację pola `average`.

Pozostawiamy pola `list` i `average` prywatnymi, aby nie było sposobu, aby
zewnętrzny kod dodawał lub usuwał elementy do lub z pola `list` bezpośrednio;
w przeciwnym razie pole `average` mogłoby stać się niezsynchronizowane, gdy `list`
się zmienia. Metoda `average` zwraca wartość w polu `average`,
pozwalając zewnętrznemu kodowi odczytać `average`, ale nie modyfikować go.

Ponieważ zaenkapsulowaliśmy szczegóły implementacji struktury
`AveragedCollection`, możemy łatwo zmienić aspekty, takie jak struktura danych,
w przyszłości. Na przykład moglibyśmy użyć `HashSet<i32>` zamiast
`Vec<i32>` dla pola `list`. Dopóki sygnatury publicznych metod `add`,
`remove` i `average` pozostają takie same, kod używający
`AveragedCollection` nie musiałby się zmieniać. Gdybyśmy zamiast tego uczynili `list` publicznym,
niekoniecznie tak by było: `HashSet<i32>` i `Vec<i32>` mają
różne metody dodawania i usuwania elementów, więc zewnętrzny kod prawdopodobnie
musiałby się zmienić, gdyby bezpośrednio modyfikował `list`.

Jeśli enkapsulacja jest wymaganym aspektem, aby język był uważany za obiektowy,
to Rust spełnia to wymaganie. Opcja użycia `pub` lub nie dla
różnych części kodu umożliwia enkapsulację szczegółów implementacji.

### Dziedziczenie jako system typów i jako współdzielenie kodu

_Dziedziczenie_ to mechanizm, dzięki któremu obiekt może dziedziczyć elementy z
definicji innego obiektu, zyskując w ten sposób dane i zachowanie obiektu nadrzędnego
bez konieczności definiowania ich ponownie.

Jeśli język musi mieć dziedziczenie, aby być obiektowym, to Rust nie jest
takim językiem. Nie ma sposobu, aby zdefiniować strukturę, która dziedziczy pola
struktury nadrzędnej i implementacje metod bez użycia makra.

Jednak jeśli jesteś przyzwyczajony do posiadania dziedziczenia w swoim zestawie narzędzi programistycznych, możesz
użyć innych rozwiązań w Ruście, w zależności od powodu, dla którego sięgasz po
dziedziczenie w pierwszej kolejności.

Wybrałbyś dziedziczenie z dwóch głównych powodów. Jednym jest ponowne użycie kodu:
Możesz zaimplementować określone zachowanie dla jednego typu, a dziedziczenie umożliwia
ponowne użycie tej implementacji dla innego typu. Możesz to zrobić w ograniczony
sposób w kodzie Rusta, używając domyślnych implementacji metod cech, które widziałeś w
Listingu 10-14, gdy dodaliśmy domyślną implementację metody `summarize`
w cesze `Summary`. Każdy typ implementujący cechę `Summary` miałby
metodę `summarize` dostępną bez żadnego dodatkowego kodu. Jest to
podobne do klasy nadrzędnej mającej implementację metody, a dziedzicząca
klasa potomna również mająca implementację metody. Możemy również
nadpisać domyślną implementację metody `summarize`, gdy
implementujemy cechę `Summary`, co jest podobne do klasy potomnej nadpisującej
implementację metody унаследованej od klasy nadrzędnej.

Innym powodem użycia dziedziczenia jest system typów: aby umożliwić
typowi potomnemu być używanym w tych samych miejscach co typ nadrzędny. Jest to również
nazywane _polimorfizmem_, co oznacza, że możesz podstawiać wiele obiektów za
siebie nawzajem w czasie wykonywania, jeśli dzielą pewne cechy.

> ### Polimorfizm
>
> Dla wielu osób polimorfizm jest synonimem dziedziczenia. Ale to
> faktycznie bardziej ogólna koncepcja, która odnosi się do kodu, który może pracować z danymi
> wielu typów. Dla dziedziczenia te typy są zazwyczaj podklasami.
>
> Rust zamiast tego używa generyków do abstrakcji nad różnymi możliwymi typami i
> ograniczeń cech, aby narzucić ograniczenia na to, co te typy muszą dostarczać. Jest to
> czasami nazywane _ograniczonym polimorfizmem parametrycznym_.

Rust wybrał inny zestaw kompromisów, nie oferując dziedziczenia.
Dziedziczenie często jest zagrożone współdzieleniem większej ilości kodu niż to konieczne. Podklasy
nie powinny zawsze dzielić wszystkich cech swojej klasy nadrzędnej, ale będą to robić
z dziedziczeniem. To może uczynić projekt programu mniej elastycznym. Wprowadza również
możliwość wywoływania metod na podklasach, które nie mają
sensu lub które powodują błędy, ponieważ metody nie mają zastosowania do podklasy. Ponadto
niektóre języki pozwalają tylko na _pojedyncze dziedziczenie_ (co oznacza, że
podklasa może dziedziczyć tylko z jednej klasy), dodatkowo ograniczając elastyczność
projektu programu.

Z tych powodów Rust przyjmuje inne podejście, używając obiektów cech
zamiast dziedziczenia, aby osiągnąć polimorfizm w czasie wykonywania. Przyjrzyjmy się, jak
działają obiekty cech.
