## Dodatek C: Cechy pochodne

W różnych miejscach książki omawialiśmy atrybut `derive`, który możesz zastosować
do definicji struktury lub enuma. Atrybut `derive` generuje kod, który
zaimplementuje cechę z jej własną domyślną implementacją na typie, który
oznaczyłeś składnią `derive`.

W tym dodatku przedstawiamy odniesienie do wszystkich cech w bibliotece
standardowej, których możesz użyć z `derive`. Każda sekcja obejmuje:

- Jakie operatory i metody włączy wyprowadzenie tej cechy
- Co robi implementacja cechy dostarczona przez `derive`
- Co implementacja cechy oznacza dla typu
- Warunki, w których możesz lub nie możesz zaimplementować cechy
- Przykłady operacji, które wymagają cechy

Jeśli chcesz innego zachowania niż to dostarczone przez atrybut `derive`,
skonsultuj się z [dokumentacją biblioteki standardowej](../std/index.html)<!-- ignore -->
dla każdej cechy, aby uzyskać szczegóły dotyczące ręcznej implementacji.

Cechy wymienione tutaj to jedyne zdefiniowane przez bibliotekę standardową,
które mogą być zaimplementowane na twoich typach za pomocą `derive`. Inne cechy
zdefiniowane w bibliotece standardowej nie mają sensownego domyślnego zachowania,
więc to do ciebie należy ich implementacja w sposób, który ma sens dla tego, co
próbujesz osiągnąć.

Przykładem cechy, której nie można wyprowadzić, jest `Display`, która obsługuje
formatowanie dla użytkowników końcowych. Zawsze powinieneś rozważyć odpowiedni
sposób wyświetlania typu użytkownikowi końcowemu. Jakie części typu powinien
użytkownik końcowy móc zobaczyć? Jakie części uznałby za istotne? Jaki format
danych byłby dla nich najbardziej odpowiedni? Kompilator Rusta nie ma tej
wiedzy, więc nie może dostarczyć odpowiedniego domyślnego zachowania.

