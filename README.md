# MT Edition v2.14.5

MT Manager Modded Edition with enhanced file filter capabilities.

## Features
- **Multi-filter support**: Filter files by multiple extensions/names separated by commas (e.g., `.jpg, .webp, .png`)
- **BigSize sorting**: Add `(bigsize)` prefix to sort results from smallest to largest file (e.g., `(bigsize) .jpg, .webp`)
- **Regex support**: Existing `/regex/` and `!/regex/` patterns still work
- **App renamed**: "MT Edition" to distinguish from the original

## Usage Examples
- `.jpg, .webp, .png` — Show only files ending with .jpg, .webp, or .png
- `(bigsize) .jpg, .webp` — Show .jpg/.webp files sorted by size (smallest first)
- `2026, .png` — Show files containing "2026" or ending with .png
- `/regex/` — Use regex pattern (existing feature)
- `!/regex/` — Exclude matching files (existing feature)

## Package
- **Package**: `bin.mt.edition` (side-by-side installable with original MT Manager)

## Based on
- MT Manager v2.14.5 (clone version)
