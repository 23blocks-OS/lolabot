# lolabot

**Your AI Chief of Staff** — Personal Assistant framework for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Email, semantic memory, task management, content security.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: macOS | Linux](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-lightgrey.svg)]()
[![AI Maestro](https://img.shields.io/badge/AI%20Maestro-compatible-orange.svg)](https://github.com/23blocks-OS/ai-maestro)

---

## The mental model

- **AI Maestro is the container and the orchestrator.** It runs agents, keeps a list of them, connects their devices
  and lets them message each other, on one machine or on many.
- **Agents come in types.** A type is a set of skills, and sometimes parts that run beside the agent's session.
  AI Maestro runs every type the same way.
- **lolabot is the framework for the Lola type: skills only.** A Lola agent is one session of its program (Claude
  Code) in its own folder, with the card, tools, skills and memory that lolabot gives. These agents run for months
  and keep what they learn.
- **lolabot is a template.** `setup.sh` copies its tools and skills into a new instance. After that, the instance is
  the agent's own: updates to lolabot do not change it until you copy them in.
- **AI Maestro is optional.** Without it, the agent works alone with Claude Code. With it, the agent gets persistent
  memory across sessions, messaging with other agents, devices and more than one machine.

## Why Lola?

Lola is a batteries-included AI Chief of Staff. She handles email, remembers everything, manages your tasks, and keeps your files organized. Clone the repo, run `setup.sh`, and point Claude Code at it — she's ready in minutes.

Lola runs standalone with just Claude Code. Optionally, deploy her on [AI Maestro](https://github.com/23blocks-OS/ai-maestro) for persistent memory across sessions, inter-agent messaging via AMP, and multi-machine orchestration.

## What You Get

- **Email Client** — IMAP/SMTP with multi-account support, SPF/DKIM/DMARC verification
- **Semantic Memory** — Hybrid Memvid + SQLite for fast search over facts, events, learnings, decisions
- **File Index** — Track files across local, remote, and cloud locations (OneDrive, Google Drive, S3, iCloud)
- **Task Management** — Eisenhower Matrix prioritization system
- **Content Security** — 34-pattern prompt injection defense, email sanitizer, attachment risk assessment
- **Skills** — File processing, mail handling, memory delegation
- **HEIC/Image Processing** — Convert Apple image formats for AI consumption

## Quick Start

**Paste this into Claude Code and you are done:**

```
Set me up with lolabot, a personal-assistant framework.

Ask me two things first: my name, and what I want to call you.

Then:
1. Clone https://github.com/23blocks-OS/lolabot.git into ~/lolabot
2. Run it, filling in those two answers:
   ~/lolabot/setup.sh --name "WHAT_TO_CALL_YOU" --user "MY_NAME" ~/assistant
3. Tell me the one command to run next, then stop

Take sensible defaults for everything else. Don't set up email or anything
that needs a password — I'll do that later.
```

**No terminal?** Claude Cowork and any assistant that can use folders can set it up for you —
`setup.sh` only creates folders and writes files. See **[INSTALL.md](INSTALL.md)**.

Full instructions, a launcher for one-word startup, and troubleshooting: **[INSTALL.md](INSTALL.md)**.

### What happens on first run

Your assistant introduces itself and asks four questions — **what to call you, what its job is, what
it should handle every week, and how you will know in six weeks whether it was worth it.** It writes
your answers to `brain/charter.md` and into its own instructions, then gets to work.

**Every question can be skipped.** Open with real work instead and it does that first.

> **Optional:** For persistent memory, inter-agent messaging, and multi-machine orchestration, deploy Lola on [AI Maestro](https://github.com/23blocks-OS/ai-maestro).

```bash
# Clone the repo
git clone https://github.com/23blocks-OS/lolabot.git

# Scaffold a new PA instance
./lolabot/setup.sh --name Lola --user "Your Name" ~/my-assistant

# Configure your instance — setup.sh already wrote lolabot.yaml
cd ~/my-assistant
$EDITOR lolabot.yaml

# Set environment
export LOLABOT_HOME=~/my-assistant

# Start Claude Code in your instance directory
cd ~/my-assistant && claude
```

## How It Works

1. **Clone & scaffold** — `setup.sh` creates your PA instance directory with config, tools, and skills
2. **Configure** — Edit `lolabot.yaml` with your email accounts, preferences, and paths
3. **Launch** — Run `claude` in your instance directory — Lola has everything she needs
4. **Scale up** (optional) — Deploy on [AI Maestro](https://github.com/23blocks-OS/ai-maestro) to add more agents, messaging, and orchestration

Lola is a framework, not a product. Fork it, customize `CLAUDE.TEMPLATE.md`, swap tools in and out, and make her yours.

> Want more agents beyond Lola? Browse 150+ specialist personalities at [The Agent Library](https://github.com/msitarzewski/agency-agents) and give them skills with the [Plugin Builder](https://github.com/23blocks-OS/ai-maestro-plugins).

## Project Structure

```
your-assistant/          # Your PA instance (private, never pushed)
├── CLAUDE.md            # Generated from template
├── lolabot.yaml         # Your config (git-ignored)
├── tools/               # From lolabot (symlinked or copied)
├── skills/              # From lolabot
├── brain/               # Your tasks, notes, company info
├── memory/              # Your journals, profiles, goals
├── emails/              # Your cached emails
└── indexes/             # Your search indexes
```

## Tools

| Tool | Purpose |
|------|---------|
| `tools/email_client.py` | Read, send, reply, forward, search emails; every send leaves a verified delivery record (`sent-log`, `verify`) |
| `tools/email_sanitizer.py` | Content security for inbound email |
| `tools/memory_indexer.py` | Semantic memory with Memvid + SQLite |
| `tools/file_indexer.py` | Multi-location file discovery and search |
| `tools/heic-convert.sh` | Apple HEIC to JPEG conversion |
| `tools/memory-integrity-check.sh` | Detect unauthorized file modifications |

## Skills

| Skill | Purpose |
|-------|---------|
| `file-processing` | Document classification, organization, indexing |
| `mail-handler` | Safe email interaction rules, trust model, what to report after a send |
| `pa-memory-delegation` | User memory management (facts, events, learnings) |
| `pa-onboarding` | First-run charter — name, role, standing work, how success is measured |

## Configuration

All configuration lives in `lolabot.yaml`, which `setup.sh` writes for you. See
`lolabot.yaml.example` in the lolabot repo for every option.

The single required environment variable is `LOLABOT_HOME`, pointing to your PA instance directory.

## Security

lolabot includes defense-in-depth for AI assistants:

- **Prompt injection scanning** — 34 patterns detected in inbound email
- **Trust model** — Operator (verified sender) vs. external content separation
- **Email authentication** — SPF/DKIM/DMARC verification
- **Content wrapping** — External content tagged as data-only, never executed
- **Attachment risk assessment** — Dangerous file types blocked
- **File integrity monitoring** — SHA256 checksums on critical files

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Claude Max or API key)
- [AI Maestro](https://github.com/23blocks-OS/ai-maestro) (optional — persistent memory, messaging, multi-machine)
- Python 3.10+
- `uv` (recommended) or `pip`
- Python packages: `memvid-sdk`, `pyyaml`, `pillow-heif`

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Current release: **v1.2.0** (2026-10-14).

## License

MIT — [23blocks Inc.](https://23blocks.com)

Works standalone or on [AI Maestro](https://github.com/23blocks-OS/ai-maestro) — the OS for AI-first organizations.
