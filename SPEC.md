# MDON: Markdown Data Object Notation — Specification v0.1 (Draft)

- **Status:** Draft Proposal (Normative Reference)
- **Base Syntax:** CommonMark 0.31.2
- **Target AST Model:** `mdast` (or equivalent CommonMark AST node model)
- **Output Data Model:** RFC 8259 JSON (UTF-8)
- **Normative Keywords:** `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, `MAY`, and `OPTIONAL` are interpreted per RFC 2119.

---

## 1. Design Philosophy & Readability Trade-Off Matrix

MDON is a **human-readable projection and authoring notation** over CommonMark AST nodes—not a replacement for JSON on the wire. It preserves **inverted quoting** (prose strings are bare; non-string literals are delimited with inline backticks) and restricts formatting rules **only** where omitting a constraint causes silent data loss or unresolvable ambiguity.

| Design Decision | Readability Cost | Strictness / Round-Trip Benefit | Verdict |
| :--- | :--- | :--- | :--- |
| Accept both `**Key:**` (canonical) and `**Key**:` | None (matches human habits) | Eliminates the most common authoring mistake | **Adopted** (accept both, emit `**Key:**`) |
| Arbitrary Unicode keys (+ inline-code JSON escape for empty/special keys) | None for normal keys; minor for edge keys | Supports 100% of RFC 8259 keys (`@context`, `$schema`, `a.b`, spaces, `""`) | **Adopted** |
| Solo `inlineCode` coerces strict RFC 8259 literals only (`true`, `false`, `null`, number, `[]`, `{}`) | None | Prevents silent corruption of zip codes (`02138`), hex (`0xFF`), or CLI commands (`npm i`) | **Adopted** |
| RFC 8259 quoted string inside solo `inlineCode` (e.g., `` `"1"` ``, `` `""` ``, `` `"_audio_"` ``) | Low (rarely needed in prose) | Makes 100% of string edge cases lossless without inventing new sigils | **Adopted** |
| Bare empty key (`- **Notes:**`) parses as `null` (with optional lint warning) | Negative (more readable than mandatory `` `null` ``) | Matches YAML intuition; canonical serializer emits `` `null` `` explicitly | **Adopted** (parse lenient, serialize explicit) |
| Ordered lists (`1.`) REQUIRED for arrays of objects | Low (`1.` reads naturally for record lists) | Eliminates ambiguity between single objects, duplicate keys, and arrays of 1-key objects | **Adopted** |
| Unkeyed unordered items (`- audio` or `- _audio_`) both parse as strings; outer `_..._` stripped in arrays only | Negative (keeps original `_tag_` style valid while making plain bullets valid too) | Avoids breaking `my_module_name` or emphasized prose inside objects | **Adopted** |
| Fenced code blocks ALWAYS parse as verbatim multiline strings | None | Preserves code/JSON snippets safely without surprise evaluation; clean YAML `|` behavior | **Adopted** |
| Non-empty inline JSON (`` `[1, 2, 3]` ``, `` `{"a":1}` ``) excluded from core | Low (extra lines for short numeric lists) | Prevents accidentally evaluating JSON documentation strings as data structures | **Excluded from core** (optional extension) |
| Mixed keyed/unkeyed items in one unordered list are errors | None (rarely intentional) | Prevents silent guessing between `{}` and `[]` | **Adopted** (`E_MIXED_LIST`) |

---

## 2. Parsing Pipeline & Operating Modes

### 2.1 Three-Stage Pipeline

Implementations `MUST` separate Markdown lexing/parsing from MDON semantics:

1. **Stage 1 — CommonMark Parse:** Parse UTF-8 input per CommonMark 0.31.2 into an AST (exposing node types, children, literal values, and—for source-preserving strings—line/column/offset positions).
2. **Stage 2 — Structural Classification:** Walk block-level AST nodes to classify containers as JSON Objects or JSON Arrays and extract keys (§4–§5).
3. **Stage 3 — Value & Scalar Coercion:** Resolve each property value or array element in strict precedence order (§6).

### 2.2 Operating Modes

- **Document Mode (default for standalone `.mdon.md` files):**
  - Optional leading front matter (YAML/TOML/JSON delimited at byte 0) and block-level HTML comments (`<!-- ... -->`) are ignored.
  - Remaining top-level AST nodes `MUST` consist of **exactly one** `list` node. Zero nodes or multiple top-level non-comment blocks `MUST` emit `E_INVALID_ROOT`.
- **Embedded Mode (for READMEs, wikis, awesome-lists):**
  - Parsers `MAY` restrict extraction to blocks bounded by block-level HTML comment markers:
    - `<!-- mdon:start -->` ... `<!-- mdon:end -->`
  - Content outside markers is ignored. If multiple marked regions exist, parsers either return an array of parsed documents or require named markers (`<!-- mdon:start name="catalog" -->`).
- **Diagnostic Mode:**
  - `strict` (default): All `E_*` diagnostics abort parsing; `W_*` diagnostics are reported without failing.
  - `plain-strings` (optional extraction flag): Flattens bare inline strings via AST plain-text projection instead of preserving inline Markdown syntax (§6.6).

---

## 3. AST Node Model Reference

Rules below use `mdast`-style node names. Any CommonMark 0.31.2 parser providing equivalent nodes is conformant:

| AST Node | CommonMark Construct | Relevant Properties |
| :--- | :--- | :--- |
| `list` | Bullet (`-`, `*`, `+`) or ordered (`1.`, `1)`) list | `ordered: boolean`, `children: listItem[]` |
| `listItem` | Individual list entry | `children: BlockNode[]` (includes `paragraph`, `list`, `code`, `html`) |
| `paragraph` | Block of inline nodes | `children: InlineNode[]`, source offsets |
| `strong` | `**...**` or `__...__` | `children: InlineNode[]` |
| `emphasis` | `*...*` or `_..._` | `children: InlineNode[]` |
| `inlineCode` | `` `...` `` (single or multi-backtick) | `value: string` (CommonMark-normalized content) |
| `code` | Fenced (```` ``` ```` / `~~~`) or indented code block | `lang: string \| null`, `value: string` |
| `text` | Plain inline text | `value: string` |
| `softBreak` | Single `\n` inside paragraph | Represents line wrap |
| `hardBreak` | Trailing `\` or 2+ trailing spaces before `\n` | Represents explicit newline |
| `html` | Block-level `<!-- ... -->` or raw HTML block | `value: string` |

**Block-Level Comment Filtering:** Any `html` block node whose trimmed `value` matches `^<!--[\s\S]*-->$` is stripped from `root.children` and `listItem.children` before Stage 2 classification. Inline HTML comments inside paragraphs are NOT stripped (to avoid corrupting literal HTML text in prose values).

**CommonMark List-Marker Note:** In CommonMark, changing bullet characters (`-` to `*`) or ordered delimiters (`1.` to `1)`) splits a list into two sibling `list` nodes. MDON treats `-`, `*`, and `+` identically when consistent within a single list, and rejects sibling lists at the same level via `E_INVALID_ROOT` / `E_MULTIPLE_BLOCKS`.

**Trailing Spaces Note:** CommonMark 0.31.2 (§4.8) strips final spaces and tabs from paragraph lines before inline parsing. Inputs like `- **etoney/cd_daw:**   ` therefore produce no stray `hardBreak` or trailing space node.

---

## 4. Key Recognition & Normalization

### 4.1 Keyed Paragraph Rule

A `paragraph` node is **Keyed** if and only if:

1. `paragraph.children[0]` is a `strong` node.
2. **Colon Delimiter (either form accepted):**
   - **Canonical Form (`**Key:**`):** The flattened raw text of the `strong` node ends with ASCII `:`.
   - **Alternate Form (`**Key**:`):** `paragraph.children[1]` is a `text` node whose `value` begins with ASCII `:`.
3. **Post-Delimiter Boundary:** Immediately after the delimiter `:`, the remainder of the `paragraph` `MUST` be one of:
   - End of paragraph (no further inline nodes),
   - A `softBreak` or `hardBreak` node, OR
   - A `text` node beginning with at least one ASCII horizontal whitespace character (`U+0020` space or `U+0009` tab).

This prevents false matches such as `- **http**:**//example.com**` or `- **foo:**bar`.

