# data.json on Clojurust (cljrs)

A port of `clojure.data.json` to [clojurust](https://github.com/csm/clojurust)
(`cljrs`), a Rust-hosted Clojure dialect. The original JVM library is untouched;
the clojurust port lives alongside it under separate source paths.

## Install

```
cargo install cljrs
```

> **Important:** until clojurust's IR/JIT lowering bug is fixed, run everything
> with the tree-walking interpreter: add `--ir-threshold 0 --jit-threshold 0`.
> See [KNOWN-ISSUES-CLJRS.md](KNOWN-ISSUES-CLJRS.md) for details.

## Layout

| Path | Contents |
|------|----------|
| `src/main/cljrs/clojure/data/json.cljrs` | Synchronous core: `read`/`read-str`/`write`/`write-str`, reader & output protocols, predicate-based writer dispatch |
| `src/main/cljrs/clojure/data/json/async.cljrs` | Channel-first streaming API (incl. streaming JSON Lines) |
| `src/test/cljrs/clojure/data/json_test.cljrs` | Ported test suite (`clojure.test`) |
| `examples/cljrs/jsonl_demo.cljrs` | Runnable end-to-end demo |
| `src/main/clojure/clojure/data/json.clj` | Original JVM implementation (unchanged) |

## Synchronous core — `clojure.data.json`

Same surface as the JVM library for the core functions:

```clojure
(require '[clojure.data.json :as json])

(json/read-str "{\"a\":[1,2,3]}" :key-fn keyword)   ;=> {:a [1 2 3]}
(json/write-str {:a 1 :b 2})                          ;=> "{\"a\":1,\"b\":2}"
(json/write-str {:a [1 2]} :indent true)
(json/read (json/string-reader "[1,2,3]"))           ;=> [1 2 3]
```

Supported read options: `:eof-error?`, `:eof-value`, `:bigdec`, `:key-fn`,
`:value-fn`, `:extra-data-fn` (`on-extra-throw`, `on-extra-throw-remaining`).
Supported write options: `:escape-unicode`, `:escape-js-separators`,
`:escape-slash`, `:key-fn`, `:value-fn`, `:default-write-fn`, `:indent`.

### What changed vs. the JVM library

clojurust has no `java.io`, no `StringBuilder`, no `clojure.pprint`, and none of
the JVM date/UUID/`BigInteger`/boxed-number classes. Accordingly:

- **Input** is the `JSONReader` protocol (`-read-char`/`-unread-char`/`-remaining`),
  with an in-memory `string-reader`. A channel-backed reader is in the async ns.
- **Output** is the `JSONAppender` protocol over an in-memory accumulator.
- **Writer dispatch** is a predicate `cond` (clojurust has no `:default` protocol
  impl), covering nil, boolean, string, keyword/symbol, long/bigint, double,
  ratio, bigdec, map, set, and sequential/seq.
- **Dropped** (flagged): UUID/Instant/Date/sql.Date/BigInteger/boxed-number
  writers, the `:date-formatter`/`:sql-date-converter` options, and Java-array
  writing.
- **`pprint`** is a simplified `:indent`-based printer (no `clojure.pprint`).
- **Errors** are thrown via `ex-info` (catchable as `Exception`).

## Channel-first API — `clojure.data.json.async`

clojurust's IO is async/channel-based, so the port adds a streaming layer built on
`clojure.core.async` (using the `^:async` + `await` + `go` model) and designed to
compose with `clojure.rust.io.async` (`char-chan`/`line-chan`/`slurp`) and
`clojure.rust.charset`.

| Function | Description |
|----------|-------------|
| `string->char-chan` | string → channel of chars (in-memory `char-chan`) |
| `string->line-chan` | string → channel of lines |
| `read-chan` | parse one JSON value from a char channel → result channel |
| `parse-jsonl` | **streaming JSON Lines**: line channel → channel of parsed values |
| `write-jsonl` | seq of values → channel of newline-delimited JSON |
| `drain-to-string` | char/string channel → assembled string |

`parse-jsonl` reuses the synchronous `read-str` per line, so each line is parsed
by the fully-tested core engine. A malformed line yields
`{:json/error <msg> :json/line <line>}` instead of throwing across the async
boundary. (A top-level `null` line is skipped — core.async cannot convey `nil`.)

```clojure
(require '[clojure.data.json.async :as jsona]
         '[clojure.core.async :as a :refer [take!]])

;; inside an ^:async fn / go block:
(await (take! (jsona/parse-jsonl (jsona/string->line-chan jsonl-text) :key-fn keyword)))
```

For files, feed `clojure.rust.io.async/line-chan` into `parse-jsonl` for fully
streaming, backpressured JSONL parsing.

## Run & test

```sh
# Test suite (159 assertions)
cljrs --ir-threshold 0 --jit-threshold 0 test \
  --src-path src/main/cljrs --src-path src/test/cljrs \
  clojure.data.json-test

# Streaming demo
cljrs --ir-threshold 0 --jit-threshold 0 run \
  --src-path src/main/cljrs examples/cljrs/jsonl_demo.cljrs

# Quick eval (note: eval has no --src-path; use run with a small file)
```

All 159 assertions pass under the interpreter. See
[KNOWN-ISSUES-CLJRS.md](KNOWN-ISSUES-CLJRS.md) for the clojurust bugs that gate
JIT/IR execution and the `:value-fn`-omit limitation.
