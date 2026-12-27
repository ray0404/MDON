# MDON — Markdown Data Object Notation

**A formal, AST-first convention for authoring typed, JSON-compatible data directly inside readable CommonMark prose.**

- **Status:** Draft Specification (`v0.1`)
- **Base Syntax:** CommonMark `0.31.2` (`mdast`-compatible AST)
- **Data Model:** RFC 8259 JSON (UTF-8)
- **Validation Dialect:** JSON Schema Draft 2020-12 (offline-first)
- **Repository Stage:** Specification & CLI Contract (reference implementation planned)

---

## Why MDON?

In real-world documentation—awesome-lists, software catalogs, wiki specs, and LLM-generated summaries—authors frequently structure records as bolded bullet lists: `- **Key:** value`. MDON formalizes that emergent habit into a **lossless, round-trip specification** without turning Markdown into raw YAML or ugly escaped JSON.

Instead of inventing custom templating sigils, MDON relies on **inverted quoting**:

- **Prose strings are bare** — apostrophes, colons, parentheses, and long descriptions need no quote escaping.
- **Non-string scalars are backticked** — `` `1` ``, `` `true` ``, `` `null` ``, `` `[]` ``, and `` `{}` `` stay unambiguously typed.
- **Everything maps to standard CommonMark AST nodes** — documents render cleanly on GitHub, VS Code, Obsidian, and terminal pagers with zero plugins.

MDON is a **human-friendly authoring and view layer over canonical JSON**, not a replacement for JSON on the wire.

---

## Quick Example

### Input (`catalog.md`)

```markdown
- **etoney/cd_daw:** 
  - **Description:** Castle Danger Music Company's self-contained stem and multi-track processing tool, built so AI can see and run everything in a session. Drop in stems or multi-tracks, line them up, build each track's chain, and let Claude mix toward a reference song. It may grow into a full DAW. (The Mix System is the other half: plugins for mixing inside Studio One or another DAW.) Built on Tracktion Engine, used under the GPLv3, and JUCE, used under the AGPLv3. Crucible is GPLv3 (see LICENSE). The credits and licences for both, and for the code they bundle, are collected into THIRD-PARTY-NOTICES.txt at build time (installer/notices/) and ship with the app: About Crucible opens them. The Mix System plugins are separate programs and keep their own terms.
  - **Priority:** HIGH
  - **Tags:**
    - _audio_
    - _DAW_
    - _mixing_
    - _mastering_
  - **ID:** `1`
  - **isEssential:** `true`
```

### Parsed Output (RFC 8259 JSON)

```json
{
  "etoney/cd_daw": {
    "Description": "Castle Danger Music Company's self-contained stem and multi-track processing tool, built so AI can see and run everything in a session. Drop in stems or multi-tracks, line them up, build each track's chain, and let Claude mix toward a reference song. It may grow into a full DAW. (The Mix System is the other half: plugins for mixing inside Studio One or another DAW.) Built on Tracktion Engine, used under the GPLv3, and JUCE, used under the AGPLv3. Crucible is GPLv3 (see LICENSE). The credits and licences for both, and for the code they bundle, are collected into THIRD-PARTY-NOTICES.txt at build time (installer/notices/) and ship with the app: About Crucible opens them. The Mix System plugins are separate programs and keep their own terms.",
    "Priority": "HIGH",
    "Tags": ["audio", "DAW", "mixing", "mastering"],
    "ID": 1,
    "isEssential": true
  }
}
```

---

## Syntax Cheat Sheet

See [`SPEC.md`](./SPEC.md) for the complete normative parsing and serialization rules.

| JSON Type | MDON Syntax | Notes |
| :--- | :--- | :--- |
| **Object** | `- **Key:**` + nested `-` list | Accepts both `**Key:**` (canonical) and `**Key**:`. |
| **Special Key** | `` - **`$schema`:** ... `` / `` - **`"http:"`:** ... `` | Solo `inlineCode` inside `strong` handles Unicode, empty, or trailing-colon keys. |
| **String (bare)** | `- **Priority:** HIGH` | Multi-line wraps join with spaces; multi-paragraph prose joins with `\n\n`. |
| **String (multiline)** | `- **Script:**` + fenced code block | Fenced blocks remain verbatim strings regardless of language tag. |
| **String (escaped literal)** | `` - **ID_As_String:** `"1"` `` | RFC 8259 quoted string inside solo backticks encodes `"1"`, `"true"`, `""`, `"_tag_"`. |
| **Number / Boolean / Null** | `` `1` ``, `` `-3.14` ``, `` `true` ``, `` `null` `` | Strict RFC 8259 literals only; `02138` or `npm i` fall back to strings. |
| **Empty Containers** | `` `[]` `` / `` `{}` `` | Disambiguates empty arrays/objects from implicit `null` keys. |
| **Primitive / String Array** | `- audio` or `- _audio_` | Outer `_..._` stripped in unkeyed array items only. |
| **Array of Objects** | `1. **Title:** Intro` (Form A) or `1. - **Title:** Intro` (Form B) | Ordered lists (`1.`) distinguish arrays of objects from single objects. |
| **Embedded Block** | `<!-- mdon:start name="meta" -->` ... `<!-- mdon:end -->` | Allows structured MDON islands inside regular READMEs or docs. |

---

## Repository Layout

```text
mdon/
├── README.md          # Project overview, cheat sheet, and quickstart (this file)
├── SPEC.md            # Normative MDON v0.1 AST parsing & serialization specification
├── CLI-SPEC.md        # Normative `mdon` CLI & JSON Schema validation contract
├── schemas/           # (Planned) JSON Schemas for --report json and .mdonrc.json
├── fixtures/          # (Planned) Cross-language conformance suite (.md / .json / errors)
├── examples/          # (Planned) Annotated sample catalogs and embedded READMEs
└── src/               # (Planned) Reference parser, serializer, and CLI implementation
```

