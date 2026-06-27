# Command: /design

## Usage
```
/design [component or feature]
/design Button component with primary/secondary/ghost variants
/design Onboarding flow for new users
/design 404 error page
/design data table with sorting and filtering
```

## Description
Invokes the UI/UX Designer + Design System Engineer to produce a complete design specification before any implementation begins.

## Behavior
1. Load `agents/ui-ux-designer.md`
2. Load `agents/design-system-engineer.md`
3. Load `workflows/design-change.md`
4. UI/UX Designer produces: layout, states, breakpoints, interactions, accessibility notes
5. Design System Engineer maps: existing components, gaps, token usage
6. Output: Complete design spec ready for Frontend Engineer

## Flags
```
--component     Focus on a single reusable component
--page          Focus on a full page/screen
--flow          Focus on a multi-step user flow
--audit         Audit existing UI against design system (no new design)
--tokens        Show design token mapping only
```

## Output Format
```
## Design Specification: [Name]

### Layout
[Detailed layout description with spacing values]

### States
[Each state: default, hover, focus, active, disabled, loading, error, empty]

### Breakpoints
[Mobile: ..., Tablet: ..., Desktop: ...]

### Interactions & Animation
[Timing, easing, triggers]

### Design System Mapping
[Existing components used, new components needed]

### Accessibility Requirements
[ARIA, keyboard, contrast]

### Design Tokens
[Token names to use]
```
