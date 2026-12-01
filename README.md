# sjqtentacles 🐙

Programming languages, machine-checked mathematics, and a very large pile of Standard ML.

**380+** Standard ML libraries · **12** Lean 4 proof developments · **2** research preprints

## Research

<img src="assets/pulley-8-to-1.svg" align="right" width="150" alt="Three pulleys lifting a load of 8 with a pull of 1">

Original results, each with a paper and a proof checked by Lean 4.

**No rig of *n* pulleys lifts more than 2<sup>*n*</sup>.**
Which mechanical advantages can *n* ideal pulleys produce? An exhaustive enumeration finds 1, 3, 10, 32, 115, 424 distinct ratios for *n* = 0 to 5, and a Lean proof bounds every rig, for every *n*, by 2<sup>*n*</sup>. The rig on the right reaches 8 with three pulleys.
[paper](https://github.com/sjqtentacles/lean-pulley-numbers/blob/main/paper/pulley-numbers.pdf) · [code](https://github.com/sjqtentacles/lean-pulley-numbers) · [doi:10.5281/zenodo.24719722](https://doi.org/10.5281/zenodo.24719722)

**Arrhenius's sixth impossibility theorem is false as stated.**
A machine-checked counterexample from population ethics: a reflexive, transitive and complete population axiology that satisfies all five of the theorem's conditions.
[paper](https://github.com/sjqtentacles/lean-population-ethics/blob/main/paper/sixth-theorem.pdf) · [code](https://github.com/sjqtentacles/lean-population-ethics) · [doi:10.5281/zenodo.24549569](https://doi.org/10.5281/zenodo.24549569)

<br clear="right">

## Projects

| Project | What it is |
|---|---|
| [blight](https://github.com/sjqtentacles/blight) | A self-hosting, dependently-typed language with a tiny trusted kernel (cubical and quantitative types, effects). Rust. |
| [forge](https://github.com/sjqtentacles/forge) | An autonomous coding agent on a multi-agent LangGraph orchestrator, built around outcome-honesty invariants and baseline-aware merge gates. Python. |
| [multiway](https://github.com/sjqtentacles/multiway) | A multiway hypergraph rewriting engine with e-graph-style state sharing. Zero dependencies, deterministic to the byte. Rust. |
| [sonance](https://github.com/sjqtentacles/sonance) | An adaptive acoustic modem, data over sound: OFDM, LDPC, fountain codes. Rust. |
| [sml-gpt](https://github.com/sjqtentacles/sml-gpt) | GPT-2 inference in pure Standard ML, byte-identical on two compilers. |
| [orbital-memory](https://github.com/sjqtentacles/orbital-memory) and [slingshot-computing](https://github.com/sjqtentacles/slingshot-computing) | Computing with gravity: a memory cell stored in which Lagrange island a body librates in, and logic gates made of Newtonian point masses. Python. |
| [raydial](https://github.com/sjqtentacles/raydial) and [raypals](https://github.com/sjqtentacles/raypals) | raylib libraries for dialogue boxes and sprites. C. |
| [chinalang](https://github.com/sjqtentacles/chinalang) | An esoteric language with Chinese keywords and Lisp-style macros. Tree-walking interpreter in Go. |
| [lean-*](https://github.com/sjqtentacles?tab=repositories&q=lean-) | Ten verified libraries in Lean 4: red-black trees, ROBDDs, union-find, Fenwick trees, DFA/NFA, DPLL, a Pratt parser, STLC type soundness, and more. |

## The sml-* libraries

More than 380 pure Standard ML libraries. They have no external dependencies, run on both MLton and Poly/ML, and are tested against the relevant RFC and spec vectors. Many are byte-identical across the two compilers.

| Area | A few of them |
|---|---|
| Languages and tooling | A Standard ML toolchain written in Standard ML: `sml-mlast`, `sml-elab`, `sml-lsp`, `sml-lint`, `sml-fmt`, `sml-pkg`, plus `sml-parsec` |
| Logic and proofs | `sml-sat`, `sml-smt`, `sml-bdd`, `sml-hm` |
| Machine learning | GPT-2 from scratch: `sml-gpt`, `sml-transformer`, `sml-bytebpe`, `sml-safetensors`, `sml-nn`, `sml-autodiff` |
| Cryptography and Bitcoin | `sml-secp256k1`, `sml-ed25519`, `sml-aes`, `sml-aead`, `sml-rsa`, `sml-merkle` |
| Web and networking | `sml-http`, `sml-router`, `sml-jwt`, `sml-ws`, `sml-tls` |
| Encoding and serialization | `sml-json`, `sml-cbor`, `sml-asn1`, plus codecs and compression |
| Math and science | `sml-matrix`, `sml-rational`, `sml-tensor`, `sml-pde`, `sml-kalman` |
| Data structures | `sml-graph`, `sml-rope`, `sml-crdt` |
| Graphics and UI | A self-drawn immediate-mode GUI (`sml-ui`) that opens a real desktop window (`sml-window`) |

Plus games, databases, information retrieval, audio, and more. [awesome-standard-ml](https://github.com/sjqtentacles/awesome-standard-ml) indexes the whole collection.

## Also

Mostly functional languages (Standard ML, OCaml, Haskell, Clojure, Scala, Racket, Lisp, Elixir, F#), but also Rust, C, Python, Go, and TypeScript. Games with raylib, phaser, love2d and a few hand-rolled engines. Interlinear Latin, Greek, and Old English, and longform writing in TeX.
