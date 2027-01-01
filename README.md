# minijinja (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/minijinja/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/minijinja/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/minijinja@v0.2.0`
> **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.188 ms | 0.407 ms | **Blood 2.17× faster** |
| WASM32 `Oz` gz | 182.1 KiB | 229.3 KiB | -21% |
| Native ELF / RSS | 758.1 KiB / 2468 KiB | 1256.4 KiB / 3364 KiB | -40% ELF |
| LLVM Tests | 44/44 passed (1.70s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood port of Rust's [`mitsuhiko/minijinja`](https://github.com/mitsuhiko/minijinja) Jinja2 template engine for **Blood `v0.0.26`**.

- **Zero capabilities (`caps: []`), zero `unsafe`, zero disk I/O in core** — deterministic and compatible with native targets and `wasm32-unknown-unknown`.
- **Idiomatic Blood effect modeling** — template resolution for `extends`, `include`, `import`, and `from ... import` is modeled through `service TemplateLoader` (defaulting to `TemplateLoader.Empty`) with an in-memory `layer MemLoader(store: MemStore)` backed by `std.SecureMap`.
- **Jinja2 / MiniJinja semantics** — full lexer, recursive-descent parser, AST evaluator, rich `Value` model with `std.json` interop, 40+ built-in filters, 30+ built-in tests, auto-escaping (`Html` / `Json` / `None`), 4 `UndefinedBehavior` modes, recursion and loop iteration caps, and LLM chat template support (`pycompat_methods`).

---

## Installation

Add `minijinja` as a path or Git dependency in your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "minijinja", source: .Git { url: "https://github.com/Blood-Libs/minijinja.git", tag: "v0.2.0" }, caps: [] }
    ]
}
```

Import items from the `minijinja` namespace (e.g., `minijinja.render_str`, `minijinja.Environment`, `minijinja.Value`, `minijinja.MemStore`, `minijinja.MemLoader`, `minijinja.TemplateLoader`).

---

## Quick Examples

### 1. Standalone rendering with JSON context

```blood
let ctx = minijinja.Value.from_json_str("{\"name\": \"Blood\", \"items\": [1, 2, 3]}")?
let out = minijinja.render_str("Hello {{ name|upper }}: {{ items|join(', ') }}", ctx)?
// -> "Hello BLOOD: 1, 2, 3"
```

### 2. Building context values directly & evaluating expressions

```blood
let b = minijinja.Value.map()
b.set_str("user", "<b>Ada</b>")
b.set_i64("count", 3)
let ctx = b.finish()

let tmpl = minijinja.parse("page.html", "<p>{{ user }} ({{ count }})</p>")?
let html = tmpl.render_standalone(ctx)?
// -> "<p>&lt;b&gt;Ada&lt;&#x2f;b&gt; (3)</p>"

let val = minijinja.eval_expr("count * 10 + 2", ctx)?
// -> Value.Int(32)
```

### 3. Template inheritance & includes via `service TemplateLoader` and `MemLoader`

```blood
let store = minijinja.MemStore.new()
store.add("base.html", "<title>{% block title %}App{% endblock %}</title>{% block body %}{% endblock %}")
store.add("child.html", "{% extends 'base.html' %}{% block title %}{{ super() }} - Home{% endblock %}{% block body %}<p>{{ msg }}</p>{% endblock %}")

let env = minijinja.Environment.new()
let ctx = minijinja.Value.from_json_str("{\"msg\": \"Hi & welcome\"}")?

