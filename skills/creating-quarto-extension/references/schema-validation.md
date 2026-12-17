# Schema Validation Module

API guide for the `schema.lua` module, version 2.4.0.
The module loads a `_schema.yml` file and validates extension configuration at Quarto render time.

Quarto Wizard publishes the module at <https://m.canouil.dev/quarto-wizard/assets/schema/v2/schema.lua>, together with the meta-schema it implements.
That address always serves the current build, so it is where to read the module.
It is not where to vendor it from.
The major version of the module is the version of the vocabulary: module 2.4.0 implements the v2 vocabulary.

An extension declares the module as a source in `_extensions/<name>/_dependencies.yml`, naming the release asset:

```yaml
origin: https://github.com/mcanouil/quarto-wizard
fetch: "{origin}/releases/download/{version}/{file}"
tag-prefix: "schema-v"
```

Fetch the file from that address into `_vendor/<source>/`, and check it against the checksum the manifest records.
A manifest that names the published address instead can never fetch its declared version again, so every later check reports drift.

Quarto Wizard releases the validator apart from the editor extension.
Each validator release has the tag `schema-v<version>`, from `schema-v2.1.0` onward.
The manifest pins the version of the validator, and `tag-prefix` adds `schema-v` to make the tag.
Do not pin a version of the editor extension, such as 3.5.0.
The tag `schema-v3.5.0` does not exist, so the fetch fails.
A copy vendored from a release of the editor extension matches no validator release.
Vendor that copy again at the version of the validator.

## Overview

The module reads an extension `_schema.yml` file and checks a configuration against it.
It is a reference implementation of the v2 extension schema vocabulary.
One schema file therefore serves two readers: the editor, through Quarto Wizard, and the render, through this module.

Load the module with:

```lua
local schema = require(
  quarto.utils.resolve_path('_modules/schema.lua'):gsub('%.lua$', '')
)
```

The module is standalone.
It needs no sibling module.
It reaches `pandoc` and `quarto` only through the `M._env` table, so a test can replace both.

## Version 2.0.0

This version accepts the v2 vocabulary only.
The v1 keys `min`, `max`, `enum-case-insensitive`, `element-attributes` and `pattern-exact` are gone.
The canonical camelCase names are the only accepted spelling.

Three changes affect every caller.

- `load_schema` returns `schema, err` instead of raising.
  See "Errors are values" below for the reason.
- Keys are no longer rewritten.
  A descriptor named `aria-hidden` keeps that name, and `merged` uses it too.
- Every validation entry point returns a fifth value: an array of structured findings.

## Schema format

Quarto Wizard owns and publishes the `_schema.yml` format.
Do not re-document it here.
Fetch the canonical specification when you author a schema, so the information cannot go stale.

- Specification (for agents): <https://m.canouil.dev/quarto-wizard/reference/schema-specification.llms.md>.
- v2 meta-schema: <https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json>.

Declare the version on the first line of every schema file.

```yaml
$schema: https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json
```

The format defines six top-level sections: `options`, `shortcodes`, `formats`, `projects`, `attributes` (element attributes for filters) and `classes` (CSS classes a filter handles).

## Runtime support

The module enforces these keywords.

| Keyword | Applies to |
| --- | --- |
| `type` | Any value, including a union and `integer`. |
| `required` | The field-local boolean form. |
| `default` | Any value. |
| `const` | Any value. |
| `enum`, `enumCaseInsensitive` | Any value, including a mixed-type list. |
| `pattern` | A string value. |
| `minimum`, `maximum` | A number. |
| `exclusiveMinimum`, `exclusiveMaximum` | A number. |
| `multipleOf` | A number. |
| `minLength`, `maxLength` | A string. |
| `minItems`, `maxItems`, `uniqueItems` | An array. |
| `items` | Every element of an array. |
| `properties` | The members of an object. |
| `additionalProperties` | Keys an object declares no property for. |
| `propertyNames` | The keys of an object. |
| `dependentRequired` | The members of an object. |
| `aliases` | The name a value may also carry. |
| `deprecated` | A value that is present. |
| `name` | A shortcode argument. |

These keywords are read, carried through, and never enforced.
They describe the field for a person or for the editor: `description`, `title`, `examples`, `format`, `completion`, `contentEncoding`, `contentMediaType`.

`M.KEYWORDS` maps every keyword above to whether the module enforces it.
A conformance test uses that table to find a schema that declares a keyword the module does not know.

## How a value is read

### Keys stay as they are written

