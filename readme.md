# YANG to JSON Tree Converter

A tool for converting YANG modules into a hierarchical JSON tree representation that describes the **schema structure** — node names, types, hierarchy, constraints, and metadata — making it consumable by web-based YANG browsers, UI generators, documentation tools, and CI/CD pipelines.

Two variants are provided:

| File | Purpose |
|---|---|
| `jsontree_cli.py` | **Standalone CLI script** — runs directly as `python jsontree_cli.py`, manages its own YANG parsing context, and can auto-discover top-level modules from a directory |
| `jsontree.py` | **pyang plugin** — integrates with the `pyang` toolchain as `pyang -f jsontree`, inheriting all of pyang's native options (import paths, format validation, etc.) |

Both produce the same JSON tree output; choose the one that fits your workflow.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Standalone CLI (jsontree_cli.py)](#standalone-cli-jsontree_clipy)
  - [pyang Plugin (jsontree.py)](#pyang-plugin-jsontreepy)
- [Output Format](#output-format)
  - [Top-Level Structure](#top-level-structure)
  - [Node Fields](#node-fields)
  - [Type Object](#type-object-for-leaves-and-leaf-lists)
  - [RPC Nodes](#rpc-nodes)
- [Choosing Between the Two Scripts](#choosing-between-the-two-scripts)
- [License](#license)

---

## Features

### Core Conversion

- **Hierarchical JSON tree** — Converts YANG schema nodes (containers, lists, leaves, leaf-lists, choices, cases) into a nested JSON structure with parent-child relationships preserved.
- **Config state tracking** — Each node includes a `config` field indicating whether it is configuration (`true`) or state (`false`) data.
- **Path generation** — Every node includes a slash-separated `path` from the module root (e.g., `ietf-interfaces/interfaces/interface/name`).
- **Positional IDs** — Each node receives an underscore-separated `id` based on its position in the tree (e.g., `"1_2_3"`), useful for tree rendering libraries.

### Type Resolution

Recursively resolves `typedef` chains to produce a base type. Supports:

- **Built-in types** — `int8`–`int64`, `uint8`–`uint64`, `decimal64`, `string`, `boolean`, etc.
- **`enumeration`** — Inline enum values are listed under the type's `enum` field.
- **`union`** — Member types are recursively resolved and listed under the type's `type` field.
- **`leafref`** — The referenced node is located via its `path` statement and its type is fully resolved.
- **`decimal64`** — `fraction-digits` is included.
- **Typedef expansion** — Custom typedefs are followed to their ultimate base type, with all constraints inherited.

### Constraints & Defaults

- **Range constraints** — Extracted from `range` statements; for numeric types without explicit ranges, default min/max bounds are computed from the base type (e.g., `0 .. 255` for `uint8`). Range objects include `min`, `max`, and a `text` representation.
- **Length constraints** — Extracted from `length` statements on string types.
- **Pattern constraints** — Extracted from `pattern` statements; multiple patterns are collected into an array.
- **Default values** — `default` statements on leaves and leaf-lists are captured.
- **Mandatory indicator** — `mandatory true` on leaves and choices is reflected in the `mandatory` field.

### RPC Support

- `rpc` nodes are collected under a `{prefix}:rpcs` container within the module.
- `input`/`output` children are **flattened** — their children appear directly under the RPC node, and the `input`/`output` path segments are removed from child paths. This produces a more natural tree for API consumers.

### Metadata Extraction

Additional substatements are extracted and included on nodes when present:

| Category | Extracted Statements |
|---|---|
| Schema metadata | `namespace`, `prefix`, `revision`, `organization`, `contact` |
| Constraints | `mandatory`, `min-elements`, `max-elements`, `must`, `when` |
| Container metadata | `presence`, `status` |
| Vendor extensions | `real-time-change`, `privilege`, `auto-capital-convert`, `confirm-text`, `feature-id`, `reference-cell-type`, `trouble-shooting` |
| Cross-module | `import` |

> Non-ASCII characters in description fields are filtered to ensure valid JSON output.

### Key Tracking

- List key leaves are marked with `"key": true`.
- Non-key leaves within a list carry `"key": false`.
- With `--include-keys`, each non-key leaf also receives a `keys` array containing the full paths of the nearest ancestor list's key leaves — useful for building data models that need to know which fields serve as unique identifiers.

### Auto Module Discovery (CLI only)

When no top-level module is specified via `-t`, the CLI script automatically:

1. Scans the YANG directory for all `.yang` files.
2. Parses each file to determine if it is a **module** (not a submodule).
3. Resolves `import` and `include` dependencies between modules.
4. Excludes submodules (identified via `include` statements).
5. Excludes common infrastructure modules (prefixed with `tailf-`, `ietf-`, `hidden-`, or containing `common` in the name).
6. Returns only the top-level modules that should be processed.

---

## Installation

### Prerequisites

- Python 3.7+
- [pyang](https://github.com/mbj4668/pyang) — install with `pip install pyang`

### Setup

**Standalone CLI** — no extra setup needed. Just ensure `pyang` is installed as a dependency:

```bash
pip install pyang
```

**pyang plugin** — copy (or symlink) `jsontree.py` into pyang's plugin directory so pyang can discover it:

```bash
# Find your pyang plugin directory
python -c "import pyang.plugins; print(pyang.plugins.__path__[0])"

# Copy the plugin
cp jsontree.py "$(python -c 'import pyang.plugins; print(pyang.plugins.__path__[0])')"

# Or create a symlink (recommended for development)
ln -s "$(pwd)/jsontree.py" "$(python -c 'import pyang.plugins; print(pyang.plugins.__path__[0])')/jsontree.py"
```

Alternatively, you can use pyang's `--plugindir` option to specify a custom plugin directory at runtime:

```bash
pyang --plugindir /path/to/directory/containing/jsontree -f jsontree my-module.yang
```

---

## Usage

### Standalone CLI (`jsontree_cli.py`)

```bash
python jsontree_cli.py [options]
```

#### Options

| Flag | Default | Description |
|---|---|---|
| `-p`, `--path` | Current directory | Path to the directory containing YANG files |
| `-t`, `--top` | *(auto-detected)* | Root module filename(s). Specify multiple times for multiple roots (e.g., `-t root1.yang -t root2.yang`). If omitted, the script auto-detects top-level modules from the YANG directory. |
| `-o`, `--output` | `./tree.json` | Output JSON file path |
| `--include-keys` | `false` | Include key paths in each leaf node |

#### Examples

```bash
# Auto-detect top-level modules in a directory and write tree.json
python jsontree_cli.py -p /path/to/yang/modules

# Specify root module(s) explicitly
python jsontree_cli.py -p /path/to/yang/modules -t my-module.yang

# Multiple root modules
python jsontree_cli.py -p /path/to/yang/modules -t module1.yang -t module2.yang

# Custom output path
python jsontree_cli.py -p /path/to/yang/modules -o /output/schema-tree.json

# Include key paths in leaf nodes
python jsontree_cli.py -p /path/to/yang/modules --include-keys

# Combine all options
python jsontree_cli.py -p /path/to/yang/modules -t my-module.yang -o output.json --include-keys
```

> **Note:** The CLI version outputs pretty-printed JSON (4-space indentation) for readability.

---

### pyang Plugin (`jsontree.py`)

Once installed in pyang's plugin directory:

```bash
pyang -f jsontree [options] <yang-file> [yang-file ...]
```

#### Plugin-Specific Options

| Flag | Description |
|---|---|
| `--include-keys` | Include key paths in each leaf node |

#### Examples

```bash
# Convert a YANG module (output to stdout)
pyang -f jsontree my-module.yang

# Convert and write to a file
pyang -f jsontree my-module.yang > tree.json

# Use pyang's native -p flag for import search paths
pyang -f jsontree -p /path/to/yang/modules my-module.yang > tree.json

# Include key paths
pyang -f jsontree --include-keys my-module.yang > tree.json

# Multiple modules
pyang -f jsontree module1.yang module2.yang > tree.json

# Pretty-print the output using python
pyang -f jsontree my-module.yang | python -m json.tool > tree.json

# Use a custom plugin directory
pyang --plugindir ./plugins -f jsontree my-module.yang > tree.json
```

> **Note:** The plugin version outputs compact JSON (no indentation) to stdout. Pipe through `python -m json.tool` or use `jq .` for pretty-printing.

---

## Output Format

### Top-Level Structure

The JSON tree is a nested object structure. The top-level object contains a `modules` array, one entry per YANG module:

```json
{
  "modules": [
    {
      "id": "1",
      "name": "example-module",
      "description": "An example YANG module.",
      "path": "example-module",
      "schema": "module",
      "prefix": "ex",
      "namespace": "urn:example:module",
      "revision": "2025-01-01",
      "organization": "Example Org",
      "children": [...]
    }
  ]
}
```

### Node Fields

| Field | Applicable To | Description |
|---|---|---|
| `id` | All nodes | Underscore-separated identifier based on tree position (e.g., `"1_2_3"`) |
| `name` | All nodes | Schema node name |
| `path` | All nodes | Slash-separated path from the module root |
| `schema` | All nodes | YANG keyword (`module`, `container`, `list`, `leaf`, `leaf-list`, `choice`, `case`) |
| `description` | All nodes (if present) | The `description` sub-statement (non-ASCII characters filtered) |
| `config` | All nodes | `true` if the node is config data, `false` otherwise |
| `children` | Containers, lists, choices, cases, modules | Array of child nodes (empty array `[]` if no children and node is not a leaf/leaf-list) |
| `type` | Leaves, leaf-lists | Type object (see [Type Object](#type-object-for-leaves-and-leaf-lists)) |
| `mandatory` | Leaves, leaf-lists (if applicable) | `true` or `false` based on the `mandatory` statement |
| `key` | Leaves, leaf-lists | `true` if this is a list key, `false` otherwise |
| `keys` | Non-key leaves (with `--include-keys`) | Array of key paths from the nearest ancestor list |
| `prefix` | Module nodes | Module prefix |
| `presence` | Containers (if present) | Presence statement value |
| `status` | All nodes (if present) | Status value (e.g., `"current"`, `"deprecated"`, `"obsolete"`) |
| `namespace` | Module nodes | Namespace URI |
| `revision` | Module nodes | Revision date |
| `organization` | Module nodes (if present) | Organization |
| `contact` | Module nodes (if present) | Contact info |
| `min-elements` | Lists, leaf-lists (if present) | Minimum element count |
| `max-elements` | Lists, leaf-lists (if present) | Maximum element count |
| `when` | All nodes (if present) | When condition expression |
| `must` | All nodes (if present) | Must constraint expression |

### Type Object (for leaves and leaf-lists)

```json
{
  "name": "port-number",
  "base": "uint16",
  "range": [
    { "min": "0", "max": "65535", "text": "0 .. 65535" }
  ]
}
```

```json
{
  "name": "ip-address",
  "base": "union",
  "type": [
    { "name": "ipv4-address", "base": "string", "pattern": [...] },
    { "name": "ipv6-address", "base": "string", "pattern": [...] }
  ]
}
```

| Field | Description |
|---|---|
| `name` | Type name as declared in the YANG module |
| `base` | Resolved base type (after typedef expansion) |
| `enum` | Array of enum value names (enumeration types only) |
| `type` | Array of member type objects (union types only, each recursively resolved) |
| `fraction-digits` | Fraction digits value (decimal64 types only) |
| `range` | Array of range objects with `min`, `max`, and `text` fields. For numeric types without explicit ranges, default bounds are computed from the base type. |
| `length` | Array of length constraint strings (string types) |
| `pattern` | Array of pattern constraint strings (string types) |
| `default` | Default value, if declared |

> For `string` base types, `length` and `pattern` are always present (as empty arrays if no constraints are defined) to simplify consumer logic.

### RPC Nodes

RPCs are grouped under a `{prefix}:rpcs` child of the module:

```json
{
  "id": "1_2",
  "name": "ex:rpcs",
  "path": "example-module/ex:rpcs",
  "schema": "module",
  "prefix": "ex",
  "children": [
    {
      "id": "1_2_1",
      "name": "get-stats",
      "path": "example-module/ex:rpcs/get-stats/input-param",
      "schema": "rpc",
      "config": false,
      "children": [...]
    }
  ]
}
```

Input and output children are **flattened** — their children appear directly under the RPC node, and the `input`/`output` path segments are removed from child paths. For example, a leaf at `rpc-name/input/param` will have path `rpc-name/param` instead.

---

## Choosing Between the Two Scripts

| Consideration | `jsontree_cli.py` | `jsontree.py` |
|---|---|---|
| Invocation | `python jsontree_cli.py` | `pyang -f jsontree` |
| Module discovery | Auto-detects top-level modules from a directory | Relies on pyang's file arguments |
| Import path handling | `-p` points to a YANG directory | Uses pyang's native `-p` flag |
| Output | Writes to a file (`-o` flag, default `tree.json`) | Writes to stdout (redirect with `>`) |
| Output formatting | Pretty-printed (4-space indent) | Compact (single line) |
| Multiple modules | Auto-discovers or accepts `-t` repeatedly | Pass multiple `.yang` files as arguments |
| Works with pyang pipelines? | No | Yes |
| Distribution | Single file, self-contained | Must be in pyang plugin directory |
| Validation errors | Handled internally via `expect_failure_error=False` | Uses pyang's standard error handling |

Use **`jsontree_cli.py`** when you want a self-contained script that can auto-discover modules in a directory and produce a ready-to-use JSON file. This is ideal for batch processing and CI/CD workflows.

Use **`jsontree.py`** when you are already using pyang in your toolchain and want a native `pyang -f` output format. This integrates seamlessly with pyang's validation, import resolution, and other plugins.

---

## License

Same license as [pyang](https://github.com/mbj4668/pyang) (BSD 3-Clause).