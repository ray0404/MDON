# MDON CLI Specification — `mdon` v0.1 (Draft)

- **Status:** Draft Proposal (Normative Reference)
- **Target Format Spec:** `SPEC.md` — MDON v0.1 (Draft)
- **Default Schema Dialect:** JSON Schema Draft 2020-12 (`https://json-schema.org/draft/2020-12/schema`)
- **Primary Binary Name:** `mdon`
- **Implementation Target:** Language-agnostic contract (Node.js/TypeScript, Rust, Go, Python, or Zig)
- **Normative Keywords:** `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, `MAY`, and `OPTIONAL` are interpreted per RFC 2119.

---

## 1. Scope & Design Goals

This document specifies the command-line interface contract for parsing, formatting, inspecting, and validating **MDON (Markdown Data Object Notation)** files against JSON Schema.

Core guarantees:

1. **Deterministic & Offline by Default:** `$schema` and `$id` URIs are identifiers, not required network endpoints. Remote HTTP/HTTPS fetches `MUST NOT` occur unless the user passes `--allow-remote-schema`.
2. **Clean Unix Stream Separation:** Machine-readable data payloads (`stdout`) and diagnostics/reports (`stderr`) stay separated by default so output pipes cleanly into tools like `jq`, `jref`, or CI parsers.
3. **AST-to-Markdown Source Mapping:** JSON Schema validation failures (RFC 6901 JSON Pointers) map back to exact 1-based line and column spans inside the source Markdown file, not just flattened JSON paths.
4. **Non-Interactive Execution:** Commands `MUST` run without interactive prompts, stdin stalls, or browser/GUI dependencies.

---

## 2. Command Grammar & Subcommands

```text
mdon <subcommand> [options] [file ...]
mdon --help | -h
mdon --version | -V
```

### 2.1 Input Arguments

- If **no `[file]`** is supplied, or a single argument is `-`, the CLI `MUST` read UTF-8 input from `stdin` and record its virtual filename as `<stdin>`.
- Passing `-` alongside file paths reads `stdin` for that entry only (once; duplicate `-` emits `E_USAGE`).
- Passing **multiple files** executes in deterministic argument order (no silent unsorted globbing; shell expansion or future explicit glob flags govern ordering).

### 2.2 Subcommands

| Subcommand | Alias | Purpose |
| :--- | :--- | :--- |
| `validate` | `val` | Parse MDON (Stages 1–3), resolve a JSON Schema, validate the resulting RFC 8259 instance, and report schema/parse diagnostics. |
| `parse` | — | Parse MDON (Stages 1–3) and emit RFC 8259 JSON to `stdout` (or `--out`). Does not require a schema. |
| `fmt` | `format` | Round-trip canonical formatter (`parse` -> canonical `serialize` per `SPEC.md` §7). Supports `--check` for CI and `--write` (`-w`) for atomic updates. |
| `inspect` | — | Diagnostic inspection helper: prints discovered embedded regions, key/value AST classifications, resolved schema URI/path, and source spans without running full validation output formatting. |

### 2.3 Global Options

| Flag | Short | Default | Description |
| :--- | :--- | :--- | :--- |
| `--help` | `-h` | — | Print usage for root or active subcommand and exit `0`. |
| `--version` | `-V` | — | Print CLI version, target MDON spec version (`0.1`), and supported JSON Schema dialects; exit `0`. |
| `--config <path>` | `-c` | Auto-discover | Path to `.mdonrc.json` (disables discovery when `--no-config` is passed). |
| `--no-config` | — | `false` | Ignore local `.mdonrc.json` files. |
| `--color <mode>` | — | `auto` | ANSI styling for `human` output: `auto`, `always`, `never`. Honors `NO_COLOR` (overrides `auto`) and `FORCE_COLOR`. |
| `--quiet` | `-q` | `false` | Suppress informational/success lines on `stderr`; errors are still emitted. |

---

## 3. Subcommand Options Reference

### 3.1 Parsing & Input Options (`validate`, `parse`, `fmt`, `inspect`)

| Flag | Type / Values | Default | Behavior |
| :--- | :--- | :--- | :--- |
| `--mode <m>` | `document` \| `embedded` | `document` | Sets `SPEC.md` §2.2 operating mode. Automatically switches to `embedded` if `--region` or `--all-regions` is passed. |
| `--region <name>` | String (repeatable) | None | Extracts only `<!-- mdon:start name="<name>" -->` ... `<!-- mdon:end -->` regions. Missing names emit `E_REGION_NOT_FOUND` (exit `2`). |
| `--all-regions` | Boolean | `false` | Extracts every `<!-- mdon:start -->` block in file order. In `parse`, emits a JSON array of objects unless `--region-envelope` wraps each item with `{ name, index, span, data }`. |
| `--profile <ext>` | `inline-collections` \| `plain-strings` (repeatable / CSV) | None | Opt-in `SPEC.md` §10 extension profiles. `fmt` rejects `plain-strings` with `E_USAGE` because flattening Markdown destroys round-trip fidelity. |
| `--integer-mode <m>` | `number` \| `bigint` \| `string` | `number` | Controls Stage 3 handling of integers outside IEEE 754 safe bounds ($\pm(2^{53}-1)$). Under `number`, emits `W_UNSAFE_INTEGER`. Under `bigint`/`string`, preserves exact digits for parsers supporting arbitrary precision. |
| `--max-bytes <n>` | Integer (`0` disables) | `16777216` (16 MiB) | Maximum input size per file/stream before aborting with `E_MAX_BYTES_EXCEEDED` (exit `4`). |
| `--max-depth <n>` | Integer (`0` disables) | `64` | Maximum AST list nesting depth before aborting with `E_MAX_DEPTH_EXCEEDED` (exit `4`). |
| `--deny-warnings` | Boolean (alias: `-W error`) | `false` | Treats active `W_*` warnings (`W_IMPLICIT_NULL`, `W_UNSAFE_INTEGER`) as failures (exit `1` in `validate`, `2` in `parse`/`fmt --check`). |
| `--allow-warn <code>` | Code \| `all` (repeatable) | None | Suppresses specific warning codes (e.g., `--allow-warn W_IMPLICIT_NULL`). Cannot suppress `E_*` errors. |

### 3.2 Schema Resolution & Validation Options (`validate`)

| Flag | Short | Default | Behavior |
| :--- | :--- | :--- | :--- |
| `--schema <src>` | `-s` | Auto-resolve | Explicit local schema file path, `-` (read schema from `stdin` when MDON comes from file path), or registered `$id` URI. Highest precedence (§5.1). |
| `--schema-dir <dir>` | — | None | Repeatable. Recursively loads `*.schema.json` and `*.json` into an offline schema registry keyed by each file's `$id` (and normalized `file://` URI), enabling multi-file `$ref` resolution with zero network access. |
| `--schema-map <uri=path>` | — | None | Repeatable. Maps a virtual URI or prefix (e.g., `https://example.com/schemas/=/abs/path/schemas/`) to a local file or directory. |
| `--dialect <id>` | — | `2020-12` | Default JSON Schema draft when schema omits `$schema`: `2020-12`, `2019-09`, or `draft-07`. |
| `--allow-remote-schema` | — | `false` | Permits fetching `http://` or `https://` `$schema`/`$ref` targets over the network. Disabled by default; unmapped remote URIs otherwise fail with `E_SCHEMA_REMOTE_DISABLED` (exit `3`). |
| `--allow-schema-outside-root` | — | `false` | Permits **in-file** `$schema` or front matter `schema` relative paths to traverse outside the input file's directory (or `--schema-root`). Does not restrict explicit CLI `--schema` flags. |
| `--schema-root <dir>` | — | Input file dir | Restricts relative in-file schema lookups to descendants of `<dir>` unless `--allow-schema-outside-root` is set. |
| `--require-schema` / `--no-require-schema` | — | `true` | When `true`, files with no discoverable schema fail with `E_SCHEMA_MISSING` (exit `3`). When `false`, those files are parsed only (emitting `W_SCHEMA_SKIPPED`). |
| `--strip-schema-key` | — | `false` | Removes a root-level `$schema` property from the instance **after** schema lookup and **before** Draft 2020-12 validation, preventing collisions with schemas that specify `"additionalProperties": false`. |
| `--format-assert` | — | `false` | Enables strict format assertion (`uri`, `date`, `date-time`, `email`, `uuid`, `ipv4`, etc.). Draft 2020-12 treats `format` as annotation-only unless explicitly asserted. |
| `--strict-schema` / `--no-strict-schema` | — | `true` | Rejects unknown keywords or malformed schema constructs during compilation (matching strict validator semantics such as Ajv strict mode). |
| `--all-errors` / `--fail-fast` | — | `--all-errors` | Collects all validation violations per file (`--all-errors`) or stops after the first violation per file (`--fail-fast`). |
| `--max-errors <n>` | — | `100` | Caps emitted `E_SCHEMA_VIOLATION` entries per file (`0` = unlimited) to prevent log flooding on large catalog files. |
| `--emit-json` | — | `false` | Writes the validated RFC 8259 JSON payload to `stdout` when validation succeeds (suppresses payload output on failure). |

