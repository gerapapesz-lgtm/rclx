# RCLX — Release Change Language

## Specification 0.3

**Status:** Draft / Experimental
**Specification version:** 0.3 (supersedes [0.2](spec-archive/RCLX-Specification-0.2.md) and [0.1](spec-archive/RCLX-Specification-0.1.md))
**File extension:** `.rclx`
**Signature:** the first directive of the file is `RCLX <version>`
**MIME type:** not assigned (tools may use `text/x-rclx` internally)
**Encoding:** UTF-8 (a BOM is tolerated)
**Line endings:** LF recommended; CRLF accepted

---

## 1. Purpose

RCLX is a structured release-change format. It is readable by people without special tools, simple for software
to parse, and expressive enough to keep a project's whole release history in one file: to validate it, to render
release notes from it, and to build tooling around it.

RCLX is not tied to a programming language, repository host, or release platform.

## 2. Design goals

- Human-readable and human-writable in any text editor.
- Deterministic structure for parsers and validators.
- Several releases in one file, newest first.
- Stable identifiers for individual changes.
- Changes for users and for developers in the same file.
- Explicit change type, impact, scope, audience and references.
- **Multilingual text in the same file** (new in 0.2).
- **A roadmap next to the history**: what is planned, in progress, done or dropped (new in 0.3).
- Forward-compatible versioning of the format.
- No executable content, no embedded scripting, no includes.

## 3. File structure

1. Header (`RCLX <version>`)
2. Project block
3. Optional roadmap block (`ROADMAP` … `ENDROADMAP`, new in 0.3, see §7.2)
4. Release blocks, **newest first** (at least one, unless the file has a roadmap)
5. `ENDRCLX`

```rclx
RCLX 0.2

PROJECT "Example App"
ID "example-app"
CHANNEL stable
LANGUAGES hu en

RELEASE 1.2.0
DATE 2026-11-29
STATUS released
SUMMARY@hu "Áttekintő irányítópult és gyorsabb indulás."
SUMMARY@en "Overview dashboard and faster start-up."

CHANGE EX-1.2.0-01
TYPE added
SCOPE dashboard
AUDIENCE user
IMPACT minor
TITLE@hu "Új irányítópult"
TITLE@en "New dashboard"
DETAIL@hu "Egy helyen látszik minden fontos adat."
DETAIL@en "All the important data in one place."
REF "ISSUE-42"
ENDCHANGE

ENDRELEASE
ENDRCLX
```

## 4. Lexical rules

- Each directive occupies one line: a keyword, optionally followed by one space and a value.
- Keywords are case-sensitive and uppercase: `[A-Z][A-Z0-9_-]*`. Directives of project-specific extensions should
  start with `X-` (for example `X-JIRA-EPIC "PROJ-12"`); validators warn about them but tools preserve them.
- Values of `TYPE`, `SCOPE`, `AUDIENCE`, `IMPACT`, `STATUS`, `CHANNEL`, `BREAKING`, `STATE` and `PRIORITY` are bare
  lowercase words (`[a-z0-9][a-z0-9._-]*`).
- Versions, dates, periods, numbers and identifiers (`RELEASE`, `CHANGE`, `ITEM`, `DATE`, `UPDATED`, `TARGET`, `WHEN`,
  `PROGRESS`, `DEPENDS`, `LANGUAGES`) are written bare, never quoted.
- Text values are strings in double quotes. Strings may contain any UTF-8 text.
- Escape sequences inside strings: `\\`, `\"`, `\n`, `\t`. Any other backslash sequence is an error.
- A line whose first non-blank character is `#` is a comment. Comments are ignored by parsers.
- Blank lines are ignored. Leading and trailing whitespace of a line is ignored.
- Parsers must reject malformed required structure and should warn about unknown directives.

### 4.1 Localized text (new in 0.2)

Text directives may carry a language suffix:

```rclx
TITLE@hu "Gyorsabb indulás"
TITLE@en "Faster start-up"
```

- The suffix is `@` followed by a language tag: two or three lowercase letters, optionally followed by `-` and a
  region or script subtag (`hu`, `en`, `en-gb`, `pt-br`, `zh-hant`). Tags compare case-insensitively.
