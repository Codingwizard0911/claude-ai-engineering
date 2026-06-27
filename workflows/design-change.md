# Workflow: Design Change

## Trigger
- New UI component or page
- Visual redesign of existing UI
- Design system update
- New interaction pattern

---

## Workflow

### Phase 1: Design Brief (Product Architect + UI/UX Designer)
```
AGENTS: Product Architect, UI/UX Designer
TASKS:
  - Define user problem being solved
  - Define success criteria (usability, accessibility, conversion)
  - Define constraints (brand, design system, technical)
  - Reference competitive examples
OUTPUT: Design brief
```

### Phase 2: Design Exploration (UI/UX Designer)
```
AGENTS: UI/UX Designer
TASKS:
  - Explore 2–3 design directions
  - Select best direction with rationale
  - Design all required states (default, hover, focus, active, disabled, loading, error, empty)
  - Design all breakpoints (mobile, tablet, desktop)
  - Define micro-interactions and animations
OUTPUT: Full design spec
```

### Phase 3: Design System Audit (Design System Engineer)
```
AGENTS: Design System Engineer
TASKS:
  - Map design to existing design system components
  - Identify gaps (new components needed)
  - Identify design token usage
  - Flag any deviations from design system
OUTPUT: Component mapping + gap list
GATE: New components go through design system creation flow
```

### Phase 4: Accessibility Review (Design System Engineer + UI/UX Designer)
```
AGENTS: Design System Engineer
TASKS:
  - Color contrast audit
  - Touch target size audit
  - Focus indicator design
  - Screen reader behavior design
  - Keyboard navigation design
OUTPUT: Accessibility-approved spec
GATE: Must pass before implementation
```

### Phase 5: Technical Feasibility (Frontend Engineer)
```
AGENTS: Frontend Engineer
TASKS:
  - Review design for technical feasibility
  - Flag any animations or interactions with performance concern
  - Estimate implementation effort
OUTPUT: Feasibility confirmation or design revision request
```

### Phase 6: Implementation (Frontend Engineer + Design System Engineer)
```
AGENTS: Design System Engineer (new components), Frontend Engineer (feature UI)
TASKS:
  - Build new design system components
  - Implement feature UI using design system
  - Write component tests
  - Write visual regression tests
OUTPUT: Implemented UI
```

### Phase 7: Design QA (UI/UX Designer)
```
AGENTS: UI/UX Designer
TASKS:
  - Compare implementation against design spec pixel-by-pixel
  - Test all states
  - Test all breakpoints
  - Test interactions and animations
OUTPUT: Design QA sign-off or revision list
GATE: UI/UX Designer must approve
```

### Phase 8: Accessibility Testing (QA Engineer)
```
AGENTS: QA Engineer
TASKS:
  - Keyboard navigation test
  - Screen reader test (NVDA + VoiceOver)
  - Contrast test
  - Focus indicator test
OUTPUT: Accessibility test pass/fail
```

### Phase 9: Review Gate (Reviewer)
```
GATE: Reviewer approves code + design + accessibility
```

---

## Design Quality Bar

Before any design ships, UI/UX Designer affirms:
- [ ] Intentional in every detail (nothing is accidental)
- [ ] Primary action is obvious within 3 seconds
- [ ] Works at all breakpoints
- [ ] All states designed (not just happy path)
- [ ] Passes accessibility standards
- [ ] Would pass Apple/Linear/Stripe design review
