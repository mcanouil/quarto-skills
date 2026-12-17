# Lua File Template

This template provides the complete structure for a Quarto Lua extension file.

These are main extension files, so they carry no `--- @version`; the version is stored in the manifest (`_extension.yml`).
Only shared modules in `_modules/` carry `--- @version`, because they version independently of the extension.

## Complete Template

```lua
--- Extension Title - Extension Type
--- @module "extension-name"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Short one-line summary.
--- @description Longer description of the extension.

--- Extension name (only if using logging)
local EXTENSION_NAME = 'extension-name'

--- Load required modules (import only what you need)
--- local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
--- local log = require(quarto.utils.resolve_path('_modules/logging.lua'):gsub('%.lua$', ''))
--- local meta = require(quarto.utils.resolve_path('_modules/metadata.lua'):gsub('%.lua$', ''))

--- @type table<string, any> Module-level constants
local SOME_CONSTANT = 42

--- @type table Module-level state
local module_state = {}

-- ============================================================================
-- HELPER FUNCTIONS (PRIVATE)
-- ============================================================================

--- Helper function description.
--- Longer description explaining behaviour, edge cases, and usage.
--- @param param type Parameter description
--- @return type Return description
local function helper_function(param)
  -- Implementation
end

-- ============================================================================
-- PUBLIC FUNCTIONS
-- ============================================================================

--- Main function description.
--- @param el pandoc.Element The element to process
--- @return pandoc.Element Modified element
local function main_function(el)
  -- Implementation
end

-- ============================================================================
-- FILTER/SHORTCODE EXPORT
-- ============================================================================

return {
  { Div = main_function }  -- For filters
  -- OR
  -- ['shortcode-name'] = main_function  -- For shortcodes
}
```

## Filter Template

Use this template for filter extensions that process document elements.

```lua
--- My Filter - Filter
--- @module "myfilter"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Pandoc AST filter for myfilter.
--- @description Processes div elements with 'my-class' class.

--- Extension name for logging
local EXTENSION_NAME = 'myfilter'

--- Load required modules
local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
local log = require(quarto.utils.resolve_path('_modules/logging.lua'):gsub('%.lua$', ''))

-- ============================================================================
-- HELPER FUNCTIONS (PRIVATE)
-- ============================================================================

--- Check if element should be processed.
--- @param el pandoc.Div The div element to check
--- @return boolean True if element should be processed
local function should_process(el)
  return el.classes:includes('my-class')
end

-- ============================================================================
-- PUBLIC FUNCTIONS
-- ============================================================================

--- Process div elements with 'my-class' class.
--- @param el pandoc.Div The div element to process
--- @return pandoc.Div Modified element
local function process_div(el)
  if not should_process(el) then
    return el
  end

  -- Get configuration
  local option = el.attributes['option']
  if str.is_empty(option) then
    log.log_warning(EXTENSION_NAME, "Missing 'option' attribute")
    return el
  end

  -- Process the element
  -- ...

  return el
end

-- ============================================================================
-- FILTER EXPORT
-- ============================================================================

return {
  { Div = process_div }
}
```

## Shortcode Template

Use this template for shortcode extensions that provide `{{< name >}}` syntax.

