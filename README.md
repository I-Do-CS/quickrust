# Quick Rust

**A quick guide for everything Rust when you're too lazy to relearn it.**

[![Read Quick Rust](https://img.shields.io/badge/Read-quickrust.site-dea584?style=for-the-badge)](https://quickrust.site)

`Rust` · `Computer science` · `Technical writing` · `mdBook`

Quick Rust is a freely available technical reference by Ali Ghelichkhani. It began as personal learning notes and grew into a structured refresher for developers who already know Rust and want to revisit a topic without rereading an entire textbook.

It is a companion to [The Rust Programming Language](https://doc.rust-lang.org/book/). Each chapter introduces relevant computer science background before examining how Rust implements the concepts.

## Topics

| Area | Chapters |
| --- | --- |
| Foundations | [Common concepts](src/01.concepts/concepts.md), [ownership and borrowing](src/02.ownership/ownership.md), [structs](src/03.structs/structs.md), [enums](src/04.enums/enums.md) |
| Data and abstractions | [Collections](src/05.collections/collections.md), [error handling](src/06.errors/errors.md), [generics](src/07.generics/generics.md), [traits](src/08.traits/traits.md), [lifetimes](src/09.lifetimes/lifetimes.md) |
| Practical Rust | [Tests](src/10.tests/tests.md), [closures and iterators](src/11.closures/closures.md), [pointers](src/12.pointers/pointers.md) |
| Advanced topics | [Concurrency](src/13.concurrency/concurrency.md), [async](src/14.async/async.md), [patterns revisited](src/15.patterns/patterns.md), [miscellaneous](src/16.misc/misc.md) |

See the [complete table of contents](src/SUMMARY.md).

## Read or build locally

Read the published book at **[quickrust.site](https://quickrust.site)**. To preview the Markdown source locally, install Rust and mdBook:

```bash
cargo install mdbook --locked
git clone https://github.com/I-Do-CS/quickrust.git
cd quickrust
mdbook serve --open
```

Use `mdbook build` to generate a static copy. [book.toml](book.toml) contains the configuration.

## Editorial note

As described in the [author's introduction](src/quickrust/quickrust.md), LLMs were used extensively for research, fact-checking and editing. Corrections and constructive feedback are welcome.

Written by [Ali Ghelichkhani](https://github.com/I-Do-CS).
