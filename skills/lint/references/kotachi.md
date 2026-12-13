# kotachi (Kotlin)

## Run

```bash
kotachi check <build-root> --format json
```

`<build-root>` is the Gradle build root, `.` by default.

## What to know

- kotachi loads the Gradle model and analyzes Kotlin/JVM and Android builds with Kotlin 2.2 or newer. If the code does not compile, it lists the compiler errors and exits with `2`: fix the build first.
- By default it runs only the `slop` profile. Use `--profile all` only when the user asks for every rule.
- In an Android module it analyzes the first debug variant. Code that only other flavors use is not reported.

## Suppressing

```kotlin
// kotachi-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and annotations, down to the declaration), or its own line when it follows code. `// kotachi-ignore-file[<rule>]: <reason>` covers the whole file. `@Suppress("kotachi:<rule>")` does the same as an annotation and needs a comment with the reason next to it.

## Reference

- Config: `kotachi.toml` at the build root.
- Rules: https://github.com/OneMoreLint/kotachi/tree/main/docs/rules
