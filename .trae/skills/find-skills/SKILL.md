---
name: "find-skills"
description: "Helps discover and install specialized agent skills from the open ecosystem. Invoke when user asks 'how do I do X' or wants to find a skill for a task."
---

# Find Skills

This skill helps you discover and install skills from the open agent skills ecosystem.

## When to Use

Use this skill when the user:
- Asks "how do I do X" where X might be a common task with an existing skill
- Says "find a skill for X" or "is there a skill for X"
- Asks "can you do X" where X is a specialized capability
- Expresses interest in extending agent capabilities
- Wants to search for tools, templates, or workflows
- Mentions they wish they had help with a specific domain (design, testing, deployment, etc.)

## What is the Skills CLI?

The Skills CLI (`npx skills`) is the package manager for the open agent skills ecosystem. Skills are modular packages that extend agent capabilities with specialized knowledge, workflows, and tools.

## Key Commands

- `npx skills find [query]` - Search for skills interactively or by keyword
- `npx skills add <package>` - Install a skill
- `npx skills list` - List installed skills
- `npx skills check` - Check for updates
- `npx skills update` - Update installed skills

## How to Search for Skills

When the user asks for a skill, follow these steps:

1. **Understand the task**: What is the user trying to accomplish?
2. **Formulate search query**: Use relevant keywords
3. **Search using Skills CLI**: Run `npx skills find [query]`
4. **Present results**: Show the user what was found
5. **Offer to install**: Ask if they want to install any of the found skills

## Example Workflow

**User**: "I need to work with PDF files"

**Agent**: "Let me search for PDF-related skills for you..."
```bash
npx skills find pdf
```

**Agent**: "I found several PDF-related skills:
- pdf: PDF manipulation and form filling
- docx: Word document processing
- xlsx: Excel spreadsheet handling

Would you like me to install any of these?"

## Popular Skill Categories

- **Web Development**: react, nextjs, typescript, tailwind
- **Testing**: jest, playwright, e2e
- **DevOps**: deploy, docker, kubernetes, ci-cd
- **Documentation**: docs, readme, changelog, api-docs
- **Code Quality**: review, lint, refactor, best-practices
- **Design/Accessibility**: ui, ux, design-system, accessibility
- **Office Documents**: pdf, docx, xlsx, pptx

## Safety Note

Always review skills before installing them. Check:
- Source repository
- Number of installs/stars
- Security audits (when available)
- Readme and documentation

## Official Skills Repository

https://skills.sh/ - Browse and discover skills

https://github.com/vercel-labs/skills - Official Vercel skills repository
