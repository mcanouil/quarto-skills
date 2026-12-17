# Module API Reference

## Module Loading Pattern

All extensions must use the following pattern to load modules:

```lua
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))
```

**Explanation:**

1. `quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua')` resolves the module path relative to the extension directory.
2. `:gsub('%.lua$', '')` removes the `.lua` extension from the path (method chaining syntax).
3. `require()` loads the module using the processed path.

**Multiple modules example:**

```lua
--- Load required modules
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))
local log = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/logging.lua'):gsub('%.lua$', ''))
local meta_mod = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/metadata.lua'):gsub('%.lua$', ''))
```

**Why this pattern?**

- Ensures correct path resolution across different Quarto installations.
- Removes the `.lua` extension to follow Lua module conventions.
- Uses method chaining for concise, readable code.

### Inter-module Loading Pattern

Modules that depend on sibling modules use `debug.getinfo` to resolve paths relative to the module's own file location, rather than `quarto.utils.resolve_path` which resolves relative to the calling filter file:

```lua
--- Load a sibling module from the same directory as this file.
--- @param filename string The sibling module filename (e.g., 'string.lua')
--- @return table The loaded module
local function load_sibling(filename)
  local source = debug.getinfo(1, 'S').source:sub(2)
  local dir = source:match('(.*[/\\])') or ''
  return require((dir .. filename):gsub('%.lua$', ''))
end

local str = load_sibling('string.lua')
```

**Why not `quarto.utils.resolve_path` for inter-module loading?**

- `quarto.utils.resolve_path` resolves relative to the filter file that initiated the call, not the module file.
- When a filter in a subdirectory loads a module, and that module tries to load a sibling, the path resolves to the wrong directory.
- `debug.getinfo(1, 'S').source` always returns the path of the file containing the function, ensuring correct resolution.

**When to use which pattern:**

| Context                           | Pattern                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------ |
| Filter/shortcode loading a module | `require(quarto.utils.resolve_path('_vendor/<source>/MODULE.lua'):gsub('%.lua$', ''))` |
| Module loading a sibling module   | `load_sibling('MODULE.lua')` using `debug.getinfo`                             |

---

## Available Shared Modules

### 1. `string.lua` (String Manipulation and Escaping)

**Used by:** Nearly every extension. No dependencies.

**Key Functions:**

```lua
str.stringify(value)                    -- Convert to string (alias for pandoc.utils.stringify)
str.is_empty(s)                         -- Check if nil or empty
str.split(str, sep)                     -- Split string by separator
str.trim(str)                           -- Trim leading/trailing whitespace
str.to_string(val)                      -- Convert any value to string, nil if empty
str.escape_pattern(s)                   -- Escape Lua pattern characters
str.escape_lua_pattern(text)            -- Escape for string.gsub patterns
str.escape_latex(text)                  -- Escape LaTeX special characters
str.escape_typst(text)                  -- Escape Typst special characters
str.escape_typst_string(text)           -- Escape for Typst string literals
str.escape_html(text)                   -- Escape HTML special characters (&, <, >, ", ')
str.escape_attribute(value)             -- Escape HTML attribute values
str.escape_text(text, format)           -- Escape for format ('latex', 'typst', 'lua')
str.ascii_id(text)                      -- Convert text to valid HTML id
```

**Usage Example:**

```lua
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))

local text = str.stringify(args[1])
if str.is_empty(text) then
  return pandoc.Null()
end

local escaped = str.escape_html('<script>alert("xss")</script>')
```

### 2. `logging.lua` (Formatted Log Output)

**Used by:** Extensions that need standardised log messages. No dependencies.

**Key Functions:**

```lua
log.log_error(extension_name, message)
log.log_warning(extension_name, message)
log.log_output(extension_name, message)
```

**Usage Example:**

```lua
local log = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/logging.lua'):gsub('%.lua$', ''))

log.log_error(EXTENSION_NAME, "Could not find file: " .. filepath)
log.log_warning(EXTENSION_NAME, "Deprecated option used.")
log.log_output(EXTENSION_NAME, "Exported metadata to: output.json")
```

### 3. `metadata.lua` (Extension Configuration and Metadata Access)

