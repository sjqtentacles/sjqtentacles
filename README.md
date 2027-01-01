# sjqtentacles

I build languages, engines and protocols from scratch, mostly in Rust and Standard ML. Writing code since the late 2000s.

## Projects

### [blight](https://github.com/sjqtentacles/blight)

A programming language with types strong enough to rule out whole classes of bugs. It compiles to native code or WebAssembly through LLVM. A small Rust kernel checks every program, and a second, independent checker can verify the result.

```scheme
;; Takes only non-empty vectors. Passing an empty one is a compile error.
(define-rec safe-head (Pi ((A (Type 0)) (n Nat) (v (Vec A (Succ n)))) (Maybe A))
  (lam (A n v) (match v
    [(vnil) nothing]
    [(vcons m x xs) (just x)])))
```

### [multiway](https://github.com/sjqtentacles/multiway)

A graph rewriting engine in Rust with zero dependencies. It explores every possible rewrite at once and merges identical states, so one 422-million-node search collapses to about 400,000 states and runs on a laptop. **[Try it in the browser](https://sjqtentacles.github.io/multiway/)**

<a href="https://sjqtentacles.github.io/multiway/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/sjqtentacles/multiway/raw/main/docs/multiway-dark.png">
    <img src="https://github.com/sjqtentacles/multiway/raw/main/docs/multiway-light.png" alt="The multiway viewer showing a graph of states branching and merging" width="100%">
  </picture>
</a>

### [sonance](https://github.com/sjqtentacles/sonance)

A modem that sends data through the air as sound, written in Rust. It measures the channel and adapts its speed, corrects errors with LDPC and fountain codes, and runs natively, in the browser, or from C.

### [slingshot-computing](https://github.com/sjqtentacles/slingshot-computing) and [orbital-memory](https://github.com/sjqtentacles/orbital-memory)

Computer parts built out of simulated gravity, in Python. One makes logic gates and an adder from bodies flying past each other. The other stores a bit by which of two points a body keeps circling.

## Standard ML

More than 380 libraries that build on each other instead of outside packages. Nearly all are pure Standard ML and tested on both MLton and Poly/ML.

- **[sml-tls](https://github.com/sjqtentacles/sml-tls)**: TLS 1.3 client and server, tested in live handshakes with OpenSSL
- **[sml-gpt](https://github.com/sjqtentacles/sml-gpt)**: GPT-2 inference that loads the real 124M weights
- **[sml-ui](https://github.com/sjqtentacles/sml-ui)**: a GUI toolkit that draws every pixel itself, with [sml-window](https://github.com/sjqtentacles/sml-window) to put it on screen
- **[sml-lsp](https://github.com/sjqtentacles/sml-lsp)**: a language server for Standard ML, alongside a [formatter](https://github.com/sjqtentacles/sml-fmt) and [linter](https://github.com/sjqtentacles/sml-lint)

| Area | Libraries |
|---|---|
| Developer tools | [fmt](https://github.com/sjqtentacles/sml-fmt) · [lint](https://github.com/sjqtentacles/sml-lint) · [lsp](https://github.com/sjqtentacles/sml-lsp) · [pkg](https://github.com/sjqtentacles/sml-pkg) · [elab](https://github.com/sjqtentacles/sml-elab) · [doc](https://github.com/sjqtentacles/sml-doc) · [test](https://github.com/sjqtentacles/sml-test) |
| Languages | [parsec](https://github.com/sjqtentacles/sml-parsec) · [lisp](https://github.com/sjqtentacles/sml-lisp) · [wasm](https://github.com/sjqtentacles/sml-wasm) · [lambda](https://github.com/sjqtentacles/sml-lambda) · [hm](https://github.com/sjqtentacles/sml-hm) · [datalog](https://github.com/sjqtentacles/sml-datalog) · [minikanren](https://github.com/sjqtentacles/sml-minikanren) |
| Networking | [tls](https://github.com/sjqtentacles/sml-tls) · [http](https://github.com/sjqtentacles/sml-http) · [http2](https://github.com/sjqtentacles/sml-http2) · [ws](https://github.com/sjqtentacles/sml-ws) · [mqtt](https://github.com/sjqtentacles/sml-mqtt) · [dns](https://github.com/sjqtentacles/sml-dns) · [router](https://github.com/sjqtentacles/sml-router) |
| Cryptography | [aead](https://github.com/sjqtentacles/sml-aead) · [ed25519](https://github.com/sjqtentacles/sml-ed25519) · [x25519](https://github.com/sjqtentacles/sml-x25519) · [secp256k1](https://github.com/sjqtentacles/sml-secp256k1) · [sha3](https://github.com/sjqtentacles/sml-sha3) · [rsa](https://github.com/sjqtentacles/sml-rsa) |
| Formats | [json](https://github.com/sjqtentacles/sml-json) · [yaml](https://github.com/sjqtentacles/sml-yaml) · [protobuf](https://github.com/sjqtentacles/sml-protobuf) · [sqlite](https://github.com/sjqtentacles/sml-sqlite) · [png](https://github.com/sjqtentacles/sml-png) · [zstd](https://github.com/sjqtentacles/sml-zstd) · [deflate](https://github.com/sjqtentacles/sml-deflate) |
| Storage | [sql](https://github.com/sjqtentacles/sml-sql) · [kv](https://github.com/sjqtentacles/sml-kv) · [btree](https://github.com/sjqtentacles/sml-btree) · [wal](https://github.com/sjqtentacles/sml-wal) · [mvcc](https://github.com/sjqtentacles/sml-mvcc) · [redis](https://github.com/sjqtentacles/sml-redis) |
| Data structures | [rope](https://github.com/sjqtentacles/sml-rope) · [hamt](https://github.com/sjqtentacles/sml-hamt) · [fingertree](https://github.com/sjqtentacles/sml-fingertree) · [crdt](https://github.com/sjqtentacles/sml-crdt) · [bloom](https://github.com/sjqtentacles/sml-bloom) · [lru](https://github.com/sjqtentacles/sml-lru) |
| Machine learning | [gpt](https://github.com/sjqtentacles/sml-gpt) · [transformer](https://github.com/sjqtentacles/sml-transformer) · [autodiff](https://github.com/sjqtentacles/sml-autodiff) · [nn](https://github.com/sjqtentacles/sml-nn) · [tensor](https://github.com/sjqtentacles/sml-tensor) |
| Graphics | [ui](https://github.com/sjqtentacles/sml-ui) · [window](https://github.com/sjqtentacles/sml-window) · [tui](https://github.com/sjqtentacles/sml-tui) · [raster](https://github.com/sjqtentacles/sml-raster) · [svg](https://github.com/sjqtentacles/sml-svg) · [plot](https://github.com/sjqtentacles/sml-plot) |
| Audio | [synth](https://github.com/sjqtentacles/sml-synth) · [sequencer](https://github.com/sjqtentacles/sml-sequencer) · [midi](https://github.com/sjqtentacles/sml-midi) · [wav](https://github.com/sjqtentacles/sml-wav) · [dsp](https://github.com/sjqtentacles/sml-dsp) |
| Games | [chess](https://github.com/sjqtentacles/sml-chess) · [go](https://github.com/sjqtentacles/sml-go) · [roguelike](https://github.com/sjqtentacles/sml-roguelike) · [physics](https://github.com/sjqtentacles/sml-physics) · [ecs](https://github.com/sjqtentacles/sml-ecs) |

**[See all of them](https://github.com/sjqtentacles/awesome-standard-ml)**

Older projects: [forge](https://github.com/sjqtentacles/forge) (coding agent), [raydial](https://github.com/sjqtentacles/raydial) and [raypals](https://github.com/sjqtentacles/raypals) (raylib libraries).

<sub>The cryptography is reference code. It hasn't been audited and isn't constant-time.</sub>
