## Pakiety i crate'y

Pierwszymi częściami systemu modułów, które omówimy, są pakiety i crate'y.

_Crate_ jest najmniejszą ilością kodu, którą kompilator Rusta rozważa na raz.
Nawet jeśli uruchomisz `rustc` zamiast `cargo` i przekażesz pojedynczy plik kodu
źródłowego (jak robiliśmy na samym początku w ["Podstawy programu Rust"][basics]<!-- ignore
--> w Rozdziale 1), kompilator uważa ten plik za crate. Crate'y mogą
zawierać moduły, a moduły mogą być zdefiniowane w innych plikach, które są
kompilowane z crate'em, jak zobaczymy w nadchodzących sekcjach.

Crate może występować w jednej z dwóch form: binarny crate lub crate biblioteki.
_Binarne crate'y_ to programy, które możesz skompilować do pliku wykonywalnego, który możesz uruchomić,
takiego jak program wiersza poleceń lub serwer. Każdy musi mieć funkcję o nazwie
`main`, która definiuje, co się dzieje, gdy plik wykonywalny się uruchamia. Wszystkie crate'y, które
stworzyliśmy do tej pory, były binarnymi crate'ami.

_Crate'y bibliotek_ nie mają funkcji `main` i nie kompilują się do
pliku wykonywalnego. Zamiast tego definiują funkcjonalność przeznaczoną do współdzielenia z
wieloma projektami. Na przykład crate `rand`, którego użyliśmy w [Rozdziale
2][rand]<!-- ignore -->, zapewnia funkcjonalność, która generuje liczby losowe.
Przez większość czasu, gdy Rustowcy mówią "crate", mają na myśli crate biblioteki i używają
"crate" zamiennie z ogólną koncepcją programistyczną "biblioteki".

_Korzeń crate'a_ to plik źródłowy, od którego kompilator Rusta zaczyna i tworzy
moduł główny twojego crate'a (wyjaśnimy moduły dogłębnie w ["Kontrola
zakresu i prywatności za pomocą modułów"][modules]<!-- ignore -->).

_Pakiet_ to zbiór jednego lub więcej crate'ów, które zapewniają zestaw
funkcjonalności. Pakiet zawiera plik _Cargo.toml_, który opisuje, jak
zbudować te crate'y. Cargo jest w rzeczywistości pakietem, który zawiera binarny crate
dla narzędzia wiersza poleceń, którego używałeś do budowania swojego kodu. Pakiet
Cargo zawiera również crate biblioteki, od którego zależy binarny crate. Inne
projekty mogą zależeć od crate'a biblioteki Cargo, aby używać tej samej logiki, której używa
narzędzie wiersza poleceń Cargo.

Pakiet może zawierać tyle binarnych crate'ów, ile chcesz, ale co najwyżej tylko jeden
crate biblioteki. Pakiet musi zawierać co najmniej jeden crate, czy to
crate biblioteki, czy binarny.

Przejdźmy przez to, co się dzieje, gdy tworzymy pakiet. Najpierw wpisujemy
polecenie `cargo new my-project`:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Po uruchomieniu `cargo new my-project` używamy `ls`, aby zobaczyć, co Cargo tworzy. W
katalogu _my-project_ jest plik _Cargo.toml_, dający nam pakiet.
Jest również katalog _src_, który zawiera _main.rs_. Otwórz _Cargo.toml_ w
swoim edytorze tekstu i zauważ, że nie ma wzmianki o _src/main.rs_. Cargo
przestrzega konwencji, że _src/main.rs_ jest korzeniem crate'a binarnego crate'a
o tej samej nazwie co pakiet. Podobnie Cargo wie, że jeśli katalog pakietu
zawiera _src/lib.rs_, pakiet zawiera crate biblioteki o tej
samej nazwie co pakiet, a _src/lib.rs_ jest jego korzeniem crate'a. Cargo przekazuje
pliki korzenia crate'a do `rustc`, aby zbudować bibliotekę lub plik binarny.

Tutaj mamy pakiet, który zawiera tylko _src/main.rs_, co oznacza, że zawiera tylko
binarny crate o nazwie `my-project`. Jeśli pakiet zawiera _src/main.rs_
i _src/lib.rs_, ma dwa crate'y: binarny i bibliotekę, oba o tej samej
nazwie co pakiet. Pakiet może mieć wiele binarnych crate'ów przez umieszczenie plików
w katalogu _src/bin_: Każdy plik będzie oddzielnym binarnym crate'em.

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
