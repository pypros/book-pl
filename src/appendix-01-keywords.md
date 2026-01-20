## Dodatek A: Słowa kluczowe

Poniższe listy zawierają słowa kluczowe, które są zarezerwowane do obecnego lub
przyszłego użycia przez język Rust. W związku z tym nie mogą być używane jako
identyfikatory (z wyjątkiem surowych identyfikatorów, jak omawiamy w sekcji
["Surowe identyfikatory"][raw-identifiers]<!-- ignore -->). _Identyfikatory_ to
nazwy funkcji, zmiennych, parametrów, pól struktur, modułów, skrzyń, stałych,
makr, wartości statycznych, atrybutów, typów, cech lub czasów życia.

[raw-identifiers]: #raw-identifiers

### Słowa kluczowe obecnie w użyciu

Poniżej znajduje się lista słów kluczowych obecnie w użyciu, z opisem ich
funkcjonalności.

- **`as`**: Wykonuje prymitywne rzutowanie, rozróżnia konkretną cechę zawierającą
  element lub zmienia nazwę elementów w instrukcjach `use`.
- **`async`**: Zwraca `Future` zamiast blokować bieżący wątek.
- **`await`**: Zawiesza wykonanie, dopóki wynik `Future` nie będzie gotowy.
- **`break`**: Natychmiast wychodzi z pętli.
- **`const`**: Definiuje stałe elementy lub stałe surowe wskaźniki.
- **`continue`**: Kontynuuje do następnej iteracji pętli.
- **`crate`**: W ścieżce modułu odnosi się do korzenia skrzyni.
- **`dyn`**: Dynamiczne wysyłanie do obiektu cechy.
- **`else`**: Alternatywa dla konstrukcji kontroli przepływu `if` i `if let`.
- **`enum`**: Definiuje wyliczenie.
- **`extern`**: Łączy zewnętrzną funkcję lub zmienną.
- **`false`**: Literał logiczny fałsz.
- **`fn`**: Definiuje funkcję lub typ wskaźnika funkcji.
- **`for`**: Iteruje po elementach z iteratora, implementuje cechę lub określa
  czas życia wyższego rzędu.
- **`if`**: Rozgałęzia na podstawie wyniku wyrażenia warunkowego.
- **`impl`**: Implementuje wrodzoną lub cechową funkcjonalność.
- **`in`**: Część składni pętli `for`.
- **`let`**: Wiąże zmienną.
- **`loop`**: Pętla bezwarunkowa.
- **`match`**: Dopasowuje wartość do wzorców.
- **`mod`**: Definiuje moduł.
- **`move`**: Sprawia, że domknięcie przejmuje własność wszystkich swoich
  przechwytów.
- **`mut`**: Oznacza mutowalność w referencjach, surowych wskaźnikach lub
  wiązaniach wzorców.
- **`pub`**: Oznacza publiczną widoczność w polach struktur, blokach `impl` lub
  modułach.
- **`ref`**: Wiąże przez referencję.
- **`return`**: Zwraca z funkcji.
- **`Self`**: Alias typu dla typu, który definiujemy lub implementujemy.
- **`self`**: Podmiot metody lub bieżący moduł.
- **`static`**: Zmienna globalna lub czas życia trwający przez całe wykonanie
  programu.
- **`struct`**: Definiuje strukturę.
- **`super`**: Moduł nadrzędny bieżącego modułu.
- **`trait`**: Definiuje cechę.
- **`true`**: Literał logiczny prawda.
- **`type`**: Definiuje alias typu lub typ powiązany.
- **`union`**: Definiuje [unię][union]<!-- ignore -->; jest słowem kluczowym
  tylko gdy używane w deklaracji unii.
- **`unsafe`**: Oznacza niebezpieczny kod, funkcje, cechy lub implementacje.
- **`use`**: Wprowadza symbole do zakresu.
- **`where`**: Oznacza klauzule, które ograniczają typ.
- **`while`**: Pętla warunkowa oparta na wyniku wyrażenia.

[union]: ../reference/items/unions.html

### Słowa kluczowe zarezerwowane do przyszłego użycia

Poniższe słowa kluczowe nie mają jeszcze żadnej funkcjonalności, ale są
zarezerwowane przez Rusta do potencjalnego przyszłego użycia:

- `abstract`
- `become`
- `box`
- `do`
- `final`
- `gen`
- `macro`
- `override`
- `priv`
- `try`
- `typeof`
- `unsized`
- `virtual`
- `yield`

### Surowe identyfikatory

_Surowe identyfikatory_ to składnia, która pozwala używać słów kluczowych tam,
gdzie normalnie nie byłyby dozwolone. Używasz surowego identyfikatora,
poprzedzając słowo kluczowe prefiksem `r#`.

Na przykład `match` jest słowem kluczowym. Jeśli spróbujesz skompilować
następującą funkcję, która używa `match` jako swojej nazwy:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

otrzymasz ten błąd:

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

Błąd pokazuje, że nie możesz użyć słowa kluczowego `match` jako identyfikatora
funkcji. Aby użyć `match` jako nazwy funkcji, musisz użyć składni surowego
identyfikatora, w ten sposób:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

Ten kod skompiluje się bez żadnych błędów. Zauważ prefiks `r#` na nazwie funkcji
w jej definicji, a także tam, gdzie funkcja jest wywoływana w `main`.

Surowe identyfikatory pozwalają używać dowolnego słowa jako identyfikatora,
nawet jeśli to słowo jest zarezerwowanym słowem kluczowym. Daje nam to większą
swobodę w wyborze nazw identyfikatorów, a także pozwala nam integrować się z
programami napisanymi w języku, w którym te słowa nie są słowami kluczowymi.
Ponadto surowe identyfikatory pozwalają używać bibliotek napisanych w innej
edycji Rusta niż ta, której używa twoja skrzynia. Na przykład `try` nie jest
słowem kluczowym w edycji 2015, ale jest w edycjach 2018, 2021 i 2024. Jeśli
zależysz od biblioteki napisanej w edycji 2015, która ma funkcję `try`,
będziesz musiał użyć składni surowego identyfikatora, `r#try` w tym przypadku,
aby wywołać tę funkcję z twojego kodu w późniejszych edycjach. Zobacz [Dodatek
E][appendix-e]<!-- ignore --> po więcej informacji o edycjach.

[appendix-e]: appendix-05-editions.html
