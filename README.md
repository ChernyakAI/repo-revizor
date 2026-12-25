# Repo Revizor

English | [Русский](README.ru.md)

An AI agent skill for getting to know someone else's code. Give the agent a link to a repository, and it studies the project and builds an interactive HTML presentation: what the project is for, how it works, its strengths and weaknesses, how it compares with alternatives and who it suits.

There is no overall verdict: the report gives you the facts, the decision is yours.

## What it covers

- Purpose, features and how the project is put together
- Security, architecture, tests, documentation, build and release
- Dependencies and license
- Maintenance, community and trust

The repository is studied online: nothing is cloned, installed or run. The agent reads the parts it considers important rather than every file, so the result is an informed assessment, not a security guarantee.

## What's inside

Instructions for the agent and an HTML page template. There are no scripts to run and nothing to install besides the skill itself. The agent reads the repository with whatever access it already has. If it needs a helper command, it writes one on the spot, under your environment's usual permission rules.

The page template contains JavaScript for navigation; it runs only in the browser and cannot load anything from the network.

## Installation

Download this repository and copy the `skills/repo-revizor` folder to your agent's skills directory. For example:

| Environment | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| DeepSeek Harness | `~/.dsh/skills/` or `~/.agents/skills/` |

## Usage

Ask your agent and give it a link:

- "Audit this repository: `<link>`" for a full audit.
- "Quickly check this repository: `<link>`" for purpose, security, license and maintenance only.

Or call the skill by name, for example in Claude Code:

```text
/repo-revizor <link>
```

The report is saved to `repo-audits/<owner>-<repository>/<date>/report.html` in the current directory.

## What is sent where

The agent sends requests to the service that hosts the repository. In a full audit it also searches the web for alternatives and reviews and, for public repositories, checks dependency names and versions against the OSV vulnerability database. For private repositories the agent is instructed not to send their contents, names or dependencies to other services. The finished report works offline and loads nothing.

## Security notice

- **Untrusted content.** A repository may contain hidden instructions for AI agents. The skill tells the agent to treat everything it reads as data, but this is only an instruction, not a technical barrier. Keep command confirmation on and read a command before you allow it.
- **Private projects.** Everything the agent reads is passed to the model it runs on. If that is a cloud model, check that its provider's terms suit you before auditing private code.
- **Before you run anything.** A good report does not prove that a project is safe. Check what you are going to install yourself, and try unfamiliar code in an isolated environment without access to important files and keys.

## License

[MIT](LICENSE). You may share the reports you create freely, without attaching the license text.
