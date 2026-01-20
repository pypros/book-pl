## Dodatek B: Operatory i symbole

Ten dodatek zawiera słowniczek składni Rusta, w tym operatory i inne symbole,
które pojawiają się samodzielnie lub w kontekście ścieżek, generyków, ograniczeń
cech, makr, atrybutów, komentarzy, krotek i nawiasów.

### Operatory

Tabela B-1 zawiera operatory w Rust, przykład tego, jak operator pojawiłby się w
kontekście, krótkie wyjaśnienie i czy ten operator jest przeciążalny. Jeśli
operator jest przeciążalny, wymieniona jest odpowiednia cecha do użycia do
przeciążenia tego operatora.

<span class="caption">Tabela B-1: Operatory</span>

| Operator                  | Przykład                                                | Wyjaśnienie                                                                  | Przeciążalny?  |
| ------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------- |
| `!`                       | `ident!(...)`, `ident!{...}`, `ident![...]`             | Rozwinięcie makra                                                            |                |
| `!`                       | `!expr`                                                 | Dopełnienie bitowe lub logiczne                                              | `Not`          |
| `!=`                      | `expr != expr`                                          | Porównanie nierówności                                                       | `PartialEq`    |
| `%`                       | `expr % expr`                                           | Reszta arytmetyczna                                                          | `Rem`          |
| `%=`                      | `var %= expr`                                           | Reszta arytmetyczna i przypisanie                                            | `RemAssign`    |
| `&`                       | `&expr`, `&mut expr`                                    | Pożyczenie                                                                   |                |
| `&`                       | `&type`, `&mut type`, `&'a type`, `&'a mut type`        | Typ pożyczonego wskaźnika                                                    |                |
| `&`                       | `expr & expr`                                           | Bitowe AND                                                                   | `BitAnd`       |
| `&=`                      | `var &= expr`                                           | Bitowe AND i przypisanie                                                     | `BitAndAssign` |
| `&&`                      | `expr && expr`                                          | Logiczne AND z krótkim spięciem                                              |                |
| `*`                       | `expr * expr`                                           | Mnożenie arytmetyczne                                                        | `Mul`          |
| `*=`                      | `var *= expr`                                           | Mnożenie arytmetyczne i przypisanie                                          | `MulAssign`    |
| `*`                       | `*expr`                                                 | Dereferencja                                                                 | `Deref`        |
| `*`                       | `*const type`, `*mut type`                              | Surowy wskaźnik                                                              |                |
| `+`                       | `trait + trait`, `'a + trait`                           | Złożone ograniczenie typu                                                    |                |
| `+`                       | `expr + expr`                                           | Dodawanie arytmetyczne                                                       | `Add`          |
| `+=`                      | `var += expr`                                           | Dodawanie arytmetyczne i przypisanie                                         | `AddAssign`    |
| `,`                       | `expr, expr`                                            | Separator argumentów i elementów                                             |                |
| `-`                       | `- expr`                                                | Negacja arytmetyczna                                                         | `Neg`          |
| `-`                       | `expr - expr`                                           | Odejmowanie arytmetyczne                                                     | `Sub`          |
| `-=`                      | `var -= expr`                                           | Odejmowanie arytmetyczne i przypisanie                                       | `SubAssign`    |
| `->`                      | `fn(...) -> type`, <code>&vert;...&vert; -> type</code> | Typ zwracany funkcji i domknięcia                                            |                |
| `.`                       | `expr.ident`                                            | Dostęp do pola                                                               |                |
| `.`                       | `expr.ident(expr, ...)`                                 | Wywołanie metody                                                             |                |
| `.`                       | `expr.0`, `expr.1` itd.                                 | Indeksowanie krotki                                                          |                |
| `..`                      | `..`, `expr..`, `..expr`, `expr..expr`                  | Literał zakresu wykluczający prawą stronę                                    | `PartialOrd`   |
| `..=`                     | `..=expr`, `expr..=expr`                                | Literał zakresu włączający prawą stronę                                      | `PartialOrd`   |
| `..`                      | `..expr`                                                | Składnia aktualizacji literału struktury                                     |                |
| `..`                      | `variant(x, ..)`, `struct_type { x, .. }`               | Wiązanie wzorca "i reszta"                                                   |                |
| `...`                     | `expr...expr`                                           | (Przestarzałe, użyj `..=`) We wzorcu: włączający wzorzec zakresu            |                |
| `/`                       | `expr / expr`                                           | Dzielenie arytmetyczne                                                       | `Div`          |
| `/=`                      | `var /= expr`                                           | Dzielenie arytmetyczne i przypisanie                                         | `DivAssign`    |
| `:`                       | `pat: type`, `ident: type`                              | Ograniczenia                                                                 |                |
| `:`                       | `ident: expr`                                           | Inicjalizator pola struktury                                                 |                |
| `:`                       | `'a: loop {...}`                                        | Etykieta pętli                                                               |                |
| `;`                       | `expr;`                                                 | Terminator instrukcji i elementu                                             |                |
| `;`                       | `[...; len]`                                            | Część składni tablicy o stałym rozmiarze                                     |                |
| `<<`                      | `expr << expr`                                          | Przesunięcie w lewo                                                          | `Shl`          |
| `<<=`                     | `var <<= expr`                                          | Przesunięcie w lewo i przypisanie                                            | `ShlAssign`    |
| `<`                       | `expr < expr`                                           | Porównanie mniejsze niż                                                      | `PartialOrd`   |
| `<=`                      | `expr <= expr`                                          | Porównanie mniejsze lub równe                                                | `PartialOrd`   |
| `=`                       | `var = expr`, `ident = type`                            | Przypisanie/równoważność                                                     |                |
| `==`                      | `expr == expr`                                          | Porównanie równości                                                          | `PartialEq`    |
| `=>`                      | `pat => expr`                                           | Część składni ramienia match                                                 |                |
| `>`                       | `expr > expr`                                           | Porównanie większe niż                                                       | `PartialOrd`   |
| `>=`                      | `expr >= expr`                                          | Porównanie większe lub równe                                                 | `PartialOrd`   |
| `>>`                      | `expr >> expr`                                          | Przesunięcie w prawo                                                         | `Shr`          |
| `>>=`                     | `var >>= expr`                                          | Przesunięcie w prawo i przypisanie                                           | `ShrAssign`    |
| `@`                       | `ident @ pat`                                           | Wiązanie wzorca                                                              |                |
| `^`                       | `expr ^ expr`                                           | Bitowe wyłączne OR                                                           | `BitXor`       |
| `^=`                      | `var ^= expr`                                           | Bitowe wyłączne OR i przypisanie                                             | `BitXorAssign` |
| <code>&vert;</code>       | <code>pat &vert; pat</code>                             | Alternatywy wzorca                                                           |                |
| <code>&vert;</code>       | <code>expr &vert; expr</code>                           | Bitowe OR                                                                    | `BitOr`        |
| <code>&vert;=</code>      | <code>var &vert;= expr</code>                           | Bitowe OR i przypisanie                                                      | `BitOrAssign`  |
| <code>&vert;&vert;</code> | <code>expr &vert;&vert; expr</code>                     | Logiczne OR z krótkim spięciem                                               |                |
| `?`                       | `expr?`                                                 | Propagacja błędu                                                             |                |

