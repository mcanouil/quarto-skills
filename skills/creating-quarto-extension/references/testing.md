## Testing and Troubleshooting

### Running Tests with `quarto render`

Use `quarto render` to test your extension against `example.qmd`:

```bash
# Render all formats defined in example.qmd
quarto render example.qmd

# Render a specific format
quarto render example.qmd --to html
quarto render example.qmd --to pdf-lualatex
quarto render example.qmd --to typst
```

Check the rendered output for correctness.
Inspect the terminal output for warnings or errors from your extension's logging.

### Format-Specific Testing

Test only the formats your extension supports.
Check `example.qmd` or the extension's format detection code to determine which formats to test.

**Filter/Shortcode extensions:**

Test formats based on what the extension implements:

- If extension checks `quarto.doc.is_format('html:js')` → test HTML formats only.
- If extension uses `pdoc.get_quarto_format()` (from `pandoc-helpers.lua`) with format-specific code → test those formats.
- If extension has no format checks → test all formats defined in example.qmd.

**Format extensions:**

Test the contributed format defined in `_extension.yml`:

- Journal format → test the journal's PDF output.
- Custom format → test the custom format output.
- RevealJS plugin → test RevealJS output.

### Testing Multi-Format Extensions

Extensions that support multiple output formats require testing each format independently.

```bash
# Test each supported format
quarto render example.qmd --to html
quarto render example.qmd --to typst
quarto render example.qmd --to pdf-lualatex
quarto render example.qmd --to docx
```

Verify that:

- Each format produces the expected output.
- Format-specific handlers generate correct raw content (HTML, LaTeX, Typst, OpenXML).
- Unsupported formats return the element unchanged or `pandoc.Null()`.

### Testing Schema-Validated Options

When an extension uses `schema.lua` for configuration validation, test the following scenarios:

**Valid configuration:**

```yaml
---
extensions:
  myextension:
    enabled: true
    size: large
---
```

**Missing required options** (should produce an error):

```yaml
---
extensions:
  myextension: {}
---
```

**Invalid option values** (should produce an error):

```yaml
---
extensions:
  myextension:
    size: invalid-value
---
```

**Deprecated options** (should produce a warning):

```yaml
---
extensions:
  myextension:
    old_option: value
---
```

Check the terminal output for the expected error or warning messages from the schema validation.

### Verifying Module Loading

Ensure that all required modules load correctly by checking:

1. Modules are present where the `require` names them: `_extensions/<name>/_vendor/<source>/` for a declared module, and `_extensions/<name>/_modules/` for a first-party one.
2. The `require()` call uses the correct path pattern.
3. No `module not found` errors appear during rendering.

```bash
# Quick check: render and look for module errors
quarto render example.qmd --to html 2>&1 | grep -i "module\|error\|warning"
```

### Manual Testing Checklist

- [ ] **Supported formats:** Test each format the extension explicitly supports.
- [ ] **Graceful fallback:** Verify unsupported formats return `pandoc.Null()` or pass through unchanged.
- [ ] **Error handling:** Test with invalid inputs.
- [ ] **Edge cases:** Empty strings, nil values, missing attributes.
- [ ] **Metadata fallbacks:** Test argument → metadata → default hierarchy.
- [ ] **Schema validation:** Test valid, invalid, and missing configuration values.
- [ ] **Module loading:** Verify all required modules load without errors.

### Example Test Document

Create `example.qmd` (at the project root):

```markdown
---
title: "Extension Test"
format: html
extensions:
  myextension:
    option1: value1
---

## Test Cases

### Basic Usage

{{< myextension arg1 >}}Content{{< /myextension >}}

### With Options

{{< myextension arg1 option2="value" >}}Content{{< /myextension >}}

### Edge Cases

{{< myextension >}}{{< /myextension >}}
```

---

### Common Issues

#### Module Not Found

**Error:** `module '_vendor/quarto-lua-modules/string.lua' not found` (or any module)

**Solution:** Fetch the module from the public `mcanouil/quarto-lua-modules` repository into `_vendor/quarto-lua-modules/`, at the version your extension declares.

#### Duplicate Dependencies

**Symptom:** Same CSS/JS loaded multiple times.

**Solution:** Use `html.ensure_html_dependency()` (from `html.lua`) instead of `quarto.doc.add_html_dependency()`.

#### Extension Not Loading

**Check:**

1. File is in correct location: `_extensions/<name>/<name>.lua`.
2. `_extension.yml` has correct `contributes` section.
3. Lua file returns a filter/shortcode table.

#### Logging Not Working

**Check:**

1. `EXTENSION_NAME` constant is defined.
2. Using `log.log_error/warning/output` from `logging.lua` (not `quarto.log.*`).
3. Logging module is loaded correctly.

#### Schema Validation Not Triggering

**Check:**

1. Schema file `_schema.yml` exists alongside `_extension.yml`.
2. `schema.lua` module is loaded and `validate_options()` or `validate()` is called.
3. The extension name passed to `extract_meta_options()` matches the YAML key under `extensions:`.
