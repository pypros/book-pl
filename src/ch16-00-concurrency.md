# Nieustraszona współbieżność

Bezpieczna i wydajna obsługa programowania współbieżnego to kolejny z głównych
celów Rusta. _Programowanie współbieżne_, w którym różne części programu
wykonują się niezależnie, i _programowanie równoległe_, w którym różne części
programu wykonują się w tym samym czasie, stają się coraz ważniejsze, gdy więcej
komputerów wykorzystuje swoje wiele procesorów. Historycznie
programowanie w tych kontekstach było trudne i podatne na błędy. Rust ma nadzieję
to zmienić.

Początkowo zespół Rusta myślał, że zapewnienie bezpieczeństwa pamięci i zapobieganie
problemom współbieżności to dwa oddzielne wyzwania do rozwiązania różnymi
metodami. Z czasem zespół odkrył, że systemy własności i typów są
potężnym zestawem narzędzi pomagających zarządzać bezpieczeństwem pamięci _i_ problemami
współbieżności! Wykorzystując własność i sprawdzanie typów, wiele błędów współbieżności
to błędy czasu kompilacji w Rust, a nie błędy czasu wykonania. Dlatego zamiast
zmuszać cię do spędzania dużo czasu na próbach odtworzenia dokładnych okoliczności,
w których występuje błąd współbieżności w czasie wykonania, niepoprawny kod odmówi
kompilacji i przedstawi błąd wyjaśniający problem. W rezultacie możesz naprawić
swój kod podczas pracy nad nim, a nie potencjalnie po tym, jak został
wysłany do produkcji. Nazwaliśmy ten aspekt Rusta _nieustraszoną
współbieżnością_. Nieustraszona współbieżność pozwala pisać kod wolny od
subtelnych błędów i łatwy do refaktoryzacji bez wprowadzania nowych błędów.

> Uwaga: Dla uproszczenia będziemy odnosić się do wielu problemów jako
> _współbieżnych_, zamiast być bardziej precyzyjnymi, mówiąc _współbieżnych i/lub
> równoległych_. W tym rozdziale proszę mentalnie zastępować _współbieżne i/lub
> równoległe_ za każdym razem, gdy używamy _współbieżne_. W następnym rozdziale, gdzie
> rozróżnienie ma większe znaczenie, będziemy bardziej precyzyjni.

Wiele języków jest dogmatycznych co do rozwiązań, które oferują do obsługi
problemów współbieżnych. Na przykład Erlang ma elegancką funkcjonalność dla
współbieżności opartej na przekazywaniu wiadomości, ale ma tylko niejasne sposoby dzielenia stanu między
wątkami. Wspieranie tylko podzbioru możliwych rozwiązań jest rozsądną
strategią dla języków wyższego poziomu, ponieważ język wyższego poziomu obiecuje
korzyści z rezygnacji z pewnej kontroli w celu uzyskania abstrakcji. Jednak języki niższego poziomu
oczekuje się, że zapewnią rozwiązanie o najlepszej wydajności w każdej
danej sytuacji i mają mniej abstrakcji nad sprzętem. Dlatego Rust
oferuje różnorodność narzędzi do modelowania problemów w sposób odpowiedni
dla twojej sytuacji i wymagań.

Oto tematy, które omówimy w tym rozdziale:

- Jak tworzyć wątki do uruchamiania wielu fragmentów kodu w tym samym czasie
- Współbieżność oparta na _przekazywaniu wiadomości_, gdzie kanały wysyłają wiadomości między wątkami
- Współbieżność oparta na _współdzielonym stanie_, gdzie wiele wątków ma dostęp do jakiegoś fragmentu
  danych
- Cechy `Sync` i `Send`, które rozszerzają gwarancje współbieżności Rusta na
  typy zdefiniowane przez użytkownika, a także typy dostarczone przez bibliotekę standardową
