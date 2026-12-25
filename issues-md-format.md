# ISSUES.md Format

This document is the specification of the ISSUES.md format. The format keeps the
issues of a repository in one Markdown document that people, tools, and AI agents
can read and change.

## Status

- Status: draft. The format can change. The [change history](#change-history)
  records each change of the rules.
- Source: <https://issues.mprlab.com/issues-md-format.md>. No other text defines
  the format.
- Questions and proposals:
  <https://github.com/MarcoPoloResearchLab/issues-md/issues>.
- The words MUST, MUST NOT, SHOULD, and MAY in capital letters have the meaning
  that [BCP 14](https://www.rfc-editor.org/info/bcp14) defines. A rule without
  one of these words is a requirement, unless it states a recommendation or an
  option.

## File location

- A repository SHOULD keep its issues in one document with the name `ISSUES.md`
  at the root of the repository.
- A document MAY have another path. The path does not change the rules of the
  format.

[MPR Lab conventions](#mpr-lab-conventions) describes the paths that the MPR Lab
tools use.

## Structure

- The file can start with a title line (for example, `# ISSUES`),
  followed by optional guidance text.
- Issues are grouped under level-2 headings (`## ...`).
- Optional subheadings (`### ...`) may be used within a section for
  organization (for example, "Recurring"), but IDs must still match the parent
  section. Recurring semantics are canonically represented by the identifier
  suffix; parsers normalize entries under a `Recurring` subheading to that
  suffix.
- Sections are:
  - BugFixes
  - Improvements
  - Maintenance
  - Features
  - Planning

- A document SHOULD contain the five sections. A document that omits a section is
  valid.
- The order above is the canonical order. A tool that rewrites a document SHOULD
  use this order, unless the user asks it to keep the order of the document. The
  canonical form contains the five sections in this order.
- A level-2 heading with another name is invalid.
- An issue entry before the first section is invalid.
- Other Markdown text can appear before the first issue of a section or a
  subheading. It is not part of an issue, and the canonical form has no place for
  it. A tool MUST NOT remove this text without a report.
- Close each code fence. Text inside a code fence contains no headings and no
  issue entries.

Section headings should not include numeric ranges; the section name alone is
the category.

## Issue entries

Each issue entry is a single list item with this shape:

```text
- [ ] [B042] (P1) {I007} Short title
```

Rules:

- `[ ]` means open (unresolved), `[-]` means taken (actively being worked,
  but still unresolved), `[!]` means blocked (unresolved), `[x]` means closed
  (resolved).
- The external ID is required.
- Priority and dependencies are optional and appear immediately after the ID.
- The title is required. [Body text](#body-text) defines where it ends.
- A top-level checklist item in a section that does not have this shape is
  invalid.
- Blocked issues (`[!]`) MUST include a short explanation in the body (at
  minimum one indented line starting with `Blocked:`).

## Identifiers

Format: `<SectionLetter><SequenceNumber>[R]` with no repo prefix.

Section letters:

- B = BugFixes
- I = Improvements
- M = Maintenance
- F = Features
- P = Planning

Identifiers must match the section they appear in. Each identifier MUST be unique
in the document. Numbers increment independently per section. Use three digits
(`001`-`999`) per section; after a section reaches its max (example: after B999),
the next auto-number is the first free number from B001.
A capital `R` suffix inside the identifier marks the entry as recurring
(example: `[M001R]`). A separate `R` token after the identifier is invalid.
Parsers accept lowercase `r` while reading and render uppercase `R` in
canonical output.
Recurring entries represent standing or repeated work that should remain
visible during cleanup. Scheduling, timers, and job IDs are outside the
ISSUES.md format.
An identifier with a repository prefix (for example `IM-042`) is invalid.

## Priority and dependencies

- Priority uses `(P0)` through `(P2)` immediately after the ID.
- Dependencies use comma-separated references inside braces.

## Dependency references

A dependency reference identifies an issue in the current repository or another repository.

```text
B001
B001@TAuth
B001@https://github.com/tyemirov/TAuth
```

- Use `ID` for a local dependency.
- Use `ID@ALIAS` for a declared repository alias.
- Use `ID@URL` for an explicit repository URL.
- Use a section letter, three digits from `001` through `999`, and an optional recurring suffix for `ID`.
- Accept lowercase `r` as the recurring suffix. Emit uppercase `R` in canonical output.
- Separate references with commas inside braces, for example `{B002,F005@TAuth}`.
- Permit whitespace around each reference. Reject whitespace inside a reference.
- Keep issue entry IDs local, for example `[B001]`. Reject qualified entry IDs such as `[B001@TAuth]`.

### Repository declarations

Declare each alias before the first level-2 section:

```markdown
# ISSUES

[repo:TAuth]: https://github.com/tyemirov/TAuth

## Features
- [ ] [F001] {B002,F005@TAuth} Add authenticated issue access
```

- Start each declaration at the first column with the exact prefix `[repo:`.
- Use `[repo:ALIAS]: URL` on one line. Permit whitespace after the colon.
- Start an alias with an ASCII letter. Permit ASCII letters, digits, `.`, `_`, and `-` after that letter.
- Compare alias names without letter case. Preserve their spelling when possible.
- Reject duplicate alias declarations, including names that differ only in letter case.
- Reject undeclared aliases. Do not infer an owner, host, or repository from a short name.
- Ignore declarations inside fenced code or indented body text.
- Reject top-level declarations after the first level-2 section.
- Preserve declarations when an editor rewrites issue entries.

An alias applies only to its containing document. The alias declaration also uses Markdown reference-definition syntax.
A bare reference in body text remains ordinary prose. Only the dependency list declares a dependency relationship.

### Repository URLs and identity

- Use an absolute URL with the exact scheme `https://` and a nonempty host.
- Include at least two nonempty path segments for the namespace and repository.
- Permit nested namespaces, for example `https://git.example/team/subgroup/project`.
- Use only ASCII letters, digits, `.`, `_`, `~`, and `-` within path segments.
- Reject `.` and `..` segments, trailing slashes, and empty segments.
- Reject credentials, query strings, fragments, percent escapes, and backslashes.
- Convert the host to lowercase. Preserve path letter case and suffixes such as `.git`.
- Do not infer repository equivalence from redirects, host rules, or suffix removal.
- Expand aliases to their declared URLs before dependency duplicate checks.
- Reject duplicate references in one dependency list, including equivalent alias and explicit URL forms.

The pair of repository location and issue ID identifies a dependency target.
A local `B001` and `B001@TAuth` identify different targets.
The validator does not compare the current repository location with explicit repository URLs.

### Format boundary

Validation checks syntax, alias declarations, and duplicate reference identities without network access.
The format does not define dependency traversal, target existence checks, status evaluation, or dependency satisfaction.
Authentication, branch selection, document discovery, caching, cycle handling, and execution policy belong to applications.
These operations do not add fields or markers to the reference syntax.

## Body text

- The body is optional. It contains Markdown text.
- To attach a body on the same line, separate the title and body with a space,
  an em dash (U+2014), and a space. The first separator ends the title.
- On an entry line without this separator, the title ends after the first `.`,
  `!`, or `?` that precedes whitespace or the end of the line. The characters
  `"`, `'`, `)`, `]`, `}`, and `»` can occur between that mark and the
  whitespace or the end of the line. Then they belong to the body. The text after
  the title belongs to the body.
- A tool can add or omit the final period of a title.
- Additional body lines may follow on subsequent lines; indent by two spaces
  to keep them attached to the issue.
- Fenced code blocks are allowed in the body; indent them by two spaces as well.
- Structured issue bodies should use plain labels rather than Markdown
  headings. The canonical labels are `Goal:`, `Requirements:`,
  `Deliverables:`, `Validation:`, and `Blocked:`.
- `Goal:`, `Requirements:`, `Deliverables:`, and `Validation:` are recommended
  guidance for human and AI producers. Parsers recognize them but do not require
  every free-form issue body to contain all four labels.
- `Blocked:` is required only for blocked issues (`[!]`) and must include the
  concrete external dependency, missing input, or policy decision preventing
  progress.

## Example

````markdown
# ISSUES

## BugFixes
- [!] [B042] (P0) Fix crash on startup
  Goal:
  Prevent startup crashes during repository initialization.

  Requirements:
  Preserve the existing configuration loading contract.

  Deliverables:
  Patch the initialization path and document the failure mode.

  Validation:
  Reproduce the startup path with the affected configuration.
  ```bash
  make test
  ```

  Blocked: waiting on upstream API credentials.
````

## Requirements for tools

- A tool MUST report the line or the issue of each defect. It SHOULD distinguish
  an entry that it cannot read from an entry that it can read but that violates a
  rule.
- A tool MUST NOT silently drop an entry that violates a rule.
- A tool that changes a document MUST reject an invalid change before it writes
  the document. It MUST preserve the repository declarations and each
  dependency reference that the change does not concern, with its issue ID and its
  repository. It SHOULD preserve the text above the first section and the body
  text.
- A tool MUST NOT execute body text when it reads or validates a document. An
  issue describes work and gives no permission to do it.
- A tool that renders body text needs the same protection as for other Markdown
  from users. Links, images, and markup can mislead a reader.
- Issues can contain personal data, customer details, and incident details. A
  tool that sends them to another service, such as an AI service, needs a policy
  and must tell the user.

## Conformance examples

The ISSUES.md website publishes example documents, so that the author of a tool
can test it. The list of the examples is
<https://issues.mprlab.com/conformance/manifest.json>. Each path in the list is
relative to the address of the list. The examples show the rules of this document
and add no rule.

- `valid` contains the valid documents. For each `document`, a tool reports no
  defect, and it reads the issues in the file `issues`.
- `invalid` contains the invalid documents. For each `document`, a tool reports
  each entry of `defects`. An entry has the `line` of the defect, a `code`, and
  the `rule` that the line violates.
- `subject` describes the example.

A file of expected issues is a JSON object. Its field `issues` contains the issues
in the order of the document:

| Field | Value |
| --- | --- |
| `id` | The identifier. A recurring issue has the suffix `R`. |
| `section` | The name of the section |
| `status` | `open`, `taken`, `blocked`, or `closed` |
| `priority` | `P0`, `P1`, `P2`, or `null` |
| `recurring` | `true` or `false` |
| `dependencies` | For each reference: its text in `reference`, the issue ID in `id`, and the repository URL in `repositoryUrl`. A local reference has the URL `null`. The recurring suffix is uppercase, and the host of a URL is lowercase. |
| `title` | The title. Ignore a final period in a comparison. |
| `body` | The body text without its indentation of two spaces, or an empty string |

The examples use these codes. A tool MAY use other codes and messages.

| Code | Defect |
| --- | --- |
| `issue_document.repository_alias_invalid` | A repository declaration is invalid. |
| `issue_document.section_unknown` | A level-2 heading is not the name of a section. |
| `issue_document.entry_outside_section` | An issue entry comes before the first section. |
| `issue_document.entry_malformed` | A top-level checklist item does not have the shape of an issue entry. |
| `issue_document.code_fence_open` | A code fence is not closed. The line is the start of the fence. |
| `issue_document.status_invalid` | The status marker is unknown. |
| `issue_document.id_missing` | The brackets of the identifier are empty. |
| `issue_document.id_invalid` | The identifier has another syntax. |
| `issue_document.id_section_mismatch` | The letter of the identifier belongs to another section. |
| `issue_document.id_duplicate` | An earlier issue has the same identifier. |
| `issue_document.metadata_invalid` | The priority or a dependency reference is invalid, or a list repeats a reference. |
| `issue_document.dependencies_invalid` | A dependency reference uses an undeclared alias, or two different references identify the same issue. |
| `issue_document.title_missing` | The entry has no title. |
| `issue_document.blocked_reason_missing` | A blocked issue has no explanation. |

## MPR Lab conventions

These conventions belong to the MPR Lab tools. They are not rules of the format.

- The tools keep the document in `.mprlab/ISSUES.md`.
- The tools move closed issues to `.mprlab/ISSUES.archive.md`, a second document
  in the same format. An archived identifier is not used again.
- The tools write the note `*do not implement yet*` below the `Planning` heading.

## Change history

| Date | Change |
| --- | --- |
| 2026-12-25 | Added the conformance examples and their codes. No rule for a document changed. |
| 2026-12-24 | One specification replaced two older texts. It recommends the file location, requires unique identifiers, defines the end of a title, permits other Markdown text in a section, and contains the requirements for tools. The license is CC BY 4.0. |
| 2026-09-07 | Added references to issues in other repositories, and repository declarations. |
| 2026-06-25 | Added the status `[-]` for a taken issue. |
| 2026-05-06 | Added the `R` suffix for recurring entries, and the labels for structured bodies. |
| 2026-02-03 | Added the status `[!]` for a blocked issue, its required `Blocked:` explanation, and optional subheadings. Set the section order and the identifier range `001`-`999`. Removed identifiers with a repository prefix. |
| 2026-01-20 | First version. |

## License

Copyright (c) 2025-2026 Marco Polo Research Lab LLC.

ISSUES.md is an open format. This document, and the template, the agent
instructions, and the format examples on the ISSUES.md website, are available
under the
[Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/)
(`CC-BY-4.0`).

You need no permission to keep issues in this format or to write a tool that
implements it. The license does not apply to the content of your issues.
