# regexp

`ecosystem::regexp::syntax` parses a bounded regular expression language, exposes its syntax tree, simplifies structural wrappers, and compiles it to an inspectable Thompson NFA. `ecosystem::regexp` searches UTF-8 text with that NFA, captures groups, replaces matches, and splits text. Neither package uses the host Go regexp engine or Logos token selection rules.

```toml
[dependencies]
"ecosystem::regexp" = true
```

GoML dependencies are unversioned: `true` tracks each package repository’s default branch.

```goml
package main;

use ecosystem::regexp::syntax;
use std::testing;

fn main() -> () {
    let parsed = testing::expect_ok(syntax::parse("^(go|goml)[0-9]+$"), "parse");
    println(parsed.capture_count.to_string());
    let program = testing::expect_ok(syntax::compile("^(go|goml)[0-9]+$"), "compile");
    println(program.state_count().to_string());
}
```

`parse` and `parse_with` return `Parsed { expression, capture_count }`. `simplify` flattens nested concatenations and alternations, removes empty concatenation members, and reduces exact zero and one repetitions. It preserves capture numbers and assertions. `compile` and `compile_with` parse, simplify, then return `Program { states, start, capture_count }`; states and class terms use immutable vectors. `State` distinguishes ordered epsilon splits, character consumption, assertions, capture start/end tags, and acceptance. Split order preserves the pattern's alternative order and greedy repetition branch first.

## Matching

```goml
package main;

use ecosystem::regexp;
use std::testing;

fn main() -> () {
    let regex = testing::expect_ok(regexp::Regex::compile("(go|goml)[0-9]+"), "compile");
    let found = testing::expect_some(
        testing::expect_ok(regex.find("try goml42"), "find"),
        "match",
    );
    println(found.text("try goml42"));
    println(testing::expect_ok(regex.replace_all("go1 goml42", "[$1]"), "replace"));
}
```

`Regex::compile` and `compile_with` return syntax diagnostics. `find`,
`find_from_with`, and `find_all` return matches. `replace_all` expands `$0` for
the entire match, `$1` through `$9`, `${n}` for larger capture numbers, and `$$`
for a literal dollar sign. An unmatched optional capture expands to empty text.
Invalid references and template syntax return `InvalidReplacement`.

`replace_all_literal` and `replace_all_literal_with` insert replacement text exactly,
so `$1`, `${n}`, `$$` and backslashes have no template meaning. They use the same
match selection, empty-match policy, shared work/match limits and bounded output
as template replacement. The literal replacement itself obeys `max_input_bytes`;
it is not expanded or escaped before this check.

`replace_all_fn(input, callback)` computes literal replacement text from each
`Match`; capture extraction still takes the original input. The fallible
`try_replace_all_fn` accepts `(Match) -> Result[string, E]` and returns
`ReplaceError[E]`, distinguishing `Runtime(RuntimeError)` from `Callback(E)`.
Both have `*_with` variants taking `Limits` as the last argument. Callbacks run
synchronously once per visited match, in input order; panics propagate unchanged.
Matching is lazy and shares one work/match budget. A callback or output failure
stops immediately; earlier callback side effects are not rolled back, and no
partial output is returned. An oversized unmatched prefix fails before invoking
that match's callback. Returned text is charged to `max_output_bytes` including
UTF-8 bytes; `max_input_bytes` bounds the searched input, not computed text.
Callback work and allocation are caller-controlled. Empty matches use the same
Unicode advancement and adjacent-empty suppression as `find_iter`.

`split` returns the segments between nonoverlapping matches.
`split_iter` and `split_iter_with` return a lazy `Split` iterator yielding
`Result[string, RuntimeError]` without retaining every delimiter capture or output
segment. It uses the same empty-delimiter edge policy as `split`, including one
empty segment for empty input. Match/work limits apply to the whole cursor;
`max_output_bytes` bounds the sum of yielded segment bytes. Each error is yielded
once and permanently ends iteration. Earlier segments may already have been
observed. An output error can precede a matching error in an unvisited suffix;
the eager `split` keeps its existing error ordering. Iterators and returned
substrings retain input storage. Copies share state and need serialized access;
new iterators can share one compiled regex independently. Every operation has a `*_with` variant that accepts `regexp::Limits`.

Search selects the earliest start and then the longest end at that start. Equal-span capture histories keep the first ordered NFA path. This is explicit leftmost-longest behavior, not Go's default leftmost-first submatch policy. `Match.span` and every capture span use half-open UTF-8 byte offsets. Capture zero is the whole match; an unmatched group is `None`. `Match::text` and `capture` take the original input string for extraction. `find_from_with` rejects offsets inside a UTF-8 scalar.