provide { minijinja.MemLoader(store) } {
    let out = env.render("child.html", ctx)?
    // -> "<title>App - Home</title><p>Hi &amp; welcome</p>"
}
```

You can also register templates directly in an `Environment` (`env.add_template("base.html", ...)`) or provide a custom stateless `layer MyLoader: minijinja.TemplateLoader`.

### 4. LLM Chat Templates (ChatML / Llama-style)

```blood
let env = minijinja.Environment.new()
env.set_pycompat_methods(true)
let tpl = "{%- if tools %}[TOOLS:{{ tools|tojson }}]\n{% endif -%}{%- for m in messages -%}[{{ m.get('role', 'user')|upper }}]{{ m.content.strip() }}\n{% endfor -%}"
let ctx = minijinja.Value.from_json_str(
    "{\"tools\": [{\"name\": \"search\"}], \"messages\": [{\"role\": \"user\", \"content\": \"  hi  \"}]}"
)?
let prompt = provide { minijinja.TemplateLoader.Empty } { env.render_str(tpl, ctx)? }
// -> "[TOOLS:[{\"name\": \"search\"}]]\n[USER]hi\n"
```

---

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `package.blood` | Package manifest (`caps: []`, zero external deps) |
| `types.blood` | `Span`, `ErrorKind`, `Error`, `AutoEscape`, `UndefinedBehavior`, `SyntaxConfig`, `Config`, `service TemplateLoader`, `TemplateLoader.Empty`, `MemStore`, `layer MemLoader` |
| `value.blood` | `Value` (`Undefined`, `SilentUndefined`, `None`, `Bool`, `Int`, `Float`, `Str`, `SafeStr`, `Seq`, `Map`, `Namespace`, `Macro`), `MapBuilder`, Jinja2 truthiness/equality/ordering/display, `std.json.Value` interop |
| `escape.blood` | HTML escaping (`<`, `>`, `&`, `"`, `'`, `/`), JSON serialization (`tojson` & `AutoEscape.Json`), URL percent-encoding, extension-based `default_auto_escape` |
| `ast.blood` | Complete AST definitions (`TemplateAst`, `Stmt`, `Expr`, `AssignTarget`, `CallArg`, operators) |
| `lexer.blood` | Full Jinja2 lexer (`{{ }}`, `{% %}`, `{# #}`, whitespace trimming `-`/`+`, `trim_blocks`, `lstrip_blocks`, `keep_trailing_newline`, `{% raw %}`, string escapes incl. UTF-16 surrogates, dec/hex/oct/bin/float/sci numbers, dotted ints, custom delimiters) |
| `parser.blood` | Recursive-descent parser with nesting depth guard, full operator precedence, chained comparisons, slicing, splats (`*`/`**`), all Jinja2 statements, duplicate/reserved validations |
| `ops.blood` | Python/Jinja2 arithmetic (floor-div `//`, Python `%`, `**`), safety-preserving `+` and `~`, containment (`in`/`not in`), indexing, slicing, dotted path lookup, iterables |
| `tests_builtin.blood` | Built-in `is` / `is not` tests (30+ names & aliases) |
| `filters.blood` | Built-in `\|` filters (40+ filters & aliases, positional + keyword args, stable sorting, safety preservation) |
| `eval.blood` | AST evaluator: lexical scopes, multi-level `extends`/`block`/`super()`/`self.<block>()`, `include` + `ignore missing` + fallback list, `import`/`from import`, macros + defaults + closures + `call`/`caller`, `for` + `loop.*` + `recursive` + `break`/`continue`, `namespace`, `set` inline/block, `with`, `filter`, `autoescape`, `do`, `range`/`dict`/`debug`, optional `pycompat_methods`, recursion & iteration limits |
| `env.blood` | Public `Template`, `Environment`, and top-level `render_str`, `parse`, `eval_expr` |
| `*_tests.blood` | 38 test suites porting real MiniJinja cases, edge cases, and randomized `MemLoader` property tests |

---

## Parity Matrix vs Upstream `mitsuhiko/minijinja` (`3.1.0`, commit `f42734b6`)

