# RTL Guidelines

## Purpose
Make Arabic the primary product language while maintaining a complete English LTR experience.

## Rules
- Set layout direction from locale; do not mirror glyphs or hard-code left/right positioning.
- Use logical start/end alignment, padding, and navigation placement.
- Mirror directional icons (back/forward) where meaning is directional; do not mirror currency, brand marks, or non-directional icons.
- Isolate Latin identifiers, email, URLs, and mixed Arabic/English values to prevent bidi reordering.
- Keep date, time, number, and EGP formatting locale-aware and consistent; exact conventions are an **Open Question**.
- Charts should preserve chronological direction intentionally and label axes/units in the active locale.
- Validate screen readers, focus order, dialogs, validation messages, and notification previews in both directions.

## QA checklist
Test sign-in, numeric forms, property/meter labels, charts, long text, errors, and navigation in Arabic and English on small screens and with large text. Related: [typography](typography.md), [screen specifications](screen-specifications.md).
