# Kotoba

**Kotoba is a typed Lisp. Amu is its native compiler, written in Kotoba and compiled by itself.**
Together they are the core of a Lisp machine in development, with explicit
authority and bounded resources for people and AI agents.

```clojure
(ns hello (:export [main]))

(defn main [] :i64
  (+ 40 2))
```

On an Apple Silicon Mac, save that as `hello.kotoba` and run:

```sh
brew install kotoba-lang/kotoba/amu
amu run hello.kotoba
```

It prints `42`. For Linux x86_64, `curl` and checksums, see the
[Amu quick start](https://github.com/kotoba-lang/amu#readme). This is a preview
release. It is not signed, and no third party has qualified it yet.

## What is different

- **A program has to ask.** Writing text, reading a file or opening a connection
  is a request to the host, and a request that was not granted is refused. Code
  you did not write can do only what you allowed.
- **Mistakes stop before the program runs.** Types are checked, a comparison is
  not a number, and a missing value has its own type instead of `nil`.
- **Integer overflow has one answer.** It wraps around, on every target.
- **Amu writes the machine code itself.** It produces AArch64, x86-64 and
  WebAssembly without a C compiler, a JVM or Node.js.

## Where things are

| Repository | What it holds |
| --- | --- |
| [`kotoba-lang`](https://github.com/kotoba-lang/kotoba-lang) | The language: specification, documentation and the source of [kotoba-lang.org](https://kotoba-lang.org) |
| [`amu`](https://github.com/kotoba-lang/amu) | The native compiler |
| [`kotoba`](https://github.com/kotoba-lang/kotoba) | The `kotoba` command, the host implementation and the libraries |

New here? The [Amu course](https://kotoba-lang.org/docs/amu/) follows one small
program from source to native code.

## How fast is it?

The [current results](https://github.com/kotoba-lang/amu#performance-published-benchmarks-including-slower-cases)
list the cases where Amu is ahead of Clang and rustc and the cases where it is
behind, with raw data.

You may have seen another number. In October 2026, translated Kotoba ports ran in
0.80× the time of C across 19 Embench workloads on one Apple M4. That was a
research snapshot, with one sample per workload and audited algorithm
substitutions. It is not the compiler you can install today.
[Measurements, limits and reproduction](https://kotoba-lang.org/blog/embench-c-parity-20261015/).

## Why

We love Lisp: programs as data, a small expressive core, and the possibility of
understanding and reshaping a system from within. The name Kotoba evokes “the
Word” in John 1:1.

## Notes

An empty policy denies every host effect, including `:host/http`. Hosted billed
deploy of those grants is not live. The complete Lisp machine and the
independent-user release are still in development.

This organization also holds compiler, storage and database repositories. They
are implementation pieces, not extra Kotoba products.

Repositories named after another vendor or authority (`com-*`, dotted names such as `gov.sec.edgar`, and `cloud-*`) hold vendor-compatible API shapes, API clients and data snapshots. They are not Kotoba products. Their API shapes are catalogued as `api` entries in [itonami-registry](https://github.com/cloud-itonami/itonami-registry/blob/main/docs/adr/0005-api-entries.md), pinned per commit and marked shape-only, which grants nothing. The repositories themselves stay here.
