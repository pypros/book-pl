## Instalacja

Pierwszym krokiem jest zainstalowanie Rusta. Pobierzemy Rusta przez `rustup`,
narzędzie wiersza poleceń do zarządzania wersjami Rusta i powiązanymi narzędziami. Będziesz potrzebować
połączenia internetowego do pobrania.

> Uwaga: Jeśli z jakiegoś powodu wolisz nie używać `rustup`, zobacz
> [stronę Innych metod instalacji Rusta][otherinstall] po więcej opcji.

Następujące kroki instalują najnowszą stabilną wersję kompilatora Rusta.
Gwarancje stabilności Rusta zapewniają, że wszystkie przykłady w książce, które
się kompilują, będą nadal kompilować się z nowszymi wersjami Rusta. Wynik może
różnić się nieznacznie między wersjami, ponieważ Rust często ulepsza komunikaty błędów i
ostrzeżenia. Innymi słowy, każda nowsza, stabilna wersja Rusta, którą zainstalujesz używając
tych kroków, powinna działać zgodnie z oczekiwaniami z zawartością tej książki.

> ### Notacja wiersza poleceń
>
> W tym rozdziale i w całej książce pokażemy niektóre komendy używane w
> terminalu. Linie, które powinieneś wprowadzić w terminalu, wszystkie zaczynają się od `$`. Nie
> musisz wpisywać znaku `$`; to prompt wiersza poleceń pokazany, aby
> wskazać początek każdej komendy. Linie, które nie zaczynają się od `$`, zazwyczaj
> pokazują wynik poprzedniej komendy. Dodatkowo, przykłady specyficzne dla PowerShell
> będą używać `>` zamiast `$`.

### Instalowanie `rustup` na Linux lub macOS

Jeśli używasz Linux lub macOS, otwórz terminal i wprowadź następującą komendę:

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

Komenda pobiera skrypt i rozpoczyna instalację narzędzia `rustup`,
które instaluje najnowszą stabilną wersję Rusta. Możesz zostać poproszony
o hasło. Jeśli instalacja się powiedzie, pojawi się następująca linia:

```text
Rust is installed now. Great!
```

Będziesz również potrzebować _linkera_, który jest programem, którego Rust używa do łączenia
skompilowanych wyników w jeden plik. Prawdopodobnie już go masz. Jeśli otrzymasz
błędy linkera, powinieneś zainstalować kompilator C, który zazwyczaj zawiera
linker. Kompilator C jest również użyteczny, ponieważ niektóre popularne pakiety Rusta zależą od
kodu C i będą potrzebować kompilatora C.

Na macOS możesz uzyskać kompilator C uruchamiając:

```console
$ xcode-select --install
```

Użytkownicy Linuxa powinni generalnie zainstalować GCC lub Clang, zgodnie z
dokumentacją swojej dystrybucji. Na przykład, jeśli używasz Ubuntu, możesz zainstalować
pakiet `build-essential`.

### Instalowanie `rustup` na Windows

Na Windows, przejdź do [https://www.rust-lang.org/tools/install][install]<!-- ignore
--> i postępuj zgodnie z instrukcjami instalacji Rusta. W pewnym momencie
instalacji zostaniesz poproszony o zainstalowanie Visual Studio. To zapewnia
linker i natywne biblioteki potrzebne do kompilacji programów. Jeśli potrzebujesz więcej
pomocy z tym krokiem, zobacz
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore -->.

Reszta tej książki używa komend, które działają zarówno w _cmd.exe_, jak i PowerShell.
Jeśli są specyficzne różnice, wyjaśnimy, której użyć.

### Rozwiązywanie problemów

Aby sprawdzić, czy masz poprawnie zainstalowanego Rusta, otwórz powłokę i wprowadź tę
linię:

```console
$ rustc --version
```

Powinieneś zobaczyć numer wersji, hash commitu i datę commitu dla najnowszej
stabilnej wersji, która została wydana, w następującym formacie:

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

Jeśli widzisz te informacje, zainstalowałeś Rusta pomyślnie! Jeśli nie
widzisz tych informacji, sprawdź, czy Rust jest w Twojej zmiennej systemowej `%PATH%` w
następujący sposób.

W Windows CMD użyj:

```console
> echo %PATH%
```

W PowerShell użyj:

```powershell
> echo $env:Path
```

W Linux i macOS użyj:

```console
$ echo $PATH
```

Jeśli to wszystko jest poprawne, a Rust nadal nie działa, jest wiele
miejsc, gdzie możesz uzyskać pomoc. Dowiedz się, jak skontaktować się z innymi Rustaceanami (głupie
przezwisko, którym się nazywamy) na [stronie społeczności][community].

### Aktualizacja i odinstalowanie

Gdy Rust jest zainstalowany przez `rustup`, aktualizacja do nowo wydanej wersji jest
łatwa. Z Twojej powłoki uruchom następujący skrypt aktualizacji:

```console
$ rustup update
```

Aby odinstalować Rusta i `rustup`, uruchom następujący skrypt odinstalowania z Twojej
powłoki:

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### Czytanie lokalnej dokumentacji

Instalacja Rusta zawiera również lokalną kopię dokumentacji, abyś
mógł czytać ją offline. Uruchom `rustup doc`, aby otworzyć lokalną dokumentację
w przeglądarce.

Za każdym razem, gdy typ lub funkcja jest dostarczana przez bibliotekę standardową i nie jesteś
pewien, co robi lub jak jej użyć, użyj dokumentacji interfejsu programowania aplikacji
(API), aby się dowiedzieć!

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### Używanie edytorów tekstu i IDE

Ta książka nie zakłada, jakich narzędzi używasz do pisania kodu Rusta.
Prawie każdy edytor tekstu wykona zadanie! Jednak wiele edytorów tekstu i
zintegrowanych środowisk programistycznych (IDE) ma wbudowane wsparcie dla Rusta. Możesz
zawsze znaleźć dość aktualną listę wielu edytorów i IDE na [stronie
narzędzi][tools] na stronie Rusta.

### Praca offline z tą książką

W kilku przykładach użyjemy pakietów Rusta poza biblioteką standardową. Aby
przepracować te przykłady, będziesz potrzebować połączenia internetowego
lub pobrać te zależności z wyprzedzeniem. Aby pobrać
zależności z wyprzedzeniem, możesz uruchomić następujące komendy. (Wyjaśnimy
czym jest `cargo` i co robi każda z tych komend szczegółowo później.)

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.8.5 trpl@0.2.0
```

To zapisze w pamięci podręcznej pobrania dla tych pakietów, więc nie będziesz musiał
pobierać ich później. Po uruchomieniu tej komendy nie musisz zachowywać folderu
`get-dependencies`. Jeśli uruchomiłeś tę komendę, możesz użyć
flagi `--offline` ze wszystkimi komendami `cargo` w reszcie książki, aby użyć tych
zapisanych wersji zamiast próbować użyć sieci.

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools
