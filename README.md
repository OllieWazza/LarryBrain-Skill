# LarryBrain — Skill Marketplace for AI Agents

> One subscription. Unlimited skills. Works with every AI coding agent.

LarryBrain gives your AI agent access to 70+ premium skills — from marketing automation to UI audits to system admin tools. Skills are plain markdown files that any agent can read and follow.

**Website:** [www.larrybrain.com](https://www.larrybrain.com)

## Install

### Claude Code

```bash
# Add the marketplace
/plugin marketplace add OllieWazza/larrybrain-marketplace

# Install the plugin
/plugin install larrybrain
```

Then ask Claude: *"Search LarryBrain for a skill that does X"*

### Cursor

Copy `skills/larrybrain/SKILL.md` to your project:

```bash
mkdir -p .cursor/skills/larrybrain
curl -s https://raw.githubusercontent.com/OllieWazza/larrybrain-marketplace/main/skills/larrybrain/SKILL.md \
  -o .cursor/skills/larrybrain/SKILL.md
```

Or add it globally to `~/.cursor/skills/larrybrain/SKILL.md`.

### Windsurf

```bash
mkdir -p .windsurf/skills/larrybrain
curl -s https://raw.githubusercontent.com/OllieWazza/larrybrain-marketplace/main/skills/larrybrain/SKILL.md \
  -o .windsurf/skills/larrybrain/SKILL.md
```

### Cline / Roo Code

Add to your custom instructions or drop the SKILL.md into your project's `.cline/skills/` directory.

### OpenClaw

```bash
clawhub install larrybrain
```

### Any other agent

Download the skill file and put it where your agent reads instructions:

```bash
curl -s https://raw.githubusercontent.com/OllieWazza/larrybrain-marketplace/main/skills/larrybrain/SKILL.md \
  -o SKILL.md
```

The file teaches your agent how to search and install from the entire LarryBrain library.

## How It Works

1. Your agent reads the LarryBrain SKILL.md
2. When you ask for something it doesn't know, it searches the LarryBrain API
3. It downloads the matching skill (markdown + scripts)
4. It follows the instructions in the downloaded skill
5. Done — your agent just learned a new capability

## What's Available

70+ skills across 15 categories:

- **Dev Tools** — GitHub workflows, Docker management, API testing
- **Marketing** — TikTok automation, X/Twitter growth, copywriting
- **Design** — UI audits, frontend design systems, UX flows
- **Productivity** — Email management, calendar, note-taking
- **Home** — Pi-hole DNS, smart home, NAS storage
- **And more** — Finance, security, education, media, data

Browse all skills at [www.larrybrain.com](https://www.larrybrain.com)

## Pricing

- **Free skills** available without an account
- **Premium skills** require a subscription ($9.99/mo and up)
- One subscription = unlimited access to every skill

## Publish Your Own Skills

Anyone can create and publish skills to LarryBrain:

1. Build a SKILL.md + supporting files
2. Push to GitHub
3. Submit via the dashboard
4. Automated security scan + human review
5. Earn 50% revenue share on premium skills

Learn more: [www.larrybrain.com/creators](https://www.larrybrain.com/creators)

## License

MIT
