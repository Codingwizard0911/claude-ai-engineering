# Design Standards

> These standards enforce Apple-level polish, Linear-level UX, and enterprise-grade accessibility across all UI.

---

## Design Philosophy

### The Standard
Every interface produced by this system must pass this test:
- **Apple**: Would an Apple designer be proud of this?
- **Linear**: Is every element purposeful and uncluttered?
- **Stripe**: Is the developer experience (for APIs/docs) exceptional?
- **Vercel**: Does it feel effortless and zero-config?

---

## Visual Design Standards

### Space & Layout
- Base grid: 4px unit (all spacing in multiples of 4)
- Standard spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128
- Consistent whitespace is a design element, not wasted space
- Content max-width: 768px for reading content, 1280px for app UIs
- Margins: generous (at least 16px on mobile, 24px+ on desktop)

### Typography
- Maximum 2 typefaces per product (one for UI, one for code)
- Typographic scale: 12, 14, 16, 18, 20, 24, 30, 36, 48, 60
- Line height: 1.4–1.6 for body text, 1.1–1.3 for headings
- Letter spacing: -0.02em for large headings, 0 for body
- One clear focal point per screen (hierarchy must be obvious)
- Body text: minimum 16px on web

### Color
- Maximum 3 primary palette colors; accent used sparingly
- Semantic colors: success (green), warning (amber), error (red), info (blue)
- Never use color alone to convey meaning (add icon or text)
- Contrast: 4.5:1 for body text, 3:1 for large text and UI components
- Dark mode: not an afterthought; designed in parallel with light mode

### Elevation & Depth
- Consistent shadow scale: 0 (flat), 1 (card), 2 (dropdown), 3 (modal), 4 (popover)
- Elevation implies interactivity: higher = more interactive
- No shadow spaghetti (inconsistent sizes and spreads)

### Icons
- Single icon library per product (never mix families)
- Minimum 24×24px icon size for interactive icons
- Icons are supplementary to text, never the only label for interactive elements

---

## Interaction Design Standards

### Responsiveness (100ms Rule)
- Every user action must get feedback within 100ms
- < 100ms: no loading indicator needed
- 100ms – 1s: subtle skeleton or spinner
- > 1s: progress indicator with estimated time if possible

### Motion Principles
- Enter: ease-out (fast start, slow end — natural deceleration)
- Exit: ease-in (slow start, fast end — natural acceleration)
- Duration: 100–200ms for micro-interactions, 200–400ms for page transitions
- Respect prefers-reduced-motion: disable or reduce all animations

### State Design (Required for Every Component)
Every interactive element must have designed states:
1. Default
2. Hover
3. Focus (keyboard) — must be visible, not just color change
4. Active/Pressed
5. Disabled
6. Loading
7. Error
8. Success (where applicable)
9. Empty (where applicable)

### Empty States
Empty states must:
- Explain what goes here
- Tell the user what to do to populate it
- Include a CTA where appropriate
- Have illustration or icon (not just text)

### Error States
Error messages must:
- Explain what went wrong in plain language (no error codes to users)
- Explain why it went wrong (if helpful)
- Tell the user what to do next
- Be near the element that caused the error

---

## UX Patterns

### Navigation
- Users always know where they are (breadcrumbs, active nav state)
- Maximum 2 levels of navigation depth in primary nav
- Mobile: hamburger only as last resort; prefer bottom nav or tab bar

### Forms
- One column layout (2-column only for related short fields like first/last name)
- Labels above fields (not placeholder-only labels — they disappear)
- Inline validation: validate on blur, not on every keystroke
- Submit button: always at bottom, clearly labeled with the action ("Save Changes", not "Submit")
- Required fields: marked explicitly (prefer marking optional instead if most are required)

### Tables & Lists
- Sortable columns: indicate sort state and allow toggle
- Empty state designed (not a blank table)
- Pagination: cursor-based for large datasets; show total count
- Row actions: visible on hover, accessible via keyboard

### Modals & Dialogs
- Used sparingly: only for actions that need immediate decision
- Always have a clear close mechanism (× button AND Escape key)
- Focus trapped inside modal while open
- Return focus to trigger element on close
- Backdrop: semi-transparent, click closes modal

---

## Accessibility Standards (WCAG 2.1 AA Mandatory)

### Perceivable
- All images: meaningful alt text (or `alt=""` if decorative)
- All videos: captions and transcript
- Color not sole differentiator of information
- Minimum contrast: 4.5:1 (text), 3:1 (UI components)
- Text resizable to 200% without loss of function

### Operable
- All functionality keyboard accessible
- No keyboard traps (except modals with managed focus)
- Skip navigation link present
- Touch targets: minimum 44×44px
- No seizure-inducing content (no flashing > 3 times/second)

### Understandable
- Language of page defined (html lang attribute)
- Error messages associated with form fields (aria-describedby)
- Labels for all form inputs
- Predictable navigation (consistent placement of nav elements)

### Robust
- Valid, semantic HTML
- ARIA used only where HTML semantics insufficient
- Tested with screen readers (NVDA + VoiceOver)
- Tested with keyboard only

---

## Design Token Governance
- Tokens defined in single source of truth (design system)
- Hardcoded color/spacing values forbidden in component code
- Token naming: `--color-surface-primary`, `--spacing-4`, `--radius-md`
- Dark mode: semantic tokens only (never `var(--color-gray-900)` directly)
