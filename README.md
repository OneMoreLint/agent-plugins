# Deslop Linters agent plugins

<p>
  <a href="https://github.com/PfauLabs/linters-agent-plugins/actions/workflows/ci.yml"><img src="https://github.com/PfauLabs/linters-agent-plugins/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="#get-started"><img src="https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity-8a63d2" alt="Claude Code, Codex and Antigravity"></a>
  <a href="https://www.npmjs.com/package/@onemorelint/tsuka"><img src="https://img.shields.io/npm/v/@onemorelint/tsuka?label=tsuka" alt="tsuka on npm"></a>
  <a href="https://github.com/PfauLabs/korsai/releases/latest"><img src="https://img.shields.io/github/v/release/PfauLabs/korsai?label=korsai" alt="korsai release"></a>
  <a href="https://github.com/PfauLabs/kotachi/releases/latest"><img src="https://img.shields.io/github/v/release/PfauLabs/kotachi?label=kotachi" alt="kotachi release"></a>
  <a href="https://github.com/PfauLabs/jakiri/releases/latest"><img src="https://img.shields.io/github/v/release/PfauLabs/jakiri?label=jakiri" alt="jakiri release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

The `deslop-linters` plugin teaches Claude Code, Codex and Antigravity to run the Pfau Labs whole-program linters and fix what they find: [tsuka](https://github.com/PfauLabs/tsuka) for TypeScript, [korsai](https://github.com/PfauLabs/korsai) for Rust, [kotachi](https://github.com/PfauLabs/kotachi) for Kotlin and [jakiri](https://github.com/PfauLabs/jakiri) for Java.

## Get started

### 1. Install the plugin

**Claude Code**

```bash
claude plugin install deslop-linters --marketplace PfauLabs/linters-agent-plugins
```

Or in a session:

```
/plugin marketplace add PfauLabs/linters-agent-plugins
/plugin install deslop-linters@deslop-linters
```

**Codex**

```bash
codex plugin marketplace add PfauLabs/linters-agent-plugins && codex plugin add deslop-linters@deslop-linters
```

In a session: `/plugins`, then Add Marketplace, `PfauLabs/linters-agent-plugins`, and `deslop-linters`.

**Antigravity**

```bash
agy plugin install https://github.com/PfauLabs/linters-agent-plugins
```

**Other agents** that read [Agent Skills](https://agentskills.io): copy `skills/setup` and `skills/lint` into the agent's skills directory, such as `.agents/skills/` in your project.

### 2. Set up the linters

| Claude Code, Antigravity | Codex |
|---|---|
| `/deslop-linters:setup` | `$deslop-linters:setup` |

The agent finds the languages in the project, installs each linter it needs (tsuka as a dev dependency, kotachi and jakiri as Gradle plugins if you agree to the change in `settings.gradle.kts`, or korsai, kotachi and jakiri with Homebrew or their installer) and runs it once. `/deslop-linters:setup tsuka` (`$deslop-linters:setup tsuka` in Codex) sets up one linter.

Run it again later to update. It compares each install with the latest release and asks before it updates.

### 3. Keep coding

After the agent changes TypeScript, Rust, Kotlin or Java code, it runs the linter and works through the findings without being asked. To run it yourself:

| Claude Code, Antigravity | Codex |
|---|---|
| `/deslop-linters:lint` | `$deslop-linters:lint` |

## What the agent does with a finding

- Makes the change that the finding's `fix` names, then builds and runs the tests.
- Keeps code that the finding's `legit_if` describes, and suppresses the finding with the reason.
- Calls a finding wrong only when it can point to the false `evidence` line or the test that the fix breaks. It puts that proof in the suppression and offers to report the false positive, with `gh` or as a prefilled issue link.
- Never makes a finding go away with renames, extra wrappers, fake uses or looser types, and never touches the baseline, the config or `--ignore` unless you ask.
- Asks you when a fix reaches past its task, or when it cannot tell which case applies.

## Layout

The repository root is the plugin. All three agents read the same `skills/` directory, so the instructions exist once:

```
plugin.json                      # Codex and Antigravity
.claude-plugin/plugin.json       # Claude Code
.claude-plugin/marketplace.json  # Claude Code and Codex
skills/setup/SKILL.md            # install, update and first run, per linter
skills/lint/
  SKILL.md                       # the loop every linter shares
  references/<linter>.md         # invocation and suppression syntax per linter
```

The two `plugin.json` files carry the same `name`, `version` and `description`, and CI checks that they and the marketplace entry agree. To release, bump `version` in both and tag the commit.

## Checking changes

```bash
claude plugin validate . --strict
agy plugin validate . --strict
```

## License

MIT
