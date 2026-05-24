# claude-skills

A collection of [Claude Code](https://claude.ai/code) skills by [@giandemoncell-prog](https://github.com/giandemoncell-prog).

## Skills

### [remote-setup](./remote-setup/)
Configure full remote access for a new machine: SSH server, Tailscale VPN, Wake-on-LAN, SSH keys, and helper scripts.

```bash
claude skill install https://github.com/giandemoncell-prog/claude-skill-remote-setup
```

**Triggers:** "set up remote access on my new PC", "configure SSH on the new Linux box", "add this machine to my remote setup"

---

### [claude-code-setup](./claude-code-setup/)
Guided first-time setup of Claude Code: installation, API key, CLAUDE.md, settings, memory system, plugins.

```bash
claude skill install https://github.com/giandemoncell-prog/claude-skill-claude-code-setup
```

**Triggers:** "set up Claude Code on this new machine", "configure Claude Code for the first time", "help me get started with Claude Code"

---

## Install all skills at once

```bash
claude skill install https://github.com/giandemoncell-prog/claude-skill-remote-setup
claude skill install https://github.com/giandemoncell-prog/claude-skill-claude-code-setup
```

## About Claude Code skills

Skills are Markdown instruction sets that extend Claude Code's capabilities. When a matching request is detected, Claude loads the skill and follows its workflow. Each skill lives in a `SKILL.md` file with YAML frontmatter declaring its name, trigger description, and required tools.

More info: [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)

## License

MIT