**Used by:** Extensions that read configuration from document metadata.

**Depends on:** `string.lua`, `logging.lua`.

**Key Functions:**

```lua
meta_mod.get_extension_config(meta, extension_name)
meta_mod.get_metadata_value(meta, extension_name, key)
meta_mod.check_deprecated_config(meta, extension_name, key, flag)
meta_mod.get_option_with_fallbacks(spec)    -- Get config with fallbacks
meta_mod.get_options(spec)                   -- Get multiple options
```

**Usage Example:**

```lua
local meta_mod = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/metadata.lua'):gsub('%.lua$', ''))

-- Get configuration with fallbacks
local duration = meta_mod.get_option_with_fallbacks({
  extension = 'animate',
  key = 'duration',
  args = kwargs,
  meta = meta,
  default = '1s'
})

-- Get multiple options at once
local options = meta_mod.get_options({
  extension = 'animate',
  keys = { 'duration', 'delay' },
  args = kwargs,
  meta = meta,
  defaults = { duration = '1s', delay = '0s' }
})
```

### 4. `pandoc-helpers.lua` (Pandoc Element Construction and Format Detection)

**Used by:** Extensions that build Pandoc AST elements or detect output formats.

**Depends on:** `string.lua`.

**Key Functions:**

```lua
-- Pandoc/Quarto utilities
pdoc.create_link(text, uri)              -- Create pandoc.Link
pdoc.attr(id, classes, attributes)       -- Create pandoc.Attr
pdoc.has_class(classes, name)            -- Check for class
pdoc.add_class(classes, name)            -- Add class
pdoc.get_quarto_format()                 -- Get output format

-- Object/table utilities
pdoc.is_object_empty(obj)                -- Check if table/list is empty or nil
pdoc.is_type_simple(obj)                 -- Check if string, number, or boolean
pdoc.is_function_userdata(obj)           -- Check if function or userdata
pdoc.get_value(fields, obj)              -- Get nested value from field path
pdoc.attributes_to_table(element)        -- Convert Pandoc AttributeList to plain table
```

**Usage Example:**

```lua
local pdoc = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/pandoc-helpers.lua'):gsub('%.lua$', ''))

local format, language = pdoc.get_quarto_format()
local link = pdoc.create_link('Click here', 'https://example.com')
local attrs = pdoc.attributes_to_table(el)
```

### 5. `html.lua` (HTML Generation and Dependency Management)

**Used by:** Extensions that produce HTML output.

**Depends on:** `string.lua`.

**Key Functions:**

```lua
html.raw_header(level, text, id, classes, attributes)
html.ensure_html_dependency(config)      -- Add dependency once (tracked by name)
html.reset_dependencies()                -- Reset dependency tracker (for testing)
```

**Usage Example:**

```lua
local html = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/html.lua'):gsub('%.lua$', ''))

-- Add HTML dependency (only once)
html.ensure_html_dependency({
  name = 'my-library',
  version = '1.0.0',
  scripts = { 'lib.js' },
  stylesheets = { 'lib.css' }
})

-- Generate a raw HTML header
local header = html.raw_header(2, 'Section Title', 'section-id', { 'my-class' })
```

### 6. `paths.lua` (Path Resolution)

**Used by:** Extensions that resolve file paths relative to the project directory.

**Depends on:** `string.lua`.

**Key Functions:**

```lua
paths.resolve_project_path(path)          -- Resolve path relative to project directory
paths.has_extension(uri, extensions, case_sensitive)
paths.is_markdown(uri)
```

**Usage Example:**

```lua
local paths = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/paths.lua'):gsub('%.lua$', ''))

local resolved = paths.resolve_project_path("/config.yml")
```

### 7. `lookup.lua` (Validation and Mapping)

**Used by:** Extensions that validate input or map keywords.

**Key Functions:**

```lua
-- Array validation
lookup.is_valid_value(value, valid_array, formatter)
lookup.in_array(value, valid_array)

-- Keyword mapping
lookup.keyword_to_value(keyword, mapping, default)
lookup.SIZE_KEYWORDS                  -- Predefined size map
lookup.size_to_css(size)
lookup.MODAL_SIZE_CLASSES
```

**Usage Example:**