| Area | Status | Details |
|---|---|---|
| **Lexer & Syntax** | Parity | `{{ }}`, `{% %}`, `{# #}`, `{%-`/`-%}`/`{{-`/`-}}`/`+`, `trim_blocks`, `lstrip_blocks`, `keep_trailing_newline`, `{% raw %}`, custom delimiters (`SyntaxConfig`), string escapes (`\n`, `\xNN`, `\uNNNN`, surrogates), dec/hex/oct/bin/float/sci numbers, dotted integer chains (`a.0.1`) |
| **Expressions & Operators** | Parity | Full precedence, `or`/`and`/`not`, chained comparisons (`1 < x < 5`), `in`/`not in`, `is`/`is not`, `+`, `-`, `*`, `/`, `//` (floor div), `%` (Python mod), `**`, `~` (string concat with safety propagation), ternary `a if cond else b` (with optional `else`), indexing, slicing (`[a:b:c]`), attributes, list/tuple/dict literals, `*args`/`**kwargs` splats |
| **Statements & Control Flow** | Parity | `if`/`elif`/`else`, `for` (unpacking, `if` guard, `else`, `recursive`, `break`, `continue`, `loop.{index,index0,revindex,revindex0,first,last,length,depth,depth0,previtem,nextitem,cycle,changed}`), `set` (inline, unpacking, namespace attr, block with filter chain), `with`, `filter`, `macro` (defaults, kwargs, closures, recursion), `call`/`caller`, `extends` (static & dynamic, multi-level), `block` (`required`, `super()`, `self.<block>()`), `include` (`ignore missing`, list fallback), `import` / `from ... import ... as ...`, `autoescape`, `do` |
| **Value Model & JSON** | Parity | `Undefined`, `SilentUndefined`, `None`, `Bool`, `Int`, `Float`, `Str`, `SafeStr`, `Seq`, `Map`, `Namespace`, `Macro`; Jinja2 truthiness, `Display` (`True`/`False`/`None`, `42.0`), `std.json.Value` conversion (`Value.from_json`, `Value.from_json_str`, `Value.to_json`) |
| **Built-in Filters (40+)** | Parity | `upper`, `lower`, `title`, `capitalize`, `trim`, `replace`, `split`, `lines`, `join`, `length`/`count`, `first`, `last`, `reverse`, `sort`, `unique`, `default`/`d`, `escape`/`e`, `safe`, `tojson`, `int`, `float`, `bool`, `string`, `abs`, `round`, `min`, `max`, `sum`, `batch`, `slice`, `list`, `items`, `dictsort`, `groupby`, `chain`, `zip`, `indent`, `select`, `reject`, `selectattr`, `rejectattr`, `map`, `attr`, `urlencode`, `pprint` |
| **Built-in Tests (30+)** | Parity | `defined`, `undefined`, `none`, `boolean`, `integer`, `float`, `number`, `string`, `sequence`, `mapping`, `iterable`, `even`, `odd`, `divisibleby`, `in`, `eq`/`equalto`/`==`, `ne`/`!=`, `lt`/`lessthan`/`<`, `le`/`<=`, `gt`/`greaterthan`/`>`, `ge`/`>=`, `startingwith`, `endingwith`, `lower`, `upper`, `true`, `false`, `escaped`/`safe`, `sameas`, `filter`, `test` |
| **Built-in Globals & PyCompat** | Parity | `range`, `dict`, `namespace`, `debug`; optional `pycompat_methods` (`.strip`, `.lstrip`, `.rstrip`, `.lower`, `.upper`, `.split`, `.startswith`, `.endswith`, `.replace`, `.title`, `.capitalize`, `.get`, `.keys`, `.values`, `.items`) for HuggingFace/LLM chat templates |
| **Auto-Escaping** | Parity | `AutoEscape.{None, Html, Json}`, extension detection (`.html`/`.htm`/`.xml`, `.json`/`.json5`/`.js`/`.yaml`/`.yml`, ignoring `.j2`/`.jinja`/`.jinja2`), `{% autoescape ... %}` block |
| **Undefined & Safety Limits** | Parity | `UndefinedBehavior.{Lenient, Chainable, SemiStrict, Strict}`; configurable `max_depth` (default `64`) and `max_loop_iterations` (default `1_000_000`); `std.SecureMap` with deterministic or caller-supplied `SipKey` |
| **Template Loading** | Blood-idiomatic | `service TemplateLoader` + `TemplateLoader.Empty` + `layer MemLoader(store: MemStore)` + `Environment.add_template` |