`find_iter(input)` and `find_iter_with(input, limits)` return a lazy `Matches`
iterator of `Result[Match, RuntimeError]`. Construction validates limits and input;
matching starts on `next()`. All advances share one work budget and match limit,
with the same ordering and empty-match suppression as `find_all`. Exhaustion or
a runtime error permanently ends the iterator; an error is yielded exactly once.
Consumers may observe earlier matches before a later error, and must check every
result. Stopping early avoids searching the remaining input and retaining a
vector of capture histories. The iterator retains the input string and current
cursor, but no previously yielded matches. Assignment shares its mutable cursor
and budget; construct another iterator for independent traversal. Serialize use
of aliases; separate iterators can share the immutable compiled regex.

The NFA keeps at most one thread per state at each input position and remembers capture tags. Epsilon cycles are visited once per position. `find_all` uses nonoverlapping matches. An empty match advances by one full Unicode scalar; an empty match immediately adjacent to the end of a preceding nonempty match is omitted. Replacement includes valid empty matches at the beginning and end. Split ignores empty delimiters at those two edges. `^`, `$`, `\A`, and `\z` assert absolute text boundaries; `\b` and `\B` compare ASCII word characters on each side.

`regexp::Limits::new()` allows 1 MiB input, 10 million charged work units, 100,000 matches, and 16 MiB output. A replacement template is also limited to the input byte cap. Work includes NFA state scans, class terms, capture copies, and per-position state bookkeeping. All matches in `find_all`, replacement, and split share one work budget. That budget is additionally capped by a multiple of input bytes, program states, capture slots, and class terms. Thus an operation that would revisit long suffixes returns `WorkLimit` within a linear bound on input length for a fixed compiled program. The API does not claim every valid pattern and input pair completes under the default limits. `RuntimeError` distinguishes invalid limits and offsets from input, work, match, output, and replacement failures.

The supported grammar includes UTF-8 literals, concatenation, alternation, capturing groups numbered in opening order, `(?:...)`, `.`, positive and negated character classes, ranges, `?`, `*`, `+`, `{n}`, `{n,}`, and `{n,m}`. Dot excludes LF. `^`, `$`, `\A`, and `\z` mean absolute text boundaries; `\b` and `\B` are word-boundary assertions for the future matcher. The shorthand classes `\d`, `\w`, and `\s` and their uppercase complements use ASCII definitions: `[0-9]`, `[A-Za-z0-9_]`, and ASCII whitespace. Recognized Unicode properties are `L`/`Letter`, `N`/`Number`, `White_Space`, `Lowercase`, `Uppercase`, and `ASCII`, with `\p{...}` and `\P{...}` forms. Escapes include `\n`, `\r`, `\t`, `\f`, `\v`, `\a`, `\0`, `\xHH`, `\uHHHH`, `\u{H...}`, and escaped punctuation.

The `i` flag enables Unicode simple case folding. Use `(?i)` or `(?-i)` for the rest of the enclosing group, or `(?i:...)` and `(?-i:...)` for a scoped change.

Lookarounds, backreferences, lazy or stacked quantifiers, other inline flags, named captures, class set operations, nested classes, and other properties return `Error { offset, message }`. Offsets are UTF-8 byte offsets at the point where invalid syntax was detected. Invalid Unicode scalars, reversed ranges, and malformed repetitions also fail. The compiler reports state and expansion failures at offset zero because they apply to the whole expression. A syntax tree can be inspected by callers; compilation always reparses the original pattern, so callers cannot inject unchecked syntax nodes into a program.

`syntax::Limits::new()` allows 65,536 pattern bytes, 64 group levels, repeat counts up to 1,024, 1,024 captures, 16,384 parsed nodes, and 16,384 NFA states. `parse_with` and `compile_with` accept smaller or larger explicit limits within validated absolute ceilings. Compilation also bounds expansion work to eight times the state limit. These bounds prevent repeated expressions and deep nesting from exhausting the compiler.

From the repository root, run `(cd ../workflows && just ecosystem-test regexp)` to check formatting, library tests, the example and its independent downstream verification, and a cached build.

## Development and examples

Requires the source-built GoML toolchain with unversioned registry support pinned in [workflows/ci/toolchain.json](https://github.com/gomlang/workflows/blob/main/ci/toolchain.json). The `examples/basic/` example shares the root manifest. From the library root, run:

```sh
goml run --example basic
goml test
```

`goml test` builds the example and runs its tests. `(cd ../workflows && just ecosystem-test regexp)` also retains the library-specific smoke and compatibility checks.
