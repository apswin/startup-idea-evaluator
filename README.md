# startup-idea-evaluator

**A Claude skill that turns a raw startup idea into a VC-ready strategy doc and a scrollable pitch deck. You describe the idea in a sentence. It does the research, stress-tests the thesis, and writes the documents.**

<!--
  ADD A SCREENSHOT HERE.
  Take a screenshot of the rendered strategy doc (open the example HTML in a browser),
  then on GitHub's web editor drag the image into this README. GitHub uploads it and
  inserts the link automatically. An image of the output is the single biggest thing
  that earns stars. Lead with it.
-->
![Example output: the Context Layer strategy doc](docs/example-screenshot.png)

> Live example: **[view the full strategy doc here](https://apswin.github.io/startup-idea-evaluator/)** (enable GitHub Pages first; see setup below)

---

## What it does

You bring a startup idea. The skill walks through four phases, checking in with you at each step:

1. **Persona research** maps who the real customer is, rates their pain with evidence, and finds where they already pay to solve it (including live Upwork job posts).
2. **Stress-test** surfaces the graveyard of failed attempts, names the existential risks, and builds falsification tests before you fall in love with the idea.
3. **Sharpen the wedge** finds the narrowest defensible version, the why-now, and the stage-one-to-stage-two expansion path.
4. **Produce the documents** outputs a VC-facing HTML strategy doc with colored flowcharts, TAM/SAM/SOM, a risk table, and an appendix; plus a scrollable pitch-deck narrative.

It defaults to brutal honesty. There's a toggle, brutal / balanced / encouraging, depending on whether you want it to pressure-test the idea or help you develop it first.

## Why it's different

- **It researches before it claims.** Every market figure is web-searched and cited. No hallucinated TAM.
- **It names the graveyard.** Most ideas repeat a known failure pattern. The skill knows the patterns and calls them out.
- **It produces real artifacts**, not bullet points. The output is a designed document you could send to an investor and a deck you could present.
- **It writes like a human.** No em dashes, no "in a world where," no AI slop. A style-rules file enforces it.

## Install (Claude.ai)

1. You need Claude Pro, Max, Team, or Enterprise with Code Execution enabled.
2. Zip the `startup-thesis-builder/` folder so the skill folder is the zip root.
3. In Claude.ai: Settings, then Capabilities, then Skills, then "+", and upload the zip.
4. Start describing a startup idea in any chat, or say "use the startup-thesis-builder skill".

## Install (Claude Code)

Drop the `startup-thesis-builder/` folder into `~/.claude/skills/` for personal use, or `.claude/skills/` in a project repo to share with a team.

## What's inside

```
startup-thesis-builder/
├── SKILL.md                  the master recipe
├── references/
│   ├── style-rules.md        the no-AI-slop writing discipline
│   ├── pitfalls.md           the failure patterns and graveyards
│   ├── risk-framework.md     the risk table and kill criteria
│   ├── research-checklist.md what to web-search, how to cite
│   └── design-system.md      the visual identity for outputs
├── templates/                the HTML doc and deck templates
└── examples/                 a complete worked example
```

## A worked example

This skill was built while stress-testing a real idea: a horizontal context layer for the multi-tool AI operator. The full strategy doc and pitch deck it produced are in `startup-thesis-builder/examples/`. Open them in a browser to see the bar.

## License

MIT

## Contributing

This is a living skill. If you use it and find a failure pattern it should know about, or a writing tell it should catch, open a pull request against the relevant file in `references/`. See the CHANGELOG for version history.

---

*Built with Claude. If this is useful, a star helps others find it.*
