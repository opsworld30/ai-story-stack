# UPSTREAM — Style Detector

- Upstream repository: [wordflowlab/novel-writer-skills](https://github.com/wordflowlab/novel-writer-skills)
- Source Skill directory: `templates/skills/quality-assurance/style-detector`
- Skill URL: https://github.com/wordflowlab/novel-writer-skills/tree/c9756f69ee38c74df01c1f901d416b415d2bc05b/templates/skills/quality-assurance/style-detector
- Path commit SHA: `c9756f69ee38c74df01c1f901d416b415d2bc05b`
- Last upstream update: `2025-10-19T00:53:03Z` (UTC; latest commit affecting this Skill directory)
- License: MIT; the original repository-root `LICENSE` is retained unchanged.
- Sync time: `2026-11-28T17:00:19Z` (UTC)

## Package contents

Retained **11 upstream files**:
- The four original Skill files: `SKILL.md`, `CONFLICT_RESOLUTION.md`, `EXAMPLES.md`, and `KEYWORDS.md`.
- The six style-knowledge templates used by the Skill: `templates/knowledge-base/styles/README.md` and `ancient-style.md`, `literary.md`, `minimal.md`, `natural-voice.md`, and `web-novel.md`.
- The original repository-root `LICENSE`.

The five style guides are required knowledge-base content for the Skill's `.claude/knowledge-base/styles/{style-name}.md` lookup. When installing the Skill, place those five files at that target path. The template README is retained as the index. Their original upstream relative paths are preserved in this package.

## Scope and verification

- This is an Agent-oriented writing-style router that detects style intent, resolves conflicting style signals, and loads the matching guide.
- Static dependency review found no additional local scripts, binaries, or sibling Skill runtime packages required.
- The `Read` and `Edit` entries in front matter are host capabilities, not bundled dependencies.
- All 11 upstream files were fetched from the fixed commit above and are included with their original contents. No upstream script was executed and no dependency was installed.