> **Limitation / Escape:** Because CommonMark unescapes `\:` inside AST `text` nodes, an array element needing to begin with literal `**Note:** ...` `MUST` be written as a solo code span (`` - `**Note:** ...` ``) or RFC 8259 string (`` - `"**Note:** ..."` ``). Since its first inline node is `inlineCode` rather than `strong`, it is never misclassified as a key.

### 4.2 Key Extraction & Special Keys

1. Extract the content inside `strong` excluding the single trailing delimiter `:` (for Canonical Form).
   - **Solo `inlineCode` key check:** If the key content inside `strong` (after removing the trailing delimiter `:`) consists solely of a single `inlineCode` node:
     - If `inlineCode.value` matches the strict RFC 8259 JSON string regex (§6.4e), decode it via `JSON.parse()` to obtain the exact key string. This handles empty keys (`` **`""`:** ``), keys with leading/trailing spaces (`` **`" id "`:** ``), keys with trailing colons (`` **`"http:"`:** ``), or keys containing literal asterisks.
     - Otherwise, use `inlineCode.value` literally (e.g., `` **`$schema`:** `` -> `"$schema"`, `` **`a*b`:** `` -> `"a*b"`).
   - **Standard key:** Take the plain-text concatenation of inline children inside `strong` (without trailing `:`), then trim leading and trailing ASCII whitespace (`U+0020`, `U+0009`).
     - Any valid UTF-8 characters are allowed (`etoney/cd_daw`, `@context`, `a.b.c`, `Release Date`, `foo:bar` -> `"foo:bar"`).
     - Note: Intraword underscores (`etoney/cd_daw`) remain literal in CommonMark.
