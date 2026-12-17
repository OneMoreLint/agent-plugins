# jakiri (Java)

## Run

If `settings.gradle(.kts)` applies the `io.pfaulabs.jakiri` plugin, run jakiri through Gradle:

```bash
./gradlew jakiriCheck --format=json --output=build/jakiri.json
```

Then read `build/jakiri.json`. Gradle fails the build with `jakiri check failed with exit code 1` when there are `warning` or `error` findings, and `exit code 2` when jakiri cannot run. `info`-severity findings do not fail the build or the CLI exit code, but are still written to the JSON report. Gradle keeps `--profile` and `--dry-run` for itself, so the plugin's options are `--rule-profile` and, for `jakiriFix`, `--preview`; the others are the CLI's, written as `--only=<rules>` or `--ignore-profile=<profiles>`.

Without the plugin, run the command-line tool:

```bash
jakiri check <build-root> --format json
```

`<build-root>` is the Gradle build root, `.` by default.

## What to know

- jakiri loads the Gradle model via an ephemeral init script and analyzes Java 8+ builds (up to the host JDK version) using `javac` (`JavacTask` + `Trees` API). It requires JDK 21+ to run. If the code does not compile, it lists the compiler errors and exits with `2`: fix the build first.
- Maven (`pom.xml`-only) builds are not supported (exit `2`).
- It runs every rule unless the settings choose a profile or rules. The `slop` profile holds the highest-precision rules (including `class-could-be-record` on Java 16+); `architecture` holds structural and visibility rules; `lombok` activates automatically only on modules with Lombok on the annotation processor path; `experimental` holds rules still being tuned, so read their `legit_if` closely.
- `lombok-accessor`, `lombok-standard-methods` and `lombok-builder` report at `info` severity and never fail the exit code on their own. Apply straightforward ones in files you are already changing; do not churn unrelated files or add suppressions just to silence `info` suggestions. Prefer a Java `record` over Lombok `@Value`, and `@RequiredArgsConstructor` over `@AllArgsConstructor`, as the findings suggest.
- In mixed Java + Kotlin/Groovy/Scala builds, `jakiriModel` compiles sibling non-Java sources and scans their `.class` bytecode so cross-language callers do not trigger false positives.
- Annotation-processor generated compilation units (such as MapStruct `*MapperImpl`) are analyzed as generated roots automatically so generated callers keep target methods and getters live; project-declared `@Retention(RUNTIME)` annotations queried reflectively in live code (`isAnnotationPresent`, `getAnnotation`, etc.) are automatically treated as reflective dispatch markers.
- Per-unit analysis facts are cached on disk by source and classpath ABI; if an unusual annotation processor generates code that jakiri skipped, retry with `JAKIRI_FULL_AP=1` (or `JAKIRI_NO_CACHE=1` to bypass the cache). For very large builds, raise the Gradle plugin worker heap via `jakiri { maxHeapSize.set("4g") }` (default `2g`).

## Mechanical fixes

```bash
./gradlew jakiriFix        # with the plugin
jakiri fix <build-root>    # without it
```

The fix makes the changes jakiri can make by itself: deleting unreachable code and emptied files (`unwired-code`), deleting private write-only fields and their pure write statements (`write-only-state`), removing redundant `@Nullable` annotations (`overwide-contract`), narrowing closed-world `public` visibility (`overwide-visibility`), and deleting unused suppressions. It compiles the result with `javac` in memory, bisects out any change that breaks compilation, and ends with the findings left by rule; work through those as usual.

It edits many files at once, so run it only when the user asks for the findings to be fixed, not as part of a smaller task. It refuses uncommitted changes: ask the user to commit or stash, or ask before passing `--allow-dirty`. `--dry-run` (`--preview` with the plugin) reports what it would change. Afterwards review the diff with git and run the tests: a build is not proof that behavior stayed the same.

## Configuration & library models

Never edit `jakiri.toml` or the `jakiri { }` block in `settings.gradle(.kts)` without asking the user, but suggest these built-in mechanisms when they fit better than repeated inline suppressions:

- **Library Models (`[models.*]` in `jakiri.toml`, `[models] files = [...]`, or `jakiri { modelsFiles; disableModels; metaAnnotations }`):** jakiri ships 42 built-in JVM/Kotlin ecosystem packs (covering Spring/Web/Data/AI/Retry, Resilience4j, Kora, Jakarta EE, Micronaut, Quarkus, Hibernate, Jackson, MapStruct, Bukkit/Paper, JUnit, and more) with positive-allowlist root detection and transitive composed meta-annotation resolution (`meta_annotations = "all"` by default). When a project uses custom or internal framework annotations, prefer adding them to `jakiri.toml` (or a model file via `modelsFiles`) instead of per-declaration suppressions:
  - `[models.roots]` `entry_annotations` (type + all members live, e.g. RPC/event handlers), `instantiated_annotations` (DI beans: type + constructors live while dead `public` methods are still caught), `binding_annotations` (framework-bound fields/accessors), `entry_supertypes`, `member_ref_attributes` (`"fqcn#attr"` reflective member names such as fallback or provider methods), and `expr_ref_attributes` (`"fqcn#attr"` SpEL expressions referencing `@bean.member`, `#root.target.*`, or `T(pkg.Type).*`).
  - `[models.reflection]` `payload_param_annotations` (reflectively-read DTO parameters exempt from `write-only-state`), `instantiated_supertypes` (kept `public` in `overwide-visibility`), and `proxy_type_annotations` (AOP-proxied bean annotations protecting `public` methods from `overwide-visibility` and `pass-through-layer`).
  - `[models.async]` `blocking_calls` / `non_blocking_calls` for `blocking-in-async`.
- **Excluding non-production modules:** `exclude` (`:benchmarks`, `:samples`) skips excluded modules cleanly without resolving their classpaths while preserving liveness for shared production code they call.

## Suppressing

```java
// jakiri-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and annotations, down to the declaration), or its own line when it follows code. `// jakiri-ignore-file[<rule>]: <reason>` covers the whole file. `@SuppressWarnings("jakiri:<rule>")` does the same as an annotation and needs a `// <reason>` comment above or beside it.

## Reference

- Config: the `jakiri { }` block in `settings.gradle(.kts)` with the plugin, or `jakiri.toml` at the build root.
- Rules: https://github.com/PfauLabs/jakiri/tree/main/docs/rules
