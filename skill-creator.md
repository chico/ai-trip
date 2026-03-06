---
name: skill-creator
description: Guidelines for creating effective AI skills for the Papayo codebase. Use when needing to create new skills, modify existing skills, or understand the skill structure and best practices. Triggers when working with .agents/skills/ directory.
---

# Skill Creator Guide

This skill provides guidance for creating effective skills that work with any AI assistant.

---

## What Are Skills

Skills are modular, self-contained packages that extend AI capabilities by providing specialized knowledge, workflows, and tools. Think of them as "onboarding guides" for specific domains or tasks—they transform an AI from a general-purpose agent into a specialized agent equipped with procedural knowledge.

### What Skills Provide

- **Specialized workflows** - Multi-step procedures for specific domains
- **Tool integrations** - Instructions for working with specific file formats or APIs
- **Domain expertise** - Company-specific knowledge, schemas, business logic
- **Bundled resources** - Scripts, references, and assets for complex tasks

---

## Core Principles

### Concise is Key

The context window is limited. Skills share space with system prompts, conversation history, other skills, and user requests.

**Default assumption:** The AI is already smart. Only add context it doesn't already have.

**Challenge each piece of information:**

- "Does the AI really need this explanation?"
- "Does this paragraph justify its token cost?"

Prefer concise examples over verbose explanations.

### Set Appropriate Degrees of Freedom

Match the level of specificity to the task's fragility and variability:

- **High freedom (text-based instructions):** Use when multiple approaches are valid, decisions depend on context, or heuristics guide the approach
- **Medium freedom (pseudocode or scripts with parameters):** Use when a preferred pattern exists, some variation is acceptable
- **Low freedom (specific scripts, few parameters):** Use when operations are fragile and error-prone, consistency is critical

Think of it as exploring a path: a narrow bridge with cliffs needs specific guardrails (low freedom), while an open field allows many routes (high freedom).

---

## Anatomy of a Skill

Every skill consists of a required SKILL.md file and optional bundled resources:

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter metadata (required)
│   │   ├── name: (required)
│   │   ├── description: (required)
│   │   └── related_skills: (optional)
│   └── Markdown instructions (required)
└── Bundled Resources (optional)
    ├── scripts/          - Executable code (Python/Bash/etc.)
    ├── references/       - Documentation loaded into context as needed
    └── assets/           - Files used in output (templates, icons, etc.)
```

### SKILL.md (required)

Every SKILL.md consists of:

**Frontmatter (YAML):** Contains name and description fields (required), plus optional related_skills. Only name and description are read by AI to determine when the skill triggers, so be clear about what the skill is and when it should be used.

**Body (Markdown):** Instructions and guidance for using the skill. Only loaded AFTER the skill triggers.

### Bundled Resources (optional)

**Scripts (scripts/)**
Executable code for tasks that require deterministic reliability or are repeatedly rewritten.

- When to include: When the same code is rewritten repeatedly or deterministic reliability is needed
- Benefits: Token efficient, deterministic, may be executed without loading into context
- Note: Scripts may still need to be read for patching or environment-specific adjustments

**References (references/)**
Documentation loaded as needed into context to inform the AI's process.

- When to include: For documentation that should be referenced while working
- Examples: Database schemas, API documentation, domain knowledge, company policies
- Benefits: Keeps SKILL.md lean, loaded only when needed
- Best practice: If files are large (>10k words), include grep search patterns in SKILL.md
- **Avoid duplication:** Information should live in either SKILL.md or references, not both

**Assets (assets/)**
Files not intended to be loaded into context, but used within the output.

- When to include: When the skill needs files for final output
- Examples: Templates, images, icons, boilerplate code, fonts
- Benefits: Separates output resources from documentation

### What to NOT Include

Do NOT create extraneous documentation:

- README.md
- INSTALLATION_GUIDE.md
- QUICK_REFERENCE.md
- CHANGELOG.md
- etc.

The skill should only contain information needed for an AI agent to do the job. No auxiliary context about creation process, setup procedures, or user-facing docs.

---

## Progressive Disclosure Design Principle

Skills use a three-level loading system:

1. **Metadata (name + description)** - Always in context (~100 words)
2. **SKILL.md body** - When skill triggers (<5k words)
3. **Bundled resources** - As needed by AI (unlimited, scripts can run without context)

### Progressive Disclosure Patterns

Keep SKILL.md body under 500 lines. Split content into separate files when approaching this limit.

**Pattern 1: High-level guide with references**

```markdown
## Quick start