2. If the resulting bare (non-quoted) key is empty (`""`, e.g., `**:**`), emit `E_EMPTY_KEY`.
3. If an object already contains an identical key string, emit `E_DUPLICATE_KEY`.

### 4.3 Post-Key Inline Slice

Everything in `paragraph.children` immediately after the delimiter `:` and **one** optional separator (either a single `softBreak`/`hardBreak`, or all leading ASCII spaces/tabs immediately after `:`) forms the **Key's Inline Value**.

---

## 5. Structural Container Classification

Let `parseList(listNode)` determine the JSON container type:

```text
FUNCTION parseList(listNode):
  IF listNode.ordered == true:
    // Ordered lists ALWAYS produce JSON Arrays.
    RETURN listNode.children.map(parseOrderedItem)

  // Unordered list: classify every item as keyed or unkeyed.
  statuses = listNode.children.map(item -> isKeyedItem(item))

  IF ALL statuses are false:
    RETURN listNode.children.map(parseArrayItem)

  IF ALL statuses are true:
    obj = {}
    FOR item IN listNode.children:
      (key, value) = parseSingleKeyObjectItem(item)
      IF key IN obj: THROW E_DUPLICATE_KEY(key)
      obj[key] = value
    RETURN obj

  THROW E_MIXED_LIST
```

### 5.1 Unordered Keyed Item (`parseSingleKeyObjectItem`)

Inside an unordered object list (`- **Key:** ...`):

- `item.children[0]` `MUST` be a Keyed `paragraph`.
- **Single-key constraint:** Additional `paragraph` siblings inside the same `item` are treated as **continuation paragraphs of that same key's string value** (joined with `"\n\n"`), even if a later paragraph happens to start with `**Note:**`. This protects prose descriptions from accidentally spawning sibling keys.
- **Exception — accidental multi-key detection:** If `item.children[0]` itself contains a `softBreak`/`hardBreak` followed immediately by another Keyed line **and** no empty line separates them (e.g., `- **Title:** A\n  **Dur:** \`1\``), parsers `SHOULD` emit `E_MULTI_KEY_UNORDERED` ("Split into separate `- **Key:**` items for an object, or use an ordered list `1.` for an array of objects").
- **Block value rules:**
  - If `item.children` contains a nested `list` or `code` block, the Key's Inline Value `MUST` be empty; otherwise emit `E_HYBRID_VALUE`.
  - At most one `list` or one `code` block may follow the Keyed `paragraph` (`E_MULTIPLE_BLOCKS` otherwise).
  - Loose lists (blank line between `- **Tags:**` and its nested `- item` list) are fully valid because the AST places `paragraph` and `list` as direct siblings inside `item.children`.

