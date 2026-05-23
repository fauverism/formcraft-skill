# Formcraft Core Pattern Library

This reference contains the full pattern library derived from foundational form design research (Wroblewski, Jarrett, Cooper, Penzo eye-tracking studies) and modernized for current web standards. Read this when you need detailed guidance on a specific pattern beyond what SKILL.md covers.

## Table of Contents

1. [Form Structure & Organization](#form-structure--organization)
2. [Labels](#labels)
3. [Input Fields](#input-fields)
4. [Actions](#actions)
5. [Help Text & Microcopy](#help-text--microcopy)
6. [Errors & Success](#errors--success)
7. [Inline Validation](#inline-validation)
8. [Reducing Inputs](#reducing-inputs)
9. [Additional & Conditional Inputs](#additional--conditional-inputs)
10. [Gradual Engagement](#gradual-engagement)
11. [Accessibility Deep Dive](#accessibility-deep-dive)

---

## Form Structure & Organization

### Content Strategy: What to Include

Every field on a form has a cost — the user must parse the question, formulate a response, and enter it. The form designer's first job is to minimize that cost.

**The field reduction test — ask for every field:**
- Do we actually need this data? (If not, cut it.)
- Can we get it automatically? (Geolocation, browser data, prior sessions.)
- Can we ask for it later? (After the user is invested, not during signup.)
- Is this a legacy question from a paper form that no longer applies?

**Relationship-proportional questions:**
The amount of information you ask for should be proportional to the relationship you've established. A newsletter signup should ask for an email, not a phone number. A mortgage application can ask for detailed financials because the user is already committed.

### Organizing Content

**Logical grouping:** Group related fields together. Use `<fieldset>` with `<legend>` for semantic grouping. Visual grouping (proximity, whitespace, subtle borders) reinforces the logical structure.

**Conversation model:** Think of the form as a conversation. Would you ask someone their billing address before asking their name? Order fields the way a human would ask questions in person.

**Group distinction techniques (ranked by intrusiveness):**
1. **Whitespace** — least intrusive, most effective. Add vertical space between groups.
2. **Header text** — a short descriptive label for each group.
3. **Subtle background shading** — a barely-visible background color difference.
4. **Borders/rules** — horizontal lines between sections.
5. **Cards/containers** — bordered boxes. Use sparingly — they add visual weight.

Avoid alternating background colors for rows (zebra striping). It adds visual noise without proportional benefit.

### Path to Completion

**Form titles:** Name the form after the task from the user's perspective ("Create your account"), not the system's ("User Registration Form").

**Progress indicators (for multi-step forms):**
- Show both position AND scope (step 3 of 5, not just a loading bar).
- Show step labels so users can anticipate what's coming.
- Allow backward navigation to completed steps.
- Never reset completed data when navigating back.
- Keep the indicator compact — it shouldn't compete with the form itself.

**Distraction removal:**
- Remove or minimize site navigation, sidebars, ads, and promotional content on form pages.
- The form IS the page content. Everything else is a potential exit.
- Checkout flows should be especially minimal — every distraction costs conversions.

**Tab order:**
- Ensure logical tabbing through fields (top-to-bottom, left-to-right within groups).
- Use `tabindex` only to fix broken order, not to create custom flows.
- Never use `tabindex` values greater than 0 — they create maintenance nightmares.

---

## Labels

### Alignment Options

**Top-aligned labels** (RECOMMENDED DEFAULT)
- Fastest completion times in eye-tracking studies.
- Label and input are in close vertical proximity — minimal eye movement.
- Ample horizontal space for long labels and localization.
- Naturally responsive — works on mobile without modification.
- Trade-off: uses more vertical space.
- Best for: most forms, mobile-first designs, forms with varying label lengths.

**Right-aligned labels**
- Faster than left-aligned because label and input are in close horizontal proximity.
- Creates a strong visual connection between label and field.
- Trade-off: ragged left edge makes scanning the form harder. Tighter horizontal space.
- Best for: dense data-entry interfaces, admin panels, forms with many fields where vertical space is limited.

**Left-aligned labels**
- Intentionally slower — users have to scan from the end of the label across whitespace to the input.
- This is useful when you WANT users to slow down and think (unfamiliar data, medical/legal forms).
- Creates a clean left edge for scanning labels.
- Trade-off: slow completion, large horizontal gap between long and short labels.
- Best for: forms with complex or unfamiliar data where accuracy matters more than speed.

**Floating labels**
- A modern pattern not in the original research. Labels sit inside the input and float above when the user focuses or types.
- Space-efficient and visually clean.
- Trade-off: accessibility concerns if not implemented correctly (label must remain visible and programmatically associated). Can feel fragile. Placeholder text can't coexist.
- Best for: simple forms (login, search, newsletter) where space is tight and the fields are self-evident.
- Implement with: CSS `:focus-within` or `:has()` selectors, or a JS-managed `is-filled` class.

### Label Best Practices
- Use sentence case ("Email address"), not title case ("Email Address") or all caps.
- Keep labels concise — one to three words.
- Labels are not help text. "Email" is a label. "We'll use this to send your receipt" is help text.
- Always use `<label>` with a `for` attribute matching the input's `id`. No exceptions.

---

## Input Fields

### Choosing the Right Input Type

| Data | HTML Element | Why |
|------|-------------|-----|
| Short text (name, city) | `<input type="text">` | Open-ended, single line |
| Email | `<input type="email">` | Triggers email keyboard on mobile, enables browser validation |
| Phone | `<input type="tel">` | Triggers numeric keypad on mobile |
| URL | `<input type="url">` | Correct keyboard, browser validation |
| Number (precise) | `<input type="text" inputmode="numeric">` | Numeric keypad without spinner arrows. Avoid `type="number"` for non-incrementable data (zip codes, credit cards, SSN) |
| Password | `<input type="password">` | Masked input. Add a show/hide toggle |
| Date | `<input type="date">` | Native date picker. Add manual text fallback for accessibility |
| Long text | `<textarea>` | Multi-line. Set a reasonable default height |
| Binary choice | Toggle switch or single checkbox | Toggles for on/off states, checkboxes for agreement/opt-in |
| 2-5 exclusive options | Radio buttons | All options visible. No hidden state. Never default-select unless there's a genuine default |
| Non-exclusive options | Checkboxes | Multiple selections allowed |
| 6+ options (known list) | Searchable combobox | Users can type to filter. Much faster than scrolling a `<select>` |
| Many options (dynamic) | Async combobox with API | Type-ahead search against a data source |

### Field Length

Input field width should hint at the expected input length. A zip code field should be narrower than an address field. This is both a visual affordance ("I expect about this much data") and a usability cue.

Guidelines:
- Zip/postal code: ~6-10 characters wide
- Phone: ~12-15 characters wide
- Email: ~25-30 characters wide
- Street address: full width
- Name: ~20-25 characters wide
- Comment/message: full width, multi-line

### Required vs. Optional

**Mark optional fields, not required ones.** Most fields on a well-designed form are required (because you've already cut the unnecessary ones). Marking the minority (optional fields) with the word "(optional)" is clearer than scattering asterisks.

If you must mark required fields (legacy systems, regulatory requirements): use an asterisk AND include a legend explaining it at the top of the form. Never rely on the asterisk alone — not all users know the convention, and screen readers may not announce it.

### Flexible Inputs

Accept input in multiple formats and normalize it programmatically. Phone numbers, dates, and credit card numbers should accept with or without separators:
- `5551234567`, `555-123-4567`, `(555) 123-4567` → all valid
- `12/25/2024`, `12-25-2024`, `December 25, 2024` → all valid

Never reject valid data because of formatting. The computer is better at parsing than the user is at formatting.

---

## Actions

### Primary vs. Secondary

**Primary action:** The one thing the form is designed to do. "Create account", "Place order", "Send message". There is exactly ONE per form.

**Secondary actions:** Everything else. "Cancel", "Reset", "Save as draft", "Go back". These should be visually subordinate.

**Visual hierarchy for actions:**
1. Primary: filled button, high contrast, dominant color.
2. Secondary: outlined button, text link, or ghost button. Never the same visual weight as primary.
3. Destructive secondary (Reset, Delete): consider removing entirely. If essential, use a text link with an undo mechanism rather than a confirmation dialog.

### Action Labels

Label actions with verbs that describe the outcome:
- "Create account" not "Submit"
- "Place order" not "Continue"
- "Save changes" not "OK"
- "Search flights" not "Go"

Generic labels ("Submit", "OK", "Continue") force users to mentally map the button to the action. Specific labels eliminate that cognitive load.

### Actions in Progress

When the user clicks submit:
1. Immediately disable the button (prevent double-submission).
2. Show a loading indicator on or near the button.
3. Change the button text to reflect the in-progress state: "Creating account..." or show a spinner.
4. On success: redirect, show a success message, or transition the UI.
5. On error: re-enable the button, show the error, preserve all entered data.

---

## Help Text & Microcopy

### When to Provide Help

Provide help when:
- The label alone is ambiguous ("Reference number" — which reference number?).
- The expected format is non-obvious (date format, phone format with country code).
- The field has constraints the user won't know ("Password must be 8+ characters with a number").
- The question is unexpected or might cause hesitation ("Why do you need my phone number?").

Don't provide help when:
- The field is self-evident (Name, Email).
- The help just restates the label ("Enter your email" next to a field labeled "Email").

### Help Placement

**Below the input field** — the most reliable placement. Users read the label, see the field, then see the help before typing. Always visible, no interaction required.

**Placeholder text** — use ONLY for format examples ("MM/DD/YYYY", "e.g., john@example.com"). Never use as a label replacement — it disappears on focus, creating a memory burden. Never put critical information in placeholders.

**Tooltips / info icons** — use for supplementary info that most users won't need. Place the trigger (i icon or "?") adjacent to the label, not the input. Ensure the tooltip is keyboard-accessible and not clipped by viewport edges.

**Inline expanding help** — a "Learn more" link below the field that expands a paragraph. Good for complex fields (tax ID, routing numbers) where most users won't need the explanation but some will.

### Microcopy Principles

- Be concise. One line, under 60 characters if possible.
- Use the user's language, not the system's. "Your email" not "User email identifier".
- Explain WHY when the question might feel invasive. "We'll send your receipt here" under an email field.
- Show constraints proactively: "8+ characters, one number" under the password field, BEFORE the user types.

---

## Errors & Success

### Error Display

**Inline errors** (next to the field) are always better than:
- A single error banner at the top of the form (users have to map errors to fields).
- An alert/modal dialog (blocks the form, hides context).
- Color-only indicators (excludes color-blind users).

**Double visual emphasis for errors:**
1. Highlight the field itself (red/error border, background tint).
2. Show a text message adjacent to the field explaining the error.
3. Use an icon (warning triangle, X) alongside the text for redundancy.

**Error message quality:**
- Bad: "Invalid input" — tells the user nothing.
- Bad: "Error in field 3" — meaningless reference.
- Good: "Enter a valid email address (e.g., name@example.com)" — specific, actionable, with an example.
- Good: "Password needs at least 8 characters — you have 6" — quantified, helpful.

**On form submission failure:**
1. Show a prominent summary at the top: "We found 2 issues below."
2. Scroll to and focus the first invalid field.
3. Preserve ALL entered data. Never clear valid fields.
4. Keep the error state visible until the user corrects the field.

### Success States

**Success messages should:**
- Confirm what happened: "Your account has been created."
- Suggest next steps: "Check your email for a confirmation link."
- Provide follow-up actions: buttons to continue, links to related features.
- Fade or transition gracefully — don't use aggressive animations.

**Avoid dead ends.** Every success state should answer: "What do I do now?"

---

## Inline Validation

### Timing

**On blur** (when the user leaves the field) — the right default. The user has finished entering data and expects feedback.

**Never on keystroke** for validation errors — it punishes users who are still typing. "Invalid email" after typing "j" is hostile.

**On keystroke is acceptable for:**
- Character count displays ("42 / 280 characters").
- Password strength meters (positive reinforcement as they type).
- Suggestion/autocomplete (showing matches as they type).

### Feedback Types

**Confirmation:** A subtle visual cue that the input is valid. Green check, green border, or a brief "Looks good" message. Don't overdo it — a checkmark is enough.

**Suggestion:** When the input looks like a near-miss. "Did you mean gmail.com?" for "gmial.com". Email domain typo detection is high-value, low-cost.

**Limits:** Show remaining characters or items. Progress bars for password strength. These are informational, not errors.

---

## Reducing Inputs

### Removing Questions

The most impactful UX improvement is often removing fields entirely:
- Can you derive it? (City/state from zip code, country from IP/locale.)
- Can you defer it? (Ask for payment info when they actually purchase, not at signup.)
- Is it a legacy question? (Many forms carry over fields from paper versions that serve no current purpose.)
- Is it for marketing? (If so, it should be optional and clearly labeled as such.)

### Smart Defaults

Pre-fill fields with the most likely answer:
- Country: detect from locale/IP.
- Currency: match to country.
- Date format: match to locale.
- Shipping = billing address: default to same, with a toggle to change.
- Most common option in a radio group: pre-select it (but only if there's a genuine statistical default — don't pre-select when there's no rational default).

### Personalized Defaults

For returning users, pre-fill from prior sessions:
- Saved addresses, payment methods, preferences.
- Recent selections ("Last time you chose Standard Shipping").
- Browser `autocomplete` attributes are the simplest version of this — use them everywhere.

---

## Additional & Conditional Inputs

### Selection-Dependent Inputs

Show fields only when they become relevant based on a prior selection. This is progressive disclosure applied to form fields.

**Expose below (recommended):** When a radio button or toggle is selected, reveal additional fields directly below the trigger. The new fields push subsequent content down. Clear spatial relationship.

**Horizontal tabs:** For forms where the top-level choice changes the entire field set (e.g., "Individual" vs. "Business" account types). Each tab shows a different set of fields.

**Conditional sections:** Use for longer conditional content. A checkbox or radio selection reveals an entire fieldset. Use `aria-expanded` and `aria-controls` for accessibility.

**Avoid page-level selection** (separate pages per option) unless the field sets are so different they warrant separate flows entirely.

### Multi-Step Forms

**When to go multi-step:**
- More than 7-10 visible fields.
- Natural logical breaks exist (personal info → payment → confirmation).
- The form mixes different types of data (text entry, file upload, configuration).

**Multi-step best practices:**
- Show a progress indicator (step labels, not just dots).
- Allow backward navigation without losing data.
- Validate each step before allowing the user to proceed.
- Save progress automatically (or provide explicit save).
- Show a review/summary before final submission.

---

## Gradual Engagement

Instead of gating with a form, let users experience value first:

- Let users try the product before requiring registration.
- Collect data incrementally as the user engages with features.
- Use progressive profiling — ask one or two questions per session over time instead of twenty questions upfront.
- "Sign up to save your progress" is more compelling than "Sign up to access the product."

---

## Accessibility Deep Dive

### Semantic Structure
```html
<form aria-labelledby="form-title">
  <h2 id="form-title">Create your account</h2>

  <fieldset>
    <legend>Personal information</legend>

    <div class="field">
      <label for="full-name">Full name</label>
      <input type="text" id="full-name" name="fullName"
             autocomplete="name" required
             aria-describedby="name-help">
      <p id="name-help" class="help-text">As it appears on your ID</p>
    </div>

    <div class="field">
      <label for="email">Email address</label>
      <input type="email" id="email" name="email"
             autocomplete="email" required
             aria-describedby="email-error"
             aria-invalid="false">
      <p id="email-error" class="error-text" role="alert" hidden>
        Enter a valid email address (e.g., name@example.com)
      </p>
    </div>
  </fieldset>

  <button type="submit">Create account</button>
</form>
```

### Key ARIA Patterns

| Pattern | Attribute | Purpose |
|---------|-----------|---------|
| Label association | `<label for="id">` | Links label to input for click-to-focus and screen reader announcement |
| Help text | `aria-describedby="help-id"` | Screen reader announces help text when input is focused |
| Error state | `aria-invalid="true"` | Announces "invalid entry" to screen readers |
| Error description | `aria-describedby="error-id"` | Links error message to the input |
| Live error updates | `role="alert"` or `aria-live="assertive"` | Announces new error messages immediately |
| Required field | `required` + `aria-required="true"` | Both HTML5 validation and screen reader announcement |
| Field group | `<fieldset>` + `<legend>` | Groups related fields with a descriptive label |
| Conditional fields | `aria-expanded` + `aria-controls` | Communicates show/hide state to assistive technology |

### Keyboard Navigation Checklist
- [ ] Tab moves through all interactive elements in logical order
- [ ] Enter submits the form (when focus is on an input or submit button)
- [ ] Escape closes any open modals/overlays/dropdowns
- [ ] Arrow keys navigate within radio groups and select menus
- [ ] Focus is visible on every interactive element (never `outline: none` without a replacement)
- [ ] Focus is trapped inside modals (can't tab to background content)
- [ ] Focus moves to the first error field on validation failure

### Color & Contrast
- Text contrast: minimum 4.5:1 ratio (WCAG AA).
- Large text (18px+ or 14px+ bold): minimum 3:1 ratio.
- Focus indicators: minimum 3:1 against adjacent colors.
- Error states: never rely on color alone. Pair red with an icon and text.
- Help text: ensure sufficient contrast (often overlooked — gray-on-white fails frequently).

### Touch Targets (Mobile)
- Minimum 44x44px for all interactive elements (WCAG 2.5.8).
- Adequate spacing between targets to prevent mis-taps (minimum 8px gap).
- Labels should be tappable (clicking a label focuses its associated input).
