# Skill Style Checklist

Use this checklist when creating or reviewing skills or agent instruction documents.

## Structure

- [ ] Essential structure follows: frontmatter → main content → critical rules
- [ ] YAML frontmatter present for skills (name + description required)
- [ ] Metadata includes version and author (SHOULD)
- [ ] Description includes triggering contexts and use cases
- [ ] Markdown headers used for section boundaries
- [ ] No deep nesting (prefer h1-h3, avoid h4+)
- [ ] Sequential flow maintained (flat hierarchy, no conditional document structure)
- [ ] Optional YAML blocks used for structured config when needed
- [ ] YAML blocks use flat structure (no top-level keys)

## Language

- [ ] Imperative mood used for instructions ("Analyze data" not "You should analyze")
- [ ] RFC 2119 keywords used for requirement levels (MUST/SHOULD/MAY/MUST NOT)
- [ ] Telegraphic reductions applied appropriately (dropped articles/auxiliaries)
- [ ] Semantic line breaks (one clause per line)
- [ ] Sentences target 20 words maximum

## Content Patterns

- [ ] Tables used for parameter/option descriptions
- [ ] Code fences used for specialized formats (BNF, YAML, schemas)
- [ ] Examples included for key patterns
- [ ] Before/after comparisons shown where helpful

## Formatting

- [ ] **Bold** used for emphasis and labels
- [ ] `Inline code` used for technical references (files, parameters, commands)
- [ ] _Italics_ used sparingly for subtle emphasis
- [ ] Blockquotes used minimally for notes/warnings

## Scannability

- [ ] Visual chunking applied (consistent spacing between sections)
- [ ] Keywords are prominent (ALL CAPS for RFC 2119)
- [ ] Section purposes immediately clear from headers
- [ ] No walls of text (paragraphs broken into clauses/lists)
- [ ] Critical information extractable at-a-glance

## Token Efficiency

- [ ] Unnecessary prose removed
- [ ] Verbose phrases replaced with keywords
- [ ] Structured notation preferred over prose explanations
- [ ] No duplicate information
- [ ] Examples concise and focused

## Skill-Specific (for SKILL.md files)

- [ ] Bundled resources referenced from SKILL.md
- [ ] References indicated with clear "when to load" guidance
- [ ] Scripts tested and working
- [ ] Assets properly organized (scripts/, references/, assets/)
- [ ] No extraneous documentation files (README, CHANGELOG, etc.)
- [ ] Progressive disclosure pattern followed (keep SKILL.md under 500 lines)
