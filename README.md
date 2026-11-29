# RCLX — Release Change Language

**HU** · Strukturált, kétnyelvű (több nyelvű) changelog-formátum `.rclx` kiterjesztéssel. Ember által olvasható és
írható, gép által egyszerűen ellenőrizhető; egyetlen fájlban tartja a projekt teljes kiadási történetét.

**EN** · A structured, multilingual changelog format with the `.rclx` extension. Readable and writable by people,
easy to validate by software; one file holds a project's whole release history.

```rclx
RCLX 0.2

PROJECT "Grandfile"
ID "grandfile"
LANGUAGES hu en

RELEASE 0.6.0
DATE 2026-11-29
STATUS released

CHANGE GF-0.6.0-01
TYPE added
SCOPE rclx
AUDIENCE user
IMPACT minor
TITLE@hu "RCLX changelog-nézet"
TITLE@en "RCLX changelog view"
ENDCHANGE

ENDRELEASE
ENDRCLX
```

## Contents

| Path | |
| --- | --- |
| [SPECIFICATION.md](SPECIFICATION.md) | The current specification (0.2) |
| [examples/](examples) | Valid example files |
| [examples/invalid/](examples/invalid) | Files every validator must reject (test fixtures) |
| [spec-archive/](spec-archive) | Earlier drafts |
| [CHANGELOG.rclx](CHANGELOG.rclx) | Changes of the specification itself – in RCLX, of course |

## Tooling

- **Grandfile** (Windows) opens `.rclx` files as a release-history view: validation with exact positions, syntax
  highlighting, type / audience / scope filters, language switch, a form to add changes with the next free
  identifier, canonical formatting and Markdown / HTML export. Its parser is the current reference implementation
  (`src/Grandfile.Rclx` in the Grandfile repository).

## Name

As of 2026-11 no other changelog or data format uses the name RCLX or the `.rclx` extension in a documented way.
The only known file with this extension is an application-private XML file (`<RoboCommandList>`) in a small
CANopen automation project; RCLX files are told apart by their first directive, `RCLX <version>`.
