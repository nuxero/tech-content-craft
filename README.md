# tech-content-craft

An [agent skill](https://github.com/nuxero/tech-content-craft) for drafting and reviewing technical blog posts with a structured, opinionated workflow.

## What It Does

This skill guides AI coding agents to:

- **Draft** tech blog posts following a problem → solution → demo → best practices narrative arc
- **Review** existing posts and produce a revised draft alongside a change log explaining every edit

## Key Principles

- One main idea per post, max 3 supporting ideas
- 5-6 sections with natural transitions
- Bullets and mermaid diagrams over walls of text
- Code snippets always preceded by prose explanation, with inline comments referencing it
- Tangential procedures linked, not explained inline
- Concepts defined on first introduction

## Installation

Add this skill to your agent's skills directory. For example:

```bash
# Clone into your skills folder
git clone https://github.com/hectorzelaya/tech-content-craft.git ~/.kiro/skills/tech-content-craft
```

Or add as a git submodule in a project:

```bash
git submodule add https://github.com/hectorzelaya/tech-content-craft.git .kiro/skills/tech-content-craft
```

## Usage

Once installed, trigger the skill by asking your agent to:

- "Draft a blog post about [topic]"
- "Review this blog post draft"
- "Outline a tech article on [topic]"

## License

MIT — see [LICENSE](LICENSE) for details.
