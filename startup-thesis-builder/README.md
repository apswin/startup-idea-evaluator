# startup-thesis-builder

A Claude skill that stress-tests early-stage startup ideas and produces a VC-facing strategy doc and a scrollable pitch-deck narrative.

**Home:** https://github.com/apswin/startup-idea-evaluator

## What's in here

```
startup-thesis-builder/
├── SKILL.md                  ← the master recipe (start here)
├── README.md                 ← you are here
├── CHANGELOG.md              ← edit this when you update the skill
├── references/
│   ├── style-rules.md        ← the dash ban + prose tone rules
│   ├── pitfalls.md           ← the recurring traps and graveyards
│   ├── risk-framework.md     ← the canonical risk set + kill criteria
│   ├── research-checklist.md ← what to web-search and how
│   └── design-system.md      ← the visual identity for outputs
├── templates/
│   ├── strategy-doc-template.html  ← VC brief template
│   └── pitch-deck-template.html    ← scrollable pitch template
└── examples/
    ├── persona-output.md
    ├── strategy-doc-context-layer.html  ← a real worked example
    └── pitch-deck-context-layer.html
```

## How to install on Claude.ai

1. Make sure you're on Pro, Max, Team, or Enterprise and have Code Execution enabled.
2. Zip this folder so its root is `startup-thesis-builder/` (not nested inside another folder).
3. In Claude.ai, go to Settings → Capabilities → Skills → "+" → upload the zip.
4. In any chat, mention the skill or start describing a startup idea and Claude should invoke it automatically based on the description match.

If Claude doesn't pick it up, you can invoke it explicitly:
> "Use the startup-thesis-builder skill on this idea: [your idea]"

## How to use it

Start with a raw idea, however unformed. Claude will ask the brutality setting (brutal / balanced / encouraging), then walk you through four phases:

1. Persona research and pain mapping
2. Stress-test against the graveyard
3. Sharpen the wedge
4. Produce the documents (strategy doc + pitch deck)

You confirm at each phase before moving to the next. The final outputs are a VC-facing HTML strategy doc and a scrollable HTML pitch deck, both designed to print to PDF cleanly.

## How to update the skill

The skill gets sharper as you use it on more ideas. After each run:

- **New trap observed?** Add to `references/pitfalls.md`.
- **New persona pattern?** Add to `examples/persona-output.md`.
- **AI-slop tells creeping in?** Add to `references/style-rules.md`.
- **New competitive category to watch?** Add to `references/pitfalls.md` or a new reference file.
- **Bigger changes to the flow?** Edit `SKILL.md` directly.

Whenever you make a change, add a line to `CHANGELOG.md`. Re-zip the folder and re-upload to Claude.ai. The new version replaces the old.

## Author

You. Built collaboratively with Claude in a long conversation about the "Context Layer" idea in May 2026.
