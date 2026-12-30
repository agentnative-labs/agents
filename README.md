# agents

My working agent definitions, global instructions and skills for [agent-cli](https://github.com/agentnative-labs/agent-cli), with shell commands checked by [agent-guard](https://github.com/agentnative-labs/agent-guard). The skills and AGENTS.md can also be used in [Claude Code, Codex CLI and OpenCode](#other-harnesses). Use it as a starting point: copy it and change it. It is published as is.

## What is here

### Agents

| Agent | Job | Model | Can write |
|---|---|---|---|
| [architect](agents/architect.md) | Talks to you, decides the design, delegates | `primary` | No |
| [implementer](agents/implementer.md) | Makes the changes the architect specifies | `worker` | Yes |
| [explorer](agents/explorer.md) | Finds things in the repository | `cheap` | No |
| [researcher](agents/researcher.md) | Looks things up on the web | `cheap` | No |
| [reviewer](agents/reviewer.md) | Reviews changes that are not yet reviewed | `strong` | No |
| [goldfish](agents/goldfish.md) | Reviews a risky plan without seeing the conversation | `strong` | No |
| [image](agents/image.md) | Generates or edits one image | `cheap` | Image files |
| [commit](agents/commit.md) | Writes a commit message from a staged diff on stdin | `cheap` | No (no tools) |
| [default](agents/default.md) | General purpose coding agent | `worker` | Yes |

"No" means the agent has no `edit` or `write` tool. Those with `bash` also need a [guard role](#guard-roles) to stay read-only.

### Skills

| Skill | Origin |
|---|---|
| [architecture-review](skills/architecture-review/SKILL.md), [code-review](skills/code-review/SKILL.md), [domain-language](skills/domain-language/SKILL.md), [grill-me](skills/grill-me/SKILL.md), [interface-design](skills/interface-design/SKILL.md), [issue-breakdown](skills/issue-breakdown/SKILL.md), [issue-triage](skills/issue-triage/SKILL.md), [refactor-plan](skills/refactor-plan/SKILL.md), [tdd](skills/tdd/SKILL.md) | adapted from [mattpocock/skills](https://github.com/mattpocock/skills), wording shortened and reworked |
| [humanizer](skills/humanizer/SKILL.md) | [blader/humanizer](https://github.com/blader/humanizer) |
| [i-have-adhd](skills/i-have-adhd/SKILL.md) | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) |
| [adhd-brief](skills/adhd-brief/SKILL.md) | condensed from i-have-adhd |
| [antialgorithm](skills/antialgorithm/SKILL.md) | [mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| [coding-rules](skills/coding-rules/SKILL.md), [project-kickoff](skills/project-kickoff/SKILL.md), [repo-understand](skills/repo-understand/SKILL.md), [codex-image](skills/codex-image/SKILL.md), [reimagine](skills/reimagine/SKILL.md) | my own, under the root [LICENSE](LICENSE) |

The architect preloads `adhd-brief`, which shapes its answers for a reader with ADHD. Remove it from [architect.md](agents/architect.md) if you don't want that.

[AGENTS.md](AGENTS.md) holds the user-level instructions agent-cli adds to agents unless they set `instructions: false`. They are personal preferences, so edit them. They expect `rg`, `fd` and `curl` to be installed. Among other things, they tell agents not to start browsers, apps, simulators or UI tests unless asked. The researcher's `webfetch` tool renders JavaScript-built pages only when a headless browser is installed, and `agent-cli doctor` shows whether one is found.

### Git rules

I stage hunks while reviewing an agent's work and commit by hand, so AGENTS.md tells agents to work on the working tree only, ignore staged changes they did not make, not remind me about uncommitted or unpushed work, and run no Git action that changes the working tree, index, history, branches or remote without an explicit request. If you want agents to commit, change three places: the "Git / workflow" block there, the line "Never run git write commands (...)" in [implementer.md](agents/implementer.md), and the `deny_always` entries for `git commit` and `git push` in the example [guard policy](#guard-roles) below. The read-only agents, the architect included, still cannot commit because their guard role denies it, so commits would come from the implementer.

## How the agents work together

The architect holds the conversation and never changes a file itself. It sends repository lookups to `explorer`, web lookups to `researcher`, image work to `image` and every change to `implementer`. The first implementer change of a request gets a `reviewer` round before the architect reports back. Some plans, such as a schema migration or an auth change, go to `goldfish` before any code is written. The architect can also call a project's own agents.

## Install

Requirements: [agent-cli](https://github.com/agentnative-labs/agent-cli#readme) and [agent-guard](https://github.com/agentnative-labs/agent-guard#readme) must be installed, on macOS with the commands below and on other platforms as each README describes.

```sh
brew install --cask agentnative-labs/tap/agent-cli
brew install --cask agentnative-labs/tap/agent-guard
```

`~/.agents` must not exist when you link it, or `ln -s` creates the link inside that directory. If you have one, move it away first and merge what you need afterwards:

```sh
mv ~/.agents ~/.agents.bak    # only if ~/.agents exists
git clone https://github.com/agentnative-labs/agents.git
ln -s "$PWD/agents" ~/.agents
```

To take only some files, copy them into your existing `~/.agents`, keeping the `agents/` and `skills/<name>/` layout. The nine skills adapted from mattpocock/skills have no license file of their own, so if you redistribute a copy, include their notice from [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Model aliases

The agent files use `primary`, `worker`, `strong` and `cheap`. The architect may also ask for `strong` when it calls the implementer. Define them in `~/.config/agent-cli/config.yaml`:

```yaml
default_model: primary
default_agent: architect
providers:
  openrouter:
    base_url: https://openrouter.ai/api/v1
    api_key_env: OPENROUTER_API_KEY     # name of the env var holding the key
profile: openrouter
profiles:
  openrouter:
    primary: openrouter/anthropic/claude-sonnet-5.6
    worker: openrouter/your-vendor/your-worker-model    # pick your own
    strong: openrouter/your-vendor/your-strong-model    # pick your own
    cheap: openrouter/your-vendor/your-cheap-model      # pick your own
# image_model: openrouter/your-vendor/your-image-model  # pick your own; the image agent needs it
```

Export the variable named by `api_key_env` (here `OPENROUTER_API_KEY`) and replace the `your-...` model ids before use: a wrong id fails only when an agent that uses it is first called.

See the [configuration guide](https://github.com/agentnative-labs/agent-cli/blob/main/docs/guide/configuration.md) for other providers and profiles.

## Guard roles

The architect's "never edits" rule needs more than its prompt. Its tool list has no `edit` or `write`, and agent-guard limits what its `bash` calls can do. agent-cli runs the guard before every `bash` call and refuses the call if the guard is missing. Map the agents to roles in `~/.config/agent-guard/policy.yaml`. The block below is a complete policy that replaces the starter file agent-guard creates on first use (pasting it underneath would duplicate top-level keys and break the policy):

```yaml
version: 1
default_role: unrestricted

# Applies to every role, so unlisted agents such as default cannot commit or push either.
deny_always:
  - git commit
  - git push

roles:
  researcher:
    extends: readonly
    rules:
      curl: fetch-only

agents:
  architect: readonly
  explorer: readonly
  reviewer: readonly
  goldfish: readonly
  product-analyst: readonly
  verifier: readonly
  researcher: researcher
  implementer: writer
```

`researcher` is the read-only role plus fetching with `curl`. Agents that are not listed, including `default`, get `default_role`. The implementer's other git write restrictions rest on its prompt. agent-guard checks shell commands only; see its [README](https://github.com/agentnative-labs/agent-guard#readme) for protected paths, `deny_always` and limitations.

## Check

`agent-cli agents` lists the loaded agents, skills and load warnings. `agent-cli doctor` checks the config, keys and the guard.

## Other harnesses

The skills and AGENTS.md are plain Markdown and can be used in Claude Code, Codex CLI and OpenCode. For these you need only the clone linked as `~/.agents`; agent-cli and agent-guard are not required. The files in `agents/` are agent-cli definitions (its tool names, role aliases such as `primary` and `worker`, and the `agent(...)` delegation list) and do not load in other harnesses, though you can reuse their Markdown bodies as prompts.

| Harness | Skills | AGENTS.md | Agent files |
|---|---|---|---|
| Codex CLI | Read from `~/.agents/skills`, so linking the clone as `~/.agents` is enough | Read from `~/.codex/AGENTS.md`: link it | No: Codex agents are TOML files in `~/.codex/agents/` |
| OpenCode | Read from `~/.agents/skills` as well as `~/.config/opencode/skills` | Read from `~/.config/opencode/AGENTS.md`: link it | No: OpenCode agents are Markdown with different keys (`mode`, `permissions`) and `model` given as `provider/model`, in `~/.config/opencode/agents/` |
| Claude Code | Read from `~/.claude/skills`: link each skill directory there | No user-level AGENTS.md. `~/.claude/CLAUDE.md` can import this one with `@~/.agents/AGENTS.md` | No: its subagents in `~/.claude/agents/` use other tool names (`Read`, `Bash`, `Edit`) and model names |

Run the lines for the harnesses you use. Each `ln -s` needs its target (the second path) not to exist yet.

```sh
mkdir -p ~/.codex ~/.config/opencode ~/.claude/skills
# Codex CLI
ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md
# OpenCode
ln -s ~/.agents/AGENTS.md ~/.config/opencode/AGENTS.md
# Claude Code
for d in ~/.agents/skills/*/; do
  n=$(basename "$d"); [ -e ~/.claude/skills/"$n" ] || ln -s "${d%/}" ~/.claude/skills/"$n"
done
grep -qxF '@~/.agents/AGENTS.md' ~/.claude/CLAUDE.md 2>/dev/null || printf '\n@~/.agents/AGENTS.md\n' >> ~/.claude/CLAUDE.md
```

A skill named like one a harness ships (this repository's `code-review` in Claude Code, for example) replaces it there; skip or rename the ones you do not want.

- AGENTS.md is written for agent-cli's tools. Its "Execution rules" say to read files with `read`, change them with `write` and `edit`, and keep `cat`, redirection and heredocs out of the shell for that work. In a harness with other tool names, or one that reads files through the shell, edit that block before linking the file (to keep both versions, copy the file and edit the copy).
- `coding-rules`, `adhd-brief` and `i-have-adhd` set `disable-model-invocation: true`. In agent-cli they stay out of the catalog but can still be preloaded by an agent or sent with `/skill:NAME`. Other harnesses may treat the key differently or ignore it.
- The `reimagine` skill suggests separate delegated tasks for its prototypes, and the `codex-image` skill needs the Codex CLI.
- agent-guard also has hooks for Claude Code and Codex CLI (see its [supported harnesses](https://github.com/agentnative-labs/agent-guard#supported-harnesses)). The [guard roles](#guard-roles) example is keyed by this repository's agent names, which do not exist there, so sessions get `default_role` unless you map your own agent names. Codex CLI has one role for every session on the machine.

I use these with agent-cli only; the paths above come from each tool's documentation and I have not tested them there.

## Credits and licenses

My files are under the MIT [LICENSE](LICENSE). Third-party skills keep their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and in the `LICENSE` files inside the skill directories. The instruction style of AGENTS.md used [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) as reference material.