### Symbole nie będące operatorami

Poniższe tabele zawierają wszystkie symbole, które nie funkcjonują jako operatory;
to znaczy nie zachowują się jak wywołanie funkcji lub metody.

Tabela B-2 pokazuje symbole, które pojawiają się samodzielnie i są prawidłowe w
różnych lokalizacjach.

<span class="caption">Tabela B-2: Składnia samodzielna</span>

| Symbol                                                                 | Wyjaśnienie                                                                       |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `'ident`                                                               | Nazwany czas życia lub etykieta pętli                                             |
| Cyfry bezpośrednio po których następuje `u8`, `i32`, `f64`, `usize` itd. | Literał numeryczny konkretnego typu                                            |
| `"..."`                                                                | Literał ciągu                                                                     |
| `r"..."`, `r#"..."#`, `r##"..."##` itd.                                | Surowy literał ciągu; znaki ucieczki nie są przetwarzane                          |
| `b"..."`                                                               | Literał ciągu bajtów; konstruuje tablicę bajtów zamiast ciągu                     |
| `br"..."`, `br#"..."#`, `br##"..."##` itd.                             | Surowy literał ciągu bajtów; kombinacja surowego i bajtowego literału ciągu       |
| `'...'`                                                                | Literał znaku                                                                     |
| `b'...'`                                                               | Literał bajtu ASCII                                                               |
| <code>&vert;...&vert; expr</code>                                      | Domknięcie                                                                        |
| `!`                                                                    | Zawsze pusty typ dolny dla funkcji rozbieżnych                                    |
| `_`                                                                    | "Ignorowane" wiązanie wzorca; używane również do czytelności literałów całkowitych |

