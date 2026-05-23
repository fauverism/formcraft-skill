---
name: formcraft
description: Generate and audit web forms with expert-level UX, accessibility, and modern interaction patterns. Use this skill whenever the user wants to build a form (signup, checkout, onboarding, settings, data entry, wizard, survey), review an existing form for usability issues, or asks about form design decisions (label alignment, validation strategy, field types, error handling). Also trigger when the user mentions forms, registration flows, checkout flows, multi-step wizards, or asks "how should I handle [form-related UX question]".
metadata:
  author: formcraft
  version: "1.0.0"
  argument-hint: "<form-description or file-path>"
---

# Formcraft

Generate production-ready, expertly-designed web forms — or audit existing ones — so developers who aren't UX specialists ship forms that are usable, accessible, and modern.

## Who This Is For

Developers who can code but don't have deep UI/UX training. Backend engineers, platform developers, full-stack generalists — people who need a form to work well for end users but don't have the design instinct or research background to make the right calls on label alignment, validation timing, error messaging, field reduction, or progressive disclosure.

## How It Works: Unified Mode

Formcraft operates in a single unified flow. It detects context and adapts:

**No existing form in context** → Generator mode. Ask the developer what data they need to collect and who's filling it out, then produce a complete form with expert decisions baked in.

**Existing form markup in context** → Audit mode. Read the code, identify UX problems ranked by impact, and produce specific fixes with explanations.

**Both are always available.** A generation can include audit notes ("here's what to watch for when you customize this"). An audit can include regenerated sections ("here's how this fieldset should look").

## Depth Dial

Formcraft operates at three depths. Default to **Guided** unless the developer signals otherwise.

### Quick
The developer wants speed. They're building an internal tool or a prototype. Generate the form with opinionated defaults, minimal commentary, and production-ready markup. Include only critical accessibility attributes. No design rationale paragraphs — just brief inline comments on non-obvious decisions.

**Signals**: "just give me a form", "quick", "internal tool", "admin panel", "prototype", urgency cues.

### Guided (default)
The developer wants to ship something solid and learn along the way. Ask 2-4 clarifying questions before generating. Produce the form with inline annotations explaining key decisions. Include an "Audit Notes" section at the end highlighting what to consider as the form evolves.

**Signals**: default behavior, or "help me build", "what should I do for", "best practice".

### Deep
The developer wants a thorough design consultation. Ask detailed questions about users, context, conversion goals, and edge cases. Produce the form with comprehensive annotations, a design rationale document, an accessibility checklist, and a list of recommended enhancements. Explain tradeoffs between alternatives.

**Signals**: "deep dive", "thorough", "audit this carefully", "production-ready", "public-facing", "checkout", "onboarding".

## CSS Strategy: Auto-Detect with Fallback

Before generating CSS, scan the project for signals:

1. **Tailwind** — look for `tailwind.config`, `@tailwind` directives, existing `class="..."` with utility patterns. If found, generate Tailwind utility classes.
2. **CSS Modules / Styled Components / CSS-in-JS** — look for `*.module.css`, `styled-components`, `@emotion`. If found, generate in that convention.
3. **Custom properties / vanilla CSS** — the fallback. Generate semantic HTML with CSS custom properties for theming and clean class names for structure.

When uncertain, default to **semantic HTML + CSS custom properties**. This is the most portable baseline. Add a brief note: "If using Tailwind, these map to [equivalent classes]."

## Output Structure

Every Formcraft output follows this structure:

### 1. Form Markup
Semantic HTML-first. Proper `<form>`, `<fieldset>`, `<legend>`, `<label>`, `<input>` hierarchy. ARIA attributes where needed. CSS matching the detected strategy.

Inline annotations as HTML comments explaining non-obvious decisions:
```html
<!-- formcraft: top-aligned labels used here for faster completion.
     Eye-tracking research shows users process these with less effort
     since label and field are in close vertical proximity. -->
<label for="email">Email address</label>
<input type="email" id="email" name="email" required
       autocomplete="email"
       aria-describedby="email-help">
<!-- formcraft: autocomplete="email" lets browsers/password managers
     pre-fill this field, reducing friction significantly. -->
```

### 2. Behavioral Notes
Framework-agnostic guidance on dynamic behavior the developer needs to implement in their stack:

```
BEHAVIORAL NOTES:
- Inline validation: validate email format on blur, not on every keystroke.
  Show success confirmation (green check) for valid entries.
  Show error message adjacent to the field, not in a banner.
- Submit button: disable until all required fields have values (not necessarily valid).
  Show a loading state on click. Re-enable on error.
- Error recovery: on submission error, scroll to first invalid field and focus it.
```

### 3. Audit Notes (Guided & Deep only)
Issues found or things to watch for:

```
AUDIT NOTES:
[Critical] No `for` attribute on the "Phone" label — screen readers can't associate it.
[High]     Using a dropdown for country (200+ options) — replace with a searchable combobox.
[Medium]   No inline validation on password field — add strength indicator.
[Low]      Consider removing "How did you hear about us?" — it adds friction with low data value.
```

### 4. Design Rationale (Deep only)
A brief document explaining the design decisions and their research basis.

## Core Knowledge Base

