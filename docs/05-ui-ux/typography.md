# Typography

## Purpose
Define readable Arabic and Latin typography behavior; no font family is approved yet.

## Requirements
- Support Arabic and English with coherent metrics and visually compatible weights.
- Test Arabic shaping, diacritics, numerals, punctuation, mixed-direction text, and fallback glyphs on supported devices.
- Use a clear hierarchy for screen title, section title, body, labels, supporting text, and numeric balance.
- Respect system text scaling; avoid clipping and fixed-height text containers.
- Keep balance amounts visually prominent but always label currency/unit and observation time.

## Proposed hierarchy
Use a small, consistent set of semantic text styles (display/value, title, body, label, caption), with line-height and weight tuned per script rather than mechanically sharing one size. Exact point sizes and font choices require prototype review and accessibility testing.

## Open questions
Select licensed font families, numeral display preference, and supported minimum/maximum scaling behavior. Related: [RTL guidelines](rtl-guidelines.md), [color palette](color-palette.md).
