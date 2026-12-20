# Auto Cerrajería El Conde — Design System

## Product truth
A local locksmith in Los Palos Grandes, Caracas. The site must communicate trust, craft, rapid help, and a real neighborhood business. Preserve the business's original logo artwork and all existing service/contact copy.

## Visual direction: Taller de metal fino
A restrained, tactile identity inspired by locksmith tools, machined brass, blackened steel, and the precision of a key cut. It should feel like a carefully made local specialist, not a generic SaaS landing page.

## Tokens
- Carbon: #090908 — primary canvas.
- Blackened steel: #151512 — secondary canvas.
- Antique brass: #B88D45 — primary metal.
- Warm gold: #E5C47D — highlight.
- Ivory: #F2EBDD — primary text.
- Ash: #A9A49A — secondary text.
- Hairline: rgba(229,196,125,.18) — separators only when they clarify structure.

## Typography
- Manrope: display and navigation; confident, compact, precise.
- DM Sans: paragraphs, forms, utility labels; highly readable.
- Avoid all-caps micro-labels as decoration. Reserve uppercase for the business wordmark and short factual labels.

## Layout
- Hero: full-bleed, near-viewport-height opening. Original logo image is the only visible brand lockup. Center it on both axes. No card, border, pill, or container chrome around the logo.
- Content: generous vertical rhythm, asymmetrical editorial layouts where useful, no nested cards.
- Mobile: one-column flow, logo width constrained to viewport, no horizontal overflow, controls at least 44px high.
- Navigation: simple and functional; business identity stays recognizable.

## Motion
- One orchestrated logo reveal on load, then a very slow, low-amplitude float/tilt.
- A soft, blurred locksmith-key visual may drift behind the identity; it must never compete with the logo.
- Use CSS transforms and opacity only for ambient motion. Respect prefers-reduced-motion. No continuous high-cost WebGL or scroll hijacking.
- Buttons respond quickly and quietly; no magnetic motion on touch devices.

## Icons
Use consistent 1.75px-stroke Lucide-style SVGs, warm gold only for active/important actions. Never use emoji as interface icons.

## Quality bar
- Keep all factual copy and existing contact details unchanged.
- Preserve the administration panel and code access.
- Keyboard-visible focus, semantic headings, useful alt text, responsive layout, reduced-motion support.
- No purple gradients, generic card stacks, decorative borders around the hero logo, or animations that delay access to contact information.
