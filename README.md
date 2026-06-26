# Amin's Agent Skills

A collection of agent skills for improving AI code generation quality.

[![skills.sh](https://skills.sh/b/amin-bake/amins-agent-skills)](https://skills.sh/amin-bake/amins-agent-skills)

## Installation

```bash
npx skills add amin-bake/amins-agent-skills
```

## Available Skills

### unslop

Zero-slop TypeScript in Next.js — eliminates `isRecord`, `as any`, and unnecessary runtime guards; enforces Zod-first validation with strict typing.

**Use when:**
- Generating or editing TypeScript in Next.js projects
- Refactoring code that uses `isRecord`, `as any`, or excessive runtime guards
- Setting up strict type safety in a new project
- Reviewing code for type-safety anti-patterns

## Usage

Once installed, the agent will automatically apply these skills when relevant tasks are detected.

```
Review this component for type safety issues
```

```
Set up Zod validation for my API route
```

## Skill Structure

Each skill contains:
- `SKILL.md` — Instructions and guidelines for the agent

## License

MIT