- Localizable directives: `PROJECT`, `SUMMARY`, `COMPATIBILITY`, `TITLE`, `DETAIL`, `NOTE`.
- A directive without a suffix is in the **default language** (the first entry of `LANGUAGES`; if there is no
  `LANGUAGES`, the language is unspecified).
- Within one block, each non-repeatable localizable directive (`PROJECT`, `SUMMARY`, `COMPATIBILITY`, `TITLE`) may
  appear **at most once per language**.
- Repeatable directives (`DETAIL`, `NOTE`) are collected per language; their order is preserved per language.
- Non-localizable directives (`ID`, `CHANNEL`, `RELEASE`, `DATE`, `STATUS`, `TYPE`, `SCOPE`, `AUDIENCE`, `IMPACT`,
  `BREAKING`, `REF`, `AUTHOR`, `TAG`, and the roadmap's `UPDATED`, `ITEM`, `STATE`, `PRIORITY`, `TARGET`, `WHEN`,
  `PROGRESS`, `DEPENDS`) must not have a suffix.

**Language fallback for presentation.** A tool showing language *L* uses, for each piece of text: the text in *L*;
otherwise the text in the default language; otherwise the first available text in file order. Tools should indicate
when a fallback language is shown.

## 5. Header and project block

### Header

```rclx
RCLX 0.2
```

The header is the first directive of the file (comments and blank lines may precede it). A parser must recognize
the major version and may reject unsupported major versions. A 0.2 parser must accept 0.1 files.

### Project block

Required:

```rclx
PROJECT "Project display name"
ID "project-slug"
```

Optional:

```rclx
CHANNEL stable
LANGUAGES hu en
```

- `CHANNEL` is a free identifier; suggested values: `stable`, `beta`, `alpha`, `nightly`, `lts`.
- `LANGUAGES` lists the language tags used in the file, separated by spaces. The first one is the default language.
  Validators should warn when localized text uses a language that is not listed, and may report changes that miss a
  `TITLE` in a listed language.

## 6. Release block

```rclx
RELEASE 1.2.0
DATE 2026-11-29
STATUS released
```

- `RELEASE` (required): version string. SemVer is recommended, not mandatory.
- `STATUS` (required): `draft`, `planned`, `released` or `yanked`.
- `DATE`: ISO 8601 calendar date (`YYYY-MM-DD`). **Required for `released` and `yanked`; optional for `draft` and
  `planned`** (changed in 0.2).

Optional release directives:

```rclx
SUMMARY "Short overview of the release"
COMPATIBILITY "Windows 11 and later"
```

Each release ends with `ENDRELEASE`. A release may contain zero changes (for example a planned release).

### Release order (new in 0.2)

Writers must emit releases **newest first**. Readers should present them in file order. Validators should warn when a
release with a later date appears after an older one.

## 7. Change entries

```rclx
CHANGE APP-1.2.1-01
TYPE fixed
SCOPE sync
AUDIENCE user
IMPACT patch
TITLE "Corrected sync status"
DETAIL "The status indicator now reflects the completed sync."
ENDCHANGE
```

### Required

| Directive | Meaning |
| --- | --- |
| `CHANGE <id>` | Starts the entry and declares its identifier |
| `TYPE` | Change category |
| `TITLE` | Short, single-line summary (at least one, in any language) |

### Optional

| Directive | Meaning |
| --- | --- |
| `DETAIL` | Longer explanation (repeatable; **optional since 0.2**) |
| `SCOPE` | Module, feature, subsystem or area |
| `AUDIENCE` | Intended reader |
| `IMPACT` | Severity or SemVer-oriented impact |
| `BREAKING` | `true` or `false` |
| `REF` | Ticket, pull request, issue or link (repeatable) |
| `AUTHOR` | Contributor identifier (quoted) |
| `TAG` | Free-form tag (repeatable, quoted) |
| `NOTE` | Additional note (repeatable) |

### 7.1 Change identifiers (new in 0.2)

- An identifier matches `[A-Za-z0-9][A-Za-z0-9._-]*` and is unique within the file (case-sensitive).
- Identifiers are stable: once published, an entry keeps its identifier.
- **Recommended scheme:** `<PREFIX>-<version>-<nn>`, where `PREFIX` is a short uppercase project code, `version` the
  release that introduced the change and `nn` a two-digit counter within that release, e.g. `GF-0.6.0-03`.
  Tools that create entries should propose the next free identifier of this scheme.

