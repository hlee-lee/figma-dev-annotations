# Figma Dev Annotations — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that collaboratively generates and applies high-signal developer annotations as Figma comments. Focuses on behavior, structure, and system logic — not visual specs already visible in Dev Mode.

## What It Does

- Walks you through a guided intake to define behavior, logic, and edge cases
- Posts annotations directly as Figma comments via the REST API
- Writes like a senior product designer leaving notes for a dev

## Requirements

- [Claude Code](https://claude.ai/code)
- [Figma MCP server](https://github.com/nichochar/figma-mcp) connected in Claude Code
- Figma personal access token

## Installation

Copy the `.claude/skills/` folder into your project:

```bash
# Clone this repo
git clone https://github.com/hlee-lee/figma-dev-annotations.git

# Copy the skill into your project
cp -r figma-dev-annotations/.claude/skills/figma-dev-annotations your-project/.claude/skills/
```

Your project should look like:

```
your-project/
└── .claude/
    └── skills/
        └── figma-dev-annotations/
            └── SKILL.md
```

## Usage

In Claude Code:

```
/figma-dev-annotations [what to annotate]
```

## License

MIT