---

## Documentation Index

- **[`SPEC.md`](./SPEC.md)** — Three-stage CommonMark AST pipeline, key recognition, scalar coercion precedence, canonical serialization options, worked edge-case stress tests, diagnostic codes (`E_*` / `W_*`), and optional extension profiles (`inline-collections`, `plain-strings`, `schema-validation`).
- **[`CLI-SPEC.md`](./CLI-SPEC.md)** — Command grammar (`validate`, `parse`, `fmt`, `inspect`), stream routing (`stdout` vs `stderr`), offline `$schema`/`$ref` resolution, RFC 6901 JSON-Pointer-to-Markdown source mapping, structured diagnostic report formats (`human`, `json`, `ndjson`, `sarif`, `github`), `.mdonrc.json`, exit codes, and security guards.

---

## CLI Contract Overview (`mdon`)

The `mdon` CLI specification is defined in [`CLI-SPEC.md`](./CLI-SPEC.md). Once implemented, core workflows look like:

```bash
# Parse a standalone MDON document to RFC 8259 JSON
mdon parse catalog.md --pretty

# Validate against a local JSON Schema Draft 2020-12 file (offline by default)
mdon validate catalog.md --schema ./schemas/catalog.schema.json --strip-schema-key

# Validate embedded regions using a local $id schema registry and emit JSON report
mdon validate README.md --mode embedded --region project-meta --schema-dir ./schemas --report json --report-out -

# Pipe validated JSON straight into jq
mdon validate catalog.md --schema-dir ./schemas --emit-json --deny-warnings | jq '.Tracks[].Title'

# Enforce canonical formatting in CI
mdon fmt --check catalog.md

# Inspect classified AST blocks, regions, and resolved schemas
mdon inspect README.md --mode embedded
```

### Exit Codes

| Exit Code | Meaning |
| :--- | :--- |
| `0` | Success (warnings allowed unless `--deny-warnings` / `-W error`) |
| `1` | JSON Schema validation violation, `fmt --check` drift, or promoted warning |
| `2` | MDON syntax, AST structure, or embedded-region error |
| `3` | Schema discovery, offline resolution, remote-policy, or compilation error |
| `4` | I/O, UTF-8 encoding, or resource-limit (`--max-bytes` / `--max-depth`) error |
| `64` | Invalid CLI usage (`EX_USAGE`) |

---

## Diagnostics at a Glance

Parsers and validators share uniform codes (`E_*` error, `W_*` warning):

- **Structure & AST (`SPEC.md` §9):** `E_INVALID_ROOT`, `E_MIXED_LIST`, `E_MULTI_KEY_UNORDERED`, `E_DUPLICATE_KEY`, `E_EMPTY_KEY`, `E_HYBRID_VALUE`, `E_MULTIPLE_BLOCKS`, `W_IMPLICIT_NULL`, `W_UNSAFE_INTEGER`.
- **Regions, Schema & I/O (`CLI-SPEC.md` §7):** `E_REGION_NOT_FOUND`, `E_REGION_DUPLICATE_NAME`, `E_SCHEMA_MISSING`, `E_SCHEMA_READ_FAILED`, `E_SCHEMA_INVALID`, `E_SCHEMA_REMOTE_DISABLED`, `E_SCHEMA_REF_UNRESOLVED`, `E_SCHEMA_OUTSIDE_ROOT`, `E_SCHEMA_DIALECT_UNSUPPORTED`, `E_SCHEMA_VIOLATION`, `E_IO_ERROR`, `E_ENCODING_UTF8`, `E_MAX_BYTES_EXCEEDED`, `E_MAX_DEPTH_EXCEEDED`, `E_USAGE`.

---

## Design Non-Goals

- **Wire / storage replacement:** Keep canonical JSON as the source of truth for APIs, databases, and high-volume RPC payloads.
- **Unbounded code execution:** Fenced code blocks, inline code, and HTML tags are never executed or evaluated as templates.
- **Implicit network fetches:** `$schema` and `$ref` URLs stay offline unless `--allow-remote-schema` is explicitly supplied.

---

## Roadmap

1. **v0.1 — Specification & Contract (current):** Finalize `SPEC.md`, `CLI-SPEC.md`, and `README.md`.
2. **v0.1 — Schemas & Conformance Fixtures:** Publish `schemas/mdon-report.schema.json`, `schemas/mdonrc.schema.json`, and input/output/error fixture pairs covering every rule and diagnostic code.
3. **v0.1 — Reference Parser & CLI:** Implement TypeScript reference package (`unified`/`remark` `mdast` + Draft 2020-12 validator) passing the conformance suite with source-span error mapping.
4. **v0.2 — Tooling Extensions:** Watch mode, schema inference (`mdon infer-schema`), and optional LSP diagnostics layer over `--report json`.

---

## Initializing This Repository Locally

```bash
mkdir mdon && cd mdon
git init
mkdir -p schemas fixtures examples src
# Place SPEC.md, CLI-SPEC.md, and README.md in the repo root
git add README.md SPEC.md CLI-SPEC.md
git commit -m "docs: initial MDON v0.1 spec, CLI contract, and README"
```

---

## Versioning & Authorship

- **Spec & CLI Versioning:** Specification documents (`SPEC.md`, `CLI-SPEC.md`) version independently under SemVer pre-1.0 rules (breaking syntax changes bump the minor version during `0.x`).
- **Maintainer:** Ray Valentin (`ray0404`) / Ray Valentin Technologies LLC
- **License:** Not yet selected (consider MIT for reference code and CC-BY-4.0 or MIT for specification documents prior to public release).