Tabela B-3 pokazuje symbole, które pojawiają się w kontekście ścieżki przez
hierarchię modułów do elementu.

<span class="caption">Tabela B-3: Składnia związana ze ścieżkami</span>

| Symbol                                  | Wyjaśnienie                                                                                                      |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ident::ident`                          | Ścieżka przestrzeni nazw                                                                                         |
| `::path`                                | Ścieżka względna do korzenia skrzyni (czyli jawnie bezwzględna ścieżka)                                         |
| `self::path`                            | Ścieżka względna do bieżącego modułu (czyli jawnie względna ścieżka)                                            |
| `super::path`                           | Ścieżka względna do rodzica bieżącego modułu                                                                     |
| `type::ident`, `<type as trait>::ident` | Powiązane stałe, funkcje i typy                                                                                  |
| `<type>::...`                           | Powiązany element dla typu, który nie może być bezpośrednio nazwany (np. `<&T>::...`, `<[T]>::...` itd.)        |
| `trait::method(...)`                    | Rozróżnianie wywołania metody przez nazwanie cechy, która ją definiuje                                           |
| `type::method(...)`                     | Rozróżnianie wywołania metody przez nazwanie typu, dla którego jest zdefiniowana                                 |
| `<type as trait>::method(...)`          | Rozróżnianie wywołania metody przez nazwanie cechy i typu                                                        |

Tabela B-4 pokazuje symbole, które pojawiają się w kontekście używania
parametrów typu generycznego.

<span class="caption">Tabela B-4: Generyki</span>

| Symbol                         | Wyjaśnienie                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `path<...>`                    | Określa parametry typu generycznego w typie (np. `Vec<u8>`)                                                                                |
| `path::<...>`, `method::<...>` | Określa parametry typu generycznego, funkcji lub metody w wyrażeniu; często nazywane _turbofish_ (np. `"42".parse::<i32>()`)              |
| `fn ident<...> ...`            | Definiuje funkcję generyczną                                                                                                               |
| `struct ident<...> ...`        | Definiuje strukturę generyczną                                                                                                             |
| `enum ident<...> ...`          | Definiuje wyliczenie generyczne                                                                                                            |
| `impl<...> ...`                | Definiuje implementację generyczną                                                                                                         |
| `for<...> type`                | Ograniczenia czasu życia wyższego rzędu                                                                                                    |
| `type<ident=type>`             | Typ generyczny, w którym jeden lub więcej typów powiązanych ma konkretne przypisania (np. `Iterator<Item=T>`)                              |

Tabela B-5 pokazuje symbole, które pojawiają się w kontekście ograniczania
parametrów typu generycznego za pomocą ograniczeń cech.

<span class="caption">Tabela B-5: Ograniczenia cech</span>

| Symbol                        | Wyjaśnienie                                                                                                                                                |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `T: U`                        | Parametr generyczny `T` ograniczony do typów, które implementują `U`                                                                                       |
| `T: 'a`                       | Typ generyczny `T` musi przeżyć czas życia `'a` (oznacza, że typ nie może przechodnio zawierać referencji z czasami życia krótszymi niż `'a`)             |
| `T: 'static`                  | Typ generyczny `T` nie zawiera pożyczonych referencji innych niż `'static`                                                                                |
| `'b: 'a`                      | Generyczny czas życia `'b` musi przeżyć czas życia `'a`                                                                                                   |
| `T: ?Sized`                   | Pozwala parametrowi typu generycznego być typem dynamicznie rozmiarowym                                                                                    |
| `'a + trait`, `trait + trait` | Złożone ograniczenie typu                                                                                                                                  |

