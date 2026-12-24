# Contributing to kotoba-lang

Thank you for looking. This page is for every repository in the
[kotoba-lang](https://github.com/kotoba-lang) organisation. A repository with its own
`CONTRIBUTING.md` has its own rules, and those come first.

## Start here

Try the language first. In the browser there is nothing to install:
<https://kotoba-lang.org/play/>. On an Apple Silicon Mac:

```sh
brew install kotoba-lang/kotoba/amu
```

For Linux, see the [quick start of Amu](https://github.com/kotoba-lang/amu#readme). Amu is the
compiler of the language.

Then choose where to help:

| You would like to | Go to |
| --- | --- |
| make a first small change | [good first issues](https://github.com/kotoba-lang/amu/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22) in `amu`, with [its guide](https://github.com/kotoba-lang/amu/blob/main/CONTRIBUTING.md) from an empty machine to a pull request |
| correct or translate the documentation or the website | [`kotoba-lang`](https://github.com/kotoba-lang/kotoba-lang) |
| work on the compiler | [`amu`](https://github.com/kotoba-lang/amu) |
| work on the libraries | [`kotoba`](https://github.com/kotoba-lang/kotoba) |
| ask a question or report a problem | an issue in the repository it is about |

You need only the repository that you change. There is no workspace to set up.

## Pull requests

1. Fork the repository and make a branch from its default branch.
2. Change one thing in each pull request.
3. If you change what a program does, add a test that fails before your change and passes after it.
4. Say what you ran and what came out, also when something failed. "Tests pass" does not tell a
   reviewer which tests.
5. Please do not force-push after a review has started.

For your first pull request, a maintainer has to allow the automatic checks to start.

## Reporting a problem

Open an issue in the repository it is about. Write the version or commit, what you ran, what you
expected and what happened.

For a security problem, do not open an issue. Follow [`SECURITY.md`](SECURITY.md).

## Licence

Most of the code is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). A few
repositories have a different licence; the `LICENSE` file in each repository decides.

Your contribution comes under the licence of the repository you send it to, and you confirm that
you have the right to send it. There is no separate agreement to sign.

## Code of conduct

The [code of conduct](CODE_OF_CONDUCT.md) (Contributor Covenant 2.1) applies to everyone here.