Extract text with pdfplumber:
[code example]

## Advanced features

- **Form filling**: See [FORMS.md](references/FORMS.md) for complete guide
- **API reference**: See [REFERENCE.md](references/REFERENCE.md) for all methods
```

**Pattern 2: Domain-specific organization**

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── references/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    └── product.md (API usage, features)
```

**Pattern 3: Conditional details**

```markdown
## DOCX Processing

### Creating documents

Use docx-js for new documents. See [DOCX-JS.md](references/DOCX-JS.md).

### Editing documents

For simple edits, modify the XML directly.

**For tracked changes**: See [REDLINING.md](references/REDLINING.md)
**For OOXML details**: See [OOXML.md](references/OOXML.md)
```

**Important guidelines:**

- Avoid deeply nested references - Keep references one level deep from SKILL.md
- Structure longer reference files - For files >100 lines, include a table of contents
- Don't duplicate info between SKILL.md and references

---

## Skill Creation Process

### Step 1: Understanding the Skill

Understand concrete examples of how the skill will be used. Ask questions like:

- "What functionality should this skill support?"
- "Can you give examples of how this skill would be used?"
- "What would trigger this skill?"

### Step 2: Planning Reusable Contents

Analyze each example to create reusable resources:

- **Scripts:** For code that's rewritten repeatedly
- **References:** For schemas, documentation, domain knowledge
- **Assets:** For templates, boilerplate files

### Step 3: Creating the Skill

Create the directory structure:

```bash
mkdir -p .agents/skills/<skill-name>/{scripts,references,assets}
```

Create SKILL.md with:

1. YAML frontmatter (name, description, related_skills)
2. Overview section
3. When to use section
4. Workflow/instructions
5. References to bundled resources

### Step 4: Writing SKILL.md

**Writing Guidelines:** Always use imperative/infinitive form.

**Frontmatter:**

```yaml
---
name: skill-name
description: What the skill does. Use when specific trigger conditions.
related_skills:
  - related-skill-1
  - related-skill-2
---
```

**Description Best Practices:**

- Include what the Skill does
- Include specific triggers/contexts for when to use it
- Include all "when to use" information here (not in body)
- Example: "Comprehensive document creation and editing. Use when working with .docx files for: (1) Creating docs, (2) Editing content, (3) Tracked changes..."

**Body Structure:**

- Overview
- When to use (brief reminder)
- Main workflow/instructions
- Examples
- Related resources

### Step 5: Syncing

Run the sync script to propagate to all AI tools:

```bash
pnpm sync:ai-config
```

---

## Example Skill Template

````markdown
---
name: example-skill
description: Does X. Use when Y happens or Z condition is met.
related_skills:
  - related-skill-name
---

## Overview

Brief explanation of what this skill enables.

## When to Use

- Situation 1: Description
- Situation 2: Description

## Workflow

1. Step one with details
2. Step two with details
3. Step three with details

## Example

```typescript
// Code example showing the pattern
```
````

## Related Resources

- [Detailed Guide](references/guide.md) - For complex scenarios
- [Helper Script](scripts/helper.sh) - For automation
- [Template](assets/template.txt) - Starting point

```

---

## Skill Maintenance

### Updating Skills

After testing a skill on real tasks:
1. Notice struggles or inefficiencies
2. Identify how SKILL.md or bundled resources should be updated
3. Implement changes
4. Run `pnpm sync:ai-config` to propagate changes
5. Test again

### Version Control

- Commit skill changes with descriptive messages
- Skills are part of the codebase
- Other developers can see and improve skills

---

## Best Practices Summary

✅ DO:
- Keep SKILL.md concise (<500 lines)
- Use references for detailed info
- Include clear triggers in description
- Provide concrete examples
- Test skills on real tasks

❌ DON'T:
- Create README.md or auxiliary docs
- Duplicate info between SKILL.md and references
- Include setup/testing procedures
- Write user-facing documentation
- Make skills too verbose
```
