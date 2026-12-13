# OneMoreLint agent plugins

<p>
  <a href="https://github.com/OneMoreLint/agent-plugins/actions/workflows/ci.yml"><img src="https://github.com/OneMoreLint/agent-plugins/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="#install"><img src="https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity-8a63d2" alt="Claude Code, Codex and Antigravity"></a>
  <a href="https://www.npmjs.com/package/@onemorelint/tsuka"><img src="https://img.shields.io/npm/v/@onemorelint/tsuka?label=tsuka" alt="tsuka on npm"></a>
  <a href="https://github.com/OneMoreLint/korsai/releases/latest"><img src="https://img.shields.io/github/v/release/OneMoreLint/korsai?label=korsai" alt="korsai release"></a>
  <a href="https://github.com/OneMoreLint/kotachi/releases/latest"><img src="https://img.shields.io/github/v/release/OneMoreLint/kotachi?label=kotachi" alt="kotachi release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

One plugin, `onemorelint`, that teaches coding agents to run the OneMoreLint linters and act on what they report:

- [tsuka](https://github.com/OneMoreLint/tsuka) for TypeScript;
- [korsai](https://github.com/OneMoreLint/korsai) for Rust;
- [kotachi](https://github.com/OneMoreLint/kotachi) for Kotlin.

The three linters share one output contract, so one plugin covers them all. It has two skills:

- `setup` installs the linter the project needs (a dev dependency for tsuka, Homebrew or the installer for korsai and kotachi) and checks that it runs. Run it again to update: it compares each installed linter with the latest release. In Claude Code: `/onemorelint:setup`, or `/onemorelint:setup tsuka` for one linter.
- `lint` runs the right linter, fixes findings as their `fix` says, and suppresses one with a reason only when its `legit_if` holds. It never hides findings in a baseline or the config unless you ask, and it never games a check with fake uses, wrappers or looser types. When a finding is wrong, it says why in the suppression and offers to report the false positive, with `gh` or as a prefilled issue link. Agents use it on their own after changing code; in Claude Code you can also call `/onemorelint:lint`.

In Codex, pick them from `/skills`. In Codex and Antigravity alike, asking in plain words works too ("set up tsuka", "lint this for slop").

## Install

**Claude Code**

```bash
claude plugin install onemorelint --marketplace OneMoreLint/agent-plugins
```

Or inside a session:

```
/plugin marketplace add OneMoreLint/agent-plugins
/plugin install onemorelint@onemorelint
```

**Codex**

```bash
codex plugin marketplace add OneMoreLint/agent-plugins && codex plugin add onemorelint@onemorelint
```

Or inside a session: run `/plugins`, choose Add Marketplace, enter `OneMoreLint/agent-plugins`, then select `onemorelint` and press Enter.

**Antigravity**

```bash
agy plugin install https://github.com/OneMoreLint/agent-plugins
```

**Other agents** that read [Agent Skills](https://agentskills.io): copy `skills/setup` and `skills/lint` into the agent's skills directory, for example `.agents/skills/` in your project.

## Layout

The repository root is the plugin. All three agents read the same `skills/` directory, so the instructions exist once:

```
plugin.json                      # Codex and Antigravity
.claude-plugin/plugin.json       # Claude Code
.claude-plugin/marketplace.json  # Claude Code and Codex
skills/setup/SKILL.md            # install and first run, per linter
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
