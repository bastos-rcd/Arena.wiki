This document summarizes Arena's visual identity: color palette, logo, and typography. It serves as the reference for all interface development.

# Principles

- **Sober and modern**: few elements, no unnecessary decoration
- **Dark theme only**: a single theme to maintain, well suited to sports use
- **One accent**: the Volt color is reserved for what matters (primary action, best time, status)

# Color Palette

## Neutrals

| Name     | Hex       | Usage                                |
|----------|-----------|--------------------------------------|
| Ink      | `#0E1116` | App background                       |
| Graphite | `#171B22` | Cards, containers                    |
| Slate    | `#252C37` | Borders, dividers, raised areas      |
| Snow     | `#F2F4F7` | Primary text, icons                  |
| Mist     | `#8B94A3` | Secondary text, labels, placeholders |

## Accent

| Name | Hex       | Usage                                     |
|------|-----------|-------------------------------------------|
| Volt | `#C8F751` | Primary button, best times, status badges |

Text placed on Volt is always **Ink** (`#0E1116`), never white.

## Functional Colors

| Name    | Hex       | Usage                                        |
|---------|-----------|----------------------------------------------|
| Gold    | `#E8B84A` | 1st place                                    |
| Silver  | `#B9C0CC` | 2nd place                                    |
| Bronze  | `#C8814F` | 3rd place                                    |
| Success | `#3DDC97` | Confirmations (activity validated, etc.)     |
| Error   | `#FF5C5C` | Errors (route mismatch, failed import, etc.) |

These colors are reserved for their intended use. They are not used for decoration.

# Logo

**Concept**: a running track seen from above (stadium shape), with a solid center core. The symbol is abstract, contains no text and works for every sport in the app.

- Background : **Ink** `#0E1116`
- Symbol : **Snow** `#F2F4F7`
- Reference size : 1024 × 1024

## Files

- `arena-icon.svg`
<img width="500" height="500" alt="arena-icon" src="https://github.com/user-attachments/assets/267bdfba-f5ff-400f-816e-57e757870cb8" />

- `arena-logo.svg`
<img width="500" height="500" alt="arena-logo" src="https://github.com/user-attachments/assets/dae83759-0178-41dd-8d92-944f853327b4" />

# Typography

**Single typeface : [Inter](https://fonts.google.com/specimen/Inter)** (Google Fonts, open license). No other font is used in the app.