# kotachi (Kotlin)

## Run

If `settings.gradle(.kts)` applies the `io.pfaulabs.kotachi` plugin, run kotachi through Gradle:

```bash
./gradlew kotachiCheck --format=json --output=build/kotachi.json
```

Then read `build/kotachi.json`. Gradle prints `kotachi found problems` and fails the build when there are findings; that is exit `1` of the steps below. `kotachi could not check this build` is exit `2`. Gradle keeps `--profile` and `--dry-run` for itself, so the plugin's options are `--rule-profile` and, for `kotachiFix`, `--preview`; the others are the CLI's, written as `--only=<rules>`.

Without the plugin, run the command-line tool:

```bash
kotachi check <build-root> --format json
```

`<build-root>` is the Gradle build root, `.` by default.

## What to know

- kotachi loads the Gradle model and analyzes Kotlin/JVM and Android builds with Kotlin 2.2 or newer. If the code does not compile, it lists the compiler errors and exits with `2`: fix the build first.
- It runs every rule unless the settings choose a profile or rules. The `slop` profile holds the most precise ones; `architecture` holds the disputable ones and `experimental` the ones still being tuned, so read their `legit_if` closely.
- In an Android module it analyzes the first debug variant. Code that only other flavors use is not reported.
- In mixed Kotlin + Java/Groovy/Scala builds, compiled sibling `.class` directories (plus string-literal FQCNs) and resources (`META-INF/services`, Spring imports, `plugin.yml`, GraphQL schemas) are scanned automatically so cross-language and reflective callers stay live. Project-declared annotations read reflectively in live code are automatically treated as runtime markers.
- Per-unit analysis facts are cached on disk by source, classpath ABI, and library model fingerprint (pass `KOTACHI_NO_CACHE=1` to bypass the cache if needed).

## Mechanical fixes

```bash
./gradlew kotachiFix        # with the plugin
kotachi fix <build-root>    # without it
```

The fix makes the changes kotachi can make by itself: deleting code nothing reaches, with its imports and the overrides of a dead interface member (`unwired-code`), `T? = null` to `T` with the null checks that become needless (`overwide-contract`), deleting a property nothing reads and its constant assignments (`write-only-state`), and deleting unused suppressions. It compiles the result, puts back each change that breaks the build, and ends with the findings left by rule; work through those as usual.

It edits many files at once, so run it only when the user asks for the findings to be fixed, not as part of a smaller task. It refuses uncommitted changes: ask the user to commit or stash, or ask before passing `--allow-dirty`. `--dry-run` (`--preview` with the plugin) reports what it would change. Afterwards review the diff with git and run the tests: a build is not proof that behavior stayed the same.

## Configuration & library models

Never edit `kotachi.toml` or the `kotachi { }` block in `settings.gradle(.kts)` without asking the user. For custom/internal framework annotations, disabling built-in packs, or excluding non-production modules (`[models.*]`, `[models] files = [...]`, `disable_models`, `meta_annotations`, `exclude` in `kotachi.toml`, or `kotachi { modelsFiles; disableModels; metaAnnotations; exclude }` in `settings.gradle(.kts)`), see the shared JVM models guide in [jvm-models.md](jvm-models.md).

Kotlin-specific notes: `@Composable` is inert (`@Preview` is the entry root), `@kotlinx.serialization.Serializable` keeps properties read without rooting otherwise unused classes, `proxy_type_annotations` also protects interfaces from `single-impl-abstraction`, and `@Singleton` respects Dagger/Guice scoping when a DI container is on the classpath.

## Suppressing

```kotlin
// kotachi-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and annotations, down to the declaration), or its own line when it follows code. `// kotachi-ignore-file[<rule>]: <reason>` covers the whole file. `@Suppress("kotachi:<rule>")` does the same as an annotation and needs a comment with the reason next to it.

## Reference

- Config: the `kotachi { }` block in `settings.gradle(.kts)` with the plugin, or `kotachi.toml` at the build root.
- Rules: https://github.com/PfauLabs/kotachi/tree/main/docs/rules