### 3.3 Diagnostic & Output Options (`validate`, `parse`, `fmt`)

| Flag | Short | Default | Behavior |
| :--- | :--- | :--- | :--- |
| `--report <fmt>` | — | `human` | Diagnostic output format: `human`, `json`, `ndjson`, `sarif` (SARIF v2.1.0), or `github` (workflow command annotations). |
| `--report-out <path>` | — | `stderr` (see §4) | Writes the formatted diagnostic report to `<path>` instead of `stderr`/`stdout`. |
| `--out <path>` | `-o` | `stdout` | Destination file for `parse` JSON output or `fmt` formatted Markdown (single-input only). |
| `--pretty` / `--compact` | — | `--pretty` (TTY), `--compact` (pipe) | Controls indentation (2 spaces vs minified) of emitted JSON payloads. |
| `--check` | — | `false` | (`fmt` only) Exits `1` if any input differs from canonical serialization, printing unified diff to `stderr` without modifying files. |
| `--write` | `-w` | `false` | (`fmt` only) Writes formatted Markdown atomically (temp file in same directory + rename) preserving original permissions. Rejected if input is `<stdin>`. |
| `--null-style <s>` | — | `explicit` | (`fmt` only) `explicit` (`` `null` ``) \| `empty` (bare `- **Key:**`). |
| `--tag-style <s>` | — | `plain` | (`fmt` only) `plain` (`- audio`) \| `italic` (`- _audio_`). |
| `--object-array-style <s>` | — | `inline-fields` | (`fmt` only) `inline-fields` (Form A) \| `nested-bullets` (Form B). |
| `--indent <n>` | — | `2` | (`fmt` only) Spaces per unordered indent level (ordered `1.`–`9.` lists use 3 spaces per `SPEC.md` §7.1). |

