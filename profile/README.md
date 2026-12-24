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

Nothing to install: **[run this program in your browser](https://kotoba-lang.org/play/#code=KG5zIGhlbGxvICg6ZXhwb3J0IFttYWluXSkpCgooZGVmbiBtYWluIFtdIDppNjQKICAoKyA0MCAyKSkK)**
([日本語](https://kotoba-lang.org/ja/play/)). The page loads the Amu compiler as
WebAssembly, and your code stays on your device.

## What is different

- **A program has to ask.** Writing text, reading a file or opening a connection
  is a request to the host, and a request that was not granted is refused. Code
  you did not write can do only what you allowed. [See a refusal](https://kotoba-lang.org/play/#code=OzsgUmVhZGluZyBhIGZpbGUgaXMgYSByZXF1ZXN0IHRvIHRoZSBob3N0Lgo7OyBUaGlzIHBhZ2UgbmV2ZXIgZ3JhbnRzIGl0LCBzbyB0aGUgcHJvZ3JhbSBpcyByZWZ1c2VkLgoobnMgYXNrICg6ZXhwb3J0IFttYWluXSkpCgooZGVmbiBtYWluIFtdIDppNjQKICAoc3RyaW5nLWxlbmd0aAogICAgKHR5cGVkLWNhcC1jYWxsIDpmcy9hcHAtZGF0YSA6c3RyaW5nIDpzdHJpbmcgIm5vdGVzLnR4dCIpKSkK)
- **Mistakes stop before the program runs.** Types are checked,
  [a comparison is not a number](https://kotoba-lang.org/play/#code=OzsgKDwgMSAyKSBpcyBhIDpib29sLCBub3QgYSBudW1iZXIsIHNvIHRoaXMgZG9lcyBub3QgY29tcGlsZS4KOzsgVHJ5IChpZiAoPCAxIDIpIDQxIDApIGluIGl0cyBwbGFjZS4KKG5zIG1pc3Rha2UgKDpleHBvcnQgW21haW5dKSkKCihkZWZuIG1haW4gW10gOmk2NAogICgrIDEgKDwgMSAyKSkpCg), and
  [a missing value](https://kotoba-lang.org/play/#code=OzsgaGFsZiByZXR1cm5zIGFuIG9wdGlvbiwgc28gbWFpbiBoYXMgdG8gc2F5IHdoYXQgYW4gb2RkIG51bWJlciBnaXZlcy4KOzsgVHJ5IDg1IGluIHBsYWNlIG9mIDg0LgoobnMgbWlzc2luZyAoOmV4cG9ydCBbbWFpbl0pKQoKKGRlZm4tIGhhbGYgW24gOmk2NF0gWzpvcHRpb24gOmk2NF0KICAoaWYgKD0gMCAocmVtIG4gMikpCiAgICAob3B0aW9uLXNvbWUtb2YgWzpvcHRpb24gOmk2NF0gKHF1b3QgbiAyKSkKICAgIChvcHRpb24tbm9uZS1vZiBbOm9wdGlvbiA6aTY0XSkpKQoKKGRlZm4gbWFpbiBbXSA6aTY0CiAgKGlmLXNvbWUgW2ggKGhhbGYgODQpXSBoIC0xKSkK) has its own type instead of `nil`.
- **Integer overflow has one answer.** It wraps around, on every target.
  [Run it](https://kotoba-lang.org/play/#code=OzsgVGhlIGxhcmdlc3QgOmk2NCBwbHVzIG9uZSBpcyB0aGUgc21hbGxlc3QgOmk2NCwgb24gZXZlcnkgdGFyZ2V0LgoobnMgb3ZlcmZsb3cgKDpleHBvcnQgW21haW5dKSkKCihkZWZuIG1haW4gW10gOmk2NAogICgrIDkyMjMzNzIwMzY4NTQ3NzU4MDcgMSkpCg)
- **Work can have a limit.** Give a program a fixed amount of fuel, and a loop
  that never ends is stopped. [Run it](https://kotoba-lang.org/play/#code=OzsgVGhpcyBsb29wIG5ldmVyIGVuZHMuIFRoZSBwcm9ncmFtIHN0b3BzIHdoZW4gaXRzIGZ1ZWwgaXMgdXNlZCB1cC4KKG5zIGZvcmV2ZXIgKDpleHBvcnQgW21haW5dKSkKCihkZWZuIG1haW4gW10gOmk2NAogIChsb29wIFtuIDBdCiAgICAocmVjdXIgKCsgbiAxKSkpKQo)
- **Amu writes the machine code itself.** It produces AArch64, x86-64 and
  WebAssembly without a C compiler, a JVM or Node.js.

## Where things are

| Repository | What it holds |
| --- | --- |
| [`kotoba-lang`](https://github.com/kotoba-lang/kotoba-lang) | The language: specification, documentation and the source of [kotoba-lang.org](https://kotoba-lang.org) |
| [`amu`](https://github.com/kotoba-lang/amu) | The native compiler |
| [`kotoba`](https://github.com/kotoba-lang/kotoba) | The `kotoba` command, the host implementation and the libraries |

New here? **[Take the tour](https://kotoba-lang.org/tour/)**
([日本語](https://kotoba-lang.org/ja/tour/)): 19 short lessons that you change and run in
the browser. After that, the [Amu course](https://kotoba-lang.org/docs/amu/) follows one
small program from source to native code.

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
