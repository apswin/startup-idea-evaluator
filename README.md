# startup-idea-evaluator

A collection of Claude skills for evaluating, stress-testing, and writing up early-stage startup ideas.

## Skills in this repo

### [startup-thesis-builder](./startup-thesis-builder/)

Stress-tests a raw startup idea through a four-phase flow (persona research, graveyard stress-test, sharpen wedge, produce documents) and outputs a VC-facing HTML strategy doc and a scrollable pitch-deck narrative. Built on a pattern of brutal honesty by default, with a brutality toggle for less-aggressive modes.

See [startup-thesis-builder/README.md](./startup-thesis-builder/README.md) for full details.

## How to use these skills with Claude.ai

1. Make sure you're on Pro, Max, Team, or Enterprise with Code Execution enabled
2. Zip the skill folder (e.g., `startup-thesis-builder/`) so the skill folder is the zip root
3. In Claude.ai, go to Settings → Capabilities → Skills → "+" → upload the zip
4. Mention the skill in any conversation or start describing a startup idea; Claude picks it up by description match

## How to use these skills with Claude Code

Skills in this repo follow the standard Agent Skills format. Drop a skill folder into `~/.claude/skills/` to make it available across all your Claude Code sessions.

## Versioning

Each skill maintains its own CHANGELOG.md. Bump the version when meaningful behavior changes.

## License

MIT (or whatever the owner prefers; update this line when set).