---

## 4. Stream Separation Contract (`stdout` vs `stderr`)

Mixing JSON data payloads and validation reports on the same stream breaks pipelines. Implementations `MUST` follow this exact routing table:

| Subcommand & Flags | `stdout` | `stderr` |
| :--- | :--- | :--- |
| `parse` (success) | Parsed RFC 8259 JSON | Warnings (`--report`) |
| `parse` (error) | Empty | Error report (`--report`) |
| `validate` (`--report human`, no `--emit-json`) | Empty (quiet on pass) | Human diagnostics + summary |
| `validate` (`--report json\|ndjson\|sarif`, no `--emit-json`) | Empty *unless* `--report-out -` | Structured report (or empty if `--report-out <path>`) |
| `validate` (`--report json`, `--report-out -`, no `--emit-json`) | Structured JSON report | Minimal fatal crash text only |
| `validate` (`--emit-json`, pass) | Validated RFC 8259 JSON | Diagnostics/warnings (`--report`) |
| `validate` (`--emit-json`, fail) | Empty | Diagnostics (`--report`) |
| `fmt` (default) | Canonically formatted MDON | Diagnostics/warnings |
| `fmt --write` / `fmt --check` | Empty | Diffs / status summary |
| `inspect` (`--report json` \| default) | Inspection JSON / tree | Fatal parse/IO errors |

