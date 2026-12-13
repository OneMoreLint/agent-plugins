---
name: setup
description: Install or update a OneMoreLint linter in this project and check that it runs. tsuka for TypeScript, korsai for Rust, kotachi for Kotlin. Use when the user asks to install, add, set up, update or upgrade tsuka, korsai, kotachi or OneMoreLint, or invokes this skill, optionally with a linter name.
---

# Set up OneMoreLint

The user asked for the setup, so install what is missing without asking again. Stop and ask only where a step below says to.

## 1. Pick the linters

If the request names a linter (`tsuka`, `korsai` or `kotachi`), set up that one. Otherwise set up every linter the project needs:

| The project has | Linter |
|---|---|
| `tsconfig.json` | tsuka |
| `Cargo.toml` | korsai |
| `settings.gradle(.kts)` or `build.gradle(.kts)` | kotachi |

If none of these files is there, tell the user that OneMoreLint covers TypeScript, Rust and Kotlin, and stop.

## 2. Check what is there

For each linter, compare the installed version with the latest release:

| Linter | Installed | Latest |
|---|---|---|
| tsuka | `npx tsuka --version` in the directory with the dev dependency | `npm view @onemorelint/tsuka version` |
| korsai, kotachi | `<tool> --version` | `curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/OneMoreLint/<tool>/releases/latest`, which ends in `/tag/v<version>` |

- Not installed: install it (step 3).
- Older than the latest release: if the user asked to update, update it (step 4). Otherwise tell the user both versions and ask once, for every linter that is behind, whether to update.
- Up to date: keep it.

A project without a `package.json` runs tsuka through `npx @onemorelint/tsuka`, which always fetches the latest version, so there is nothing to update.

## 3. Install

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

kotachi needs JDK 17 or newer: if `java -version` fails or reports an older one, tell the user and skip kotachi. Otherwise:

- With Homebrew: `brew install onemorelint/tap/korsai` or `brew install onemorelint/tap/kotachi`.
- Without it: `curl -LsSf https://github.com/OneMoreLint/<korsai|kotachi>/releases/latest/download/install.sh | sh`. The installer links the tool into `~/.local/bin`. If that directory is not on the `PATH`, call `~/.local/bin/<tool>` for now and tell the user which line to add to their shell profile.
- If neither works because the tool has no release, tell the user and skip it.

korsai ships prebuilt for macOS and for Linux with glibc 2.28 or newer, and carries its own `rustc`, so the project needs no nightly toolchain. On Windows or Alpine there is no korsai: tell the user and skip it. kotachi runs wherever the JDK does, and Android builds need the Android SDK (`ANDROID_HOME`), as Gradle itself does.

## 4. Update

- tsuka: install `@onemorelint/tsuka@latest` with the command from the table in step 3, such as `npm install -D @onemorelint/tsuka@latest`. A `^0.x` range in `package.json` never reaches the next minor version, so `npm update` is not enough.
- korsai and kotachi: if `brew list <tool>` succeeds, run `brew update && brew upgrade onemorelint/tap/<tool>`. Otherwise run the installer from step 3 again. It replaces its earlier install.

Before you cross a minor version, such as 0.2 to 0.3, read the `Changed` section of the new releases at `https://github.com/OneMoreLint/<tool>/releases`. If the project's scripts or CI use a flag or an output field that changed, tell the user what to adjust.

## 5. Check that it runs

Run the linter once on the project root:

```bash
npx tsuka check <dir> --format json      # or npx @onemorelint/tsuka without the dev dependency
korsai check <workspace> --format json
kotachi check <build-root> --format json
```

- Exit `0` or `1`: the setup works. `1` only means there are findings.
- Exit `2`: the tool could not run. Read stderr. For korsai and kotachi this is usually a build that does not compile, and their first run takes about as long as a build. Fix what is in the way if it is part of the setup. If the project itself is broken, tell the user and stop.

Do not fix findings here.

## 6. Report

Tell the user, in a few lines:

- which linters you installed or updated, the versions (from and to, for an update), and where (dev dependency, Homebrew, `~/.local/bin`);
- how many findings the first run reported, grouped by rule;
- that the `lint` skill of this plugin works through them (`/onemorelint:lint` in Claude Code);
- if an existing codebase has many findings: a baseline (`--write-baseline <file>`) accepts the current ones, so that only new findings fail. Write one only if the user says so.
