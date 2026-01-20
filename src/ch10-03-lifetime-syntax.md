## Walidacja referencji za pomocą czasów życia

Czasy życia to kolejny rodzaj generyków, których już używaliśmy. Zamiast
zapewniać, że typ ma zachowanie, którego chcemy, czasy życia zapewniają, że
referencje są poprawne tak długo, jak ich potrzebujemy.

Jeden szczegół, którego nie omówiliśmy w sekcji ["Referencje i
pożyczanie"][references-and-borrowing]<!-- ignore --> w Rozdziale 4, to
że każda referencja w Rust ma czas życia, który jest zakresem, dla którego
ta referencja jest poprawna. Przez większość czasu czasy życia są niejawne i wnioskowane,
tak jak przez większość czasu typy są wnioskowane. Musimy tylko
adnotować typy, gdy możliwe jest wiele typów. W podobny sposób musimy
adnotować czasy życia, gdy czasy życia referencji mogą być powiązane na kilka
różnych sposobów. Rust wymaga od nas adnotowania relacji używając generycznych
parametrów czasów życia, aby zapewnić, że rzeczywiste referencje używane w czasie wykonania będą
definitywnie poprawne.

Adnotowanie czasów życia nie jest nawet koncepcją, którą ma większość innych języków programowania,
więc będzie to wydawać się nieznane. Chociaż nie omówimy czasów życia w
całości w tym rozdziale, omówimy powszechne sposoby, w jakie możesz napotkać
składnię czasów życia, abyś mógł oswoić się z koncepcją.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

### Wiszące referencje

Głównym celem czasów życia jest zapobieganie wiszącym referencjom, które, gdyby
mogły istnieć, spowodowałyby, że program odwoływałby się do danych innych niż
dane, do których ma się odwoływać. Rozważ program w Listingu 10-16, który
ma zakres zewnętrzny i zakres wewnętrzny.

<Listing number="10-16" caption="Próba użycia referencji, której wartość wyszła poza zakres">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

</Listing>

> Uwaga: Przykłady w Listingach 10-16, 10-17 i 10-23 deklarują zmienne
> bez nadawania im wartości początkowej, więc nazwa zmiennej istnieje w zakresie zewnętrznym.
> Na pierwszy rzut oka może się to wydawać sprzeczne z tym, że Rust nie ma
> wartości null. Jednak jeśli spróbujemy użyć zmiennej przed nadaniem jej wartości,
> otrzymamy błąd w czasie kompilacji, co pokazuje, że rzeczywiście Rust nie pozwala na
> wartości null.

Zakres zewnętrzny deklaruje zmienną o nazwie `r` bez wartości początkowej, a
zakres wewnętrzny deklaruje zmienną o nazwie `x` z wartością początkową `5`. Wewnątrz
zakresu wewnętrznego próbujemy ustawić wartość `r` jako referencję do `x`.
Następnie zakres wewnętrzny się kończy i próbujemy wypisać wartość w `r`. Ten kod
się nie skompiluje, ponieważ wartość, do której odnosi się `r`, wyszła poza zakres
zanim spróbujemy jej użyć. Oto komunikat błędu:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

Komunikat błędu mówi, że zmienna `x` "nie żyje wystarczająco długo". Powodem
jest to, że `x` będzie poza zakresem, gdy zakres wewnętrzny zakończy się w linii 7.
Ale `r` jest nadal poprawne dla zakresu zewnętrznego; ponieważ jego zakres jest większy, mówimy,
że "żyje dłużej". Gdyby Rust pozwolił na działanie tego kodu, `r` odwoływałoby się
do pamięci, która została zwolniona, gdy `x` wyszło poza zakres, i
cokolwiek próbowalibyśmy zrobić z `r`, nie działałoby poprawnie. Jak więc Rust
określa, że ten kod jest niepoprawny? Używa sprawdzacza pożyczek.

### Sprawdzacz pożyczek

Kompilator Rusta ma _sprawdzacz pożyczek_, który porównuje zakresy, aby określić,
czy wszystkie pożyczenia są poprawne. Listing 10-17 pokazuje ten sam kod co Listing
10-16, ale z adnotacjami pokazującymi czasy życia zmiennych.

<Listing number="10-17" caption="Adnotacje czasów życia `r` i `x`, nazwane odpowiednio `'a` i `'b`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

Tutaj zaadnotowaliśmy czas życia `r` jako `'a`, a czas życia `x`
jako `'b`. Jak widać, wewnętrzny blok `'b` jest znacznie mniejszy niż zewnętrzny
blok czasu życia `'a`. W czasie kompilacji Rust porównuje rozmiar dwóch
czasów życia i widzi, że `r` ma czas życia `'a`, ale odnosi się do pamięci
z czasem życia `'b`. Program jest odrzucany, ponieważ `'b` jest krótsze niż
`'a`: Przedmiot referencji nie żyje tak długo, jak referencja.

Listing 10-18 naprawia kod tak, aby nie miał wiszących referencji i
kompiluje się bez błędów.

<Listing number="10-18" caption="Poprawna referencja, ponieważ dane mają dłuższy czas życia niż referencja">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

Tutaj `x` ma czas życia `'b`, który w tym przypadku jest większy niż `'a`. To
oznacza, że `r` może odwoływać się do `x`, ponieważ Rust wie, że referencja w `r` będzie
zawsze poprawna, gdy `x` jest poprawne.

Teraz, gdy wiesz, gdzie są czasy życia referencji i jak Rust analizuje
czasy życia, aby zapewnić, że referencje będą zawsze poprawne, zbadajmy generyczne
czasy życia w parametrach funkcji i wartościach zwracanych.

### Generyczne czasy życia w funkcjach

Napiszemy funkcję, która zwraca dłuższy z dwóch wycinków ciągów. Ta
funkcja przyjmie dwa wycinki ciągów i zwróci pojedynczy wycinek ciągu. Po
zaimplementowaniu funkcji `longest` kod w Listingu 10-19 powinien
wypisać `The longest string is abcd`.

<Listing number="10-19" file-name="src/main.rs" caption="Funkcja `main`, która wywołuje funkcję `longest`, aby znaleźć dłuższy z dwóch wycinków ciągów">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

Zauważ, że chcemy, aby funkcja przyjmowała wycinki ciągów, które są referencjami,
a nie ciągi, ponieważ nie chcemy, aby funkcja `longest` przejmowała
własność swoich parametrów. Odwołaj się do ["Wycinki ciągów jako
parametry"][string-slices-as-parameters]<!-- ignore --> w Rozdziale 4, aby uzyskać więcej
dyskusji o tym, dlaczego parametry, których używamy w Listingu 10-19, są tymi, których
chcemy.

Jeśli spróbujemy zaimplementować funkcję `longest`, jak pokazano w Listingu 10-20,
nie skompiluje się.

<Listing number="10-20" file-name="src/main.rs" caption="Implementacja funkcji `longest`, która zwraca dłuższy z dwóch wycinków ciągów, ale jeszcze się nie kompiluje">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

Zamiast tego otrzymujemy następujący błąd mówiący o czasach życia:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

Tekst pomocy ujawnia, że typ zwracany potrzebuje generycznego parametru czasu życia,
ponieważ Rust nie może stwierdzić, czy zwracana referencja odnosi się do
`x`, czy `y`. W rzeczywistości my też nie wiemy, ponieważ blok `if` w ciele
tej funkcji zwraca referencję do `x`, a blok `else` zwraca
referencję do `y`!

Gdy definiujemy tę funkcję, nie znamy konkretnych wartości, które będą
przekazane do tej funkcji, więc nie wiemy, czy przypadek `if`, czy
przypadek `else` zostanie wykonany. Nie znamy również konkretnych czasów życia
referencji, które będą przekazane, więc nie możemy spojrzeć na zakresy, jak zrobiliśmy w
Listingach 10-17 i 10-18, aby określić, czy referencja, którą zwracamy, będzie
zawsze poprawna. Sprawdzacz pożyczek również nie może tego określić, ponieważ
nie wie, jak czasy życia `x` i `y` odnoszą się do czasu życia
wartości zwracanej. Aby naprawić ten błąd, dodamy generyczne parametry czasów życia, które
definiują relację między referencjami, aby sprawdzacz pożyczek mógł
przeprowadzić swoją analizę.

### Składnia adnotacji czasów życia

Adnotacje czasów życia nie zmieniają tego, jak długo żyją referencje. Raczej
opisują relacje czasów życia wielu referencji względem siebie
bez wpływania na czasy życia. Tak jak funkcje mogą akceptować dowolny typ,
gdy sygnatura określa generyczny parametr typu, funkcje mogą akceptować
referencje z dowolnym czasem życia przez określenie generycznego parametru czasu życia.

Adnotacje czasów życia mają nieco niezwykłą składnię: Nazwy parametrów
czasów życia muszą zaczynać się od apostrofu (`'`) i są zwykle małymi literami
i bardzo krótkie, jak typy generyczne. Większość ludzi używa nazwy `'a` dla pierwszej
adnotacji czasu życia. Umieszczamy adnotacje parametrów czasów życia po `&`
referencji, używając spacji do oddzielenia adnotacji od typu referencji.

Oto kilka przykładów—referencja do `i32` bez parametru czasu życia,
referencja do `i32`, która ma parametr czasu życia o nazwie `'a`, i mutowalna
referencja do `i32`, która również ma czas życia `'a`:

```rust,ignore
&i32        // referencja
&'a i32     // referencja z jawnym czasem życia
&'a mut i32 // mutowalna referencja z jawnym czasem życia
```

Jedna adnotacja czasu życia sama w sobie nie ma dużego znaczenia, ponieważ
adnotacje mają na celu powiedzieć Rustowi, jak generyczne parametry czasów życia wielu
referencji odnoszą się do siebie nawzajem. Zbadajmy, jak adnotacje czasów życia
odnoszą się do siebie w kontekście funkcji `longest`.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

### W sygnaturach funkcji

Aby używać adnotacji czasów życia w sygnaturach funkcji, musimy zadeklarować
generyczne parametry czasów życia wewnątrz nawiasów kątowych między nazwą funkcji a
listą parametrów, tak jak zrobiliśmy z generycznymi parametrami typu.

Chcemy, aby sygnatura wyrażała następujące ograniczenie: Zwrócona
referencja będzie poprawna tak długo, jak oba parametry są poprawne. To jest
relacja między czasami życia parametrów a wartością zwracaną.
Nazwiemy czas życia `'a`, a następnie dodamy go do każdej referencji, jak pokazano w
Listingu 10-21.

<Listing number="10-21" file-name="src/main.rs" caption="Definicja funkcji `longest` określająca, że wszystkie referencje w sygnaturze muszą mieć ten sam czas życia `'a`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

Ten kod powinien się skompilować i wyprodukować wynik, którego chcemy, gdy użyjemy go z
funkcją `main` w Listingu 10-19.

Sygnatura funkcji teraz mówi Rustowi, że dla pewnego czasu życia `'a` funkcja
przyjmuje dwa parametry, z których oba są wycinkami ciągów, które żyją co najmniej tak
długo, jak czas życia `'a`. Sygnatura funkcji mówi również Rustowi, że wycinek ciągu
zwrócony z funkcji będzie żył co najmniej tak długo, jak czas życia `'a`.
W praktyce oznacza to, że czas życia referencji zwróconej przez
funkcję `longest` jest taki sam jak mniejszy z czasów życia wartości,
do których odnoszą się argumenty funkcji. Te relacje to to, czego chcemy,
aby Rust używał podczas analizowania tego kodu.

Pamiętaj, że gdy określamy parametry czasów życia w tej sygnaturze funkcji,
nie zmieniamy czasów życia żadnych wartości przekazanych lub zwróconych. Raczej
określamy, że sprawdzacz pożyczek powinien odrzucić wszelkie wartości, które nie
przestrzegają tych ograniczeń. Zauważ, że funkcja `longest` nie musi
wiedzieć dokładnie, jak długo `x` i `y` będą żyły, tylko że jakiś zakres może być
podstawiony za `'a`, który spełni tę sygnaturę.

Gdy adnotujemy czasy życia w funkcjach, adnotacje idą w sygnaturze
funkcji, a nie w ciele funkcji. Adnotacje czasów życia stają się częścią
kontraktu funkcji, podobnie jak typy w sygnaturze. Posiadanie
sygnatur funkcji zawierających kontrakt czasu życia oznacza, że analiza, którą wykonuje
kompilator Rusta, może być prostsza. Jeśli jest problem ze sposobem, w jaki funkcja jest
adnotowana lub sposobem, w jaki jest wywoływana, błędy kompilatora mogą wskazać na część
naszego kodu i ograniczenia bardziej precyzyjnie. Gdyby zamiast tego kompilator Rusta
robił więcej wniosków o to, jakie zamierzaliśmy relacje czasów życia,
kompilator mógłby tylko wskazać na użycie naszego kodu wiele kroków
od przyczyny problemu.

Gdy przekazujemy konkretne referencje do `longest`, konkretny czas życia, który jest
podstawiony za `'a`, to część zakresu `x`, która nakłada się z
zakresem `y`. Innymi słowy, generyczny czas życia `'a` otrzyma konkretny
czas życia równy mniejszemu z czasów życia `x` i `y`. Ponieważ
zaadnotowaliśmy zwróconą referencję tym samym parametrem czasu życia `'a`,
zwrócona referencja będzie również poprawna przez długość mniejszego z
czasów życia `x` i `y`.

Przyjrzyjmy się, jak adnotacje czasów życia ograniczają funkcję `longest` przez
przekazanie referencji, które mają różne konkretne czasy życia. Listing 10-22 jest
prostym przykładem.

<Listing number="10-22" file-name="src/main.rs" caption="Używanie funkcji `longest` z referencjami do wartości `String`, które mają różne konkretne czasy życia">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

W tym przykładzie `string1` jest poprawne do końca zakresu zewnętrznego, `string2`
jest poprawne do końca zakresu wewnętrznego, a `result` odnosi się do czegoś,
co jest poprawne do końca zakresu wewnętrznego. Uruchom ten kod, a zobaczysz,
że sprawdzacz pożyczek zatwierdza; skompiluje się i wypisze `The longest string
is long string is long`.

Następnie spróbujmy przykładu, który pokazuje, że czas życia referencji w
`result` musi być mniejszym czasem życia z dwóch argumentów. Przeniesiemy
deklarację zmiennej `result` poza zakres wewnętrzny, ale zostawimy
przypisanie wartości do zmiennej `result` wewnątrz zakresu z
`string2`. Następnie przeniesiemy `println!`, które używa `result`, na zewnątrz
zakresu wewnętrznego, po zakończeniu zakresu wewnętrznego. Kod w Listingu 10-23
nie skompiluje się.

<Listing number="10-23" file-name="src/main.rs" caption="Próba użycia `result` po tym, jak `string2` wyszło poza zakres">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

Gdy próbujemy skompilować ten kod, otrzymujemy ten błąd:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

Błąd pokazuje, że aby `result` było poprawne dla instrukcji `println!`,
`string2` musiałoby być poprawne do końca zakresu zewnętrznego. Rust wie
o tym, ponieważ zaadnotowaliśmy czasy życia parametrów funkcji i wartości
zwracanych używając tego samego parametru czasu życia `'a`.

Jako ludzie możemy spojrzeć na ten kod i zobaczyć, że `string1` jest dłuższe niż
`string2`, a zatem `result` będzie zawierało referencję do `string1`.
Ponieważ `string1` jeszcze nie wyszło poza zakres, referencja do `string1` będzie
nadal poprawna dla instrukcji `println!`. Jednak kompilator nie może zobaczyć,
że referencja jest poprawna w tym przypadku. Powiedzieliśmy Rustowi, że czas życia
referencji zwróconej przez funkcję `longest` jest taki sam jak mniejszy z
czasów życia przekazanych referencji. Dlatego sprawdzacz pożyczek
nie zezwala na kod w Listingu 10-23 jako potencjalnie mający niepoprawną referencję.

Spróbuj zaprojektować więcej eksperymentów, które zmieniają wartości i czasy życia
referencji przekazanych do funkcji `longest` i sposób, w jaki zwrócona referencja
jest używana. Postaw hipotezy o tym, czy twoje eksperymenty przejdą przez
sprawdzacz pożyczek przed kompilacją; następnie sprawdź, czy masz rację!

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

### Relacje

Sposób, w jaki musisz określić parametry czasów życia, zależy od tego, co robi twoja
funkcja. Na przykład, gdybyśmy zmienili implementację funkcji
`longest`, aby zawsze zwracała pierwszy parametr zamiast najdłuższego
wycinka ciągu, nie musielibyśmy określać czasu życia dla parametru `y`.
Następujący kod się skompiluje:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

Określiliśmy parametr czasu życia `'a` dla parametru `x` i typu zwracanego,
ale nie dla parametru `y`, ponieważ czas życia `y` nie ma
żadnej relacji z czasem życia `x` lub wartością zwracaną.

Gdy zwracamy referencję z funkcji, parametr czasu życia dla
typu zwracanego musi pasować do parametru czasu życia jednego z parametrów. Jeśli
zwrócona referencja _nie_ odnosi się do jednego z parametrów, musi odnosić się
do wartości utworzonej wewnątrz tej funkcji. Jednak byłaby to wisząca
referencja, ponieważ wartość wyjdzie poza zakres na końcu funkcji.
Rozważ tę próbę implementacji funkcji `longest`, która się nie
skompiluje:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

Tutaj, mimo że określiliśmy parametr czasu życia `'a` dla typu zwracanego,
ta implementacja nie skompiluje się, ponieważ czas życia wartości zwracanej
nie jest w ogóle powiązany z czasem życia parametrów. Oto
komunikat błędu, który otrzymujemy:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

Problem polega na tym, że `result` wychodzi poza zakres i jest czyszczony na końcu
funkcji `longest`. Próbujemy również zwrócić referencję do `result`
z funkcji. Nie ma sposobu, abyśmy mogli określić parametry czasów życia, które
zmieniłyby wiszącą referencję, a Rust nie pozwoli nam utworzyć wiszących
referencji. W tym przypadku najlepszym rozwiązaniem byłoby zwrócenie posiadanego typu danych
zamiast referencji, aby funkcja wywołująca była wtedy odpowiedzialna za
czyszczenie wartości.

Ostatecznie składnia czasów życia polega na łączeniu czasów życia różnych
parametrów i wartości zwracanych funkcji. Gdy są połączone, Rust ma
wystarczające informacje, aby zezwolić na operacje bezpieczne dla pamięci i nie zezwolić na operacje, które
utworzyłyby wiszące wskaźniki lub w inny sposób naruszyłyby bezpieczeństwo pamięci.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

### W definicjach struktur

Do tej pory wszystkie struktury, które zdefiniowaliśmy, przechowują posiadane typy. Możemy definiować struktury,
aby przechowywały referencje, ale w tym przypadku musielibyśmy dodać adnotację
czasu życia do każdej referencji w definicji struktury. Listing 10-24 ma
strukturę o nazwie `ImportantExcerpt`, która przechowuje wycinek ciągu.

<Listing number="10-24" file-name="src/main.rs" caption="Struktura, która przechowuje referencję, wymagająca adnotacji czasu życia">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

Ta struktura ma pojedyncze pole `part`, które przechowuje wycinek ciągu, który jest
referencją. Podobnie jak w przypadku generycznych typów danych, deklarujemy nazwę generycznego
parametru czasu życia wewnątrz nawiasów kątowych po nazwie struktury, abyśmy
mogli użyć parametru czasu życia w ciele definicji struktury. Ta
adnotacja oznacza, że instancja `ImportantExcerpt` nie może przeżyć referencji,
którą przechowuje w swoim polu `part`.

Funkcja `main` tutaj tworzy instancję struktury `ImportantExcerpt`,
która przechowuje referencję do pierwszego zdania `String` posiadanego przez
zmienną `novel`. Dane w `novel` istnieją przed utworzeniem instancji
`ImportantExcerpt`. Dodatkowo `novel` nie wychodzi poza zakres, dopóki
`ImportantExcerpt` nie wyjdzie poza zakres, więc referencja w
instancji `ImportantExcerpt` jest poprawna.

### Elizja czasów życia

Nauczyłeś się, że każda referencja ma czas życia i że musisz określić
parametry czasów życia dla funkcji lub struktur, które używają referencji. Jednak
mieliśmy funkcję w Listingu 4-9, pokazaną ponownie w Listingu 10-25, która skompilowała się
bez adnotacji czasów życia.

<Listing number="10-25" file-name="src/lib.rs" caption="Funkcja, którą zdefiniowaliśmy w Listingu 4-9, która skompilowała się bez adnotacji czasów życia, mimo że parametr i typ zwracany są referencjami">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

Powodem, dla którego ta funkcja kompiluje się bez adnotacji czasów życia, jest historia:
We wczesnych wersjach (przed 1.0) Rusta ten kod nie skompilowałby się, ponieważ
każda referencja potrzebowała jawnego czasu życia. W tamtym czasie sygnatura
funkcji byłaby napisana tak:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Po napisaniu dużej ilości kodu Rusta zespół Rusta odkrył, że programiści Rusta
wprowadzali te same adnotacje czasów życia w kółko w określonych
sytuacjach. Te sytuacje były przewidywalne i podążały za kilkoma deterministycznymi
wzorcami. Deweloperzy zaprogramowali te wzorce w kodzie kompilatora, aby
sprawdzacz pożyczek mógł wnioskować czasy życia w tych sytuacjach i
nie potrzebował jawnych adnotacji.

Ten fragment historii Rusta jest istotny, ponieważ możliwe jest, że więcej
deterministycznych wzorców pojawi się i zostanie dodanych do kompilatora. W przyszłości
może być wymaganych jeszcze mniej adnotacji czasów życia.

Wzorce zaprogramowane w analizie referencji Rusta nazywane są
_regułami elizji czasów życia_. Nie są to reguły, których programiści muszą przestrzegać;
to zestaw szczególnych przypadków, które kompilator rozważy, a jeśli twój kod
pasuje do tych przypadków, nie musisz pisać czasów życia jawnie.

Reguły elizji nie zapewniają pełnego wnioskowania. Jeśli nadal istnieje niejednoznaczność
co do tego, jakie czasy życia mają referencje po zastosowaniu reguł przez Rusta,
kompilator nie zgadnie, jaki powinien być czas życia pozostałych referencji.
Zamiast zgadywać, kompilator da ci błąd, który możesz rozwiązać
przez dodanie adnotacji czasów życia.

Czasy życia parametrów funkcji lub metody nazywane są _czasami życia wejściowymi_, a
czasy życia wartości zwracanych nazywane są _czasami życia wyjściowymi_.

Kompilator używa trzech reguł, aby ustalić czasy życia referencji,
gdy nie ma jawnych adnotacji. Pierwsza reguła dotyczy czasów życia
wejściowych, a druga i trzecia reguła dotyczą czasów życia wyjściowych. Jeśli
kompilator dojdzie do końca trzech reguł i nadal są referencje, dla
których nie może ustalić czasów życia, kompilator zatrzyma się z błędem.
Te reguły dotyczą definicji `fn`, a także bloków `impl`.

Pierwsza reguła mówi, że kompilator przypisuje parametr czasu życia każdemu
parametrowi, który jest referencją. Innymi słowy, funkcja z jednym parametrem
otrzymuje jeden parametr czasu życia: `fn foo<'a>(x: &'a i32)`; funkcja z dwoma
parametrami otrzymuje dwa oddzielne parametry czasów życia: `fn foo<'a, 'b>(x: &'a i32,
y: &'b i32)`; i tak dalej.

Druga reguła mówi, że jeśli jest dokładnie jeden parametr czasu życia wejściowego, ten
czas życia jest przypisywany do wszystkich parametrów czasu życia wyjściowego: `fn foo<'a>(x: &'a i32)
-> &'a i32`.

Trzecia reguła mówi, że jeśli jest wiele parametrów czasu życia wejściowego, ale
jeden z nich to `&self` lub `&mut self`, ponieważ jest to metoda, czas życia
`self` jest przypisywany do wszystkich parametrów czasu życia wyjściowego. Ta trzecia reguła sprawia,
że metody są znacznie przyjemniejsze do czytania i pisania, ponieważ potrzeba mniej symboli.

Udawajmy, że jesteśmy kompilatorem. Zastosujemy te reguły, aby ustalić
czasy życia referencji w sygnaturze funkcji `first_word` w
Listingu 10-25. Sygnatura zaczyna się bez żadnych czasów życia powiązanych z
referencjami:

```rust,ignore
fn first_word(s: &str) -> &str {
```

Następnie kompilator stosuje pierwszą regułę, która określa, że każdy parametr
otrzymuje własny czas życia. Nazwiemy go `'a` jak zwykle, więc teraz sygnatura to:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

Druga reguła ma zastosowanie, ponieważ jest dokładnie jeden czas życia wejściowy. Druga
reguła określa, że czas życia jednego parametru wejściowego jest przypisywany do
czasu życia wyjściowego, więc sygnatura jest teraz taka:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Teraz wszystkie referencje w tej sygnaturze funkcji mają czasy życia, a
kompilator może kontynuować swoją analizę bez potrzeby, aby programista adnotował
czasy życia w tej sygnaturze funkcji.

Przyjrzyjmy się innemu przykładowi, tym razem używając funkcji `longest`, która nie miała
parametrów czasów życia, gdy zaczęliśmy z nią pracować w Listingu 10-20:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

Zastosujmy pierwszą regułę: Każdy parametr otrzymuje własny czas życia. Tym razem mamy
dwa parametry zamiast jednego, więc mamy dwa czasy życia:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

Widzisz, że druga reguła nie ma zastosowania, ponieważ jest więcej niż jeden
czas życia wejściowy. Trzecia reguła również nie ma zastosowania, ponieważ `longest` jest
funkcją, a nie metodą, więc żaden z parametrów nie jest `self`. Po
przejściu przez wszystkie trzy reguły nadal nie ustaliliśmy, jaki jest czas życia
typu zwracanego. Dlatego otrzymaliśmy błąd próbując skompilować kod w
Listingu 10-20: Kompilator przeszedł przez reguły elizji czasów życia, ale nadal
nie mógł ustalić wszystkich czasów życia referencji w sygnaturze.

Ponieważ trzecia reguła naprawdę ma zastosowanie tylko w sygnaturach metod, przyjrzymy się
czasom życia w tym kontekście dalej, aby zobaczyć, dlaczego trzecia reguła oznacza, że nie musimy
adnotować czasów życia w sygnaturach metod bardzo często.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

### W definicjach metod

Gdy implementujemy metody na strukturze z czasami życia, używamy tej samej składni co
w przypadku generycznych parametrów typu, jak pokazano w Listingu 10-11. Gdzie deklarujemy
i używamy parametrów czasów życia, zależy od tego, czy są powiązane z
polami struktury, czy z parametrami metody i wartościami zwracanymi.

Nazwy czasów życia dla pól struktury zawsze muszą być deklarowane po słowie kluczowym `impl`,
a następnie używane po nazwie struktury, ponieważ te czasy życia są częścią
typu struktury.

W sygnaturach metod wewnątrz bloku `impl` referencje mogą być powiązane z
czasem życia referencji w polach struktury lub mogą być niezależne.
Dodatkowo reguły elizji czasów życia często sprawiają, że adnotacje czasów życia
nie są konieczne w sygnaturach metod. Przyjrzyjmy się kilku przykładom używając
struktury o nazwie `ImportantExcerpt`, którą zdefiniowaliśmy w Listingu 10-24.

Najpierw użyjemy metody o nazwie `level`, której jedynym parametrem jest referencja do
`self`, a której wartością zwracaną jest `i32`, który nie jest referencją do niczego:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

Deklaracja parametru czasu życia po `impl` i jego użycie po nazwie typu
są wymagane, ale ze względu na pierwszą regułę elizji nie musimy
adnotować czasu życia referencji do `self`.

Oto przykład, gdzie ma zastosowanie trzecia reguła elizji czasów życia:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

Są dwa czasy życia wejściowe, więc Rust stosuje pierwszą regułę elizji czasów życia
i daje zarówno `&self`, jak i `announcement` własne czasy życia. Następnie, ponieważ
jeden z parametrów to `&self`, typ zwracany otrzymuje czas życia `&self`,
i wszystkie czasy życia zostały uwzględnione.

### Statyczny czas życia

Jednym specjalnym czasem życia, który musimy omówić, jest `'static`, który oznacza, że
dotknięta referencja _może_ żyć przez cały czas trwania programu. Wszystkie
literały ciągów mają czas życia `'static`, który możemy zaadnotować w następujący sposób:

```rust
let s: &'static str = "I have a static lifetime.";
```

Tekst tego ciągu jest przechowywany bezpośrednio w pliku binarnym programu, który jest
zawsze dostępny. Dlatego czas życia wszystkich literałów ciągów to `'static`.

Możesz zobaczyć sugestie w komunikatach błędów, aby użyć czasu życia `'static`. Ale
przed określeniem `'static` jako czasu życia dla referencji pomyśl o tym,
czy referencja, którą masz, faktycznie żyje przez cały czas życia
twojego programu i czy tego chcesz. Przez większość czasu komunikat błędu
sugerujący czas życia `'static` wynika z próby utworzenia wiszących
referencji lub niezgodności dostępnych czasów życia. W takich przypadkach rozwiązaniem
jest naprawienie tych problemów, a nie określenie czasu życia `'static`.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

## Generyczne parametry typu, ograniczenia cech i czasy życia razem

Przyjrzyjmy się krótko składni określania generycznych parametrów typu, ograniczeń
cech i czasów życia wszystkich w jednej funkcji!

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

To jest funkcja `longest` z Listingu 10-21, która zwraca dłuższy z
dwóch wycinków ciągów. Ale teraz ma dodatkowy parametr o nazwie `ann` typu generycznego
`T`, który może być wypełniony przez dowolny typ implementujący cechę `Display`,
jak określono w klauzuli `where`. Ten dodatkowy parametr będzie wypisany
używając `{}`, dlatego ograniczenie cechy `Display` jest konieczne. Ponieważ
czasy życia są rodzajem generyków, deklaracje parametru czasu życia
`'a` i generycznego parametru typu `T` idą w tej samej liście wewnątrz nawiasów
kątowych po nazwie funkcji.

## Podsumowanie

Omówiliśmy wiele w tym rozdziale! Teraz, gdy wiesz o generycznych parametrach
typu, cechach i ograniczeniach cech oraz generycznych parametrach czasów życia, jesteś
gotowy do pisania kodu bez powtórzeń, który działa w wielu różnych sytuacjach.
Generyczne parametry typu pozwalają zastosować kod do różnych typów. Cechy i
ograniczenia cech zapewniają, że mimo iż typy są generyczne, będą miały
zachowanie, którego kod potrzebuje. Nauczyłeś się, jak używać adnotacji czasów życia, aby zapewnić,
że ten elastyczny kod nie będzie miał żadnych wiszących referencji. I cała ta
analiza odbywa się w czasie kompilacji, co nie wpływa na wydajność w czasie wykonania!

Wierz lub nie, jest jeszcze wiele do nauczenia się na tematy, które omówiliśmy w
tym rozdziale: Rozdział 18 omawia obiekty cech, które są innym sposobem używania
cech. Są również bardziej złożone scenariusze obejmujące adnotacje czasów życia,
których będziesz potrzebować tylko w bardzo zaawansowanych scenariuszach; dla nich powinieneś przeczytać
[Rust Reference][reference]. Ale następnie nauczysz się, jak pisać testy w
Rust, abyś mógł upewnić się, że twój kod działa tak, jak powinien.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slices-as-parameters
[reference]: ../reference/trait-bounds.html

