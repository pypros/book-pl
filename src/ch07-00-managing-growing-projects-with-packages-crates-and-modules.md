<!-- Old headings. Do not remove or links may break. -->

<a id="managing-growing-projects-with-packages-crates-and-modules"></a>

# Pakiety, crate'y i moduły

Gdy piszesz duże programy, organizowanie kodu stanie się coraz bardziej
ważne. Przez grupowanie powiązanej funkcjonalności i oddzielanie kodu z odrębnymi
cechami wyjaśnisz, gdzie znaleźć kod, który implementuje konkretną
cechę i gdzie pójść, aby zmienić sposób działania cechy.

Programy, które napisaliśmy do tej pory, były w jednym module w jednym pliku. Gdy
projekt rośnie, powinieneś organizować kod przez podzielenie go na wiele modułów,
a następnie wiele plików. Pakiet może zawierać wiele binarnych crate'ów i
opcjonalnie jeden crate biblioteki. Gdy pakiet rośnie, możesz wyodrębnić części do
oddzielnych crate'ów, które stają się zewnętrznymi zależnościami. Ten rozdział omawia wszystkie
te techniki. Dla bardzo dużych projektów składających się z zestawu powiązanych
pakietów, które ewoluują razem, Cargo zapewnia przestrzenie robocze, które omówimy w
["Przestrzenie robocze Cargo"][workspaces]<!-- ignore --> w Rozdziale 14.

Omówimy również enkapsulację szczegółów implementacji, która pozwala ci ponownie używać
kodu na wyższym poziomie: Gdy zaimplementujesz operację, inny kod może
wywołać twój kod przez jego publiczny interfejs bez konieczności wiedzy, jak
implementacja działa. Sposób, w jaki piszesz kod, definiuje, które części są publiczne dla
innego kodu do użycia, a które części są prywatnymi szczegółami implementacji, które
rezerwujesz sobie prawo do zmiany. To jest kolejny sposób na ograniczenie ilości szczegółów,
które musisz trzymać w głowie.

Powiązaną koncepcją jest zakres: Zagnieżdżony kontekst, w którym kod jest pisany, ma
zestaw nazw, które są zdefiniowane jako "w zakresie". Podczas czytania, pisania i
kompilowania kodu programiści i kompilatory muszą wiedzieć, czy konkretna
nazwa w konkretnym miejscu odnosi się do zmiennej, funkcji, struktury, enuma, modułu,
stałej lub innego elementu i co ten element oznacza. Możesz tworzyć zakresy i
zmieniać, które nazwy są w zakresie lub poza zakresem. Nie możesz mieć dwóch elementów z tą
samą nazwą w tym samym zakresie; narzędzia są dostępne do rozwiązywania konfliktów nazw.

Rust ma wiele funkcji, które pozwalają ci zarządzać organizacją twojego kodu,
w tym które szczegóły są eksponowane, które szczegóły są prywatne
i jakie nazwy są w każdym zakresie w twoich programach. Te funkcje, czasami
zbiorowo nazywane _systemem modułów_, obejmują:

* **Pakiety**: Funkcja Cargo, która pozwala ci budować, testować i udostępniać crate'y
* **Crate'y**: Drzewo modułów, które produkuje bibliotekę lub plik wykonywalny
* **Moduły i use**: Pozwalają ci kontrolować organizację, zakres i prywatność
ścieżek
* **Ścieżki**: Sposób nazywania elementu, takiego jak struktura, funkcja lub moduł

W tym rozdziale omówimy wszystkie te funkcje, przedyskutujemy, jak współdziałają, i
wyjaśnimy, jak ich używać do zarządzania zakresem. Pod koniec powinieneś mieć solidne
zrozumienie systemu modułów i być w stanie pracować z zakresami jak profesjonalista!

[workspaces]: ch14-03-cargo-workspaces.html