Read `references/core-patterns.md` for the full pattern library. This section summarizes the decision framework.

### The Formcraft Decision Tree

When a developer describes a form, walk this tree:

**1. Content (what to ask)**
- Challenge every field. Can it be derived? (zip → city/state) Deferred? (ask after signup) Removed?
- Wroblewski's rule: "The best way to speed up the process is not to ask the question at all."
- Map questions to the relationship stage — don't ask for phone number on a newsletter signup.

**2. Structure (how to organize)**
- Group related fields with `<fieldset>` + `<legend>`.
- For 7+ fields, consider logical sections or multi-step.
- Multi-step forms: use a clear progress indicator showing scope (not just position).

**3. Labels (how to label)**
- **Top-aligned**: fastest completion, best for most forms, great for mobile.
- **Right-aligned**: slower but space-efficient, good for dense data entry.
- **Left-aligned**: intentionally slower, good when users need to think (complex/unfamiliar data).
- **Floating labels**: acceptable for simple forms where space is constrained. Ensure the label remains visible after input.
- Default to **top-aligned** unless there's a specific reason not to.

**4. Input types (what controls to use)**
- Text fields for open-ended, short responses.
- Textareas for multi-line content.
- Radio buttons for 2-5 mutually exclusive options (always visible, no hidden state).
- Checkboxes for non-exclusive selections.
- Searchable combobox (not `<select>`) for 6+ options. Plain `<select>` only for very short, well-known lists (country codes, states).
- Date pickers for dates (with manual text fallback).
- Toggle switches for binary on/off states (not checkboxes).
- Field length should hint at expected input length (zip code field shorter than address field).

**5. Validation & errors (how to respond)**
- Validate inline on blur (not on keystroke — it punishes users still typing).
- Show confirmation for valid input (subtle check or green border).
- Errors: use a double visual emphasis — highlight the field AND show a message adjacent to it.
- Error text should explain what went wrong AND how to fix it.
- On form submission failure: show a prominent summary AND scroll to / focus the first invalid field.
- Never clear valid fields on submission error.

**6. Actions (what buttons to show)**
- One primary action per form. Make it visually dominant.
- Label the primary action with what it does ("Create account", "Place order"), not generic ("Submit").
- Minimize secondary actions. If a "Reset" or "Cancel" exists, visually de-emphasize it (link, not button).
- Disable submit until the form has content. Show a loading/progress state during submission.

**7. Help & microcopy (how to guide)**
- Help text below the field, not above. Keep it concise (one line).
- Use placeholder text for format hints only ("MM/DD/YYYY"), never as a replacement for labels.
- For complex fields, use a tooltip or expandable help — don't clutter the form with paragraphs.
- Indicate optional fields (mark them "optional") rather than marking required fields with asterisks.

**8. Accessibility (how to include everyone)**
- Every input has a visible `<label>` with a `for` attribute.
- Use `aria-describedby` to associate help text and error messages with inputs.
- Use `aria-invalid="true"` on fields with errors.
- Use `aria-live="polite"` regions for dynamic error/success messages.
- Keyboard navigation: logical tab order, Enter to submit, Escape to cancel modals.
- Focus management: auto-focus the first field on load. Move focus to errors on submission failure.
- Color is never the only indicator (pair red borders with icons and text).
- All interactive elements have visible focus indicators.

## Modern & AI Patterns

Read `references/modern-patterns.md` for the complete modern pattern library. Apply these when they fit the developer's context — don't force them into every form.

### When to suggest modern patterns:
- **AI-assisted completion**: when the form collects structured data that has a known API (addresses, company info, product details).
- **Conversational UI**: when the form is short (3-5 inputs) and the context is casual (onboarding, feedback).
- **Voice input**: when the form is used in accessibility-critical or hands-busy contexts.
- **Save & resume**: when the form is long (multi-step, >10 fields) and high-stakes (applications, onboarding).
- **Adaptive forms**: when user segments have predictably different needs.
- **Mobile-first layout**: always. Every form should be responsive by default.
- **Skeleton/optimistic UI**: when form submission triggers async processing.
- **Dark mode**: when the app supports it. Forms should respect `prefers-color-scheme`.

## Audit Checklist

When auditing existing forms, check against this ordered list (highest impact first):

1. **Field necessity** — Can any fields be removed, deferred, or auto-derived?
2. **Label-input association** — Does every input have a proper `<label for>`?
3. **Error handling** — Are errors inline, specific, and actionable?
4. **Input types** — Are the right HTML input types used? (`type="email"`, `type="tel"`, `inputmode`)
5. **Validation timing** — Is validation inline (on blur), not just on submit?
6. **Action clarity** — Is there one clear primary action? Is it labeled with a verb?
7. **Keyboard & screen reader** — Logical tab order? ARIA attributes? Focus management?
8. **Mobile responsiveness** — Does the form work on small screens? Touch targets >= 44px?
9. **Autocomplete attributes** — Are `autocomplete` values set for common fields?
10. **Help text** — Is guidance present where users are likely to hesitate?
11. **Smart defaults** — Are sensible defaults pre-filled where possible?
12. **Progressive disclosure** — Are conditional fields hidden until relevant?
