---
name: setup
description: Install a OneMoreLint linter in this project and check that it runs. tsuka for TypeScript, korsai for Rust, kotachi for Kotlin. Use when the user asks to install, add or set up tsuka, korsai, kotachi or OneMoreLint, or invokes this skill, optionally with a linter name.
---

# Set up OneMoreLint

The user asked for the install, so do it without asking again. Stop and ask only where a step below says to.

## 1. Pick the linters

If the request names a linter (`tsuka`, `korsai` or `kotachi`), set up that one. Otherwise set up every linter the project needs:

| The project has | Linter |
|---|---|
| `tsconfig.json` | tsuka |
| `Cargo.toml` | korsai |
| `settings.gradle(.kts)` or `build.gradle(.kts)` | kotachi |

If none of these files is there, tell the user that OneMoreLint covers TypeScript, Rust and Kotlin, and stop.

## 2. Install

### tsuka

Add `@onemorelint/tsuka` as a dev dependency, so the whole team and CI run the same version. Use the package manager whose lockfile the project has, in the directory with the `package.json` (the workspace root in a monorepo):

| Lockfile | Command |
|---|---|
| `pnpm-lock.yaml` | `pnpm add -D @onemorelint/tsuka` (`pnpm add -Dw` at a workspace root) |
| `yarn.lock` | `yarn add -D @onemorelint/tsuka` (Yarn 1 at a workspace root needs `-W`) |
| `bun.lock` or `bun.lockb` | `bun add -d @onemorelint/tsuka` |
| `package-lock.json`, or no lockfile | `npm install -D @onemorelint/tsuka` |

The package ships native binaries for macOS, Linux (glibc) and Windows, so nothing else is needed. If the project has no `package.json`, install nothing: `npx @onemorelint/tsuka` runs it.

### korsai and kotachi

If `korsai --version` (or `kotachi --version`) already works, keep that install. kotachi also needs JDK 17 or newer: if `java -version` fails or reports an older one, tell the user and skip kotachi. Otherwise:

- With Homebrew: `brew install onemorelint/tap/korsai` or `brew install onemorelint/tap/kotachi`.
- Without it: `curl -LsSf https://github.com/OneMoreLint/<korsai|kotachi>/releases/latest/download/install.sh | sh`. The installer links the tool into `~/.local/bin`. If that directory is not on the `PATH`, call `~/.local/bin/<tool>` for now and tell the user which line to add to their shell profile.
- If neither works because the tool has no release, tell the user and skip it.

korsai ships prebuilt for macOS and for Linux with glibc 2.28 or newer, and carries its own `rustc`, so the project needs no nightly toolchain. On Windows or Alpine there is no korsai: tell the user and skip it. kotachi runs wherever the JDK does, and Android builds need the Android SDK (`ANDROID_HOME`), as Gradle itself does.

## 3. Check that it runs

Run the linter once on the project root:

```bash
npx tsuka check <dir> --format json      # or npx @onemorelint/tsuka without the dev dependency
korsai check <workspace> --format json
kotachi check <build-root> --format json
```

- Exit `0` or `1`: the setup works. `1` only means there are findings.
- Exit `2`: the tool could not run. Read stderr. For korsai and kotachi this is usually a build that does not compile, and their first run takes about as long as a build. Fix what is in the way if it is part of the setup. If the project itself is broken, tell the user and stop.

Do not fix findings here.

## 4. Report

Tell the user, in a few lines:

- which linters and versions you installed, and where (dev dependency, Homebrew, `~/.local/bin`);
- how many findings the first run reported, grouped by rule;
- that the `lint` skill of this plugin works through them (`/onemorelint:lint` in Claude Code);
- if an existing codebase has many findings: a baseline (`--write-baseline <file>`) accepts the current ones, so that only new findings fail. Write one only if the user says so.
