# Documentation Standards

This file covers admonitions and code block identifiers in extension documentation.

## Admonitions

GitHub's `> [!NOTE]` syntax works in `README.md` and other files GitHub renders.
It does **not** work in `.qmd`: Quarto renders it as a plain blockquote, with no
callout styling and no icon.
In `.qmd`, use a callout div instead:

```markdown
::: {.callout-note}
The note text.
:::
```

Available types: `note`, `tip`, `important`, `caution`, `warning`.

In `README.md` and `CHANGELOG.md`, use GitHub-flavoured admonitions:

```markdown
> [!WARNING]
> For deprecations or breaking changes.

> [!IMPORTANT]
> For critical information users must know.

> [!NOTE]
> For helpful tips and additional information.

> [!CAUTION]
> For experimental features or potential issues.
```

## Code Block Language Identifiers

| Content Type       | Identifier                     |
| ------------------ | ------------------------------ |
| Shell commands     | `bash`                         |
| YAML configuration | `yaml`                         |
| Markdown examples  | `markdown`                     |
| Lua code           | `lua`                          |
| Shortcode examples | `{.markdown shortcodes=false}` |