Tabela B-6 pokazuje symbole, które pojawiają się w kontekście wywoływania lub
definiowania makr i określania atrybutów na elemencie.

<span class="caption">Tabela B-6: Makra i atrybuty</span>

| Symbol                                      | Wyjaśnienie           |
| ------------------------------------------- | --------------------- |
| `#[meta]`                                   | Atrybut zewnętrzny    |
| `#![meta]`                                  | Atrybut wewnętrzny    |
| `$ident`                                    | Podstawienie makra    |
| `$ident:kind`                               | Metazmienna makra     |
| `$(...)...`                                 | Powtórzenie makra     |
| `ident!(...)`, `ident!{...}`, `ident![...]` | Wywołanie makra       |

Tabela B-7 pokazuje symbole, które tworzą komentarze.

<span class="caption">Tabela B-7: Komentarze</span>

| Symbol     | Wyjaśnienie                      |
| ---------- | -------------------------------- |
| `//`       | Komentarz liniowy                |
| `//!`      | Wewnętrzny komentarz doc liniowy |
| `///`      | Zewnętrzny komentarz doc liniowy |
| `/*...*/`  | Komentarz blokowy                |
| `/*!...*/` | Wewnętrzny komentarz doc blokowy |
| `/**...*/` | Zewnętrzny komentarz doc blokowy |

Tabela B-8 pokazuje konteksty, w których używane są nawiasy okrągłe.

<span class="caption">Tabela B-8: Nawiasy okrągłe</span>

| Symbol                   | Wyjaśnienie                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| `()`                     | Pusta krotka (aka jednostka), zarówno literał, jak i typ                                             |
| `(expr)`                 | Wyrażenie w nawiasach                                                                                |
| `(expr,)`                | Wyrażenie krotki jednoelementowej                                                                    |
| `(type,)`                | Typ krotki jednoelementowej                                                                          |
| `(expr, ...)`            | Wyrażenie krotki                                                                                     |
| `(type, ...)`            | Typ krotki                                                                                           |
| `expr(expr, ...)`        | Wyrażenie wywołania funkcji; używane również do inicjalizacji struktur krotkowych i wariantów enumów |

Tabela B-9 pokazuje konteksty, w których używane są nawiasy klamrowe.

<span class="caption">Tabela B-9: Nawiasy klamrowe</span>

| Kontekst     | Wyjaśnienie          |
| ------------ | -------------------- |
| `{...}`      | Wyrażenie blokowe    |
| `Type {...}` | Literał struktury    |

Tabela B-10 pokazuje konteksty, w których używane są nawiasy kwadratowe.

<span class="caption">Tabela B-10: Nawiasy kwadratowe</span>

| Kontekst                                           | Wyjaśnienie                                                                                                                                  |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `[...]`                                            | Literał tablicy                                                                                                                              |
| `[expr; len]`                                      | Literał tablicy zawierający `len` kopii `expr`                                                                                               |
| `[type; len]`                                      | Typ tablicy zawierający `len` instancji `type`                                                                                               |
| `expr[expr]`                                       | Indeksowanie kolekcji; przeciążalne (`Index`, `IndexMut`)                                                                                    |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | Indeksowanie kolekcji udające wycinanie kolekcji, używając `Range`, `RangeFrom`, `RangeTo` lub `RangeFull` jako "indeksu"                   |
