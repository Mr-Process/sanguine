<div align="center">

<img src="docs/banner.svg" alt="sanguine — Measure what a model can reach." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-eab308?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-eab308?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-eab308?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-eab308?style=flat-square)](https://novaterraventures.digital/sanguine/)

**Measure what a model can reach.**


Site: https://novaterraventures.digital/sanguine/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Evaluation arithmetic for LLM runs, in [Blood](https://github.com/anomalyco/blood): an unbiased pass@k estimator and a usage-log summariser. `sanguine` is the same math the `asi-pathways` experiment harness uses, ported to the standard library only.

![sanguine running in a terminal](docs/screenshot.png)

## What it does

- `pass_at_k(n, c, k)` — unbiased pass@k from `n` samples with `c` correct (Chen et al., 2021), in the multiplicative form so large binomials never overflow a `u64`.
- `k_values(samples)` — `1, 2, 4, ...` up to the sample count.
- `summarize_usage(text)` — aggregates a `usage.jsonl` file: calls, prompt and completion tokens, totals and latency.
- CLI: `sanguine passk <n> <c> <k>` and `sanguine usage <usage.jsonl>`.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_asi
```

## Usage

```sh
$ ./blood_asi passk 4 1 2
pass@2 (n=4, c=1) = 0.5

$ ./blood_asi passk 16 3 4
pass@4 (n=16, c=3) = 0.6071428571428572

$ ./blood_asi usage usage.jsonl
calls=12 prompt_tokens=8421 completion_tokens=3177 tokens=11598 mean_ms=412.5 max_ms=1903.0
```

The `usage` example is the format printed for that file; the `passk` lines are real output from the built binary.

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=4 executed=0 passed=4 failed=0 skipped=0 refused=0 cached=4

$ blood build
ok: built blood_asi.main -> blood_asi
```

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Estimator, usage aggregator, CLI and four tests |
| `package.blood` | Blood package manifest |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/sanguine/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

