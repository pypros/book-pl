# Pisanie automatycznych testów

W swoim eseju z 1972 roku "The Humble Programmer" Edsger W. Dijkstra powiedział, że "testowanie
programów może być bardzo skutecznym sposobem na pokazanie obecności błędów, ale jest
beznadziejnie niewystarczające do pokazania ich braku." To nie znaczy, że nie powinniśmy
próbować testować tak dużo, jak możemy!

_Poprawność_ w naszych programach to stopień, w jakim nasz kod robi to, co
zamierzamy, aby robił. Rust jest zaprojektowany z wysokim stopniem troski o
poprawność programów, ale poprawność jest złożona i niełatwa do udowodnienia.
System typów Rusta bierze na siebie ogromną część tego ciężaru, ale system typów
nie może wychwycić wszystkiego. W związku z tym Rust zawiera wsparcie dla pisania automatycznych
testów oprogramowania.

Powiedzmy, że piszemy funkcję `add_two`, która dodaje 2 do dowolnej liczby przekazanej do
niej. Sygnatura tej funkcji akceptuje liczbę całkowitą jako parametr i zwraca
liczbę całkowitą jako wynik. Gdy implementujemy i kompilujemy tę funkcję, Rust wykonuje całe
sprawdzanie typów i sprawdzanie pożyczek, których nauczyłeś się do tej pory, aby zapewnić,
że na przykład nie przekazujemy wartości `String` lub niepoprawnej referencji
do tej funkcji. Ale Rust _nie może_ sprawdzić, że ta funkcja zrobi dokładnie
to, co zamierzamy, czyli zwróci parametr plus 2, a nie, powiedzmy,
parametr plus 10 lub parametr minus 50! Tu wkraczają testy.

Możemy pisać testy, które twierdzą, na przykład, że gdy przekazujemy `3` do
funkcji `add_two`, zwrócona wartość to `5`. Możemy uruchamiać te testy, gdy
wprowadzamy zmiany do naszego kodu, aby upewnić się, że żadne istniejące poprawne zachowanie nie
zmieniło się.

Testowanie to złożona umiejętność: Chociaż nie możemy omówić w jednym rozdziale każdego szczegółu
o tym, jak pisać dobre testy, w tym rozdziale omówimy mechanikę
narzędzi testowych Rusta. Porozmawiamy o adnotacjach i makrach
dostępnych dla ciebie podczas pisania testów, domyślnym zachowaniu i opcjach
dostarczonych do uruchamiania testów oraz o tym, jak organizować testy w testy jednostkowe i
testy integracyjne.