The module never rewrites a key.
A schema keeps the names its author wrote, in every section.
This matters most for `classes` and `attributes`, whose keys are CSS class names and element names.

A lookup still accepts either spelling.
If a descriptor is named `typst-cache`, a document that writes `typst_cache` still resolves.
The `merged` table uses the name the schema declares.

### Types are coerced

Pandoc converts every YAML number in document metadata to a string.
A value therefore arrives as `"30"` where the schema declares `type: number`.

The module coerces the value against its declared type before any check.
A value that already matches one declared type is left alone.
A `type: [boolean, string]` field therefore keeps the string `"fenced"` as a string.

The schema's own literals go through the same coercion when a descriptor is compiled.
`default`, `const`, every `enum` entry, and every numeric bound are coerced against the type the descriptor declares.
Without this step a numeric default fails the type check of the field that declares it.

### The schema file is parsed directly

The module parses `_schema.yml` with plain Lua, rather than reading it through Pandoc.
Pandoc parses a YAML string scalar as Markdown, which rewrites the file in place.
The pattern `^[a-z]+$` arrives as `+$`, and `^\d+\.?\d*m?s$` arrives as `^.??s$`.

The parser accepts block maps and sequences, plain and quoted scalars, folded and literal block scalars, flow collections over one or more lines, and `#` comments.
It reports anchors, aliases, tags, multiple documents and tab indentation rather than misreading them.

One deviation is deliberate.
A block scalar loses its trailing newline unless it is chomped with `+`.

### Boolean values

A string is normalised to a boolean when the declared type includes `boolean`.
`"true"` and `"yes"` become `true`.
`"false"` and `"no"` become `false`.

A bare YAML boolean stays a boolean.
Do not convert a resolved option with `tostring`, because that turns `false` into the string `"false"`.

A string enum of `"true"` and `"false"` under `type: string` is left as a string, so both forms can coexist in one schema.

## Patterns

A `pattern` is a JavaScript regular expression.
Lua has no regular expression engine, so the module compiles the pattern to a list of Lua patterns.
Alternation is expanded into one Lua pattern per branch, up to 64 branches.
`^(svg|style|bg|mask)$` therefore works.

These constructs compile.

| JavaScript | Lua |
| --- | --- |
| `\d`, `\D`, `\s`, `\S` | `%d`, `%D`, `%s`, `%S` |
| `\w`, `\W` | `[%w_]`, `[^%w_]` |
| `[abc]`, `[^abc]`, `[a-z]` | The same, with escapes translated inside the class. |
| `*`, `+`, `?` | The same. |
| `^`, `$` | Anchors, at the start and the end of the pattern. |
| `(a\|b)` | One branch for each alternative. |
| `.` | `.` |

These constructs do not compile: lookahead, lookbehind, a backreference, a non-greedy quantifier, a counted quantifier such as `{2,3}`, `\W` inside a character class, and a quantifier applied to a group.

A pattern that does not compile is an error against the field that declares it.
The message names the construct.
Earlier versions accepted any value in this case, which left the check silently dead.

## Unknown keys

Each entry point has its own default, because the sections mean different things.

| Section | Default |
| --- | --- |
| `options` | Report a warning. |
| Shortcode `attributes` | Report a warning. |
| Element `attributes` | Ignore. |
| `classes` | Ignore. |
| Nested `properties` | Ignore. |

A Pandoc element carries attributes from Quarto and from other filters, so a warning there is noise.
A mistyped option or shortcode attribute is a defect, so a warning there is useful.

`additionalProperties: false` makes an unknown key an error in any section.
An `additionalProperties` descriptor becomes the schema for every key that `properties` does not declare.

Every entry point takes an options table, so a caller can set `unknown` to `'warn'`, `'error'` or `'ignore'`.

## Errors are values

The module never calls `error`.

Quarto replaces `error` with a logger.
Inside a shortcode, `error('message', 0)` writes the message to the log and then returns.
Execution continues past the call, and a surrounding `pcall` reports success.

A module that trusts `error` to stop execution therefore carries on with invalid state.
It then fails somewhere unrelated, with a message that does not name the real fault.

Every function in this module reports a failure by returning a message instead.

```lua
local loaded, err = schema.load_schema(path)
if err then
  log.log_error('my-extension', err)
  return
end
```

## API

### load_schema(filename)

Reads and parses a schema file.
Returns the schema and `nil`, or `nil` and a message.
Sections absent from the file default to an empty table.