Lista cech pochodnych przedstawiona w tym dodatku nie jest wyczerpująca:
biblioteki mogą implementować `derive` dla swoich własnych cech, czyniąc listę
cech, których możesz użyć z `derive`, naprawdę otwartą. Implementacja `derive`
wymaga użycia makra proceduralnego, które jest omówione w sekcji ["Niestandardowe
makra `derive`"][custom-derive-macros]<!-- ignore --> w rozdziale 20.

### `Debug` dla wyjścia programisty

Cecha `Debug` włącza formatowanie debugowania w ciągach formatujących, które
wskazujesz dodając `:?` wewnątrz symboli zastępczych `{}`.

Cecha `Debug` pozwala drukować instancje typu w celach debugowania, więc ty i
inni programiści używający twojego typu możecie sprawdzić instancję w
określonym punkcie wykonania programu.

Cecha `Debug` jest wymagana, na przykład, przy użyciu makra `assert_eq!`. To
makro drukuje wartości instancji podanych jako argumenty, jeśli asercja równości
zawiedzie, aby programiści mogli zobaczyć, dlaczego dwie instancje nie były
równe.

### `PartialEq` i `Eq` dla porównań równości

Cecha `PartialEq` pozwala porównywać instancje typu w celu sprawdzenia równości
i włącza użycie operatorów `==` i `!=`.

Wyprowadzenie `PartialEq` implementuje metodę `eq`. Gdy `PartialEq` jest
wyprowadzane na strukturach, dwie instancje są równe tylko wtedy, gdy _wszystkie_
pola są równe, a instancje nie są równe, jeśli _jakiekolwiek_ pola nie są równe.
Gdy wyprowadzane na enumach, każdy wariant jest równy samemu sobie i nie jest
równy innym wariantom.

Cecha `PartialEq` jest wymagana, na przykład, przy użyciu makra `assert_eq!`,
które musi być w stanie porównać dwie instancje typu pod kątem równości.

Cecha `Eq` nie ma metod. Jej celem jest sygnalizowanie, że dla każdej wartości
oznaczonego typu, wartość jest równa samej sobie. Cecha `Eq` może być stosowana
tylko do typów, które również implementują `PartialEq`, chociaż nie wszystkie
typy implementujące `PartialEq` mogą implementować `Eq`. Jednym z przykładów
jest typ liczb zmiennoprzecinkowych: implementacja liczb zmiennoprzecinkowych
stanowi, że dwie instancje wartości nie-liczby (`NaN`) nie są sobie równe.

Przykładem, kiedy `Eq` jest wymagane, są klucze w `HashMap<K, V>`, aby
`HashMap<K, V>` mogła określić, czy dwa klucze są takie same.

### `PartialOrd` i `Ord` dla porównań porządkowych

Cecha `PartialOrd` pozwala porównywać instancje typu w celach sortowania. Typ
implementujący `PartialOrd` może być używany z operatorami `<`, `>`, `<=` i `>=`.
Możesz zastosować cechę `PartialOrd` tylko do typów, które również implementują
`PartialEq`.

Wyprowadzenie `PartialOrd` implementuje metodę `partial_cmp`, która zwraca
`Option<Ordering>`, które będzie `None`, gdy podane wartości nie tworzą
uporządkowania. Przykładem wartości, która nie tworzy uporządkowania, mimo że
większość wartości tego typu może być porównywana, jest wartość zmiennoprzecinkowa
`NaN`. Wywołanie `partial_cmp` z dowolną liczbą zmiennoprzecinkową i wartością
zmiennoprzecinkową `NaN` zwróci `None`.

Gdy wyprowadzane na strukturach, `PartialOrd` porównuje dwie instancje,
porównując wartość w każdym polu w kolejności, w jakiej pola pojawiają się w
definicji struktury. Gdy wyprowadzane na enumach, warianty enuma zadeklarowane
wcześniej w definicji enuma są uważane za mniejsze niż warianty wymienione
później.

Cecha `PartialOrd` jest wymagana, na przykład, dla metody `gen_range` ze skrzyni
`rand`, która generuje losową wartość w zakresie określonym przez wyrażenie
zakresu.

Cecha `Ord` pozwala wiedzieć, że dla dowolnych dwóch wartości oznaczonego typu
będzie istniało prawidłowe uporządkowanie. Cecha `Ord` implementuje metodę `cmp`,
która zwraca `Ordering` zamiast `Option<Ordering>`, ponieważ prawidłowe
uporządkowanie zawsze będzie możliwe. Możesz zastosować cechę `Ord` tylko do
typów, które również implementują `PartialOrd` i `Eq` (a `Eq` wymaga `PartialEq`).
Gdy wyprowadzane na strukturach i enumach, `cmp` zachowuje się tak samo jak
wyprowadzona implementacja dla `partial_cmp` z `PartialOrd`.

Przykładem, kiedy `Ord` jest wymagane, jest przechowywanie wartości w
`BTreeSet<T>`, strukturze danych, która przechowuje dane na podstawie kolejności
sortowania wartości.

### `Clone` i `Copy` dla duplikowania wartości

Cecha `Clone` pozwala jawnie utworzyć głęboką kopię wartości, a proces duplikacji
może obejmować uruchomienie dowolnego kodu i kopiowanie danych ze sterty. Zobacz
sekcję ["Zmienne i dane wchodzące w interakcję z
Clone"][variables-and-data-interacting-with-clone]<!-- ignore --> w rozdziale 4,
aby uzyskać więcej informacji o `Clone`.

Wyprowadzenie `Clone` implementuje metodę `clone`, która, gdy jest
zaimplementowana dla całego typu, wywołuje `clone` na każdej z części typu.
Oznacza to, że wszystkie pola lub wartości w typie muszą również implementować
`Clone`, aby wyprowadzić `Clone`.

Przykładem, kiedy `Clone` jest wymagane, jest wywołanie metody `to_vec` na
wycinku. Wycinek nie jest właścicielem instancji typu, które zawiera, ale wektor
zwrócony z `to_vec` będzie musiał być właścicielem swoich instancji, więc `to_vec`
wywołuje `clone` na każdym elemencie. Zatem typ przechowywany w wycinku musi
implementować `Clone`.

Cecha `Copy` pozwala duplikować wartość, kopiując tylko bity przechowywane na
stosie; nie jest potrzebny żaden dowolny kod. Zobacz sekcję ["Dane tylko na
stosie: Copy"][stack-only-data-copy]<!-- ignore --> w rozdziale 4, aby uzyskać
więcej informacji o `Copy`.

Cecha `Copy` nie definiuje żadnych metod, aby zapobiec przeciążaniu tych metod
przez programistów i naruszaniu założenia, że nie jest uruchamiany żaden dowolny
kod. W ten sposób wszyscy programiści mogą założyć, że kopiowanie wartości będzie
bardzo szybkie.

Możesz wyprowadzić `Copy` na dowolnym typie, którego wszystkie części
implementują `Copy`. Typ implementujący `Copy` musi również implementować `Clone`,
ponieważ typ implementujący `Copy` ma trywialną implementację `Clone`, która
wykonuje to samo zadanie co `Copy`.

Cecha `Copy` jest rzadko wymagana; typy implementujące `Copy` mają dostępne
optymalizacje, co oznacza, że nie musisz wywoływać `clone`, co czyni kod bardziej
zwięzłym.

Wszystko, co możliwe z `Copy`, możesz również osiągnąć z `Clone`, ale kod może
być wolniejszy lub musieć używać `clone` w niektórych miejscach.

### `Hash` dla mapowania wartości na wartość o stałym rozmiarze

Cecha `Hash` pozwala wziąć instancję typu o dowolnym rozmiarze i zmapować tę
instancję na wartość o stałym rozmiarze za pomocą funkcji haszującej.
Wyprowadzenie `Hash` implementuje metodę `hash`. Wyprowadzona implementacja
metody `hash` łączy wynik wywołania `hash` na każdej z części typu, co oznacza,
że wszystkie pola lub wartości muszą również implementować `Hash`, aby wyprowadzić
`Hash`.

Przykładem, kiedy `Hash` jest wymagane, jest przechowywanie kluczy w `HashMap<K, V>`
w celu efektywnego przechowywania danych.

### `Default` dla wartości domyślnych

Cecha `Default` pozwala utworzyć wartość domyślną dla typu. Wyprowadzenie
`Default` implementuje funkcję `default`. Wyprowadzona implementacja funkcji
`default` wywołuje funkcję `default` na każdej części typu, co oznacza, że
wszystkie pola lub wartości w typie muszą również implementować `Default`, aby
wyprowadzić `Default`.

Funkcja `Default::default` jest powszechnie używana w połączeniu ze składnią
aktualizacji struktury omówioną w sekcji ["Tworzenie instancji z innych instancji
za pomocą składni aktualizacji
struktury"][creating-instances-from-other-instances-with-struct-update-syntax]<!--
ignore --> w rozdziale 5. Możesz dostosować kilka pól struktury, a następnie
ustawić i użyć wartości domyślnej dla pozostałych pól, używając
`..Default::default()`.

Cecha `Default` jest wymagana, gdy używasz metody `unwrap_or_default` na
instancjach `Option<T>`, na przykład. Jeśli `Option<T>` jest `None`, metoda
`unwrap_or_default` zwróci wynik `Default::default` dla typu `T` przechowywanego
w `Option<T>`.

[creating-instances-from-other-instances-with-struct-update-syntax]: ch05-01-defining-structs.html#creating-instances-from-other-instances-with-struct-update-syntax
[stack-only-data-copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
[variables-and-data-interacting-with-clone]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone
[custom-derive-macros]: ch20-05-macros.html#custom-derive-macros
