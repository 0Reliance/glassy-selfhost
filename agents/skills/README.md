# Skills

The agent guides, packaged as skills for agents that load skills (Claude Code, the Claude app,
Codex, Hermes and others that read `SKILL.md` folders).

| Skill | Use it when | Full guide |
|---|---|---|
| [glassy-install](glassy-install/SKILL.md) | A person asks you to install Glassy on their machine | [INSTALL.md](../INSTALL.md) |
| [glassy-setup](glassy-setup/SKILL.md) | Glassy is installed and needs first sign-in, your key, and an AI choice | [CONFIGURE.md](../CONFIGURE.md) |
| [glassy-agent](glassy-agent/SKILL.md) | You are reading or writing in someone's Glassy | [USE.md](../USE.md) |
| [glassy-troubleshoot](glassy-troubleshoot/SKILL.md) | Glassy won't start, can't be reached or signed in to, or something is missing | [TROUBLESHOOT.md](../TROUBLESHOOT.md) |

Start with **glassy-agent**: it is the one every agent needs, on our cloud as well as on a Glassy
the person runs. Each skill stands on its own and links to its full guide on GitHub for detail.

Copy a skill's folder into the place your agent reads skills from. On Windows, `~` means your user
folder (`C:\Users\<you>`).

| Agent | Where the folder goes |
|---|---|
| Claude Code | `~/.claude/skills/`, or `.claude/skills/` inside a project |
| Codex, Copilot CLI, Gemini CLI | `~/.agents/skills/` |
| The Claude app | Add the folder as a skill in the app's settings |
| Hermes | `~/.hermes/skills/<category>/`, for example `~/.hermes/skills/productivity/` |
| Other agents | The agent's own skills folder (check its documentation) |

More skills for particular jobs, and templates with the prompts agents follow, are in the
[skills library](https://github.com/0Reliance/glassy-skills/tree/main/agent-skills).