---

## Known Limitations & Design Notes

1. **No runtime registration of arbitrary capturing Blood closures as custom filters/tests/globals:** Blood `v0.0.26` intentionally prohibits storing capturing closures inside heap structs (`Environment`) and has no `dyn Trait`. Custom behaviors can be expressed through macros, `import`, or by extending the engine's filter/test dispatch enums.
2. **Not included in v1:**
   - `format` (`printf`-style `%s`/`%d`) filter and `filesizeformat` (from `minijinja-contrib`).
   - Line statements (`line_statement_prefix`) and line comments (`line_comment_prefix`).
   - Custom runtime `AutoEscape.Custom` callbacks and dynamic Rust `Object` trait hooks.
   - `i128` integers (Blood `Value.Int` uses `i64`; arithmetic checks overflow and fails with `ErrorKind.InvalidOperation`).
   - Bytecode VM compilation (this port evaluates the parsed AST directly, avoiding bytecode overhead while enforcing identical scoping and recursion limits).
3. **Blood `v0.0.26` BIR VM testing note for stateful `layer`s:**
   Blood's `v0.0.26` purity analyzer (`compiler/own/sig/evidence.blood`) classifies any `layer` capturing non-`Copy` heap state (such as `MemLoader(store: MemStore)`) as `TestTier.HostEffectful` so test verdicts are not cached across runs. Under `--engine vm`, tests exercising `provide { MemLoader(store) }` run directly on the BIR VM when declared with `(seed: u64, mut t: std.Tape)` (`vm_safe == true`, `process == false`). Stateless `TemplateLoader` layers and `Environment.add_template` with `TemplateLoader.Empty` run at **Tier 0 `Pure`** without requiring a tape.

---

## Verification

Run all three Blood quality gates (with cache directories outside the checkout):

```sh
blood check
blood test --engine vm
blood lint
```

---

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mitsuhiko/minijinja` 3.1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4073554972409097289`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse, compile, and render an HTML Jinja2 template (loops, conditionals, filters, macros, autoescaping) over 120 tabular records (45,007 B HTML output).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.188 ms/call | 0.407 ms/call | **Blood 2.17× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `3.422 ms` → **`0.188 ms`** | — | **18.20× faster** (25.21× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2468 KiB | 3364 KiB | -27% |
| **Native ELF binary** (stripped release) | 758.1 KiB | 1256.4 KiB | -40% |
| **Release build time** (cold) | 8.6s | 13.4s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.303 ms/call | 0.678 ms/call | **Blood 2.23× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 652.0 KiB / **230.9 KiB** | 938.3 KiB / 314.4 KiB | -27% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 453.2 KiB / **182.1 KiB** | 569.5 KiB / 229.3 KiB | -21% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=44 executed=44 passed=44 failed=0 skipped=0 refused=0` (1.70s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, zero-copy template/context borrowing, reusable loop/macro frames, and chunked `std.text.Builder` output delivered an **18.2× speedup** over `v0.1.0` (`3.422 ms` → `0.188 ms`), making zero-`unsafe` Blood **2.17× faster natively** and **2.23× faster in WASM32** than Rust `minijinja`, with 27% lower RSS and 40% smaller native ELF.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Ported from [`mitsuhiko/minijinja`](https://github.com/mitsuhiko/minijinja) by Armin Ronacher and contributors (commit `f42734b6e4458aa3bfc8c7b8a05ea4eb84f474db`).
- Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