### 5.2 Ordered List Item (`parseOrderedItem`)

Because an ordered list (`1.`, `2.`, or `1.`, `1.`) ALWAYS represents a JSON Array, its items resolve cleanly into one of four disjoint AST shapes:

1. **Form B — Child Keyed Unordered List (Object Element, Safest for Bold-Heavy Prose):**
   - `item.children` contains exactly one child: an unordered `list` (or ordered `list`).
   - Resolves to `parseList(item.children[0])`.
   - Supports objects (via `1. - **Title:** ...\n   - **Notes:** ...`) **and** nested 2D arrays (via `1. - a\n   - b`).

2. **Form A — Compact Inline Field Sequence (Object Element, Most Readable):**
   - `item.children[0]` is a Keyed `paragraph`.
   - Walk `item.children` in order as a stream of blocks:
     - Split each `paragraph` at any `softBreak`/`hardBreak` whose immediately following inline sequence satisfies the Keyed Paragraph Rule (§4.1). Each split starts a new `(key, inlineValue)` entry in the object (checking `E_DUPLICATE_KEY`).
     - A non-keyed continuation line or non-keyed `paragraph` appends to the *current* key's string value (`" "` across soft breaks, `"\n"` across hard breaks, `"\n\n"` across paragraphs).
     - A `list` or `code` block attaches as the value of the **most recently opened key**, provided that key's inline value is empty (`E_HYBRID_VALUE` otherwise).
   - **CommonMark Indentation Note:** Inside `1. ` (marker width 3), both aligned (`   - item`, column 3) and indented (`     - item`, column 5) unordered lists interrupt the preceding `**Tags:**` paragraph and become a sibling `list` inside `item.children`. A subsequent line `   **ID:** \`1\`` (column 3) closes that nested list while remaining inside `item.children`—yielding identical AST semantics either way. For nested **ordered** lists inside `1.`, always start the inner list at `1.` (CommonMark only lets ordered lists starting with `1` interrupt a paragraph).

3. **Fenced Code Block Element (String Element):**
   - `item.children` contains exactly one `code` node → resolves as verbatim multiline string (§6.2).

4. **Unkeyed Scalar / Prose Element:**
   - Otherwise, resolve via `parseArrayItem(item)` (§6, allowing solo-`emphasis` stripping).

### 5.3 Unkeyed Array Item (`parseArrayItem`)

- `item.children` `MUST` contain either:
  - One nested `list` node only (nested array/object; wait—in unordered arrays `- - a` is technically valid CommonMark, though `1. - a` is `SHOULD` preferred for readability), OR
  - One `code` node only (verbatim multiline string), OR
  - One or more `paragraph` nodes (scalar/string value via §6).
- An unkeyed item combining `paragraph` text AND a nested `list` or `code` block `MUST` emit `E_HYBRID_VALUE`.

---

## 6. Value & Scalar Coercion Precedence

For any value node set, apply the rules below **in exact order** (first match wins):

### Step 1: Nested Container (`list`)
If a `list` child is present (with empty inline value), return `parseList(listNode)`.

### Step 2: Verbatim Multiline String (`code`)
If a `code` block child (fenced or indented) is present (with empty inline value):
- Return `codeNode.value` as a JSON string.
- Follow YAML clip semantics: strip **at most one** trailing `\n` before the closing fence (CommonMark fenced blocks normally include a final newline inside `value`).
- `codeNode.lang` (e.g., `bash`, `json`, `sql`) is **purely presentational** and `MUST` be ignored by the data parser. Fenced `json` blocks remain **strings**, never parsed as objects.

### Step 3: Empty Value
If there are zero inline nodes (or only horizontal whitespace) and zero block children:
- Return JSON `null`.
- Implementations `SHOULD` emit optional lint warning `W_IMPLICIT_NULL` so strict pipelines can flag unintentional omissions.