```lua
local lookup = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/lookup.lua'):gsub('%.lua$', ''))

-- Validate animation name
local animation = lookup.is_valid_value(
  effect,
  {"bounce", "fade", "slide"},
  "animate__"  -- Prefix to add if valid
)
-- Returns: "animate__bounce" if effect="bounce", nil if invalid

-- Convert size keyword
local font_size = lookup.size_to_css("large")
-- Returns: "font-size: 1.2em;"
```

### 8. `git.lua` (Git Repository Utilities)

**Used by:** Extensions that interact with Git.

**Key Functions:**

```lua
git.get_repository()  -- Get "owner/repo" from git remote
```

**Usage Example:**

```lua
local git = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/git.lua'):gsub('%.lua$', ''))

local repo = git.get_repository()
-- Returns: "owner/quarto-extensions" or nil
```

### 9. `colour.lua` (Colour Conversion and Attribute Access)

**Used by:** Extensions that work with colours.

**Key Functions:**

```lua
-- Colour conversion
colour.expand_hex_colour(hex)              -- Expand 3-char hex (#123) to 6-char (#112233)
colour.RGB_to_HTML(rgb)                    -- Convert "rgb(r, g, b)" to hex
colour.RGBPercent_to_HTML(rgb)             -- Convert "rgb(r%, g%, b%)" to hex
colour.HSL_to_HTML(hsl)                    -- Convert "hsl(h, s%, l%)" to hex
colour.HWB_to_HTML(hwb)                   -- Convert "hwb(h w% b%)" to hex
colour.named_to_HTML(name)                 -- Convert CSS named colour to hex
colour.hue_to_rgb(p, q, t)                -- Helper: convert hue to RGB component
colour.to_html(code, format)              -- Convert colour code to HTML hex by format

-- Colour detection
colour.is_named_colour(value)              -- Check if CSS named colour (148 standard colours)
colour.is_custom_colour(colour)            -- Check if hex/rgb/hsl/hwb colour value (excludes named)

-- Colour attribute access
colour.get_colour(attrs, default)          -- Get colour from attrs (British/American)
```

### 10. `content-extraction.lua` (Content Processing)

**Used by:** Extensions that extract or manipulate document sections.

**Depends on:** `string.lua` (for `stringify`), `html.lua` (for `raw_header`).

**Key Functions:**

```lua
content.extract_section(blocks, section_id, include_header)
content.extract_div(blocks, div_id, include_div)
content.find_block(blocks, predicate)
content.protect_headers(blocks, id_prefix, format)
content.parse_sections(blocks)
content.extract_code_metadata(code_text, pattern)
```

### 11. `schema.lua` (Schema Loading and Validation)

**Used by:** Extensions that need schema loading and configuration validation.

**Public API (11 functions):**

```lua
-- Loading
schema.key_order(map)
  -- List a parsed mapping's keys in the order the schema declared them, so a
  -- documentation generator emits rows in the authored order rather than an
  -- arbitrary one. Falls back to sorted keys for a hand-built table.

schema.load_schema(filename)
  -- Load and parse a YAML schema file (defaults to '_schema.yml')
  -- @return table|nil Schema with {['$schema'], options, shortcodes, formats,
  --                    projects, attributes, classes}
  -- @return string|nil Why the schema could not be read
  -- Returns a message rather than raising: Quarto replaces `error` with a
  -- logger that returns, so a raised error does not stop execution.

-- Validation. Each returns:
--   valid, errors, warnings, merged, findings
schema.validate(values, descriptors, options)          -- A map of values
schema.validate_arguments(args, argument_specs, options) -- Shortcode positional arguments
schema.validate_shortcode(name, args, kwargs, entry, options)
  -- One shortcode call: arguments, attributes and the parent-level required list
schema.validate_attributes(attributes, group, schema, options)
  -- Pandoc element attributes, against one group of the `attributes` section
schema.validate_format(meta, format, schema, options)
  -- The options of one output format, against the `formats` section

-- Reporting
schema.format_errors(errors, extension_name)
schema.format_warnings(warnings, extension_name)

-- High-level integration
schema.extract_meta_options(meta, extension_name)
  -- Extract extension options from metadata as a plain Lua table.
  -- Keys keep the spelling the document used.
  -- @return table Plain Lua table of option key-value pairs

schema.validate_options(meta, extension_name, schema_path, options)
  -- One-call validation: load schema, extract options, validate, and log the result
  -- @return table Validated options with defaults and coercion applied
```

