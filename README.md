# Quick Rust

*A quick guide for everything Rust when you’re too lazy to relearn it.*

Quick Rust started as notes to my future self. It became a 16-chapter reference for people who’ve already learned Rust and need a refresher on a particular topic.

**[Read the book](https://quickrust.site)** · [Browse the chapters on GitHub](src/SUMMARY.md)

## Jump to a topic

- **Borrowing and types** · [Ownership](src/02.ownership/ownership.md), [generics](src/07.generics/generics.md), [traits](src/08.traits/traits.md), [lifetimes](src/09.lifetimes/lifetimes.md)
- **Writing everyday Rust** · [Collections](src/05.collections/collections.md), [errors](src/06.errors/errors.md), [tests](src/10.tests/tests.md), [closures and iterators](src/11.closures/closures.md)
- **Under the hood** · [Pointers](src/12.pointers/pointers.md), [concurrency](src/13.concurrency/concurrency.md), [async](src/14.async/async.md)

## Read locally

Install [mdBook](https://github.com/rust-lang/mdBook) and serve it from the repository root:

```bash
cargo install mdbook --locked
mdbook serve --open
```

Run `mdbook build` to generate a static copy.

Written by [Ali Ghelichkhani](https://github.com/I-Do-CS). See the [preface](src/quickrust/quickrust.md) for the book’s scope and how I used LLMs during research and editing.
