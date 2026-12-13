# korsai (Rust)

## Run

```bash
korsai check <workspace> --format json
```

`<workspace>` is the Cargo workspace root, `.` by default. `cargo korsai` works too.

## What to know

- korsai compiles the workspace with rustc in its own cache, `target/korsai`, and never changes the project. The first run takes about as long as a build. If the workspace does not compile, korsai prints rustc's errors and exits with `2`: fix the build first.
- It checks one configuration: the host target with the features Cargo enables. Pass the project's usual `--features`, `--all-features` or `--target` when code behind them matters. `--exclude <packages>` leaves workspace packages out, such as `fuzz` or `xtask`, but only use it for packages that are not the project's own code.

## Suppressing

```rust
// korsai-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and attributes, down to the item), or its own line when it follows code. `// korsai-ignore-file[<rule>]: <reason>` covers the whole file. The old `// korsai: allow(<rule>) — <reason>` form still works but gets a note; rewrite it in the new form when you touch it.

## Reference

- Config: `[workspace.metadata.korsai]` in the root `Cargo.toml` (`[package.metadata.korsai]` in a single package).
- Rules: https://github.com/OneMoreLint/korsai/tree/main/docs/rules