The `options` argument of every validation function accepts
`{unknown = 'warn'|'error'|'ignore'}`, which overrides the default for that
section.

See [`schema-validation.md`](schema-validation.md) for complete API documentation.

---

### 12. `schema-check.lua` (Checks Against `_schema.yml`)

**Used by:** Extensions that check their options, attributes, and formats against their own `_schema.yml`.

The module takes its validator as an argument, so an extension can vendor `schema.lua` and this module from different sources.

**Usage Example:**

```lua
local schema = require(quarto.utils.resolve_path('_vendor/quarto-wizard/schema.lua'):gsub('%.lua$', ''))
local check = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/schema-check.lua'):gsub('%.lua$', ''))

local checker = check.new(schema, 'iconify')
local defaults, resolved = checker:options(meta)
local inline = checker:option('inline')
local attributes = checker:attributes(el.attributes, 'CodeBlock')
local format = checker:format('letter-pdf')
```

### 13. `embedded.lua` (Bundled Filters)

**Used by:** Format extensions that bundle other extensions under their own `_extensions/` folder and name them in their format filters.

Quarto adds the filters of a page to the format filters.
Thus, a project that keeps its own copy of a bundled extension, and names it in `filters`, runs both copies.
The format names a small wrapper in place of each bundled filter, and the wrapper calls `load`.
When the project has a copy of the extension, `load` returns no filter, and only the project copy runs.
The module looks in `_extensions/<name>/` and `_extensions/<owner>/<name>/`, from the folder of the input file up to the project directory.
A copy that the page does not name in `filters` also turns off the bundled filter.

The module uses `_quarto.withScriptFile`, which is internal to Quarto, so that `quarto.utils.resolve_path` in the bundled filter resolves against the bundled copy.
Without it, `load` stops with an error that names it.

**Key Functions:**

```lua
embedded.load(name, file)  -- The list of filters, empty when the project has its own copy
```

**Usage Example:**

A wrapper `bundled/veil.lua` in the format extension, named in its format filters at the stage of the bundled filter:

```lua
local embedded = require(quarto.utils.resolve_path('../_vendor/quarto-lua-modules/embedded.lua'):gsub('%.lua$', ''))
local file = quarto.utils.resolve_path('../_extensions/mcanouil/veil/veil.lua')
return embedded.load('veil', file)
```

`file` must be in a folder named `name`.

---

## Module Suggestions by Purpose

When creating an extension, select modules based on its purpose:

| Purpose               | Suggested Modules                                              |
| --------------------- | -------------------------------------------------------------- |
| Configuration/options | `metadata.lua` (`get_option_with_fallbacks`, `get_options`)    |
| HTML output           | `html.lua` (`ensure_html_dependency`, `raw_header`)            |
| Logging/errors        | `logging.lua` (`log_error`, `log_warning`, `log_output`)       |
| Format detection      | `pandoc-helpers.lua` (`get_quarto_format`)                     |
| String manipulation   | `string.lua` (`stringify`, `is_empty`, `split`, `trim`)        |
| Input validation      | `lookup.lua` (`is_valid_value`, `in_array`)                    |
| Size/keyword mapping  | `lookup.lua` (`size_to_css`, `keyword_to_value`)               |
| Colour processing     | `colour.lua` (`to_html`, `get_colour`, `is_custom_colour`)     |
| Git integration       | `git.lua` (`get_repository`)                                   |
| Content extraction    | `content-extraction.lua` (`extract_section`, `parse_sections`) |
| Options validation    | `schema.lua` (`load_schema`, `validate`, `format_errors`)      |
| Options checks        | `schema-check.lua` (`new`, then `options`, `attributes`)       |
| Bundled extensions    | `embedded.lua` (`load`)                                        |

**Minimum recommended modules:**

