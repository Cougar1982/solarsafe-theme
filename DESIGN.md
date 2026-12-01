# SolarSafe Outdoors — design contract

## Brand overview
SolarSafe Outdoors sells wire-free, solar-powered security for the outside of the home: Wi-Fi cameras, motion lights, alarms and video doorbells, plus 4G cameras for remote properties.
Buyers are homeowners who want to protect doors, driveways, gardens and gates without running cables or calling an electrician. A smaller group owns second homes, cabins or land with no Wi-Fi.
The site should feel tough, capable and trustworthy: gear that keeps working in rain, snow and dust.

## Design thesis
Field-equipment confidence: a dark, rugged spec-sheet look where signal orange marks the things that matter.

## Colors
| Name | Value | Token | Role |
| --- | --- | --- | --- |
| Night | #141613 | color_palette.background | Page background |
| Bone | #ECEAE3 | color_palette.foreground | Text, secondary button border |
| Signal orange | #F26B1D | color_palette.color1 | Primary buttons, spec band, sale badges, key accents only |
| Field charcoal | #1E211C | color_palette.color2 | Raised surfaces: tiles, drawers, inputs, alternate sections |
| Moss gray | #3A3E35 | color_palette.color3 | Borders, dividers |
Text on orange is always Night (#141613). Never put orange text on charcoal for body copy.

## Typography
| Role | Family | Notes |
| --- | --- | --- |
| Heading (H1–H4) | Chivo 900 (`chivo_n9`), fallback sans-serif | H1 88px uppercase, tight; H2 48px sentence case; H3 24px |
| Subheading | Chivo 700 (`chivo_n7`) | |
| Body | Archivo 400 (`archivo_n4`), fallback sans-serif | 16px, normal line height |
| Accent | Space Mono 400 (`space_mono_n4`), fallback monospace | H5/H6, badges, prices, spec labels; uppercase with loose tracking |
Only the H1 is uppercase. Other headings stay in sentence case.

## Spacing and composition
- Page width: normal. Sections use 64–96px vertical padding on desktop, 48px on mobile.
- Corner radius: 0 everywhere (buttons, cards, inputs, popovers, badges).
- No shadows. Depth comes from charcoal surfaces on the night background and 1px moss borders.
- Alternate night and charcoal section backgrounds; one orange band per page at most.

## Components
- Primary button: orange fill, night text, uppercase, square corners.
- Secondary button: transparent, 1px bone border, bone text, uppercase, square.
- Product card: square image, title in body font, price in Space Mono; lift on hover.
- Collection card: image with title on a charcoal label.
- Header: night background, sticky; announcement bar in charcoal.
- Footer: charcoal background, moss divider.
- Inputs: charcoal fill, moss border, square.
- Spec band: orange background, four Space Mono uppercase specs.

## Dos and don'ts
- Do lead with what the gear does: solar, wire-free, weatherproof, phone alerts.
- Do keep copy short and direct, in a confident field-manual voice.
- Do use real product and landscape photography; dark, moody, outdoors.
- Don't use orange for large text blocks or more than one band per page.
- Don't add rounded corners, gradients on buttons, or decorative shapes.
- Don't claim delivery times, warranties or return terms the store hasn't set.

## Motion philosophy
Minimal and functional: card lift on hover, no autoplaying carousels, nothing that delays seeing the product.