```lua
--- My Shortcode - Shortcode
--- @module "myshortcode"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Shortcode handler for myshortcode.
--- @description Provides a custom shortcode for generating styled spans.

--- Load required modules
local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
local html = require(quarto.utils.resolve_path('_modules/html.lua'):gsub('%.lua$', ''))
local meta_mod = require(quarto.utils.resolve_path('_modules/metadata.lua'):gsub('%.lua$', ''))

-- ============================================================================
-- HELPER FUNCTIONS (PRIVATE)
-- ============================================================================

--- Build HTML output for the shortcode.
--- @param text string The text content
--- @param options table The shortcode options
--- @return string HTML output
local function build_html(text, options)
  local class = options.class or 'default'
  return '<span class="' .. class .. '">' .. text .. '</span>'
end

-- ============================================================================
-- SHORTCODE HANDLER
-- ============================================================================

--- Main shortcode handler.
--- @param args table Positional arguments
--- @param kwargs table Named keyword arguments
--- @param meta table Document metadata
--- @return pandoc.RawInline|pandoc.Null Generated content or null
local function my_shortcode(args, kwargs, meta)
  -- Only process for HTML formats
  if not quarto.doc.is_format('html:js') then
    return pandoc.Null()
  end

  -- Add HTML dependencies (only once)
  html.ensure_html_dependency({
    name = 'my-shortcode',
    version = '1.0.0',
    stylesheets = { 'style.css' }
  })

  -- Get arguments
  local text = str.stringify(args[1])
  if str.is_empty(text) then
    return pandoc.Null()
  end

  -- Get options with fallbacks
  local options = meta_mod.get_options({
    extension = 'myshortcode',
    keys = { 'class', 'style' },
    args = kwargs,
    meta = meta,
    defaults = {
      class = 'default',
      style = ''
    }
  })

  -- Generate output
  local html_output = build_html(text, options)
  return pandoc.RawInline('html', html_output)
end

-- ============================================================================
-- SHORTCODE EXPORT
-- ============================================================================

return {
  ['myshortcode'] = my_shortcode
}
```

## Multi-Format Template

Use this template for extensions that support multiple output formats.

```lua
--- Multi Format - Filter
--- @module "multiformat"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Multi-format filter for multiformat.
--- @description Processes span elements across HTML, LaTeX, and Typst outputs.

--- Extension name for logging
local EXTENSION_NAME = 'multiformat'

--- Load required modules
local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
local log = require(quarto.utils.resolve_path('_modules/logging.lua'):gsub('%.lua$', ''))
local pdoc = require(quarto.utils.resolve_path('_modules/pandoc-helpers.lua'):gsub('%.lua$', ''))

-- ============================================================================
-- FORMAT-SPECIFIC HANDLERS
-- ============================================================================

--- Generate HTML output.
--- @param text string The text content
--- @return string HTML output
local function generate_html(text)
  return '<span class="highlight">' .. text .. '</span>'
end

--- Generate LaTeX output.
--- @param text string The text content
--- @return string LaTeX output
local function generate_latex(text)
  return '\\textbf{' .. str.escape_latex(text) .. '}'
end

--- Generate Typst output.
--- @param text string The text content
--- @return string Typst output
local function generate_typst(text)
  return '#strong[' .. str.escape_typst(text) .. ']'
end

-- ============================================================================
-- MAIN HANDLER
-- ============================================================================

--- Process span elements.
--- @param el pandoc.Span The span element
--- @return pandoc.RawInline|pandoc.Span Processed element
local function process_span(el)
  if not el.classes:includes('highlight') then
    return el
  end

  local text = str.stringify(el.content)
  local format, language = pdoc.get_quarto_format()

  if format == 'html' then
    return pandoc.RawInline('html', generate_html(text))
  elseif format == 'latex' then
    return pandoc.RawInline('latex', generate_latex(text))
  elseif format == 'typst' then
    return pandoc.RawInline('typst', generate_typst(text))
  else
    -- Unsupported format: return original
    log.log_warning(
      EXTENSION_NAME,
      "Format '" .. format .. "' is not supported. Returning original content."
    )
    return el
  end
end

-- ============================================================================
-- FILTER EXPORT
-- ============================================================================

return {
  { Span = process_span }
}
```

## Multi-Pass Filter Template

Use this template for filter extensions that require multiple passes over the document.
The first pass collects data, and subsequent passes use that data to transform elements.

