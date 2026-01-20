# Projekt I/O: Budowanie programu wiersza poleceń

Ten rozdział to podsumowanie wielu umiejętności, których nauczyłeś się do tej pory, i
eksploracja kilku dodatkowych funkcji biblioteki standardowej. Zbudujemy narzędzie wiersza poleceń,
które współdziała z plikami i wejściem/wyjściem wiersza poleceń, aby przećwiczyć niektóre z
koncepcji Rusta, które teraz masz pod ręką.

Szybkość Rusta, bezpieczeństwo, pojedynczy plik binarny wyjściowy i wsparcie wieloplatformowe czynią go
idealnym językiem do tworzenia narzędzi wiersza poleceń, więc dla naszego projektu stworzymy
własną wersję klasycznego narzędzia wyszukiwania wiersza poleceń `grep`
(**g**lobally search a **r**egular **e**xpression and **p**rint). W
najprostszym przypadku użycia `grep` przeszukuje określony plik w poszukiwaniu określonego ciągu. Aby
to zrobić, `grep` przyjmuje jako argumenty ścieżkę do pliku i ciąg. Następnie odczytuje
plik, znajduje linie w tym pliku, które zawierają argument ciągu, i wypisuje
te linie.

Po drodze pokażemy, jak sprawić, aby nasze narzędzie wiersza poleceń używało funkcji terminala,
których używa wiele innych narzędzi wiersza poleceń. Odczytamy wartość
zmiennej środowiskowej, aby umożliwić użytkownikowi skonfigurowanie zachowania naszego narzędzia.
Będziemy również wypisywać komunikaty błędów do standardowego strumienia błędów konsoli (`stderr`)
zamiast standardowego wyjścia (`stdout`), aby na przykład użytkownik mógł
przekierować pomyślne wyjście do pliku, nadal widząc komunikaty błędów na ekranie.

Jeden członek społeczności Rusta, Andrew Gallant, już stworzył w pełni
funkcjonalną, bardzo szybką wersję `grep`, nazwaną `ripgrep`. Dla porównania nasza
wersja będzie dość prosta, ale ten rozdział da ci część
wiedzy podstawowej potrzebnej do zrozumienia prawdziwego projektu, takiego jak
`ripgrep`.

Nasz projekt `grep` połączy wiele koncepcji, których nauczyłeś się do tej pory:

- Organizowanie kodu ([Rozdział 7][ch7]<!-- ignore -->)
- Używanie wektorów i ciągów ([Rozdział 8][ch8]<!-- ignore -->)
- Obsługa błędów ([Rozdział 9][ch9]<!-- ignore -->)
- Używanie cech i czasów życia tam, gdzie to właściwe ([Rozdział 10][ch10]<!-- ignore -->)
- Pisanie testów ([Rozdział 11][ch11]<!-- ignore -->)

Krótko przedstawimy również domknięcia, iteratory i obiekty cech, które
[Rozdział 13][ch13]<!-- ignore --> i [Rozdział 18][ch18]<!-- ignore --> omówią
szczegółowo.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
