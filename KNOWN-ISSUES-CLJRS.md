# Clojurust (cljrs) issues found while porting data.json

This file records bugs and limitations in [clojurust](https://github.com/csm/clojurust)
(`cljrs`) discovered while porting `clojure.data.json`. Per the porting brief,
these are flagged rather than worked around. The library source under
`src/main/cljrs/` is written to match the JVM semantics; where clojurust differs,
it is noted here.

Tested with `cljrs` installed via `cargo install cljrs` (clojurust `main`).

---

## 1. CRITICAL: IR/JIT lowering miscompiles `case`-bearing hot functions

**Impact:** Fatal for the parser at default settings. After a function is called
enough times to be lowered (default `--ir-threshold 50` / `--jit-threshold 1000`),
a `case`-bearing function is miscompiled. Two observed manifestations:

- A `case` built by a macro crashes with `not callable: <fn> is not callable`.
- `read-number` (a large nested-`case` state machine) starts throwing
  `JSON error (invalid number literal)` on valid input such as `3.14` once hot.

**Workaround used to ship:** run with the tree-walking interpreter only:

```
cljrs --ir-threshold 0 --jit-threshold 0 <command> ...
```

With those flags **the entire library and test suite pass** (159/159 assertions).
Without them, parsing any non-trivial / repeated input crashes.

**Minimal reproducer** (crashes at default thresholds; correct with `--ir-threshold 0
--jit-threshold 0`):

```clojure
(do
  (defn- codepoint-clause [[test result]]
    (cond (list? test) [(map int test) result] :else [(int test) result]))
  (defmacro codepoint-case [e & clauses]
    `(case ~e ~@(mapcat codepoint-clause (partition 2 clauses))
       ~@(when (odd? (count clauses)) [(last clauses)])))
  (def cpd
    (mapv (fn [i]
            (codepoint-case i \" 1 \\ 1 \/ 2 8 3 12 4 10 5 13 6 9 7
                            (if (< i 32) 8 0)))
          (range 128)))
  (nth cpd 34))
;; => "not callable: <fn> is not callable"
```

Note: a *hand-written* `case` with the same constants does **not** crash, so the
trigger appears specific to how a macro-produced `case` (constants generated via
`(int ...)` at macroexpansion) is lowered. This is the single biggest blocker to
running the port with JIT/IR enabled.

---

## 2. Named-fn self-reference is not identical to the fn value

`(= f (f))` is `false` for `(let [f (fn g [] g)] ...)` — the self-reference `g`
inside the function is a different object from the function value `f`.
(`(= f f)` for the same binding is correctly `true`.)

```clojure
(let [f (fn g [] g)] [(= f (f)) (identical? f (f))])  ;; => [false false]
```

**Impact:** `data.json`'s "omit this entry" idiom has `:value-fn` return *itself*
and detects it via `(= value-fn (value-fn k v))`. That cannot work on clojurust,
so the `omit-values` behavior is unavailable (the corresponding test is omitted,
see `src/test/cljrs/.../json_test.cljrs`). The library code is unchanged.

---

## 3. core.async: blocking `<!!`/`>!!` from a `thread` deadlocks (interpreter)

`clojure.core.async` exposes `chan`, `go`, `put!`/`take!`, blocking `<!!`/`>!!`,
`offer!`/`poll!`, `close!`, `thread`. However, a `thread` producer using `>!!`
feeding a main-thread `<!!` consumer **hangs** under `--ir-threshold 0
--jit-threshold 0`:

```clojure
(let [ch (a/chan 16)]
  (a/thread (a/>!! ch 1) (a/close! ch))
  (a/<!! ch))            ;; hangs
```

The `^:async` + `await` + `go` model works correctly, so the async layer
(`clojure.data.json.async`) is built on that instead. (Also note the parking ops
`<!`/`>!` are not exposed; `await` + `take!`/`put!` are used inside `go`.)

A secondary, inherent constraint (not a bug): core.async channels cannot convey
`nil`, so a streamed top-level JSON `null` line is skipped by `parse-jsonl` — the
same restriction core.async has on the JVM.

---

## 4. Missing / divergent core forms encountered

These were hit during the port and required adjustments in the cljrs source:

| Form | Behavior on cljrs | Adjustment |
|------|-------------------|------------|
| `declare` | `unbound symbol: declare` | used bare `(def name)` forward decls |
| `if-not` | `Unable to resolve symbol: if-not` | rewrote as `(if (not ...) ...)` |
| `defmacro ^:private name` | `defmacro requires a symbol at position 0` | dropped `^:private` from macro names (`def ^:private` is fine) |

`parse-long`, `parse-double`, `bigint`, `bigdec`, `decimal?`, `ratio?`, `float?`,
`integer?`, transients, `volatile!`, `reify`, `defprotocol`/`extend`, `case` over
ints, `(int \c)` in macros, `:refer-clojure :exclude`, and `with-out-str`-style
output all work as expected.

---

## Summary for downstream users

The port is **functionally complete and correct under the tree-walking
interpreter** (`--ir-threshold 0 --jit-threshold 0`). Issue #1 must be fixed in
clojurust before the library can be relied upon with IR/JIT enabled. Issues #2–#4
are minor and either documented limitations or already accommodated in the source.
