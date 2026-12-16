# jakiri (Java)

## Run

If `settings.gradle(.kts)` applies the `io.pfaulabs.jakiri` plugin, run jakiri through Gradle:

```bash
./gradlew jakiriCheck --format=json --output=build/jakiri.json
```

Then read `build/jakiri.json`. Gradle fails the build when there are findings (exit `1`) or when jakiri cannot run (exit `2`). Gradle keeps `--profile` and `--dry-run` for itself, so the plugin's options are `--rule-profile` and, for `jakiriFix`, `--preview`; the others are the CLI's, written as `--only=<rules>`.

Without the plugin, run the command-line tool:

```bash
jakiri check <build-root> --format json
```

`<build-root>` is the Gradle build root, `.` by default.

## What to know

- jakiri loads the Gradle model via an ephemeral init script and analyzes Java 8+ builds (up to the host JDK version) using `javac` (`JavacTask` + `Trees` API). It requires JDK 21+ to run. If the code does not compile, it lists the compiler errors and exits with `2`: fix the build first.
- Maven (`pom.xml`-only) builds are not supported (exit `2`).
- It runs every rule unless the settings choose a profile or rules. The `slop` profile holds the most precise ones; `architecture` holds the disputable ones and `experimental` the ones still being tuned, so read their `legit_if` closely.

## Mechanical fixes

```bash
./gradlew jakiriFix        # with the plugin
jakiri fix <build-root>    # without it
```

The fix makes the changes jakiri can make by itself: deleting unreachable code and emptied files (`unwired-code`), deleting private write-only fields and their pure write statements (`write-only-state`), removing redundant `@Nullable` annotations (`overwide-contract`), narrowing closed-world `public` visibility (`overwide-visibility`), and deleting unused suppressions. It compiles the result with `javac` in memory, bisects out any change that breaks compilation, and ends with the findings left by rule; work through those as usual.

It edits many files at once, so run it only when the user asks for the findings to be fixed, not as part of a smaller task. It refuses uncommitted changes: ask the user to commit or stash, or ask before passing `--allow-dirty`. `--dry-run` (`--preview` with the plugin) reports what it would change. Afterwards review the diff with git and run the tests: a build is not proof that behavior stayed the same.

## Suppressing

```java
// jakiri-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and annotations, down to the declaration), or its own line when it follows code. `// jakiri-ignore-file[<rule>]: <reason>` covers the whole file. `@SuppressWarnings("jakiri:<rule>")` does the same as an annotation and needs a `// <reason>` comment above or beside it.

## Reference

- Config: the `jakiri { }` block in `settings.gradle(.kts)` with the plugin, or `jakiri.toml` at the build root.
- Rules: https://github.com/PfauLabs/jakiri/tree/main/docs/rules
