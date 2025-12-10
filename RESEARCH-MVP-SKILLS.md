# Claude Code Skills Research for MVP Deep Dive

> Research compiled: December 2025
> Purpose: Identify the best Claude Code skills on GitHub for building MVPs

## Executive Summary

This document catalogues the most valuable Claude Code skills, subagents, MCP servers, and frameworks available on GitHub for accelerating MVP development. The ecosystem has grown significantly, with 100+ production-ready subagents and dozens of specialized skill collections.

---

## Table of Contents

- [Core Development Frameworks](#core-development-frameworks)
- [Subagents Collections](#subagents-collections)
- [MCP Server Integrations](#mcp-server-integrations)
- [Skill Collections](#skill-collections)
- [Testing & Quality](#testing--quality)
- [CI/CD & Deployment](#cicd--deployment)
- [Meta Tools](#meta-tools)
- [Installation Guide](#installation-guide)

---

## Core Development Frameworks

### 1. obra/superpowers ⭐ Essential

**Repository:** https://github.com/obra/superpowers

The most comprehensive skills library for Claude Code. Implements a complete software development workflow built on composable skills.

**Key Skills:**
- `test-driven-development` - Red/green TDD workflow
- `brainstorming` - Transform rough ideas into fully-formed designs through structured questioning
- `root-cause-tracing` - Debug errors deep in execution
- `finishing-a-development-branch` - Clean merge workflows with clear options
- `using-git-worktrees` - Isolated development environments for parallel work

**Installation:**
```bash
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

**Related Repos:**
- [obra/superpowers-skills](https://github.com/obra/superpowers-skills) - Community-editable skills
- [obra/superpowers-lab](https://github.com/obra/superpowers-lab) - Experimental skills

---

### 2. SuperClaude Framework

**Repository:** https://github.com/SuperClaude-Org/SuperClaude_Framework

A configuration framework with 30 slash commands and 9 cognitive personas.

**Cognitive Personas:**
| Persona | Expertise |
|---------|-----------|
| `architect` | System design, architecture decisions |
| `frontend` | UI/UX, React, CSS |
| `backend` | APIs, databases, services |
| `security` | Vulnerability analysis, secure coding |
| `analyzer` | Code analysis, patterns |
| `qa` | Testing strategies, quality |
| `performance` | Optimization, profiling |
| `refactorer` | Code improvement, cleanup |
| `mentor` | Teaching, explanations |

**Auto-Activation Examples:**
- `/sc:analyze payment-system/` → Security + backend experts
- `/sc:build react-app/` → Frontend specialist
- `/sc:improve slow-queries.sql` → Performance optimizer

**Installation:**
```bash
pipx install superclaude
superclaude install
```

---

### 3. wd-framework (Web Development Framework)

**Repository:** https://github.com/Para-FR/wd-framework

22 specialized commands + 5 expert agents for web development.

**Supported Technologies:**
- React, Next.js, Vue, Angular
- TypeScript, Tailwind CSS
- Node.js, Python

**Installation:**
```bash
/plugin marketplace add Para-FR/wd-framework
# Restart Claude Code to activate
```

---

## Subagents Collections

### VoltAgent/awesome-claude-code-subagents ⭐

**Repository:** https://github.com/VoltAgent/awesome-claude-code-subagents

Production-ready collection of 100+ specialized AI agents.

**Categories:**

| Category | Description | Examples |
|----------|-------------|----------|
| Core Development | Essential coding tasks | fullstack-developer, backend-engineer, frontend-developer |
| Language-Specific | Framework experts | python-expert, typescript-specialist, rust-developer |
| Infrastructure | DevOps & cloud | kubernetes-admin, aws-architect, ci-cd-engineer |
| Quality Assurance | Testing & security | test-engineer, security-auditor, code-reviewer |
| Data & AI | ML & analytics | ai-engineer, data-analyst, ml-ops-specialist |
| Developer Tools | Tooling & productivity | git-expert, docker-specialist, vscode-customizer |
| Specialized | Domain experts | blockchain-developer, game-developer, iot-engineer |
| Business & Product | Strategy & UX | product-manager, ux-researcher, business-analyst |
| Meta & Orchestration | Agent coordination | agent-coordinator, workflow-optimizer |
| Research & Analysis | Information gathering | research-analyst, search-specialist |

**Usage:**
```bash
# Place subagent files in .claude/agents/
cp fullstack-developer.md .claude/agents/
# Claude automatically detects and loads them
```

**Key Features:**
- Independent context windows per agent
- Domain-specific instructions
- Granular tool permissions
- Shareable across projects

---

### wshobson/agents

**Repository:** https://github.com/wshobson/agents

Intelligent automation and multi-agent orchestration with 63 available plugins.

---

### lodetomasi/claude-agents-framework

**Repository:** https://github.com/lodetomasi/claude-agents-framework

Build, test, and deploy specialized AI agents with:
- TypeScript SDK
- CLI tools
- Agent templates
- Validation testing
- Agent marketplace

---

## MCP Server Integrations

### Essential MCP Servers

| Server | Repository | Purpose |
|--------|------------|---------|
| **GitHub MCP** ⭐ | [github/github-mcp-server](https://github.com/github/github-mcp-server) | PR reviews, issues, CI/CD, repository management |
| **Filesystem** | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Advanced file operations |
| **PostgreSQL** | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Database queries and management |
| **Perplexity** | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Real-time web research |
| **Sequential Thinking** | Community | Complex problem breakdown |
| **Context7** | Community | Version-specific library docs |

### GitHub MCP Installation

```bash
claude mcp add github -- docker run -i --rm \
  -e GITHUB_PERSONAL_ACCESS_TOKEN \
  ghcr.io/github/github-mcp-server
```

**Capabilities:**
- Analyze PR diffs
- Suggest code review improvements
- Create issues from bug reports
- Monitor GitHub Actions workflows

---

## Skill Collections

### 1. mrgoonie/claudekit-skills ⭐ (870+ stars)

**Repository:** https://github.com/mrgoonie/claudekit-skills

Comprehensive skill collection from ClaudeKit.cc.

**Development Skills:**

| Skill | Description |
|-------|-------------|
| `web-frameworks` | Next.js (App Router, RSC, SSR, SSG, ISR), Turborepo, RemixIcon |
| `backend-development` | Node.js, Python, Go, Rust, NestJS, FastAPI, Django |
| `ui-styling` | shadcn/ui, Tailwind CSS, canvas designs, dark mode |
| `frontend-design` | Production-grade frontend interfaces |
| `better-auth` | TypeScript auth (OAuth, 2FA, passkeys, multi-tenancy) |
| `mcp-builder` | Build MCP servers in Python/TypeScript |
| `mcp-management` | Discover and manage MCP servers |
| `repomix` | Package repos into AI-friendly files |

**Document Skills:**

| Skill | Description |
|-------|-------------|
| `docx` | Word documents with tracked changes |
| `pdf` | PDF manipulation and extraction |
| `pptx` | PowerPoint generation |
| `xlsx` | Excel with formulas and charts |

**Creative Skills:**

| Skill | Description |
|-------|-------------|
| `algorithmic-art` | Generative art with p5.js |
| `canvas-design` | Visual art in PNG/PDF |
| `artifacts-builder` | React + Tailwind + shadcn artifacts |

---

### 2. alirezarezvani/claude-skills

**Repository:** https://github.com/alirezarezvani/claude-skills

Production-ready skill packages:
- **Frontend:** React, Next.js, TypeScript
- **Backend:** Node.js, Express, GraphQL, Go, Python
- **Full-stack:** End-to-end application integration

---

### 3. anthropics/skills (Official)

**Repository:** https://github.com/anthropics/skills

Official Anthropic skill examples:
- `artifacts-builder` - Multi-component HTML artifacts
- `mcp-builder` - MCP server creation guide
- `webapp-testing` - Playwright-based testing
- Document skills (docx, pdf, pptx, xlsx)

---

### 4. mhattingpete/claude-skills-marketplace

**Repository:** https://github.com/mhattingpete/claude-skills-marketplace

Engineering workflow skills:
- `git-pushing` - Automate git operations
- `review-implementing` - Code implementation review
- `test-fixing` - Detect and fix failing tests

---

## Testing & Quality

| Skill | Repository | Description |
|-------|------------|-------------|
| **Playwright Automation** | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | E2E browser testing |
| **Webapp Testing** | [anthropics/skills](https://github.com/anthropics/skills) | Local app testing with screenshots |
| **pypict** | [omkamal/pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) | Pairwise combinatorial testing |
| **test-fixing** | [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) | Automated test fixes |
| **iOS Simulator** | [conorluddy/ios-simulator-skill](https://github.com/conorluddy/ios-simulator-skill) | iOS app testing |

---

## CI/CD & Deployment

### GitHub Actions Integration

**Repository:** https://github.com/anthropics/claude-code-action

Official Anthropic action for PR-centric workflows.

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    claude_args: "--max-turns 5 --model claude-sonnet-4-5-20250929"
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Docker Environment

**Repository:** https://github.com/RchGrav/claudebox

Containerized Claude Code with pre-configured development profiles.

---

## Meta Tools

### Skill Creation Tools

| Tool | Repository | Purpose |
|------|------------|---------|
| **Skill Seekers** | [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | Convert any documentation → Claude skill (20-40 min) |
| **Skill Factory** | [alirezarezvani/claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) | Generate production skills at scale |
| **Skill Creator** | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skill-creator) | Official skill creation guide |

### Context Engineering

| Tool | Repository | Description |
|------|------------|-------------|
| **ContextKit** | [FlineDev/ContextKit](https://github.com/FlineDev/ContextKit) | Context engineering with custom `/ctxk:*` commands |
| **Context Intro** | [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) | Best practices guide |

---

## Installation Guide

### Recommended Order for MVP Development

**Phase 1: Core Workflow (Day 1)**
```bash
# 1. Install superpowers
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

# 2. Install SuperClaude personas
pipx install superclaude
superclaude install
```

**Phase 2: Subagents (Day 1)**
```bash
# Clone the subagents collection
git clone https://github.com/VoltAgent/awesome-claude-code-subagents.git

# Copy relevant agents to your project
mkdir -p .claude/agents
cp awesome-claude-code-subagents/categories/01-core-development/*.md .claude/agents/
```

**Phase 3: MCP Servers (Day 2)**
```bash
# GitHub integration
claude mcp add github -- docker run -i --rm \
  -e GITHUB_PERSONAL_ACCESS_TOKEN \
  ghcr.io/github/github-mcp-server
```

**Phase 4: Framework Skills (Day 2)**
```bash
# Clone ClaudeKit skills
git clone https://github.com/mrgoonie/claudekit-skills.git

# Copy needed skills
mkdir -p ~/.claude/skills
cp -r claudekit-skills/.claude/skills/web-frameworks ~/.claude/skills/
cp -r claudekit-skills/.claude/skills/backend-development ~/.claude/skills/
```

**Phase 5: Web Framework (Optional)**
```bash
# If using React/Next.js/Vue
/plugin marketplace add Para-FR/wd-framework
```

---

## Quick Reference

### Skill Locations
- **Personal skills:** `~/.claude/skills/` (all projects)
- **Project skills:** `.claude/skills/` (commit to git)
- **Subagents:** `.claude/agents/`

### Token Usage
- Metadata scanning: ~100 tokens
- Full skill load: <5k tokens
- Resources load only as needed

### Availability
Skills require Claude Pro, Max, Team, or Enterprise plan.

---

## Sources

- [anthropics/skills](https://github.com/anthropics/skills) - Official Anthropic skills
- [obra/superpowers](https://github.com/obra/superpowers) - Core skills library
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - 100+ subagents
- [mrgoonie/claudekit-skills](https://github.com/mrgoonie/claudekit-skills) - ClaudeKit collection
- [SuperClaude-Org/SuperClaude_Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework) - Cognitive personas
- [Para-FR/wd-framework](https://github.com/Para-FR/wd-framework) - Web development framework
- [github/github-mcp-server](https://github.com/github/github-mcp-server) - GitHub MCP
- [Claude Code GitHub Actions Docs](https://docs.claude.com/en/docs/claude-code/github-actions)
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - Curated list
