## Zmienne i modyfikowalność

Jak wspomniano w sekcji ["Przechowywanie wartości za pomocą
zmiennych"][storing-values-with-variables]<!-- ignore -->, domyślnie
zmienne są niemodyfikowalne. To jest jednym z wielu popchnięć, które Rust daje Ci, aby pisać
kod w sposób, który wykorzystuje bezpieczeństwo i łatwą współbieżność, które
Rust oferuje. Jednak nadal masz opcję uczynienia zmiennych modyfikowalnymi.
Zbadajmy, jak i dlaczego Rust zachęca Cię do faworyzowania niemodyfikowalności i dlaczego
czasami możesz chcieć z tego zrezygnować.

Gdy zmienna jest niemodyfikowalna, gdy wartość jest związana z nazwą, nie możesz zmienić
tej wartości. Aby to zilustrować, wygeneruj nowy projekt o nazwie _variables_ w
swoim katalogu _projects_, używając `cargo new variables`.

Następnie w swoim nowym katalogu _variables_ otwórz _src/main.rs_ i zastąp jego
kod następującym kodem, który jeszcze się nie skompiluje:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Zapisz i uruchom program używając `cargo run`. Powinieneś otrzymać komunikat błędu
dotyczący błędu niemodyfikowalności, jak pokazano w tym wyniku:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Ten przykład pokazuje, jak kompilator pomaga znaleźć błędy w Twoich programach.
Błędy kompilatora mogą być frustrujące, ale naprawdę oznaczają tylko, że Twój program
nie robi jeszcze bezpiecznie tego, co chcesz, aby robił; _nie_ oznaczają, że nie jesteś
dobrym programistą! Doświadczeni Rustaceanie nadal otrzymują błędy kompilatora.

Otrzymałeś komunikat błędu `` cannot assign twice to immutable variable `x` ``, ponieważ próbowałeś przypisać drugą wartość do niemodyfikowalnej zmiennej `x`.

Ważne jest, abyśmy otrzymywali błędy czasu kompilacji, gdy próbujemy zmienić
wartość, która jest oznaczona jako niemodyfikowalna, ponieważ ta właśnie sytuacja może prowadzić do
błędów. Jeśli jedna część naszego kodu działa przy założeniu, że wartość nigdy
się nie zmieni, a inna część naszego kodu zmienia tę wartość, możliwe jest,
że pierwsza część kodu nie zrobi tego, do czego została zaprojektowana. Przyczyna
tego rodzaju błędu może być trudna do wyśledzenia po fakcie, szczególnie
gdy drugi fragment kodu zmienia wartość tylko _czasami_. Kompilator
Rusta gwarantuje, że gdy stwierdzisz, że wartość się nie zmieni, naprawdę
się nie zmieni, więc nie musisz tego śledzić sam. Twój kod jest zatem
łatwiejszy do przemyślenia.

Ale modyfikowalność może być bardzo użyteczna i może uczynić kod wygodniejszym do pisania.
Chociaż zmienne są domyślnie niemodyfikowalne, możesz uczynić je modyfikowalnymi przez
dodanie `mut` przed nazwą zmiennej, jak zrobiłeś w [Rozdziale
2][storing-values-with-variables]<!-- ignore -->. Dodanie `mut` również przekazuje
intencję przyszłym czytelnikom kodu, wskazując, że inne części kodu
będą zmieniać wartość tej zmiennej.

Na przykład zmieńmy _src/main.rs_ na następujące:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Gdy teraz uruchomimy program, otrzymamy to:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Możemy zmienić wartość związaną z `x` z `5` na `6`, gdy używane jest `mut`.
Ostatecznie decyzja, czy używać modyfikowalności, czy nie, należy do Ciebie i
zależy od tego, co uważasz za najjaśniejsze w tej konkretnej sytuacji.

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Deklarowanie stałych

Podobnie jak niemodyfikowalne zmienne, _stałe_ są wartościami, które są związane z nazwą i
nie mogą się zmieniać, ale jest kilka różnic między stałymi
a zmiennymi.

Po pierwsze, nie możesz używać `mut` ze stałymi. Stałe nie są tylko
niemodyfikowalne domyślnie—są zawsze niemodyfikowalne. Deklarujesz stałe używając
słowa kluczowego `const` zamiast słowa kluczowego `let`, a typ wartości _musi_
być oznaczony. Omówimy typy i adnotacje typów w następnej sekcji,
["Typy danych"][data-types]<!-- ignore -->, więc nie martw się o szczegóły
teraz. Po prostu wiedz, że zawsze musisz oznaczyć typ.

Stałe mogą być deklarowane w dowolnym zakresie, włączając zakres globalny, co czyni
je użytecznymi dla wartości, o których wiele części kodu musi wiedzieć.

Ostatnia różnica polega na tym, że stałe mogą być ustawione tylko na wyrażenie stałe,
nie na wynik wartości, która mogłaby być obliczona tylko w czasie wykonania.

Oto przykład deklaracji stałej:

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Nazwa stałej to `THREE_HOURS_IN_SECONDS`, a jej wartość jest ustawiona na
wynik mnożenia 60 (liczba sekund w minucie) przez 60 (liczba
minut w godzinie) przez 3 (liczba godzin, które chcemy policzyć w tym
programie). Konwencja nazewnictwa Rusta dla stałych to używanie wszystkich wielkich liter z
podkreśleniami między słowami. Kompilator jest w stanie ocenić ograniczony zestaw
operacji w czasie kompilacji, co pozwala nam wybrać zapisanie tej wartości w
sposób, który jest łatwiejszy do zrozumienia i zweryfikowania, zamiast ustawiania tej stałej
na wartość 10,800. Zobacz [sekcję Rust Reference o ewaluacji
stałych][const-eval] po więcej informacji o tym, jakie operacje mogą być używane
podczas deklarowania stałych.

Stałe są ważne przez cały czas działania programu, w zakresie, w
którym zostały zadeklarowane. Ta właściwość czyni stałe użytecznymi dla wartości w
Twojej domenie aplikacji, o których wiele części programu może potrzebować wiedzieć,
takich jak maksymalna liczba punktów, które dowolny gracz gry może
zdobyć, lub prędkość światła.

Nazywanie zakodowanych wartości używanych w całym programie jako stałe jest użyteczne w
przekazywaniu znaczenia tej wartości przyszłym opiekunom kodu. Pomaga również
mieć tylko jedno miejsce w kodzie, które musiałbyś zmienić, gdyby
zakodowana wartość musiała być zaktualizowana w przyszłości.

### Przesłanianie

Jak widziałeś w tutorialu gry zgadywania w [Rozdziale
2][comparing-the-guess-to-the-secret-number]<!-- ignore -->, możesz zadeklarować
nową zmienną o tej samej nazwie co poprzednia zmienna. Rustaceanie mówią, że
pierwsza zmienna jest _przesłonięta_ przez drugą, co oznacza, że druga
zmienna jest tym, co kompilator zobaczy, gdy użyjesz nazwy zmiennej.
W efekcie druga zmienna przesłania pierwszą, przejmując wszelkie użycia
nazwy zmiennej dla siebie, dopóki sama nie zostanie przesłonięta lub zakres się nie skończy.
Możemy przesłonić zmienną, używając tej samej nazwy zmiennej i powtarzając
użycie słowa kluczowego `let` w następujący sposób:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Ten program najpierw wiąże `x` z wartością `5`. Następnie tworzy nową zmienną
`x`, powtarzając `let x =`, biorąc oryginalną wartość i dodając `1`, tak że
wartość `x` wynosi `6`. Następnie w wewnętrznym zakresie stworzonym za pomocą nawiasów
klamrowych trzecia instrukcja `let` również przesłania `x` i tworzy nową
zmienną, mnożąc poprzednią wartość przez `2`, aby dać `x` wartość `12`.
Gdy ten zakres się kończy, wewnętrzne przesłanianie kończy się i `x` wraca do bycia `6`.
Gdy uruchomimy ten program, wyprowadzi następujące:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

Przesłanianie różni się od oznaczania zmiennej jako `mut`, ponieważ otrzymamy
błąd czasu kompilacji, jeśli przypadkowo spróbujemy przypisać ponownie do tej zmiennej bez
użycia słowa kluczowego `let`. Używając `let`, możemy wykonać kilka transformacji
na wartości, ale mieć zmienną niemodyfikowalną po zakończeniu tych transformacji.

Inna różnica między `mut` a przesłanianiem polega na tym, że ponieważ
efektywnie tworzymy nową zmienną, gdy ponownie używamy słowa kluczowego `let`, możemy
zmienić typ wartości, ale ponownie użyć tej samej nazwy. Na przykład, powiedzmy, że nasz
program prosi użytkownika o pokazanie, ile spacji chce między tekstem przez
wprowadzenie znaków spacji, a następnie chcemy przechować to wejście jako liczbę:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

Pierwsza zmienna `spaces` jest typu łańcucha znaków, a druga zmienna `spaces`
jest typu liczbowego. Przesłanianie oszczędza nam więc konieczności wymyślania
różnych nazw, takich jak `spaces_str` i `spaces_num`; zamiast tego możemy ponownie użyć
prostszej nazwy `spaces`. Jednak jeśli spróbujemy użyć `mut` do tego, jak pokazano
tutaj, otrzymamy błąd czasu kompilacji:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

Błąd mówi, że nie możemy mutować typu zmiennej:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Teraz, gdy zbadaliśmy, jak działają zmienne, przyjrzyjmy się więcej typom danych, które
mogą mieć.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html
