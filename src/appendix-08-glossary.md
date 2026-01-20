# Dodatek H: Słowniczek terminów tłumaczenia

Ten słowniczek zawiera decyzje tłumaczeniowe podjęte podczas tłumaczenia książki "The Rust Programming Language" na język polski. Jego celem jest zapewnienie spójności terminologii w całym tłumaczeniu.

## Terminy pozostawione bez tłumaczenia

Niektóre terminy techniczne pozostają w języku angielskim, ponieważ są powszechnie używane w społeczności Rust i ich tłumaczenie mogłoby wprowadzić zamieszanie.

| Termin angielski | Uzasadnienie |
|------------------|--------------|
| trait | Kluczowa koncepcja Rust bez dobrego polskiego odpowiednika |
| crate | Specyficzny termin dla pakietów w ekosystemie Rust |
| cargo | Nazwa narzędzia |
| package manager | Powszechnie używany termin w branży IT |
| prompt | Standardowy termin w kontekście wiersza poleceń |

### Nazwy typów

Nazwy typów z biblioteki standardowej pozostają bez tłumaczenia:

`String`, `Vec`, `Option`, `Result`, `Box`, `Rc`, `RefCell`, `Arc`, `Mutex`

### Słowa kluczowe języka

Wszystkie słowa kluczowe języka Rust pozostają bez tłumaczenia:

`fn`, `let`, `mut`, `const`, `static`, `impl`, `trait`, `struct`, `enum`, `match`, `if`, `else`, `loop`, `while`, `for`, `return`, `break`, `continue`, `unsafe`, `async`, `await`

## Terminy tłumaczone konsekwentnie

| Angielski | Polski | Kontekst |
|-----------|--------|----------|
| ownership | własność | System własności w Rust |
| borrowing | pożyczanie | Pożyczanie referencji |
| reference | referencja | Referencja do wartości |
| mutable | modyfikowalny | Modyfikowalna zmienna |
| immutable | niemodyfikowalny | Niemodyfikowalna wartość |
| lifetime | czas życia | Czas życia referencji |
| pattern matching | dopasowywanie wzorców | Konstrukcja match |
| closure | domknięcie | Funkcje anonimowe |
| iterator | iterator | Iteracja po kolekcjach |
| slice | wycinek | Wycinek tablicy lub wektora |
| heap | sterta | Alokacja pamięci na stercie |
| stack | stos | Alokacja pamięci na stosie |
| thread | wątek | Wielowątkowość |
| error handling | obsługa błędów | Zarządzanie błędami |
| panic | panika | Nieodwracalny błąd |
| smart pointer | inteligentny wskaźnik | Typy jak Box, Rc, Arc |
| concurrency | współbieżność | Programowanie współbieżne |
| race condition | wyścig | Warunek wyścigu |
| deadlock | zakleszczenie | Zakleszczenie wątków |
| channel | kanał | Komunikacja między wątkami |
| scope | zakres | Zakres widoczności |
| shadowing | przesłanianie | Przesłanianie zmiennych |
| expression | wyrażenie | Wyrażenie zwracające wartość |
| statement | instrukcja | Instrukcja bez wartości zwracanej |
| generic | generyczny | Typy generyczne |
| trait bound | ograniczenie trait | Ograniczenia dla typów generycznych |

## Typy danych

| Angielski | Polski |
|-----------|--------|
| integer | liczba całkowita |
| floating point | liczba zmiennoprzecinkowa |
| boolean | wartość logiczna |
| character | znak |
| string | łańcuch znaków (ale typ `String` bez tłumaczenia) |
| array | tablica |
| vector | wektor (ale typ `Vec` bez tłumaczenia) |
| tuple | krotka |

## Elementy języka

| Angielski | Polski |
|-----------|--------|
| variable | zmienna |
| function | funkcja |
| method | metoda |
| parameter | parametr |
| argument | argument |
| return value | wartość zwracana |
| field | pole |
| module | moduł |
| package | pakiet |
| library | biblioteka |
| binary | program wykonywalny |
| dependency | zależność |

## Frazy w tytułach rozdziałów

| Angielski | Polski |
|-----------|--------|
| Getting Started | Pierwsze kroki |
| Common Programming Concepts | Podstawowe koncepcje programowania |
| Understanding Ownership | Zrozumienie własności |
| Error Handling | Obsługa błędów |
| Fearless Concurrency | Współbieżność bez obaw |

## Zasady ogólne

1. **Nazwy funkcji i metod** pozostają w oryginale (np. `println!`, `push`, `pop`)
2. **Komunikaty błędów kompilatora** pozostają w oryginale
3. **Nazwy plików** pozostają w oryginale (np. `main.rs`, `Cargo.toml`)
4. **Polecenia terminala** pozostają w oryginale (np. `cargo build`, `rustc`)
5. **Nazwy zmiennych w przykładach** mogą być tłumaczone dla lepszego zrozumienia
6. **Komentarze w kodzie** są tłumaczone
7. **Fraza "Hello, World!"** pozostaje bez tłumaczenia jako tradycyjna nazwa pierwszego programu