```lua
local loaded, err = schema.load_schema(quarto.utils.resolve_path('_schema.yml'))
-- loaded['$schema'], loaded.options, loaded.shortcodes, loaded.formats,
-- loaded.projects, loaded.attributes, loaded.classes
```

### key_order(map)

Lists the keys of a parsed mapping in the order the schema declared them.

A Lua table has no key order, so a generator that turns a schema into
documentation would otherwise emit its rows in an arbitrary order, which
changes from run to run.
The order is kept beside the data rather than inside it, so it can never be
mistaken for a key of the mapping.
A table this module did not parse falls back to sorted keys.

```lua
for _, name in ipairs(schema.key_order(loaded.options)) do
  local spec = loaded.options[name]
end
```

### validate(values, descriptors, options)

Checks a map of values against a map of field descriptors.

```lua
local valid, errors, warnings, merged, findings =
  schema.validate(values, loaded.options, { unknown = 'warn' })
```

- `valid` is true when no error was reported.
- `errors` and `warnings` are arrays of strings, each one `path: message`.
- `merged` holds the values with aliases, coercion and defaults applied.
- `findings` holds one table per report: `{path, keyword, message, severity}`.

### validate_arguments(args, argument_specs, options)

Checks the positional arguments of a shortcode.
`merged` is keyed by argument name, not by position.

### validate_shortcode(name, args, kwargs, entry, options)

Checks one shortcode call against its entry in the `shortcodes` section.
It covers the positional `arguments`, the named `attributes`, and the parent-level `required` array.

```lua
local valid, errors, warnings, merged =
  schema.validate_shortcode('iconify', args, kwargs, loaded.shortcodes.iconify)
-- merged.arguments, merged.attributes
```

### validate_attributes(attributes, group, schema, options)

Checks the attributes of a Pandoc element against one group of the `attributes` section.
The group is a class, an identifier or an element name.
An undeclared attribute is ignored by default.

```lua
local valid, errors = schema.validate_attributes(el.attributes, 'callout-note', loaded)
```

### validate_format(meta, format, schema, options)

Checks the options of one output format against the `formats` section.

### extract_meta_options(meta, extension_name)

Reads `meta.extensions[extension_name]` and converts the Pandoc values to native Lua values.
Keys keep the spelling the document used.

### validate_options(meta, extension_name, schema_path, options)

Loads the schema, checks the options, and logs the result.
Returns the merged options.
A schema that cannot be read is logged and an empty table is returned, so a configuration file cannot stop a render.

### format_errors(errors, extension_name) and format_warnings(warnings, extension_name)

Join an array of messages into one numbered block.

## Features

### Alias resolution

```yaml
options:
  colour:
    type: string
    aliases:
      - color
```

A document that writes `color` resolves to `colour` in `merged`.
An alias never counts as an unknown key.

### Deprecation

`deprecated` accepts a boolean, a string, or a descriptor.

```yaml
options:
  old-name:
    type: string
    deprecated:
      since: "1.2.0"
      message: "The behaviour moved to the filter."
      replaceWith: new-name
```

With `replaceWith`, the value moves to the replacement key when that key has no value.
The deprecated key is then removed from `merged`, and its own `default` does not bring it back.

### Nested validation

`items` checks every element of an array.
`properties` checks the members of an object.
A path names the exact place, such as `preload[2]` or `input.name`.

### Object defaults

From version 2.4.0, an absent object option takes its value from the defaults of its properties.
The module builds the object at any depth, and validates each member as it builds it.
In `merged`, the option then holds an object of these defaults.

```yaml
options:
  frame:
    type: object
    properties:
      colour:
        type: string
        default: "#b22222"
      width:
        type: number
        default: 1
```

If the document does not set `frame`, `merged.frame` is `{ colour = "#b22222", width = 1 }`.

These conditions apply:

- The descriptor must have `type: object` and no other type.
  A type such as `[boolean, object]` stays absent, so a filter that tests the option for truth sees no object.
- An object with a `default` of its own keeps that default.
- If no property declares a default, the option stays absent.
- A built object does not satisfy `required`.
  If the option is required and absent, the module reports an error.
- A `required` member of a built object is not reported, because the author did not write the object.

### Content type

`type: content` accepts any value that is present.
Use it for a shortcode argument that carries Pandoc inlines.

## Integration

### Report only

This pattern adds a check and changes nothing about the output.
Use it when the extension already holds its own defaults.