```lua
--- Multi Pass Filter - Filter
--- @module "multipass"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Multi-pass filter for collecting and reusing content.
--- @description First pass collects div content by ID, second pass
---   inserts collected content into divs with a 'reuse' attribute.

--- Extension name for logging
local EXTENSION_NAME = 'multipass'

--- Load modules as needed:
--- local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
--- local log = require(quarto.utils.resolve_path('_modules/logging.lua'):gsub('%.lua$', ''))

--- @type table<string, table> Collected content keyed by div identifier
local collected_data = {}

-- ============================================================================
-- PASS 1: COLLECTION
-- ============================================================================

--- Collect div content by identifier.
--- Stores the content of each named div for later reuse.
--- @param el pandoc.Div The div element to inspect
--- @return pandoc.Div Unmodified element
local function collect_phase(el)
  if el.identifier ~= '' then
    collected_data[el.identifier] = el.content
  end
  return el
end

-- ============================================================================
-- PASS 2: TRANSFORMATION
-- ============================================================================

--- Replace div content from collected data.
--- If a div has a 'reuse' attribute matching a collected identifier,
--- its content is replaced with the collected content.
--- @param el pandoc.Div The div element to transform
--- @return pandoc.Div Modified element
local function transform_phase(el)
  local ref = el.attributes['reuse']
  if ref and collected_data[ref] then
    el.content = collected_data[ref]
  end
  return el
end

-- ============================================================================
-- FILTER EXPORT (ordered passes)
-- ============================================================================

return {
  { Div = collect_phase },
  { Div = transform_phase }
}
```

## Hybrid (Filter + Shortcode) Template

Use this template for extensions that combine both filter and shortcode functionality.
Each component lives in a separate Lua file to keep concerns separated.

**Project structure:**

```txt
quarto-myextension/
└── _extensions/myextension/
    ├── _extension.yml
    ├── myextension-filter.lua
    ├── myextension-shortcode.lua
    └── _modules/
        ├── string.lua
        ├── logging.lua
        └── (other modules as needed)
```

**`_extension.yml` configuration:**

```yaml
title: My Extension
author: Author Name
version: 0.1.0
quarto-required: ">=1.6.0"
contributes:
  filters:
    - myextension-filter.lua
  shortcodes:
    - myextension-shortcode.lua
```

**Filter file (`myextension-filter.lua`):**

```lua
--- My Extension Filter - Filter
--- @module "myextension-filter"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Filter component for myextension.
--- @description Processes div elements with 'myextension' class.

--- Extension name for logging
local EXTENSION_NAME = 'myextension'

--- Load modules as needed:
--- local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))
--- local log = require(quarto.utils.resolve_path('_modules/logging.lua'):gsub('%.lua$', ''))

-- ============================================================================
-- FILTER HANDLER
-- ============================================================================

--- Process div elements.
--- @param el pandoc.Div The div element to process
--- @return pandoc.Div Modified element
local function process_div(el)
  if not el.classes:includes('myextension') then
    return el
  end

  if not quarto.doc.is_format('html:js') then
    return el
  end

  -- Process the element for HTML output
  -- ...

  return el
end

-- ============================================================================
-- FILTER EXPORT
-- ============================================================================

return {
  { Div = process_div }
}
```

**Shortcode file (`myextension-shortcode.lua`):**

```lua
--- My Extension Shortcode - Shortcode
--- @module "myextension-shortcode"
--- @license MIT
--- @copyright 2026 Author Name
--- @author Author Name
--- @brief Shortcode component for myextension.
--- @description Provides {{< myextension >}} syntax.

--- Load required modules
local str = require(quarto.utils.resolve_path('_modules/string.lua'):gsub('%.lua$', ''))

-- ============================================================================
-- SHORTCODE HANDLER
-- ============================================================================

--- Main shortcode handler.
--- @param args table Positional arguments
--- @param kwargs table Named keyword arguments
--- @param meta table Document metadata
--- @return pandoc.RawInline|pandoc.Null Generated content or null
local function my_shortcode(args, kwargs, meta)
  if not quarto.doc.is_format('html:js') then
    return pandoc.Null()
  end

  local text = str.stringify(args[1])
  if str.is_empty(text) then
    return pandoc.Null()
  end

  return pandoc.RawInline('html', '<span class="myextension">' .. text .. '</span>')
end

-- ============================================================================
-- SHORTCODE EXPORT
-- ============================================================================

return {
  ['myextension'] = my_shortcode
}
```