### Step 4: Solo `inlineCode` Span (Typed Literal Candidate)
Triggers **only** when the value consists of **exactly one** `paragraph` containing **exactly one** `inlineCode` node (ignoring surrounding ASCII whitespace/breaks).

Let `v = inlineCode.value`. Evaluate strictly in this order:
- **(a) Boolean:** If `v === "true"` -> `true`. If `v === "false"` -> `false`.
- **(b) Null:** If `v === "null"` -> `null`.
- **(c) Empty Containers:** If `v === "[]"` -> `[]`. If `v === "{}"` -> `{}`.
- **(d) Strict RFC 8259 Number:** If `v` matches:
  ```regex
  ^-?(?:0|[1-9][0-9]*)(?:\.[0-9]+)?(?:[eE][+-]?[0-9]+)?$
  ```
  -> JSON `number`.
  - Rejects leading zeros (`02138`), hex (`0xFF`), leading `+` (`+1`), leading/trailing dots (`.5`, `1.`), numeric separators (`1_000`), `NaN`, and `Infinity`; all of these fall through to **(f)** as strings.
  - **IEEE 754 Precision Warning:** Implementations targeting JS `Number` lose precision above `9007199254740991` ($2^{53}-1$) or below `-9007199254740991`. Arbitrary-precision parsers `SHOULD` preserve raw numeric tokens or emit `W_UNSAFE_INTEGER`; authors storing 64-bit IDs `SHOULD` quote them per **(e)**.
- **(e) Explicit RFC 8259 String Escape:** If `v` matches:
  ```regex
  ^"(?:[^"\\\x00-\x1F]|\\["\\/bfnrt]|\\u[0-9a-fA-F]{4})*"$
  ```
  -> return `JSON.parse(v)` as a JSON string.
  - Enables lossless encoding of `"1"`, `"true"`, `"false"`, `"null"`, `"[]"`, `"{}"`, `""` (empty string), `"  padded  "`, `"_audio_"`, and `"**Key:** literal"`.
- **(f) Fallback String:** Return `v` verbatim as a JSON string (e.g., `` `npm i -g pkg` `` -> `"npm i -g pkg"`, `` `02138` `` -> `"02138"`, `` `**Note:** hi` `` -> `"**Note:** hi"`).

*(Note: Multiple backticks in CommonMark handle values containing literal backticks seamlessly, e.g., ``` `` `"true"` `` ``` -> `inlineCode.value === '"`true`"'` -> string `` "`true`" ``.)*

### Step 5: Solo `emphasis` Wrapper (Array Items Only)
If parsing an **unkeyed array item** (NOT an object property value) whose sole paragraph contains **exactly one** `emphasis` node (`_..._` or `*...*`, ignoring outer whitespace):
- Extract the inner text/inline content of the `emphasis` node **without** the outer `_` or `*` markers and return it as a JSON **string** (using Step 6 folding rules).
- Do **NOT** re-run Step 4 on the inner contents (so `` - _`1`_ `` resolves as string `"1"`, never number `1`).
- Intraword underscores (`- my_module_name`) and partial emphasis (`- Use *extreme* caution`) are NOT solo `emphasis` nodes and pass untouched to Step 6.
- Object property values like `- **Motto:** _Carpe diem_` bypass Step 5 so intentional inline Markdown italics are preserved as `"_Carpe diem_"`.

