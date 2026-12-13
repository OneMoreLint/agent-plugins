# tsuka (TypeScript)

## Run

```bash
npx tsuka check <dir> --format json
```

`<dir>` is the directory with the `tsconfig.json` to check, `.` by default. `npx tsuka` runs the version in the project's devDependencies. Without one, run `npx @onemorelint/tsuka`, which needs no install.

## What to know

- tsuka reads the whole program through the TypeScript checker. It reads `package.json` entry points (`exports`, `main`, `module`, `types`, workspace packages) and treats what they export as public API, so findings are about code only the project itself uses. When a finding is about something callers outside the project use, its `legit_if` says to export it from an entry point. Do that only if it really is public API.
- Tests count as callers: a value that a test passes differently is a seam, and tsuka stays silent about it. Only `time-in-test` reports test code.
- Generated files (`@generated`, `@ts-nocheck`, `vendor/`, `generated/`) and support files (stories, fixtures, mocks, examples) are not checked.
- A monorepo without a root `tsconfig.json` gets one run per package directory that has one.

## Suppressing

```ts
// tsuka-ignore[<rule>]: <reason>
```

The comment covers the next line of code (past blank lines, comments and decorators), or its own line when it follows code. `// tsuka-ignore-file[<rule>]: <reason>` covers the whole file. One comment can name several rules: `tsuka-ignore[pass-through, semantic-clone]`.

## Reference

- Config: `tsuka.toml` in the project directory.
- Rules: https://github.com/OneMoreLint/tsuka/tree/main/docs/rules
