# ISSUES.md

ISSUES.md is an open format for the issues of a repository. One Markdown file,
next to your code, gives you and your coding agent the same status, priority,
dependencies, and checks.

```markdown
## Features
- [ ] [F012] (P1) {B042} Export the report as CSV.
  Goal:
  An accountant can open the report in a spreadsheet.

  Validation:
  - `make test-export` passes.
```

The first line contains the status, the ID, the priority, the issue that must be
closed first, and the title. You do not need exact spaces. The specification
starts with [short instructions](issues-md-format.md#how-to-write-an-issue).

## Start

1. If your repository has no `ISSUES.md`, copy
   [`template/ISSUES.md`](template/ISSUES.md) to its root, and replace the sample
   issues. If it has an `ISSUES.md`, keep it and change it to the format.
2. Add the text of
   [`template/agent-instructions.md`](template/agent-instructions.md) to your
   `AGENTS.md`. Two cases need more:
   - Claude Code reads `AGENTS.md` from version 2.1.277, when no `CLAUDE.md`,
     `.claude/CLAUDE.md`, or `CLAUDE.local.md` is in the repository or above it.
     If you have one of these files or an older version, add the line
     `@AGENTS.md` to the `CLAUDE.md` at the root, or create that file.
   - Codex reads an `AGENTS.override.md` in place of the `AGENTS.md` next to it.
     If you have one, add the text there.
3. Start a new session of your agent, and name an issue: "Do B001 from
   ISSUES.md."

You need no account and no tool. The [website](https://issues.mprlab.com/) has
more examples.

## Contents

| Path | Contents |
| --- | --- |
| [`issues-md-format.md`](issues-md-format.md) | The specification |
| [`template/`](template) | A sample file, and the instructions for an agent |
| [`conformance/`](conformance) | Valid and invalid documents, to test a tool. [`manifest.json`](conformance/manifest.json) lists them. |

## Status

The format is a draft and can change. The specification has a
[change history](issues-md-format.md#change-history).

This repository contains the format and no tool. You need no permission to write
a tool that implements the format.

## Questions and proposals

[Open an issue](https://github.com/MarcoPoloResearchLab/issues-md/issues) to ask
a question, report an unclear rule, or propose a change.
[CONTRIBUTING.md](CONTRIBUTING.md) describes what to include, and the terms for a
contribution.

## License

Copyright (c) 2025-2026 Marco Polo Research Lab LLC.

The files in this repository are available under the
[Creative Commons Attribution 4.0 International license](LICENSE) (`CC-BY-4.0`).
The license does not apply to the content of your own issues.