```lua
local function validate_document_options(meta)
  local loaded, err = schema.load_schema(quarto.utils.resolve_path('_schema.yml'))
  if err then
    log.log_error(EXTENSION_NAME, err)
    return
  end

  local valid, errors, warnings = schema.validate(
    schema.extract_meta_options(meta, EXTENSION_NAME), loaded.options)

  for _, message in ipairs(warnings) do
    log.log_warning(EXTENSION_NAME, message)
  end
  if not valid then
    for _, message in ipairs(errors) do
      log.log_error(EXTENSION_NAME, message)
    end
  end
end
```

### Use the merged result

Use this pattern when the schema is the only place a default is written.

```lua
function Meta(meta)
  cached_options = schema.validate_options(
    meta, EXTENSION_NAME, quarto.utils.resolve_path('_schema.yml'))
  return meta
end
```

Do not write a default in the schema and again in the Lua code.
One of the two then becomes wrong without anything reporting it.

### Where to put the check

A contributed filter runs only when the document asks for it, with `filters: [name]`.
A shortcode runs whenever the document uses it.
If an extension contributes both, put the document-level check in the shortcode, behind a flag that runs it once.

## Examples

### A filter with options and attributes

```yaml
$schema: https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json

options:
  colour:
    type: string
    default: "#b22222"
    description: "Default highlight colour."
    aliases:
      - color
  opacity:
    type: number
    minimum: 0
    maximum: 1
    default: 1
    description: "Highlight opacity."

attributes:
  highlight:
    colour:
      type: string
      description: "Highlight colour for this element."

classes:
  highlight-strong:
    description: "Applies a stronger highlight."
```

```lua
local loaded, load_error = schema.load_schema(quarto.utils.resolve_path('_schema.yml'))

function Span(el)
  if load_error then return nil end
  local valid, errors = schema.validate_attributes(el.attributes, 'highlight', loaded)
  if not valid then
    for _, message in ipairs(errors) do
      log.log_error(EXTENSION_NAME, message)
    end
  end
  return el
end
```

### A shortcode with arguments and attributes

```yaml
$schema: https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json

shortcodes:
  badge:
    description: "Renders a badge."
    arguments:
      - name: label
        type: string
        required: true
        description: "Badge label."
      - name: value
        type: string
        description: "Badge value."
    attributes:
      colour:
        type: string
        enum: [blue, green, red, grey]
        enumCaseInsensitive: true
        description: "Badge colour."
      size:
        type: string
        pattern: "^\\d+(\\.\\d+)?(px|em|rem)$"
        description: "Badge size as a CSS length."
```

```lua
return {
  ['badge'] = function(args, kwargs, meta)
    local positional = {}
    for index, value in ipairs(args) do
      positional[index] = pandoc.utils.stringify(value)
    end

    local valid, errors, warnings, merged = schema.validate_shortcode(
      'badge', positional, kwargs, loaded.shortcodes.badge)

    for _, message in ipairs(warnings) do
      log.log_warning(EXTENSION_NAME, message)
    end
    if not valid then
      for _, message in ipairs(errors) do
        log.log_error(EXTENSION_NAME, message)
      end
    end

    return render(merged.arguments.label, merged.attributes.colour)
  end
}
```

Quarto passes five arguments to a shortcode handler: `args`, `kwargs`, `meta`, `raw_args` and a context string.
Do not add a parameter after `meta` for your own use.

### A format with format-specific options

```yaml
$schema: https://m.canouil.dev/quarto-wizard/assets/schema/v2/extension-schema.json

formats:
  typst:
    paper:
      type: string
      enum: [a4, letter]
      default: a4
      description: "Paper size."
```

```lua
local valid, errors, _, merged = schema.validate_format(meta, 'typst', loaded)
```

## Tests

The suite lives with the module, in `packages/schema/tests/validation/lua/` of the [quarto-wizard](https://github.com/mcanouil/quarto-wizard) repository.
Run it with the Pandoc that Quarto ships, so the tests use the real Pandoc typing rules.

```sh
npm run test:lua
```

`run.lua` holds one test for each defect the rewrite corrected.
`conformance.lua` sweeps every `_schema.yml` under the directories it is given.
For each file it makes sure that the schema loads, that every descriptor uses a known keyword and a known type, that every pattern compiles, and that an empty configuration is accepted.

The last check is the one that finds a mistyped default.

## Performance

Load the schema once, not once per element.
Keep the result in a module-local variable behind a flag.

A descriptor is compiled once and cached, so repeated validation against the same schema does no repeated work.
The parser reads the file with plain Lua, so loading a schema costs no Pandoc call.