- **Shortcode:** `string.lua` + `logging.lua` (+ `html.lua` for HTML dependencies).
- **Filter:** `logging.lua` (+ `string.lua` if processing text).
- **Format:** Usually no modules needed (YAML/SCSS only).
- **Journal:** `string.lua` (for document processing).
- **RevealJS plugin:** Usually no modules needed (JavaScript only).

---

## Format Detection

### Format Detection Functions

Use `quarto.doc.is_format()` to detect the output format:

```lua
-- HTML family (includes html, html4, html5).
local function is_html_output()
  return quarto.doc.is_format('html')
end

-- HTML with JavaScript support (for interactive features).
local function is_html_js_output()
  return quarto.doc.is_format('html:js')
end

-- PDF via LaTeX (includes all LaTeX engines).
local function is_pdf_output()
  return quarto.doc.is_format('pdf')
end

-- PDF via Typst.
local function is_typst_output()
  return quarto.doc.is_format('typst')
end

-- Reveal.js presentations.
local function is_revealjs_output()
  return quarto.doc.is_format('revealjs')
end

-- Beamer presentations (LaTeX).
local function is_beamer_output()
  return quarto.doc.is_format('beamer')
end

-- Microsoft Word.
local function is_docx_output()
  return quarto.doc.is_format('docx')
end

-- Microsoft PowerPoint.
local function is_pptx_output()
  return quarto.doc.is_format('pptx')
end
```

### Format Detection Patterns

**Pattern 1: Single format support (e.g., HTML only):**

```lua
local function my_shortcode(args, kwargs, meta)
  if not quarto.doc.is_format('html:js') then
    return pandoc.Null()
  end
  -- HTML-specific implementation.
  return pandoc.RawInline('html', '<span>content</span>')
end
```

**Pattern 2: Multiple format support with fallback:**

```lua
function Div(el)
  if quarto.doc.is_format('html') then
    return process_for_html(el)
  elseif quarto.doc.is_format('pdf') then
    return process_for_pdf(el)
  elseif quarto.doc.is_format('typst') then
    return process_for_typst(el)
  elseif quarto.doc.is_format('docx') then
    return process_for_docx(el)
  else
    -- Graceful fallback for unsupported formats.
    return el
  end
end
```

**Pattern 3: Grouped format handling:**

```lua
function Div(el)
  -- Web formats (HTML, Reveal.js).
  if quarto.doc.is_format('html') or quarto.doc.is_format('revealjs') then
    return process_for_web(el)
  -- PDF formats (LaTeX, Typst, Beamer).
  elseif quarto.doc.is_format('pdf') or quarto.doc.is_format('typst') or quarto.doc.is_format('beamer') then
    return process_for_print(el)
  -- Office formats (Word, PowerPoint).
  elseif quarto.doc.is_format('docx') or quarto.doc.is_format('pptx') then
    return process_for_office(el)
  else
    return el
  end
end
```

### Raw Content by Format

Generate format-specific raw content:

```lua
-- HTML raw content.
local html_content = pandoc.RawInline('html', '<span class="highlight">text</span>')

-- LaTeX raw content (for PDF).
local latex_content = pandoc.RawInline('latex', '\\textbf{text}')

-- Typst raw content.
local typst_content = pandoc.RawInline('typst', '#text(weight: "bold")[text]')

-- OpenXML raw content (for DOCX).
local docx_content = pandoc.RawInline('openxml', '<w:r><w:t>text</w:t></w:r>')
```

### When to Use Format-Specific Code

| Scenario                      | Approach                                                  |
| ----------------------------- | --------------------------------------------------------- |
| Extension works universally   | No format detection needed.                               |
| Extension uses HTML/CSS       | Check `is_format('html:js')`, return `Null()` for others. |
| Extension adds styling        | Provide separate implementations per format.              |
| Extension uses JavaScript     | Limit to `html:js` and `revealjs`.                        |
| Extension modifies PDF layout | Check `is_format('pdf')` or `is_format('typst')`.         |

## Error Handling Pattern

```lua
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))
local log = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/logging.lua'):gsub('%.lua$', ''))

if str.is_empty(required_attr) then
  log.log_error(
    EXTENSION_NAME,
    "Missing required 'required' attribute. " ..
    "Usage: {{< myext required=\"value\" >}}"
  )
  return pandoc.Null()
end
```