### Step 6: Bare Inline / Multi-Paragraph Text (String)
For all remaining values (including mixed text + `inlineCode`, bare `"quoted"` text, URLs, links, and multi-paragraph prose):
- **Canonical Mode (Source-Preserving):** Slice the raw UTF-8 source spanning the inline value (per paragraph), stripping each continuation line's CommonMark block indentation prefix.
  - Inline Markdown (`[LICENSE](LICENSE)`, `` `npm test` ``, `*emphasis*`, literal `"quotes"`, backslashes) is preserved verbatim.
  - `softBreak` (plus continuation indent) -> single ASCII space `" "`.
  - `hardBreak` (`\` or 2+ trailing spaces before `\n`) -> `"\n"`.
  - Multiple sibling `paragraph` nodes -> joined with `"\n\n"`.
  - Trim leading and trailing ASCII whitespace (`U+0020`, `U+0009`) on the final string.
- **AST-Only Fallback (when source offsets are unavailable):** Re-serialize each paragraph's inline AST nodes via a canonical CommonMark inline writer (e.g., `mdast-util-to-markdown`) and apply the same break-joining rules.

---

## 7. Canonical Serialization Rules (JSON to MDON)

A serializer implementing `serialize(value, options)` `MUST` satisfy `parse(serialize(v))` deep-equality with `v` for all RFC 8259 values (modulo IEEE 754 float limits and `-0` normalization).

### 7.1 Configurable Style Options (All Round-Trip Safe)
- `nullStyle`: `"explicit"` (default: `` `null` ``) | `"empty"` (bare `- **Key:**`).
- `tagStyle`: `"plain"` (default: `- audio`) | `"italic"` (`- _audio_` for single-line plain strings in unkeyed arrays with no whitespace-only/marker collisions).
- `objectArrayStyle`: `"inline-fields"` (default, Form A) | `"nested-bullets"` (Form B — recommended whenever prose fields contain line-start `**Word:**`).
- `indent`: `2` spaces (default) for unordered lists; `3` spaces inside `1. `–`9. ` (aligning with CommonMark marker width).

### 7.2 Value Encoding Rules
1. **Keys:**
   - Emit `**key:**` when `key` is non-empty, has no leading/trailing whitespace, does not end with `:`, does not contain `*` / `_` emphasis triggers or backticks, and equals its CommonMark flattened text.
   - Otherwise emit `` **`${JSON.stringify(key)}`** `` with trailing `:`, i.e., `` **`"..."`:** ``.
2. **Booleans / Null:** Emit `` `true` ``, `` `false` ``, `` `null` `` (or empty if `nullStyle == "empty"`).
3. **Numbers:** Emit canonical RFC 8259 numeric representation inside backticks (e.g., `` `1` ``, `` `-3.14` ``).
4. **Empty Containers:** Emit `` `[]` `` and `` `{}` ``.
5. **Strings:**
   - Use **fenced code block** (fence length = `max consecutive backticks in string + 1`, minimum `3`) whenever the string contains a literal `\n` (unless multi-paragraph plain prose with no code block / key collisions).
   - Use **solo `inlineCode` RFC 8259 JSON string** (`` `"..."` ``, choosing backtick wrapper length = `max consecutive backticks inside JSON.stringify(s) + 1`) whenever `s` is:
     - Empty (`""`),
     - Has leading/trailing whitespace,
     - Starts with `**` (or matches a keyed line pattern inside an array or Form A),
     - Is a single string matching a Step 4 typed literal (`true`, `false`, `null`, `[]`, `{}`, RFC 8259 number),
     - Starts AND ends with `` ` `` (which would trigger Step 4), OR
     - Inside an array and parses as a solo `emphasis` node (`_..._` or `*...*`).
   - Otherwise emit bare text.
6. **Objects:** Emit unordered `-` list of single-key items.
7. **Arrays:**
   - Containing **any object** (or nested array): emit ordered list (`1.`, `2.`, ...).
   - Containing **only primitives/strings**: emit unordered list (`-`) (or ordered if requested).

---

## 8. Worked Conformance Examples

### 8.1 Example A — Original `etoney/cd_daw` Entry

**Input (MDON):**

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

**Output (JSON):**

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

### 8.2 Example B — Edge-Case Stress Test

**Input (MDON):**

````markdown
<!-- mdon:start -->
- **`$schema`:** https://example.com/catalog.schema.json
- **Release Date**: 2026-12-26
- **`"http:"`:** https://example.com
- **ZipCode:** `02138`
- **ID_As_String:** `"1"`
- **EmptyString:** `""`
- **ExplicitNull:** `null`
- **ImplicitNull:**
- **EmptyTags:** `[]`
- **EmptyMeta:** `{}`
- **Command:** `npm i -g pkg`
- **DocLine:** Run `npm test` before tagging.
- **QuotedProse:** "hello"
- **LiteralArrayItems:**
  - `**Warning:** not a key`
  - `"_audio_"`
  - _`1`_
  - `true`
  - -3.14
  - my_module_name
- **MultiPara:** First paragraph wraps
  across two lines.

  Second paragraph here. **Note:** stays prose inside unordered item.
- **Script:**
  ```bash
  echo "hello"
  exit 0
  ```
- **Grid:**
  1. - `1`
     - `2`
  2. - `3`
     - `4`
- **SingleKeyRecords:**
  1. **Name:** Alpha
  2. **Name:** Beta
- **Tracks:**
  1. **Title:** Intro
     **Duration:** `120`
     **Tags:**
       - _ambient_
       - _opener_
  2. - **Title:** Main Theme
     - **Duration:** `215`
     - **Tags:** `[]`
<!-- mdon:end -->
````

**Output (JSON):**

```json
{
  "$schema": "https://example.com/catalog.schema.json",
  "Release Date": "2026-12-26",
  "http:": "https://example.com",
  "ZipCode": "02138",
  "ID_As_String": "1",
  "EmptyString": "",
  "ExplicitNull": null,
  "ImplicitNull": null,
  "EmptyTags": [],
  "EmptyMeta": {},
  "Command": "npm i -g pkg",
  "DocLine": "Run `npm test` before tagging.",
  "QuotedProse": "\"hello\"",
  "LiteralArrayItems": [
    "**Warning:** not a key",
    "_audio_",
    "1",
    true,
    "-3.14",
    "my_module_name"
  ],
  "MultiPara": "First paragraph wraps across two lines.\n\nSecond paragraph here. **Note:** stays prose inside unordered item.",
  "Script": "echo \"hello\"\nexit 0",
  "Grid": [
    [1, 2],
    [3, 4]
  ],
  "SingleKeyRecords": [
    { "Name": "Alpha" },
    { "Name": "Beta" }
  ],
  "Tracks": [
    {
      "Title": "Intro",
      "Duration": 120,
      "Tags": ["ambient", "opener"]
    },
    {
      "Title": "Main Theme",
      "Duration": 215,
      "Tags": []
    }
  ]
}
```

---

## 9. Formal Diagnostic Codes

| Code | Severity | Trigger Condition |
| :--- | :--- | :--- |
| `E_INVALID_ROOT` | Error | Document Mode found 0 or >1 non-comment top-level block nodes, or a non-`list` root |
| `E_MIXED_LIST` | Error | An unordered list mixes keyed and unkeyed items at the same level |
| `E_MULTI_KEY_UNORDERED` | Error | Single unordered list item holds multiple unseparated keyed lines (use `1.` for object arrays) |
| `E_DUPLICATE_KEY` | Error | Same key string appears twice inside one object |
| `E_EMPTY_KEY` | Error | Bare `**:**` with empty text (use `` **`""`:** `` if intentionally empty) |
| `E_HYBRID_VALUE` | Error | Item contains both inline value/prose and a nested `list` or `code` block |
| `E_MULTIPLE_BLOCKS` | Error | Keyed item contains more than one nested `list` or `code` block |
| `W_IMPLICIT_NULL` | Warning | Bare key with no value or child block resolved to `null` |
| `W_UNSAFE_INTEGER` | Warning | Numeric literal exceeds IEEE 754 safe integer bounds ($\pm(2^{53}-1)$) |

---

## 10. Optional Non-Core Extension Profiles

Extensions `MUST` be opt-in (never enabled silently in strict v0.1 parsers):

1. **`inline-collections`:** Extends Step 4 to run `JSON.parse()` on solo `inlineCode` values beginning with `[` or `{` (e.g., `` **Ports:** `[80, 443]` `` -> `[80, 443]`), falling back to string on syntax error. Useful for compact numeric tuples; trades off safety when documenting literal JSON strings.
2. **`plain-strings`:** Overrides Step 6 to extract plain unformatted text via AST node flattening (dropping Markdown links/emphasis markers) for search-indexing consumers that do not round-trip back to Markdown.
3. **`schema-validation`:** Treats a root-level `$schema` key (or front matter `schema` field) as a JSON Schema Draft 2020-12 validator run immediately after Stage 3 coercion.
