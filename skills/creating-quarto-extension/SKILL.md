---
name: creating-quarto-extension
description: >
  Coding standards for the Lua/JS/shell/LaTeX/Typst code of a Quarto extension: file headers,
  module loading, naming, schema validation, testing.
  Use when writing, reviewing or extending that code, or choosing a shared module or pattern.
license: MIT
metadata:
  author: Mickaël Canouil
  version: "1.3.1"
compatibility: >
  Requires Quarto CLI and Lua 5.4.
  Works with Claude Code, Claude, GPT-4, and other AI assistants.
---

# Creating Quarto Extensions

This skill provides comprehensive guidance for developing Quarto Lua extensions with consistent patterns and best practices: coding standards, module APIs, and testing.

## Before You Start

- Read the reference file for the task (see "References" below) and study a similar existing extension.
- Follow "File Headers", "Naming Conventions", "String Quoting", "Module System", and the "Validation Checklist" below.
- Prefer shared module functions over new ones, check the output format before format-specific code, and give errors a usage hint or suggestion.

## Coding Standards

### File Headers

All source files must include a metadata header with licence, copyright, and author fields.
The format varies by language but the fields are consistent.

**Lua files** (`.lua`) use LuaDoc comments:

```lua
--- Extension Title - Extension Type
--- @module "extension-name"
--- @license MIT
--- @copyright %%year%% %%author%%
--- @author %%author%%
--- @brief Short one-line summary.
--- @description Longer description of the extension.
```

Main extension Lua files omit `@version`.
The version is stored in the manifest (`_extension.yml`) as the single source of truth.
Only shared modules in `_modules/` carry `--- @version`, because they version independently of the extension.

**JavaScript files** (`.js`) use JSDoc comments:

```javascript
/**
 * Extension Title - RevealJS Plugin
 * Extension description.
 *
 * @license MIT
 * @copyright %%year%% %%author%%
 * @author %%author%%
 * @version %%version%%
 */
```

**SCSS/CSS files** (`.scss`, `.css`) are exempt from file headers.
Quarto requires these files to start with a `/*-- scss:defaults --*/` section marker, so a licence header cannot precede it.

**LaTeX files** (`.tex`, `.cls`, `.sty`) use `%` comments:

```latex
% Extension Title - LaTeX Header
% Extension description.
%
% @license MIT
% @copyright %%year%% %%author%%
% @author %%author%%
```

**Typst files** (`.typ`) use `//` comments:

```typst
// Extension Title - Typst Template
// Extension description.
//
// @license MIT
// @copyright %%year%% %%author%%
// @author %%author%%
```

**Shell scripts** (`.sh`) use `#` comments (after the shebang):

```bash
#!/usr/bin/env bash
#
# Extension Title - Script Purpose
# Script description.
#
# @license MIT
# @copyright %%year%% %%author%%
# @author %%author%%
```

**YAML files** (`.yml`) use `#` comments at the top when the file is standalone (not for `_extension.yml` or `_quarto.yml` which have their own structure):

```yaml
# Extension Title - Configuration
# Extension description.
#
# @license MIT
# @copyright %%year%% %%author%%
# @author %%author%%
```

**BibTeX files** (`.bib`) do not require a header (data-only files).

### Naming Conventions

| Element           | Convention             | Example                                |
| ----------------- | ---------------------- | -------------------------------------- |
| Functions         | snake_case             | `process_div`, `get_metadata_value`    |
| Variables         | snake_case             | `github_repository`, `animation_array` |
| Constants         | UPPER_SNAKE_CASE       | `EXTENSION_NAME`, `MAX_DEPTH`          |
| Modules           | snake_case             | `utils_module`, `validation_module`    |
| Private functions | Prefix with underscore | `_parse_internal`                      |

### String Quoting

- **Single quotes** for Lua strings: `local name = 'badge'`
- **Double quotes** for HTML attributes: `'<span class="badge">'`

### Code Organisation

Required sections in order:

1. MIT License header.
2. Extension name constant (only if using logging).
3. Module imports.
4. Constants.
5. Module-level variables.
6. Helper functions (private).
7. Public functions.
8. Filter/Shortcode export.

## Module System

### Loading Pattern

```lua
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))
local log = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/logging.lua'):gsub('%.lua$', ''))
```

### Available Modules

