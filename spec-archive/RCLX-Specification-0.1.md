# RCLX --- Release Change Language

## Specification Draft 0.1

**Status:** Draft / Experimental\
**Specification version:** 0.1\
**File extension:** `.rclx`\
**MIME type:** Not assigned\
**Encoding:** UTF-8\
**Line endings:** LF recommended; CRLF accepted

------------------------------------------------------------------------

## 1. Purpose

RCLX is a structured release-change format intended to be readable by
humans, easy to parse by software, and expressive enough for projects to
maintain release history, produce release notes, validate entries, and
build tooling.

RCLX is not tied to a programming language, repository host, or release
platform.

## 2. Design goals

-   Human-readable without requiring a specialized editor.
-   Deterministic structure for parsers and validators.
-   Multiple releases in one file.
-   Stable identifiers for individual change entries.
-   Support for user-facing and developer-facing changes.
-   Explicit change categories, impact, scope, and references.
-   Forward-compatible format versioning.
-   No executable content or embedded scripting.

## 3. File structure

An RCLX file has this structure:

1.  Header
2.  Project block
3.  One or more release blocks
4.  End-of-file

The recommended canonical order is shown below.

``` rclx
RCLX 0.1

PROJECT "Example App"
ID "example-app"
CHANNEL stable

RELEASE 1.2.0
DATE 2026-11-29
STATUS released

CHANGE RCLX-001
TYPE added
SCOPE dashboard
AUDIENCE user
IMPACT minor
TITLE "New dashboard"
DETAIL "Introduced a dashboard with a consolidated overview."
REF "ISSUE-42"
ENDCHANGE

ENDRELEASE
ENDRCLX
```

## 4. Lexical rules

-   Keywords are case-sensitive and written in uppercase as shown in
    this specification.
-   Values for `TYPE`, `SCOPE`, `AUDIENCE`, `IMPACT`, and `STATUS` are
    lowercase.
-   Strings are enclosed in double quotes.
-   Strings may contain UTF-8 text.
-   Escape sequences: `\\`, `\"`, `\n`, and `\t`.
-   A line beginning with `#` is a comment.
-   Blank lines are ignored.
-   Each directive occupies one line.
-   Multi-line descriptions use repeated `DETAIL` lines or escaped `\n`.
-   Parsers must reject malformed required structure and may warn about
    unknown optional directives.

## 5. Header and project metadata

### Header

``` rclx
RCLX 0.1
```

The header declares the format version. A parser must recognize the
major format version and may reject unsupported major versions. Minor
versions should add compatible features where possible.

### Project block

Required:

``` rclx
PROJECT "Project Display Name"
ID "project-slug"
```

Optional:

``` rclx
CHANNEL stable
```

`CHANNEL` is a free-form identifier. Suggested values include `stable`,
`beta`, `alpha`, `nightly`, and `lts`.

## 6. Release block

Required fields:

``` rclx
RELEASE 1.2.0
DATE 2026-11-29
STATUS released
```

-   `RELEASE`: version string; SemVer is recommended but not mandatory.
-   `DATE`: ISO 8601 calendar date (`YYYY-MM-DD`).
-   `STATUS`: suggested values `draft`, `planned`, `released`, `yanked`.

Optional release fields:

``` rclx
SUMMARY "Short release overview"
COMPATIBILITY "Windows 11 and later"
```

Each release ends with:

``` rclx
ENDRELEASE
```

## 7. Change entries

Every change entry starts with `CHANGE` and a unique identifier, and
ends with `ENDCHANGE`.

``` rclx
CHANGE APP-104
TYPE fixed
SCOPE sync
AUDIENCE user
IMPACT patch
TITLE "Corrected sync status"
DETAIL "The status indicator now reflects the completed sync operation."
ENDCHANGE
```

### Required fields

  Field      Meaning
  ---------- -----------------------------------------
  `CHANGE`   Begins entry and declares its unique ID
  `TYPE`     Change category
  `TITLE`    Short, single-line summary
  `DETAIL`   Explanation of the change

### Optional fields

  Field        Meaning
  ------------ ------------------------------------------
  `SCOPE`      Module, feature, subsystem, or area
  `AUDIENCE`   Intended reader
  `IMPACT`     Severity or SemVer-oriented impact
  `REF`        Ticket, PR, issue, or external reference
  `BREAKING`   `true` or `false`
  `AUTHOR`     Contributor identifier
  `TAG`        Repeatable free-form tag
  `NOTE`       Repeatable additional note

## 8. Change types

Recommended standard types:

-   `added` --- new capability
-   `changed` --- behavior or existing feature changed
-   `fixed` --- defect correction
-   `removed` --- capability removed
-   `deprecated` --- capability marked for future removal
-   `security` --- security-related change
-   `performance` --- performance improvement
-   `docs` --- documentation-only change
-   `build` --- build, packaging, or dependency change
-   `internal` --- internal change not normally user-visible

Projects may define custom types, but should prefer these values for
interoperability.

## 9. Audience values

Suggested values:

-   `user` --- end users
-   `developer` --- developers or integrators
-   `admin` --- administrators/operators
-   `all` --- broadly relevant
-   `internal` --- internal team only

Custom audience labels are allowed.

## 10. Impact values

Suggested values:

-   `major` --- breaking or major behavior change
-   `minor` --- additive feature or meaningful enhancement
-   `patch` --- compatible fix or small improvement
-   `none` --- no functional impact

`IMPACT` is advisory and does not automatically determine the release
version.

## 11. Breaking changes

Breaking changes should be explicit:

``` rclx
CHANGE API-008
TYPE changed
SCOPE api
AUDIENCE developer
IMPACT major
BREAKING true
TITLE "Authentication endpoint updated"
DETAIL "Clients must now send the account identifier in the new field."
NOTE "Migration guidance is available in the API documentation."
ENDCHANGE
```

If `BREAKING true` is present, tools should prominently highlight the
entry.

## 12. Repeated fields

These fields may be repeated:

-   `DETAIL`
-   `REF`
-   `TAG`
-   `NOTE`

Their order must be preserved. Repeated `DETAIL` lines are concatenated
with a newline when presented as a single description.

## 13. Comments

``` rclx
# Changes related to synchronization
```

Comments are ignored by parsers and should not be used to store required
metadata.

## 14. Validation rules

A conforming RCLX 0.1 file must:

1.  Start with a valid `RCLX` header.
2.  Contain exactly one project block.
3.  Contain at least one release.
4.  Have a release version, date, and status for each release.
5.  Close each release with `ENDRELEASE`.
6.  Close the file with `ENDRCLX`.
7.  Give each change entry a non-empty unique ID within the file.
8.  Include `TYPE`, `TITLE`, and at least one `DETAIL` for each change.
9.  Close each change with `ENDCHANGE`.
10. Use valid quoted strings and escapes.

Recommended validator behavior: - **Error:** missing required fields,
invalid nesting, duplicate IDs, unterminated blocks, malformed string. -
**Warning:** unknown type, unknown status, unknown audience/impact,
unrecognized directive. - **Info:** noncanonical field ordering, unused
metadata.

## 15. Canonical ordering

For predictable diffs, writers should emit:

### File

`RCLX` → `PROJECT` → `ID` → `CHANNEL` → releases → `ENDRCLX`

### Release

`RELEASE` → `DATE` → `STATUS` → optional release metadata → changes →
`ENDRELEASE`

### Change

`CHANGE` → `TYPE` → `SCOPE` → `AUDIENCE` → `IMPACT` → `BREAKING` →
`TITLE` → `DETAIL` → `REF` → `AUTHOR` → `TAG` → `NOTE` → `ENDCHANGE`

Readers should not require this ordering unless a field's placement is
necessary to resolve ambiguity.

## 16. Example: compact release

``` rclx
RCLX 0.1

PROJECT "SAM"
ID "sam"
CHANNEL stable

RELEASE 1.4.0
DATE 2026-11-29
STATUS released
SUMMARY "Asset management and synchronization improvements."

CHANGE SAM-104
TYPE added
SCOPE assets
AUDIENCE user
IMPACT minor
TITLE "Asset dashboard"
DETAIL "Added a central overview of managed assets."
REF "ISSUE-104"
ENDCHANGE

CHANGE SAM-105
TYPE fixed
SCOPE sync
AUDIENCE user
IMPACT patch
TITLE "Synchronization status"
DETAIL "Corrected a status that could remain stale after completion."
ENDCHANGE

CHANGE SAM-106
TYPE performance
SCOPE startup
AUDIENCE all
IMPACT patch
TITLE "Faster startup"
DETAIL "Reduced startup time by optimizing initialization."
ENDCHANGE

ENDRELEASE
ENDRCLX
```

## 17. Example: breaking release

``` rclx
RCLX 0.1

PROJECT "Example API"
ID "example-api"
CHANNEL stable

RELEASE 2.0.0
DATE 2026-11-29
STATUS released
SUMMARY "A major API update."

CHANGE API-201
TYPE changed
SCOPE authentication
AUDIENCE developer
IMPACT major
BREAKING true
TITLE "Authentication request format"
DETAIL "Authentication requests now require the account field."
NOTE "Update integrations before upgrading."
REF "MIGRATION-GUIDE"
ENDCHANGE

ENDRELEASE
ENDRCLX
```

## 18. Tooling roadmap

A minimal ecosystem can be built in this order:

1.  **Parser** --- read RCLX and produce an internal data structure.
2.  **Validator** --- report syntax errors and conformance warnings.
3.  **Formatter** --- normalize files to canonical ordering.
4.  **Renderer** --- output Markdown, HTML, or plain-text release notes.
5.  **CLI** --- commands such as `rclx validate`, `rclx render`, and
    `rclx format`.
6.  **Editor support** --- syntax highlighting and snippets.
7.  **Schema and test suite** --- fixtures for valid and invalid
    documents.

## 19. Compatibility and evolution

-   The format header is versioned independently of project releases.
-   Compatible additions should increment the minor format version.
-   Breaking syntax changes should increment the major format version.
-   Parsers should clearly report unsupported versions.
-   Unknown optional metadata should be preserved where practical by
    editor/parser implementations.

## 20. License and governance

This draft does not prescribe a license. If published, the specification
and reference implementation should use clearly stated licenses. A
permissive license such as MIT or CC0 for the specification may
encourage adoption, but the project owner should make the final choice.

------------------------------------------------------------------------

## 21. Summary

RCLX is designed as a release-history language rather than merely a
visual changelog template. Its structured entries support people reading
releases, tools validating them, and generators transforming them into
other publication formats.

**Draft 0.1 is intentionally small.** The syntax can evolve based on
implementation experience before declaring a stable 1.0 specification.
