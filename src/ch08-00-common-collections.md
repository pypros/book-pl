# Powszechne kolekcje

Biblioteka standardowa Rusta zawiera wiele bardzo użytecznych struktur danych nazywanych
_kolekcjami_. Większość innych typów danych reprezentuje jedną konkretną wartość, ale
kolekcje mogą zawierać wiele wartości. W przeciwieństwie do wbudowanych typów tablicy i krotki,
dane, na które wskazują te kolekcje, są przechowywane na stercie, co
oznacza, że ilość danych nie musi być znana w czasie kompilacji i może rosnąć
lub maleć podczas działania programu. Każdy rodzaj kolekcji ma różne
możliwości i koszty, a wybór odpowiedniej dla twojej bieżącej
sytuacji to umiejętność, którą rozwiniesz z czasem. W tym rozdziale omówimy
trzy kolekcje, które są bardzo często używane w programach Rust:

- _Wektor_ pozwala ci przechowywać zmienną liczbę wartości obok siebie.
- _Łańcuch_ to kolekcja znaków. Wspomnieliśmy wcześniej o typie `String`,
  ale w tym rozdziale porozmawiamy o nim dogłębnie.
- _Mapa haszująca_ pozwala ci powiązać wartość z konkretnym kluczem. To
  konkretna implementacja bardziej ogólnej struktury danych nazywanej _mapą_.

Aby dowiedzieć się o innych rodzajach kolekcji dostarczanych przez bibliotekę standardową,
zobacz [dokumentację][collections].

Omówimy, jak tworzyć i aktualizować wektory, łańcuchy i mapy haszujące, a także
co czyni każdą z nich wyjątkową.

[collections]: ../std/collections/index.html
