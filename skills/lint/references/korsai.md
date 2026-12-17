# korsai (Rust)

## Run

```bash
korsai check <workspace> --format json
```

`<workspace>` is the Cargo workspace root, `.` by default. `cargo korsai` works too.

## What to know

- korsai compiles the workspace with rustc in its own cache, `target/korsai`, and never changes the project. The first run takes about as long as a build. If the workspace does not compile, korsai prints rustc's errors and exits with `2`: fix the build first.
- It checks one configuration: the host target with the features Cargo enables. Pass the project's usual `--features`, `--all-features` or `--target` when code behind them matters. `--exclude <packages>` leaves workspace packages out, such as `fuzz` (an `xtask` package is skipped by default), but only use it for packages that are not the project's own code.

## Mechanical fixes

```bash
korsai fix <workspace>
```

`korsai fix` makes the changes korsai can make by itself: `pub` to `pub(crate)` (`pub-without-workspace-user`), a private field (`accessor-beside-pub-field`), deleting code nothing references (`unwired-code`), dropping a shim re-export (`shim-reexport`) and merging synonym getters (`synonym-function`). It builds the workspace, puts back each change that breaks it, and leaves alone names that `#[cfg]`-gated code mentions. It ends with the findings left by rule; work through those as usual.

It edits many files at once, so run it only when the user asks for the findings to be fixed, not as part of a smaller task. It refuses uncommitted changes: ask the user to commit or stash, or ask before passing `--allow-dirty`. `--dry-run` reports what it would change. Afterwards review the diff with git and run the tests: a build is not proof that behavior stayed the same.

## Panics: let the compiler hold the bound

`panic-reachable-from-pub` reports an `unwrap`, `expect`, index or panicking call that a public function reaches. Many of them guard a fact the code already knows: two lists have one length, a search found the item, a slice is not empty. The panic cannot fire today, so the finding looks like noise. The fact still lives only in the author's head, and the next change can break it without a word from the compiler. Rust checks such a fact once the code states it in its shape, and then the panic and the finding are both gone.

So before asking whether the panic can fire, ask which shape would let the compiler see why it cannot:

| The code knows | Write it as |
|---|---|
| two lists have one length (`a[i]`, `b[i]`) | `a.iter().zip(&b)` |
| a position found earlier still points at the item | carry the item (`&T`, `&mut T`); a function that finds it returns the item, not its index |
| the slice is not empty (`v[0]`, `&v[1..]`) | `split_first`, `first`, `let [first, rest @ ..] = v` |
| counts add up to the length (`&v[at..at + n]`) | take runs off the front with `split_at_checked(n)`; fail once if they do not add up |
| neighbours with one key form a group | `chunk_by` |
| the item to remove is the one that matched (`v.remove(i)`) | `extract_if` |
| `names[i]` and `prices[i]` describe one thing | one `Vec` of a struct |
| an index into a list the code owns and only grows | an index type that only the `push` adding the item constructs |
| an `Option` is always `Some` in one state | an enum whose variant for that state holds the value |

Return an `Option` or a `Result` only where input from outside can fail the check. Replacing an index that cannot miss with a `get` that skips or takes a default games the linter: the bug the panic would have shown still happens, silently.

For poisoned `Mutex`/`RwLock` findings, read the `lock analysis` line in `evidence` and follow its `fix`: remove panics from the code that runs under the guard, pack ≤ 64-bit scalar state into an atomic, or move state into an owning task behind a channel. Never silence a poisoned lock by switching to `if let Ok(g) = m.lock()` without an `else` (`silent-error` catches that too), and do not swap in `parking_lot` or `PoisonError::into_inner` without asking the user.

Suppress only where the reason cannot live in a type: a contract of another crate, or a constant the code parses at run time. The one accessor where an index type meets its `Vec` is such a place too, with the reason that only `push` constructs the index. A check elsewhere in the code is a reason to reshape it. The rule's page lists the checks korsai already follows: https://github.com/PfauLabs/korsai/blob/main/docs/rules/panic-reachable-from-pub.md

## Configuration & crate models

Never edit `[workspace.metadata.korsai]` without asking the user, but suggest these built-in mechanisms when they fit better than repeated inline suppressions:

- **Crate Models (`[workspace.metadata.korsai.models]` or `models = ["..."]`):** korsai ships 42 built-in ecosystem packs (including `tokio`, `madsim`, `tracing`, `parking_lot`, `serde_json`, `sqlx`, `reqwest`, `axum`, `clap`, etc.) that activate automatically from `cargo metadata`. For internal or unmodeled crates, users can declare custom `time_in_test.paused_test_macros`, `panics.infallible`, `silent_error.{normal_err,strict_errors}`, `held_across_await.types`, and more in `[workspace.metadata.korsai.models]`.
- **Rule options:** `[workspace.metadata.korsai.rules.panic-reachable-from-pub]` supports `allow = ["expect", "poisoned", "assert", "unreachable", "panic", "indexing"]` (where `"expect"` allows non-empty `.expect("...")` while still catching `.unwrap()`) and `ignore_error_types = ["std::sync::PoisonError", ...]`.

## Suppressing

```rust
// korsai-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and attributes, down to the item), or its own line when it follows code. `// korsai-ignore-file[<rule>]: <reason>` covers the whole file. The old `// korsai: allow(<rule>) — <reason>` form still works but gets a note; rewrite it in the new form when you touch it.

## Reference

- Config: `[workspace.metadata.korsai]` in the root `Cargo.toml` (`[package.metadata.korsai]` in a single package).
- Rules: https://github.com/PfauLabs/korsai/tree/main/docs/rules
