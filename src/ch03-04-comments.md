## Komentarze

Wszyscy programiści dążą do tego, aby ich kod był łatwy do zrozumienia, ale czasami
dodatkowe wyjaśnienie jest uzasadnione. W tych przypadkach programiści zostawiają _komentarze_ w
swoim kodzie źródłowym, które kompilator zignoruje, ale które ludzie czytający
kod źródłowy mogą uznać za użyteczne.

Oto prosty komentarz:

```rust
// hello, world
```

W Rust idiomatyczny styl komentarza rozpoczyna komentarz dwoma ukośnikami, a
komentarz trwa do końca linii. Dla komentarzy, które rozciągają się poza
pojedynczą linię, musisz dołączyć `//` w każdej linii, tak jak to:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

Komentarze mogą również być umieszczone na końcu linii zawierających kod:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Ale częściej zobaczysz je używane w tym formacie, z komentarzem w
oddzielnej linii powyżej kodu, który adnotuje:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Rust ma również inny rodzaj komentarza, komentarze dokumentacyjne, które omówimy
w sekcji ["Publikowanie crate na Crates.io"][publishing]<!-- ignore -->
Rozdziału 14.

[publishing]: ch14-02-publishing-to-crates-io.html
