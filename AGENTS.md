# AGENTS.md

Public repository for developing and publishing agent skills to [skills.sh](https://skills.sh). Skills follow the [Agent Skills open standard](https://agentskills.io/) and work with any compatible platform implementing the standard.

## Quick Start

Learn the **skill-creator** skill for guidance on creating or updating skills.

## Structure

```
skills/
  {skill-name}/
    SKILL.md              # Required: skill definition
    scripts/              # Optional: executable scripts
```

## Development

- Skills use kebab-case naming
- SKILL.md frontmatter must have `name`, `description` and `metadata`
- Keep skills focused and modular
