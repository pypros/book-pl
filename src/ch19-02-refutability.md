## Refutability: Czy wzorzec może nie pasować

Wzorce występują w dwóch formach: refutable i irrefutable. Wzorce, które będą pasować
do każdej możliwej przekazanej wartości, są _irrefutable_ (nieodrzucalne). Przykładem byłoby `x` w
instrukcji `let x = 5;`, ponieważ `x` pasuje do wszystkiego i dlatego nie może nie
pasować. Wzorce, które mogą nie pasować do niektórych możliwych wartości, są
_refutable_ (odrzucalne). Przykładem byłoby `Some(x)` w wyrażeniu `if let Some(x) =
a_value`, ponieważ jeśli wartość w zmiennej `a_value` to `None`, a nie
`Some`, wzorzec `Some(x)` nie będzie pasował.

Parametry funkcji, instrukcje `let` i pętle `for` mogą akceptować tylko
wzorce irrefutable, ponieważ program nie może zrobić nic sensownego, gdy
wartości nie pasują. Wyrażenia `if let` i `while let` oraz instrukcja
`let...else` akceptują wzorce refutable i irrefutable, ale
kompilator ostrzega przed wzorcami irrefutable, ponieważ z definicji są one
przeznaczone do obsługi możliwej porażki: Funkcjonalność warunku polega na
jego zdolności do działania inaczej w zależności od sukcesu lub porażki.

Ogólnie rzecz biorąc, nie powinieneś martwić się rozróżnieniem między wzorcami refutable
i irrefutable; jednak musisz być zaznajomiony z koncepcją
refutability, abyś mógł zareagować, gdy zobaczysz to w komunikacie o błędzie. W
tych przypadkach będziesz musiał zmienić albo wzorzec, albo konstrukcję, z którą
używasz wzorca, w zależności od zamierzonego zachowania kodu.

Przyjrzyjmy się przykładowi tego, co się dzieje, gdy próbujemy użyć wzorca refutable
tam, gdzie Rust wymaga wzorca irrefutable i odwrotnie. Listing 19-8 pokazuje
instrukcję `let`, ale dla wzorca określiliśmy `Some(x)`, wzorzec refutable.
Jak możesz się spodziewać, ten kod się nie skompiluje.

<Listing number="19-8" caption="Próba użycia wzorca refutable z `let`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-08/src/main.rs:here}}
```

</Listing>

Gdyby `some_option_value` było wartością `None`, nie pasowałoby do wzorca
`Some(x)`, co oznacza, że wzorzec jest refutable. Jednak instrukcja `let` może
akceptować tylko wzorzec irrefutable, ponieważ nie ma nic sensownego, co kod może
zrobić z wartością `None`. W czasie kompilacji Rust będzie narzekał, że próbowaliśmy
użyć wzorca refutable tam, gdzie wymagany jest wzorzec irrefutable:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-08/output.txt}}
```

Ponieważ nie pokryliśmy (i nie mogliśmy pokryć!) każdej ważnej wartości
wzorcem `Some(x)`, Rust słusznie produkuje błąd kompilatora.

Jeśli mamy wzorzec refutable tam, gdzie potrzebny jest wzorzec irrefutable, możemy
to naprawić, zmieniając kod, który używa wzorca: Zamiast używać `let`, możemy
użyć `let...else`. Wtedy, jeśli wzorzec nie pasuje, kod w nawiasach
klamrowych obsłuży wartość. Listing 19-9 pokazuje, jak naprawić kod z
Listingu 19-8.

<Listing number="19-9" caption="Używanie `let...else` i bloku ze wzorcami refutable zamiast `let`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-09/src/main.rs:here}}
```

</Listing>

Daliśmy kodowi wyjście! Ten kod jest całkowicie poprawny, chociaż oznacza to, że nie
możemy użyć wzorca irrefutable bez otrzymania ostrzeżenia. Jeśli damy
`let...else` wzorzec, który zawsze będzie pasował, taki jak `x`, jak pokazano w Listingu
19-10, kompilator wyda ostrzeżenie.

<Listing number="19-10" caption="Próba użycia wzorca irrefutable z `let...else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-10/src/main.rs:here}}
```

</Listing>

Rust narzeka, że nie ma sensu używać `let...else` ze wzorcem
irrefutable:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-10/output.txt}}
```

Z tego powodu ramiona match muszą używać wzorców refutable, z wyjątkiem ostatniego
ramienia, które powinno pasować do wszystkich pozostałych wartości ze wzorcem irrefutable. Rust
pozwala nam użyć wzorca irrefutable w `match` z tylko jednym ramieniem, ale
ta składnia nie jest szczególnie użyteczna i mogłaby być zastąpiona prostszą
instrukcją `let`.

Teraz, gdy wiesz, gdzie używać wzorców i jaka jest różnica między wzorcami refutable
i irrefutable, omówmy całą składnię, której możemy użyć do tworzenia
wzorców.
