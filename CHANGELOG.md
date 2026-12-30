# Changelog

All notable changes to `minijinja` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Major evaluator, rendering, filter, and lexer/parser optimization pass preserving 100% public API compatibility, `caps: []`, and `0 unsafe`:

- **Zero-copy template, environment, and root context evaluation (`env.blood`, `eval.blood`):**
  - `Environment.render` now borrows registered `TemplateAst` via `get_view_str` instead of deep-cloning the AST and `env.templates` `SecureMap` on every render.
  - The root `ctx: Value` is borrowed read-only across evaluation instead of deep-cloning all root entries into the initial scope frame.
- **Zero-copy `{% for %}` loops & reusable scope frames (`eval.blood`):**
  - Added `LoopItems.RootSeq` / `LoopItems.Owned` and `ScopeVal.{RootSeqElem, LoopOwnedElem}` so iterating over root or dynamic sequences never clones the iterable, `LoopFrame.items`, or per-iteration loop variables (`item`).
  - Reuses a single scope frame across all loop iterations (`truncate(1)` + in-place index update) backed by a small frame pool (`EvalState.free_frames`), and skips cloning loop AST fields (`body`, `else_body`, `target`, `filter_expr`) for non-recursive loops.
- **Zero-clone macro calls & direct-to-builder output (`eval.blood`):**
  - Lexical macro closures capture only local scopes (excluding the immutable root `ctx`), store a self-binding once at definition time, and are read in place via `EvalState.active_macro` without cloning `MacroDef` or its closure on each invocation.
  - Replaced `scopes`/`loops` take-and-reallocate isolation with `scope_base`/`loop_base` stack watermarks.
  - Non-reentrant macros move `body` via `std.mem.take` + `defer` restore (zero AST clone per call), bypass `EvalArgs` allocation for positional-only calls (`call_macro_raw_into`), and stream directly into the active output `std.text.Builder` when invoked from `{{ macro(...) }}`.
- **Zero-copy expression fast paths (`eval.blood`, `ops.blood`, `value.blood`):**
  - Added `resolve_fast_view` to borrow `Const`, existing `Var`, and `Var.attr` (on `Map` and `Namespace`) without cloning containers for `GetAttr`, `Compare`, `Binary`, `If` (`eval_cond_fast`), `|length`, `|replace`, `|upper`, `|lower`, and `EmitExpr`.
  - Ordered `.Int` / `.Str` fast paths first in `val_eq`, `val_cmp`, `op_add`, `op_sub`, `op_mul`, `op_floor_div`, and `op_rem`; avoided `path.split(".")` and root cloning in single-segment `val_get_path`.
  - Pre-reserved `MapBuilder` capacity on first `.set()` without allocating for empty builders.
- **Single-pass `std.text.Builder` output & chunked HTML escaping (`escape.blood`, `value.blood`, `eval.blood`):**
  - Switched template rendering to a pre-sized `std.text.Builder` (`estimate_output_capacity` + zero-copy `.finish()`).
  - Replaced two-pass allocating `out.push(html_escape(s))` with single-pass chunked `push_html_escaped_builder` using a single-range ASCII guard `(b - 34u8) <= 28u8` and slice copies (`s[start..i]`).
  - Added direct-to-builder ASCII fast paths `push_str_upper_builder` / `push_str_lower_builder` with integrated HTML escaping and chunked copy for already-cased strings; also chunked `url_encode_str` and `push_repr_str`.
- **Hot filter & test ASCII fast paths (`filters.blood`, `tests_builtin.blood`):**
  - Changed `wrap_safety` to take `move s: str` (eliminating double clones) and added `std.text.is_ascii` fast paths using `std.text.ascii_upper_str`, `std.text.ascii_lower_str`, `std.text.replace_ascii_byte`, `s.replace`, zero-clone `|join` on `.Seq`, and ASCII `Value.len` / `is lower` / `is upper`.
- **Single-pass lexer & zero-clone parser (`lexer.blood`, `parser.blood`):**
  - Replaced 3× repeated full-buffer delimiter scans (`O(N^2)` when comments are absent) with a single linear scan in `find_next_start_marker` (with a fast path for standard `{{` / `{%` / `{#` delimiters).
  - Removed full source/syntax/filename cloning in `tokenize`, added `Vec.with_capacity` pre-sizing, `lex_advance_ascii`, single-pass `lex_skip_ws`, and zero-allocation decimal integer lexing.
  - Replaced token `.text.clone()` in `parser.blood` with `std.mem.take` when building AST nodes.

### Infrastructure & Tests

- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, `blood test --engine vm`, `blood test --engine native`, `blood lint`, and purity checks (`caps: []`, `0 unsafe`).
- Added `perf_fastpath_tests.blood` covering chunked HTML escaping with all special characters + multi-byte UTF-8, deep/nested loops with `loop.*` + `namespace` + scope isolation, macros inside loops (non-reentrant, recursive, closure, `caller`), hot filter fast paths, and heap-allocation budget regression checks.

## [0.1.0] - 2026-12-29

- Initial pure-Blood (`caps: []`, `0 unsafe`) port of `mitsuhiko/minijinja` 3.1.0 for Blood `v0.0.26`: full lexer, recursive-descent parser, AST evaluator, `Value` + `std.json` interop, 40+ built-in filters, 30+ built-in tests, auto-escaping (`Html`/`Json`/`None`), `UndefinedBehavior` modes, `service TemplateLoader` + `MemLoader`, and 38 test suites.
