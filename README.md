# glowup-theme

A custom JSON theme for [Glow](https://github.com/charmbracelet/glow), the terminal-based markdown renderer from Charm.

## Installation

Copy `glowup.json` to your Glow configuration directory:

```bash
cp glowup.json ~/.config/glow/
```

## Usage

Use the theme with the `-s` flag:

```bash
glow -s ~/.config/glow/glowup.json README.md
```

Or set it as the default in your Glow config file (`~/.config/glow/glow.yml`):

```yaml
style: "~/.config/glow/glowup.json"
```

## Color Palette

The theme uses ANSI color codes, so it automatically adapts to your terminal's color scheme:

| Element        | ANSI Code | Standard Color |
| -------------- | --------- | -------------- |
| Headings       | `4`       | Blue           |
| Links          | `6`       | Cyan           |
| Link text      | `5`       | Magenta        |
| Code/Strings   | `2`       | Green          |
| Keywords       | `5`       | Magenta        |
| Emphasis       | `3`       | Yellow         |
| Strong         | `11`      | Bright Yellow  |
| Errors/Deleted | `1`       | Red            |
| Comments       | `8`       | Bright Black   |

## Customization

Edit `glowup.json` to customize the theme. The file follows the [Glamour](https://github.com/charmbracelet/glamour) style format used by Glow.

Key sections:

- `document` - overall document styling
- `heading`, `h1`-`h6` - heading styles
- `code`, `code_block` - code formatting
- `code_block.chroma` - syntax highlighting tokens
- `link`, `link_text` - hyperlink styling
- `list`, `item`, `enumeration` - list formatting
- `table` - table rendering

## License

MIT
