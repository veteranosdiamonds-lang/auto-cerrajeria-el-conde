# Auto Cerrajería El Conde — Design System

## Product truth
A local locksmith in Los Palos Grandes, Caracas. The site must communicate trust, craft, rapid help, and a real neighborhood business. Preserve the original logo artwork and every existing visible text string.

## Visual direction
A restrained, tactile identity inspired by machined brass, blackened steel, and the precision of a key cut. It should feel like a carefully art-directed local specialist, not a generic SaaS landing page.

## Tokens
- Warm carbon: #0b0b0a — primary canvas.
- Dark steel: #13120f — secondary surface.
- Antique gold: #c9a45e — accent.
- Pale gold: #ead39c — highlight and primary action.
- Warm ivory: #f4f0e7 — primary text.
- Warm gray: #b0aa9e — secondary text.
- Hairline: rgba(236,220,185,.18) — separators only when they clarify structure.

## Typography
- Barlow Condensed: display headings and short service titles; strong, signage-like hierarchy.
- IBM Plex Sans: body copy, navigation, utility labels, and controls.
- The original logo is an image asset. Never recreate its lettering with a font or alter its proportions.

## Layout
- Hero: full-width, near-viewport-height opening. Keep the original logo front-facing, centered on both axes, and free of surrounding cards or frames.
- Services: open editorial entries with fine separators; no nested cards or icon tiles.
- Experience: three clean metric columns separated by hairlines, not a card container.
- Gallery: immersive photographic panels with minimal chrome.
- Contact/location: two clear editorial columns, not glass panels.
- Mobile: one-column flow, logo constrained to viewport width, no horizontal overflow, touch targets at least 44px high.

## Motion
- Keep motion restrained and purposeful. The logo may float vertically by a few pixels but must never rotate or appear skewed.
- Use transforms and opacity for ambient motion; respect prefers-reduced-motion.
- Contact information and primary actions must be immediately available and never depend on animation.

## Icons
Use one consistent 1.7–1.8px stroke family. Keep icons unboxed; gold is an accent, not a decorative tile fill.

## Quality bar
- Keep all factual copy and contact details unchanged.
- Preserve the administration panel and code access.
- Maintain visible keyboard focus, semantic headings, useful alt text, responsive layouts, and reduced-motion support.
- Avoid purple/blue gradients, generic card stacks, glassmorphism, pill-shaped-everything, excessive glow, and generic typography.