| Module                   | Use When                                                          |
| ------------------------ | ----------------------------------------------------------------- |
| `string.lua`             | String manipulation, escaping (HTML, LaTeX, Typst), conversion    |
| `logging.lua`            | Formatted error, warning, and info messages with extension prefix |
| `metadata.lua`           | Extension configuration access, fallback hierarchies, deprecation |
| `pandoc-helpers.lua`     | Pandoc element construction, format detection, type checking      |
| `html.lua`               | Raw HTML generation, HTML dependency management                   |
| `paths.lua`              | Path resolution, file extension checks                            |
| `lookup.lua`             | Input validation, keyword mapping, size conversions               |
| `colour.lua`             | Colour parsing (hex, RGB, HSL, HWB), colour attribute access      |
| `git.lua`                | Git repository information                                        |
| `content-extraction.lua` | Section extraction, content parsing                               |
| `schema.lua`             | Schema loading and validation (fetched, see below)                |
| `schema-check.lua`       | Checks of options and attributes against `_schema.yml`            |
| `embedded.lua`           | Wrappers of bundled filters that skip when a project has a copy   |

See `references/module-api.md` for full module documentation.
Shared modules that load siblings use the `debug.getinfo`-based `load_sibling` pattern instead (see `references/module-api.md`).

## Schema (`_schema.yml`)

Each extension may ship a `_schema.yml` describing its options, shortcode arguments, format keys, element attributes, and classes.
The runtime `schema.lua` module validates against it, and the IDE (`quarto-wizard`) reads the same file for autocompletion.

The `_schema.yml` format is owned and published by Quarto Wizard, not by this skill.
When generating a schema, fetch the canonical v2 specification rather than relying on embedded knowledge, so the output cannot go stale:

- Specification: <https://m.canouil.dev/quarto-wizard/reference/schema-specification.llms.md>.
- v2 meta-schema: <https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json>.

Target v2 and declare it on the first line of every generated file:

```yaml
$schema: https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json
```

`schema.lua` accepts the v2 vocabulary only.
It is the reference implementation of the vocabulary, so Quarto Wizard owns it and releases it with the meta-schema it implements.
This skill does not hold a copy.
An extension declares it as a source in `_extensions/<name>/_dependencies.yml`.
The `fetch` template must name the release asset, which never moves:

```txt
{origin}/releases/download/{version}/{file}
```

Fetch the file from that address into `_vendor/<source>/` and check it against the recorded checksum.
Do not point a manifest at `https://m.canouil.dev/quarto-wizard/assets/schema/v2/schema.lua`.
That address serves whatever is current, so a declared version can never be fetched from it again and every later check reports drift.
Its tests live with the module in that repository.

See `references/schema-validation.md` for its runtime API and the keywords it enforces.

## Common Mistakes to Avoid

1. Don't use double quotes for Lua strings (use single quotes).
2. Don't use `quarto.log.*` (use `log.log_*` from `logging.lua`).
3. Don't use `quarto.doc.add_html_dependency()` directly (use `html.ensure_html_dependency()` from `html.lua`).
4. Don't forget the MIT licence header.
5. Don't skip LuaDoc annotations.
6. Don't use `yml` for YAML code blocks (use `yaml`).
7. Don't use `sh` for shell commands (use `bash`).
8. Don't forget to check output format for format-specific code.
9. Don't create new utility functions if they exist in shared modules.
10. Don't emit errors without a usage hint or suggestion.

## Validation Checklist

Before submitting generated code, verify:

**All source files:**

- [ ] MIT licence header present in the correct format for the language (see "File Headers" section).

**Lua files:**

- [ ] Module loading uses correct pattern with gsub.
- [ ] EXTENSION_NAME defined if using logging.
- [ ] All functions have LuaDoc annotations.
- [ ] Single quotes for Lua, double quotes for HTML.
- [ ] Format checking for format-specific code.
- [ ] Returns filter/shortcode table at end.

## References

Read the file when the task matches.

| File | Read it when |
| ---- | ------------ |
| `references/module-api.md` | Loading modules, choosing a shared module, detecting formats, or handling errors. |
| `references/schema-validation.md` | Using the `schema.lua` runtime API or the keywords it enforces. |
| `references/lua-templates.md` | Writing a Lua file: full templates, minimal filter and shortcode patterns, LuaDoc annotations. |
| `references/testing.md` | Testing an extension or fixing common issues. |
| `references/documentation-standards.md` | Writing admonitions or code block language identifiers. |

## Related Skills

### Quarto Authoring

This skill focuses on Lua extension development.
For writing Quarto documents (`example.qmd`, `template.qmd`), use the `quarto-authoring` skill from this plugin.
For Lua shortcodes and filters, use the `quarto-lua` skill from this plugin.