## LuaDoc Annotation Reference

### Common Annotations

```lua
--- @param name type Description of parameter
--- @param optional type|nil Optional parameter (can be nil)
--- @return type Description of return value
--- @return type|nil Return value that may be nil
--- @type type Type annotation for variable
--- @usage local result = my_function(arg)
--- @see other_function For related functionality
```

### Common Types

| Type               | Description                            |
| ------------------ | -------------------------------------- |
| `string`           | String value                           |
| `number`           | Numeric value                          |
| `boolean`          | True or false                          |
| `table`            | Lua table                              |
| `table<K, V>`      | Table with key type K and value type V |
| `function`         | Function reference                     |
| `pandoc.Div`       | Pandoc div element                     |
| `pandoc.Span`      | Pandoc span element                    |
| `pandoc.Element`   | Generic pandoc element                 |
| `pandoc.RawInline` | Raw inline content                     |
| `pandoc.RawBlock`  | Raw block content                      |
| `pandoc.Null`      | Null/empty element                     |
| `type\|nil`        | Type or nil (optional)                 |

### Example with Full Annotations

```lua
--- Extract and validate configuration options.
--- Retrieves options from multiple sources with fallback chain:
--- kwargs (shortcode arguments) → meta (document metadata) → defaults.
---
--- @param kwargs table Named arguments from shortcode
--- @param meta table Document metadata
--- @param defaults table<string, any> Default values
--- @return table<string, any> Validated configuration options
--- @return string|nil Error message if validation failed
--- @usage local opts, err = get_config(kwargs, meta, { size = 'md' })
--- @see metadata.get_options For the underlying implementation
local function get_config(kwargs, meta, defaults)
  -- Implementation
end
```

## Minimal Patterns

Short skeletons without the full file header.
The hybrid layout is in the Hybrid template above.

### Simple Filter (No Logging)

```lua
local function process_div(el)
  if el.classes:includes('special') then
    return el
  end
  return el
end

return {
  { Div = process_div }
}
```

### Filter With Logging

```lua
local EXTENSION_NAME = 'myextension'
local log = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/logging.lua'):gsub('%.lua$', ''))

local function process_div(el)
  local ref_id = el.attributes['reference']
  if not ref_id then
    log.log_warning(EXTENSION_NAME, "Div is missing required 'reference' attribute")
    return el
  end
  return el
end

return {
  { Div = process_div }
}
```

### Shortcode

```lua
local str = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/string.lua'):gsub('%.lua$', ''))
local html = require(quarto.utils.resolve_path('_vendor/quarto-lua-modules/html.lua'):gsub('%.lua$', ''))

local function my_shortcode(args, kwargs, meta)
  if not quarto.doc.is_format('html:js') then
    return pandoc.Null()
  end

  html.ensure_html_dependency({
    name = 'my-library',
    scripts = { 'lib.js' }
  })

  local text = str.stringify(args[1])
  return pandoc.RawInline('html', '<span>' .. text .. '</span>')
end

return {
  ['my-shortcode'] = my_shortcode
}
```

### Multi-Pass Filter

```lua
local collected_data = {}

local function collect_phase(el)
  if el.identifier ~= '' then
    collected_data[el.identifier] = el.content
  end
  return el
end

local function transform_phase(el)
  local ref = el.attributes['reuse']
  if ref and collected_data[ref] then
    el.content = collected_data[ref]
  end
  return el
end

return {
  { Div = collect_phase },
  { Div = transform_phase }
}
```