### 7.2 Roadmap (new in 0.3)

The release blocks record what happened; the optional roadmap block records what is coming. It stands after the
project block and before the releases; a file has at most one.

```rclx
ROADMAP
UPDATED 2026-12-02
SUMMARY@hu "Merre tart a projekt"
SUMMARY@en "Where the project is heading"

ITEM GF-R-01
STATE in-progress
SCOPE ui
PRIORITY high
TARGET 0.10.0
PROGRESS 40
TITLE@hu "Megújult felület"
TITLE@en "Redesigned interface"
DETAIL@en "The sidebar stays clear with many open files."
ENDITEM

ITEM GF-R-02
STATE planned
WHEN 2027-Q1
TITLE@hu "Mappanézet"
TITLE@en "Folder view"
DEPENDS GF-R-01
ENDITEM

ENDROADMAP
```

Roadmap block directives (all optional): `UPDATED` (ISO date of the last review), `SUMMARY` (localizable).

Item directives:

| Directive | Meaning |
| --- | --- |
| `ITEM <id>` | Starts the item. The identifier follows §7.1 and is unique in the whole file (recommended: `<PREFIX>-R-<nn>`) |
| `STATE` | **Required.** `idea`, `planned`, `in-progress`, `done` or `dropped` |
| `TITLE` | **Required** (at least one language). Short, single line |
| `DETAIL`, `NOTE` | Longer text, notes (repeatable, localizable) |
| `SCOPE` | Area, like the change scope |
| `PRIORITY` | `low`, `normal`, `high` or `critical` |
| `TARGET` | Version the item is meant to ship in; may name a `RELEASE` of the file (planned or released) |
| `WHEN` | Expected time: `YYYY`, `YYYY-Hn` (half year), `YYYY-Qn` (quarter), `YYYY-MM` or `YYYY-MM-DD` |
| `PROGRESS` | Whole number 0–100 |
| `DEPENDS <id>` | Another item this one needs first (repeatable) |
| `REF`, `TAG` | As for changes (repeatable) |

Each item ends with `ENDITEM`, the block with `ENDROADMAP`.

**Presentation.** Tools may show a board by state, a milestone track (items grouped by `TARGET`, or by `WHEN` when
there is no target, ordered by version and time) and overall progress. Suggested progress when `PROGRESS` is absent:
`done` 100, `in-progress` 50, otherwise 0; `dropped` items are left out of totals.

**Delivered items.** When an item ships, set `STATE done` and its `TARGET` to the released version; the changes in that
release describe what actually changed. Items are not removed, so the roadmap keeps its history.

## 8. Change types

- `added` — new capability
- `changed` — behaviour or existing feature changed
- `fixed` — defect corrected
- `removed` — capability removed
- `deprecated` — capability marked for future removal
- `security` — security-related change
- `performance` — performance improvement
- `docs` — documentation only
- `build` — build, packaging or dependency change
- `internal` — internal change, not normally visible to users

Projects may use custom types; validators should warn about them.

## 9. Audience

`user`, `developer`, `admin`, `all`, `internal`. Custom values are allowed (validators warn).

## 10. Impact

`major`, `minor`, `patch`, `none`. Advisory only; it does not decide the release version.

## 11. Breaking changes

```rclx
BREAKING true
```

Tools should prominently highlight entries with `BREAKING true`.

## 12. Repeated directives

`DETAIL`, `NOTE`, `REF` and `TAG` may repeat. Their order is preserved (per language for localized ones). Repeated
`DETAIL` lines of one language are joined with a line break when shown as one description.

## 13. Comments

```rclx
# Changes related to synchronization
```

Comments are ignored by parsers and must not carry required metadata. Formatters should keep a comment together with
the directive that follows it.

## 14. Validation

A conforming RCLX 0.3 file:

1. starts with a valid `RCLX` header;
2. contains exactly one project block with `PROJECT` and `ID`;
3. contains at least one release, or a roadmap;
4. gives every release `RELEASE` and `STATUS`, and `DATE` when the status is `released` or `yanked`;
5. closes every release with `ENDRELEASE` and the file with `ENDRCLX`;
6. gives every change a non-empty identifier that is unique within the file;
7. gives every change a `TYPE` and at least one `TITLE`;
8. closes every change with `ENDCHANGE`;
8a. has at most one `ROADMAP` block, outside any release, closed with `ENDROADMAP`; gives every item an identifier,
    a `STATE` and at least one `TITLE`, and closes it with `ENDITEM`; uses valid `WHEN` periods, `UPDATED` dates and
    `PROGRESS` numbers;
9. uses valid strings, escapes and language tags;
10. does not repeat a non-repeatable directive (per language for localized ones).

Recommended severities:

- **Error:** missing required directives, invalid nesting, duplicate identifiers, unterminated blocks, malformed
  strings or language tags, invalid dates or periods, progress outside 0–100, a non-repeatable directive repeated.
- **Warning:** unknown type, status, audience, impact, state or priority; unknown directive; a language not listed in
  `LANGUAGES`; releases not newest first; content after `ENDRCLX`; `DEPENDS` naming an unknown item or itself.
- **Info:** non-canonical directive order; a change or item without a `TITLE` in one of the `LANGUAGES`; a `done`
  item whose `TARGET` is not among the releases; a roadmap in a file whose header says 0.1 or 0.2.

## 15. Canonical order

Writers and formatters emit:

- **File:** `RCLX` → `PROJECT` → `ID` → `CHANNEL` → `LANGUAGES` → roadmap → releases (newest first) → `ENDRCLX`
- **Roadmap:** `ROADMAP` → `UPDATED` → `SUMMARY` → items → `ENDROADMAP`
- **Item:** `ITEM` → `STATE` → `SCOPE` → `PRIORITY` → `TARGET` → `WHEN` → `PROGRESS` → `TITLE` → `DETAIL` → `DEPENDS`
  → `REF` → `TAG` → `NOTE` → `ENDITEM`
- **Release:** `RELEASE` → `DATE` → `STATUS` → `SUMMARY` → `COMPATIBILITY` → changes → `ENDRELEASE`
- **Change:** `CHANGE` → `TYPE` → `SCOPE` → `AUDIENCE` → `IMPACT` → `BREAKING` → `TITLE` → `DETAIL` → `REF` →
  `AUTHOR` → `TAG` → `NOTE` → `ENDCHANGE`
- **Localized directives:** in the order of `LANGUAGES`, then any other languages alphabetically; the unsuffixed
  (default-language) form first.

Readers must not depend on this order.

## 16. Compatibility and evolution

- The format version is independent of project versions.
- Compatible additions increase the minor version; breaking syntax changes increase the major version.
- Parsers report unsupported versions clearly.
- Editors and formatters should preserve unknown directives where practical.

### Changes from 0.2

- Optional `ROADMAP` block with `ITEM` entries (`STATE`, `PRIORITY`, `TARGET`, `WHEN`, `PROGRESS`, `DEPENDS`, …).
- A file may hold only a roadmap (no release yet).
- The 0.3 additions are compatible: 0.2 files are valid 0.3 files, and a 0.2 reader that warns about unknown
  directives still reads the releases of a 0.3 file.

### Changes from 0.1

- Localized text with `@lang` suffixes and the `LANGUAGES` project directive.
- `DETAIL` is optional; a change needs `TYPE` and at least one `TITLE`.
- `DATE` is optional for `draft` and `planned` releases.
- Releases are written newest first.
- Identifier syntax and a recommended identifier scheme.

## 17. Security

RCLX files are data. Implementations must not execute, evaluate or fetch anything named in a file. `REF` values are
plain text; tools may show them as links but should open them only on an explicit user action.

## 18. License, governance and implementations

This specification is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`.
Anyone may implement RCLX in free or commercial software without fees; credit “RCLX by Gera Software” and link to
the repository. The format is maintained by Gera Software; changes are proposed through issues in the repository.

Known implementations: [Grandfile](https://software.gerappa.eu/grandfile) (Windows, free) reads, validates, edits
and formats RCLX and shows releases and the roadmap; its parser is the reference implementation.