> **Pipeline Note:** To capture a machine-readable JSON validation report on `stdout` (for `jq`), pass `--report json --report-out -`. To pipe parsed JSON data into `jq` only when schema validation succeeds, pass `--emit-json` (keeping diagnostics on `stderr`).

---

## 5. Schema Resolution & Validation Semantics

### 5.1 Precedence Order

For each parsed document (or embedded region), `mdon validate` resolves the active schema using the first matching rule:

1. **CLI `--schema` flag** (explicit override).
2. **YAML/TOML/JSON Front Matter `schema` field** (if present and front matter is not ignored). Relative paths resolve against the **input MDON file's directory** (`cwd` for `<stdin>`).
3. **Root-level MDON `$schema` property** (if the parsed root is a JSON object with a string `"$schema"` value).
4. **Configuration file `rules` match** (`.mdonrc.json` glob matching the input file path relative to the config directory).
5. **None found:** Emit `E_SCHEMA_MISSING` (exit `3`), unless `--no-require-schema` is passed (emits `W_SCHEMA_SKIPPED` and skips validation).

### 5.2 Offline URI & `$ref` Resolution

In JSON Schema Draft 2020-12, `$schema` and `$id` serve as **canonical URI identifiers** and do not need to resolve on the public internet. For any URI encountered in `--schema`, front matter, root `$schema`, or nested `$ref` keywords, resolve in order:

1. Exact match in `--schema-map` (and longest prefix match for directory mappings).
2. Exact `$id` match in schemas preloaded via `--schema-dir`.
3. Local filesystem path (absolute, `file://`, or relative to the referring schema/MDON file's base directory, enforced against `--schema-root` for untrusted in-file declarations).
4. If the URI scheme is `http` or `https`:
   - If `--allow-remote-schema` is `false` (default): fail immediately with `E_SCHEMA_REMOTE_DISABLED`.
   - If `--allow-remote-schema` is `true`: fetch with TLS verification, a 10-second timeout, and a 5 MiB response cap.
5. Otherwise: fail with `E_SCHEMA_REF_UNRESOLVED`.

### 5.3 Root `$schema` vs `additionalProperties: false`

Because MDON files commonly declare their schema inline via `- **$schema:** ./catalog.schema.json`, schemas authored with `"additionalProperties": false` will reject `"$schema"` unless the schema explicitly permits `"$schema": { "type": "string" }`.

- By default, `mdon validate` passes the **complete** parsed object (including `$schema`) to the validator to preserve strict JSON Schema semantics.
- Passing `--strip-schema-key` removes only the root-level `$schema` property **after** step 5.1 resolves it and **before** running validation, and annotates the hint in `E_SCHEMA_VIOLATION` messages when `additionalProperty === "$schema"`.

### 5.4 Region Validation in Embedded Mode

When `--mode embedded` validates multiple regions inside a single README:

- Each region is validated **independently** against its resolved schema (each region keeps its own source span offsets relative to the full host Markdown file, so line numbers always reflect the real file).
- Front matter `schema` applies as the fallback default for regions lacking an inline `$schema` key.
- Named regions can match distinct schemas via `.mdonrc.json` using `"region"` selectors (see §8.1).

---

## 6. AST-to-JSON-Pointer Source Mapping

Every compliant validator implementation `SHOULD` construct a `SourceMap` during Stage 2 and Stage 3 mapping each **RFC 6901 JSON Pointer** (`~` escaped as `~0`, `/` escaped as `~1`) to its originating Markdown location:

```text
SourceMap Entry:
  pointer:    RFC 6901 string (e.g., "/Tracks/1/Duration")
  file:       string (path or "<stdin>")
  region:     string | null
  keySpan:    { start: { line, column, offset }, end: { line, column, offset } } | null
  valueSpan:  { start: { line, column, offset }, end: { line, column, offset } }
```

All `line` and `column` values are **1-based** (UTF-8 Unicode scalar / code-point columns, matching editors); `offset` is **0-based UTF-8 byte offset**.

### 6.1 Error Location Fallback Rules

JSON Schema errors do not always point directly to a scalar value:

1. **Value error** (`type`, `enum`, `pattern`, `minimum`, `format`): anchor caret on `valueSpan`.
2. **Missing required property** (`required`, `missingProperty: "Priority"`): anchor on the parent object's `keySpan` (or first line of the object `list` node when root), noting the missing key name in the hint.
3. **Additional / disallowed property** (`additionalProperties`, `propertyNames`): anchor on the offending property's `keySpan` (using `instancePath + "/" + escapeJsonPointer(additionalProperty)`).
4. **Array length error** (`minItems`, `maxItems`, `uniqueItems`): for `uniqueItems`, point to the duplicate element's `valueSpan` when exposed by validator params; otherwise point to the array's `keySpan`.

### 6.2 Example Human Diagnostic (`stderr`)

If `catalog.md` accidentally encodes `Duration` as `"215"` (string instead of integer) inside `Tracks[1]`:

```text
error[E_SCHEMA_VIOLATION]: /Tracks/1/Duration must be integer (received string)
  --> catalog.md:38:20
   |
37 |   2. - **Title:** Main Theme
38 |      - **Duration:** `"215"`
   |                      ^^^^^^^ expected type "integer" (schema: #/properties/Tracks/items/properties/Duration/type)
   |
   = hint: Remove inner quotes to emit an integer literal: `215`

Validated 1 file: 0 passed, 1 failed (1 error, 0 warnings)
```

---

## 7. Diagnostic Codes & Structured Report Format

### 7.1 Complete Diagnostic Code Registry

Core parse/AST codes (`SPEC.md` §9) and CLI/schema codes share one uniform code format (`E_*` error, `W_*` warning):

| Code | Severity | Exit Class | Trigger |
| :--- | :--- | :--- | :--- |
| `E_INVALID_ROOT` | Error | `2` | Root has 0 or >1 non-comment blocks, or is not a `list` |
| `E_MIXED_LIST` | Error | `2` | Unordered list mixes keyed and unkeyed items |
| `E_MULTI_KEY_UNORDERED` | Error | `2` | Unordered item has multiple unseparated keyed lines |
| `E_DUPLICATE_KEY` | Error | `2` | Duplicate key inside one object |
| `E_EMPTY_KEY` | Error | `2` | Bare `**:**` key with empty text |
| `E_HYBRID_VALUE` | Error | `2` | Item mixes inline text and a nested `list` or `code` block |
| `E_MULTIPLE_BLOCKS` | Error | `2` | Keyed item has more than one nested `list` or `code` block |
| `E_REGION_NOT_FOUND` | Error | `2` | Requested `--region <name>` missing in file |
| `E_REGION_DUPLICATE_NAME` | Error | `2` | Two embedded blocks share the same `name="..."` |
| `W_IMPLICIT_NULL` | Warning | `0` (`1` w/ `-W error`) | Bare empty key resolved to `null` |
| `W_UNSAFE_INTEGER` | Warning | `0` (`1` w/ `-W error`) | Integer exceeds IEEE 754 safe bounds |
| `W_SCHEMA_SKIPPED` | Warning | `0` | No schema resolved while `--no-require-schema` is active |
| `E_SCHEMA_MISSING` | Error | `3` | No schema resolved and `--require-schema` is active |
| `E_SCHEMA_READ_FAILED` | Error | `3` | Schema file unreadable or invalid JSON syntax |
| `E_SCHEMA_INVALID` | Error | `3` | Schema fails Draft meta-schema / strict compilation |
| `E_SCHEMA_REMOTE_DISABLED` | Error | `3` | Unmapped `http(s)://` URI hit without `--allow-remote-schema` |
| `E_SCHEMA_REF_UNRESOLVED` | Error | `3` | `$ref` target cannot be resolved in registry or local filesystem |
| `E_SCHEMA_OUTSIDE_ROOT` | Error | `3` | In-file schema path escaped `--schema-root` |
| `E_SCHEMA_DIALECT_UNSUPPORTED` | Error | `3` | Schema declares an unsupported `$schema` dialect |
| `E_SCHEMA_VIOLATION` | Error | `1` | Instance violates JSON Schema rule |
| `E_IO_ERROR` | Error | `4` | Input file missing, permission denied, or write failure |
| `E_ENCODING_UTF8` | Error | `4` | Invalid UTF-8 byte sequence in input |
| `E_MAX_BYTES_EXCEEDED` | Error | `4` | Input exceeded `--max-bytes` |
| `E_MAX_DEPTH_EXCEEDED` | Error | `4` | AST nesting exceeded `--max-depth` |
| `E_USAGE` | Error | `64` | Unknown flag, invalid flag value, or conflicting options |

### 7.2 Exit Codes & Precedence

| Code | Meaning |
| :--- | :--- |
| `0` | Success (all files passed; warnings allowed unless `--deny-warnings`) |
| `1` | Schema validation violation (or `fmt --check` drift, or warning promoted via `--deny-warnings`) |
| `2` | MDON syntax, AST, or embedded-region error |
| `3` | Schema discovery, resolution, remote-policy, or compilation error |
| `4` | I/O, UTF-8 decoding, or resource-limit error |
| `64` | Invalid CLI invocation (`sysexits.h` `EX_USAGE`) |

When batch processing yields multiple distinct failure classes, the process exit code `MUST` follow precedence **`64 > 4 > 3 > 2 > 1 > 0`**, while the diagnostic report lists every file's individual errors.

### 7.3 JSON Report Format (`--report json`)

```json
{
  "reportVersion": "0.1.0",
  "tool": {
    "name": "mdon",
    "version": "0.1.0-draft",
    "specVersion": "0.1"
  },
  "ok": false,
  "exitCode": 1,
  "summary": {
    "files": 1,
    "passed": 0,
    "failed": 1,
    "errors": 1,
    "warnings": 0
  },
  "files": [
    {
      "path": "catalog.md",
      "mode": "document",
      "regions": [
        {
          "name": null,
          "schema": "./schemas/catalog.schema.json",
          "ok": false,
          "diagnostics": [
            {
              "code": "E_SCHEMA_VIOLATION",
              "severity": "error",
              "stage": "validation",
              "message": "/Tracks/1/Duration must be integer (received string)",
              "instancePath": "/Tracks/1/Duration",
              "schemaPath": "#/properties/Tracks/items/properties/Duration/type",
              "keyword": "type",
              "params": { "type": "integer" },
              "span": {
                "start": { "line": 38, "column": 20, "offset": 912 },
                "end": { "line": 38, "column": 27, "offset": 919 }
              },
              "hint": "Remove inner quotes to emit an integer literal: `215`"
            }
          ]
        }
      ]
    }
  ]
}
```

- **`--report ndjson`:** Emits one self-contained JSON diagnostic object per line (plus a final `{"type":"summary", ...}` record), suitable for streaming large batches.
- **`--report sarif`:** Emits SARIF v2.1.0 mapping `code` -> `ruleId`, `span` -> `physicalLocation.region`, and `severity` -> `level`.
- **`--report github`:** Emits `::error file=...,line=...,col=...,title=E_SCHEMA_VIOLATION::...` workflow annotations.

---

## 8. Configuration File & Environment Variables

### 8.1 `.mdonrc.json`

Auto-discovered by walking upward from `cwd` to the nearest `.git` directory or filesystem root (unless `--no-config` or `--config` is passed).

```json
{
  "$schema": "./schemas/mdonrc.schema.json",
  "schemaDir": ["./schemas"],
  "schemaMap": {
    "[https://example.com/schemas/](https://example.com/schemas/)": "./schemas/"
  },
  "dialect": "2020-12",
  "allowRemoteSchema": false,
  "stripSchemaKey": true,
  "denyWarnings": false,
  "format": {
    "nullStyle": "explicit",
    "tagStyle": "plain",
    "objectArrayStyle": "inline-fields",
    "indent": 2
  },
  "rules": [
    {
      "files": ["docs/catalog/*.md"],
      "mode": "document",
      "schema": "./schemas/catalog.schema.json"
    },
    {
      "files": ["README.md"],
      "mode": "embedded",
      "region": "project-meta",
      "schema": "./schemas/project-meta.schema.json",
      "profiles": ["inline-collections"]
    }
  ]
}
```

### 8.2 Environment Variables & Precedence

| Variable | Maps To | Notes |
| :--- | :--- | :--- |
| `MDON_CONFIG` | `--config` | Default config file path if `--config` is unset |
| `MDON_SCHEMA_DIR` | `--schema-dir` | Path-separator list (`:` on POSIX, `;` on Windows) |
| `MDON_MAX_BYTES` | `--max-bytes` | Numeric byte limit |
| `NO_COLOR` | `--color never` | Any non-empty value disables ANSI output when `--color auto` |
| `FORCE_COLOR` | `--color always` | Overridden by `NO_COLOR` |

**Configuration Precedence:** CLI flags > environment variables > `.mdonrc.json` > built-in defaults.

---

## 9. Security & CI Integration Examples

### 9.1 Security Requirements for Untrusted Input

- **Path Traversal Guard:** In-file `$schema` and front matter `schema` relative paths `MUST` resolve strictly inside `--schema-root` (default: input file directory) unless `--allow-schema-outside-root` is set.
- **ReDoS Mitigation:** Implementations validating untrusted data against third-party JSON Schemas `SHOULD` use a linear-time regex engine (e.g., RE2) or enforce per-pattern evaluation timeouts for `pattern` / `patternProperties`.
- **Resource Caps:** Enforce `--max-bytes` and `--max-depth` before handing input to the CommonMark AST builder.
- **No Code Execution:** `mdon` `MUST NOT` evaluate code inside fenced blocks, inline code, HTML `<script>` tags, or schema custom JS functions.

### 9.2 Unix Pipeline & CI Snippets

Validate and pipe into `jq` only on success:

```bash
mdon validate catalog.md \
  --schema ./schemas/catalog.schema.json \
  --strip-schema-key \
  --emit-json \
  --deny-warnings \
| jq '.Tracks[] | select(.Duration > 180) | .Title'
```

Validate embedded README blocks offline using a local `$id` registry:

```bash
mdon validate README.md \
  --mode embedded \
  --region project-meta \
  --schema-dir ./schemas \
  --report json \
  --report-out -
```

Minimal GitHub Actions CI step:

```yaml
- name: Validate MDON specs and formatting
  run: |
    mdon fmt --check docs/catalog/*.md
    mdon validate docs/catalog/*.md --schema-dir ./schemas --format-assert --report github
```

---

## 10. Non-Goals (Deferred to v0.2+)

The following capabilities are intentionally outside v0.1 scope:

- **Watch mode / interactive TUI** (stdout/stderr stateless batch invocation only in v0.1).
- **Schema inference (`mdon infer-schema`)** generating Draft 2020-12 schemas from sample MDON documents.
- **Streaming multi-GB input** (CommonMark block parsing operates in-memory; `--max-bytes` sets an explicit ceiling).
- **Language Server Protocol (LSP)** diagnostics for editors (the `--report json` source-span contract is structured so an LSP wrapper can consume it cleanly later).
