# Formcraft Modern & AI Pattern Library

Patterns that extend foundational form design for the current web landscape. These should be suggested when they fit the developer's context — not forced into every form.

## Table of Contents

1. [Mobile-First & Responsive Layout](#mobile-first--responsive-layout)
2. [AI-Assisted Form Completion](#ai-assisted-form-completion)
3. [Conversational & Chat-Based Data Collection](#conversational--chat-based-data-collection)
4. [Voice Input](#voice-input)
5. [Natural Language Input Parsing](#natural-language-input-parsing)
6. [AI-Generated Inline Suggestions](#ai-generated-inline-suggestions)
7. [Adaptive & Self-Restructuring Forms](#adaptive--self-restructuring-forms)
8. [Confidence Indicators on AI-Filled Fields](#confidence-indicators-on-ai-filled-fields)
9. [Multi-Step Forms with Save & Resume](#multi-step-forms-with-save--resume)
10. [Skeleton States & Optimistic UI](#skeleton-states--optimistic-ui)
11. [Dark Mode & Theming](#dark-mode--theming)
12. [Real-Time Collaborative Forms](#real-time-collaborative-forms)

---

## Mobile-First & Responsive Layout

Mobile is the default context for form design today. Design for small screens first, then enhance for larger ones.

### Layout Principles

- **Single column always on mobile.** Multi-column layouts on mobile create zigzag reading patterns and mis-taps.
- **Full-width inputs on mobile.** Narrow inputs are hard to tap and create wasted space.
- **Stack labels above inputs on mobile** (top-aligned). Even if the desktop layout uses side-aligned labels.
- **Generous vertical spacing.** Touch targets need breathing room. `gap: 1.5rem` between field groups minimum.

### Mobile-Specific Input Optimizations

```html
<!-- Trigger the right mobile keyboard -->
<input type="email" inputmode="email">          <!-- @ key visible -->
<input type="tel" inputmode="tel">              <!-- phone keypad -->
<input type="text" inputmode="numeric">         <!-- number pad, no spinners -->
<input type="text" inputmode="decimal">         <!-- number pad with decimal -->
<input type="url" inputmode="url">              <!-- .com key visible -->
<input type="search" inputmode="search">        <!-- search/go button -->
```

### Responsive Breakpoint Strategy

```css
/* Mobile-first: single column, full-width fields */
.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

/* Tablet+: two columns for short related fields */
@media (min-width: 640px) {
  .form-grid--two-col {
    grid-template-columns: 1fr 1fr;
  }

  /* Full-width fields that shouldn't split */
  .form-grid .field--full {
    grid-column: 1 / -1;
  }
}

/* Desktop: optional side-aligned labels */
@media (min-width: 1024px) {
  .field--inline {
    display: grid;
    grid-template-columns: 200px 1fr;
    align-items: baseline;
    gap: 1rem;
  }
}
```

### Avoiding the Mobile Keyboard Problem

Forms that require frequent switching between keyboard types (text → number → text) create friction on mobile. Group fields by keyboard type when possible:
- All text fields together, then all numeric fields.
- Or use `inputmode` to provide the right keyboard without changing field order.

---

## AI-Assisted Form Completion

Use AI or APIs to pre-fill, predict, or complete form fields, reducing manual entry.

### Address Autocomplete

The highest-value AI assist for forms. Type a few characters and get full address suggestions from a geocoding API.

```html
<div class="field field--ai-assist">
  <label for="address">Street address</label>
  <input type="text" id="address" name="address"
         autocomplete="street-address"
         role="combobox"
         aria-expanded="false"
         aria-controls="address-suggestions"
         aria-autocomplete="list">
  <ul id="address-suggestions" role="listbox" hidden>
    <!-- Populated dynamically by geocoding API -->
  </ul>
  <p class="help-text">Start typing and select from suggestions</p>
</div>
```

**Implementation notes:**
- Use Google Places API, Mapbox, or Radar for suggestions.
- Show suggestions after 3+ characters to avoid noise.
- Debounce API calls (250-300ms).
- When a suggestion is selected, auto-fill city, state, zip, and country fields.
- Always allow manual override — the user knows their address better than the API.

### Smart Field Derivation

When one field implies another, auto-fill the derived field and let the user correct if wrong:
- **Zip/postal code → city + state/province** (via postal API).
- **Email domain → company name** (for B2B forms).
- **Phone country code → country** (and vice versa).
- **URL → site title, favicon** (for link/bookmark forms).

```
BEHAVIORAL NOTE:
When auto-filling derived fields, visually indicate they were auto-filled
(subtle background tint or a small "auto-filled" chip). The user should
know which fields were populated by the system vs. their own input.
Let them edit freely — auto-filled is a suggestion, not a lock.
```

### Browser Autocomplete Integration

The simplest AI assist that requires zero backend. Use the `autocomplete` attribute on every applicable field:

```html
<input autocomplete="given-name">      <!-- First name -->
<input autocomplete="family-name">     <!-- Last name -->
<input autocomplete="email">           <!-- Email -->
<input autocomplete="tel">             <!-- Phone -->
<input autocomplete="street-address">  <!-- Address line -->
<input autocomplete="address-level2">  <!-- City -->
<input autocomplete="address-level1">  <!-- State/Province -->
<input autocomplete="postal-code">     <!-- Zip/Postal -->
<input autocomplete="country">         <!-- Country -->
<input autocomplete="cc-name">         <!-- Card name -->
<input autocomplete="cc-number">       <!-- Card number -->
<input autocomplete="new-password">    <!-- New password (triggers pw generator) -->
<input autocomplete="current-password"> <!-- Existing password -->
```

This single attribute enables browser autofill, password manager integration, and 1Password/Bitwarden support. It's the highest-ROI accessibility and UX improvement available.

---

## Conversational & Chat-Based Data Collection

Replace traditional form layouts with a chat-like interface for short, casual data collection.

### When to Use

- Short forms (3-5 inputs): feedback, RSVP, quick surveys.
- Casual contexts: onboarding, product setup wizards.
- When the data collection is inherently sequential (each answer depends on the prior one).

### When NOT to Use

- Long forms (10+ fields): the one-at-a-time pace becomes tedious.
- Data comparison: users can't see all their answers at once.
- Editing: going back to change an answer is awkward in chat UI.
- Complex forms: conditional logic is hard to communicate in a linear flow.

### Design Principles

- Show one question at a time with a clear input mechanism.
- Show prior answers in a scrollable thread (so the user can review).
- Allow editing prior answers by clicking on them.
- Use quick-reply chips for common/expected answers (radio-button equivalent).
- Always provide a text input for open-ended responses.
- Show a summary/confirmation at the end before submission.
- Provide a way to switch to a traditional form view for users who prefer it.

### Accessibility Considerations

Conversational UIs can be inaccessible if implemented poorly:
- Each question-answer pair must be in a live region so screen readers announce new content.
- Quick-reply chips must be keyboard-navigable.
- The conversation history must be scrollable and readable by assistive technology.
- Focus must move to the new question's input after each answer.

---

## Voice Input

Enable voice-to-text input for accessibility, hands-busy contexts, or long-form text entry.

### When to Suggest

- Forms used in physical environments (warehouses, kitchens, healthcare).
- Accessibility contexts (motor impairments, RSI).
- Long-form text fields (comments, descriptions, notes).

### Implementation Pattern

```html
<div class="field field--voice">
  <label for="notes">Notes</label>
  <div class="input-wrapper">
    <textarea id="notes" name="notes"></textarea>
    <button type="button" class="voice-toggle"
            aria-label="Dictate into notes field"
            aria-pressed="false">
      <!-- Microphone icon -->
    </button>
  </div>
  <p class="help-text">Type or click the microphone to dictate</p>
</div>
```

**Behavioral notes:**
- Use the Web Speech API (`SpeechRecognition`) where supported.
- Show a clear recording indicator (pulsing icon, "Listening..." text).
- Display real-time transcription so the user can see what's being captured.
- Allow easy editing of transcribed text.
- Provide a fallback for unsupported browsers (the microphone button simply doesn't appear).
- Never make voice the only input method.

---

## Natural Language Input Parsing

Accept free-text input and parse it into structured data, instead of forcing the user to fill discrete fields.

### When to Use

- Date/time entry: "next Tuesday at 3pm" → parsed into a datetime.
- Quantity + unit: "5 pounds" or "2.5 kg" → parsed into value + unit fields.
- Address: "123 Main St, Springfield, IL 62701" → parsed into street, city, state, zip.
- Search/filter: "red shoes under $50 size 10" → parsed into structured filters.

### Design Pattern

```html
<div class="field field--nlp">
  <label for="event-date">When is the event?</label>
  <input type="text" id="event-date" name="eventDateRaw"
         placeholder='e.g., "next Friday at 2pm" or "June 15, 2025"'
         aria-describedby="date-parsed">
  <output id="date-parsed" class="parsed-result" aria-live="polite">
    <!-- Dynamically populated: "Understood as: Friday, May 30, 2025 at 2:00 PM" -->
  </output>
</div>
```

**Principles:**
- Show the parsed result in real time so the user can confirm.
- Always allow manual correction (provide a fallback to discrete fields or a date picker).
- Use an `<output>` element with `aria-live` so screen readers announce the parsed result.
- Handle ambiguity gracefully: "Tuesday" could be this Tuesday or next — ask or show which was assumed.
- Libraries: chrono.js (dates), natural (NLP), compromise (general parsing).

---

## AI-Generated Inline Suggestions

Show AI-powered suggestions as the user fills in fields — similar to code completion but for form data.

### When to Use

- **Product descriptions**: suggest copy based on product title/category.
- **Subject lines**: suggest email subject lines based on body content.
- **Tags/categories**: suggest relevant tags based on entered content.
- **Bio/summary fields**: suggest a summary based on other profile data.

### Design Pattern

```html
<div class="field field--suggestion">
  <label for="description">Product description</label>
  <textarea id="description" name="description"
            aria-describedby="suggestion-desc"></textarea>
  <div id="suggestion-desc" class="suggestion-chip" hidden>
    <span class="suggestion-label">Suggested:</span>
    <span class="suggestion-text"><!-- AI-generated text --></span>
    <button type="button" class="suggestion-accept" aria-label="Accept suggestion">
      Use this
    </button>
    <button type="button" class="suggestion-dismiss" aria-label="Dismiss suggestion">
      Dismiss
    </button>
  </div>
</div>
```

**Principles:**
- Suggestions are always optional — never auto-insert into the field.
- Show suggestions after the user has entered enough context (not on empty fields).
- Clearly distinguish AI-generated content from user-entered content.
- "Accept" inserts the suggestion. "Dismiss" hides it. The user should never feel pressured.
- Rate-limit AI calls — debounce generously (500ms+).
- Show a brief loading indicator while generating ("Thinking...").

---

## Adaptive & Self-Restructuring Forms

Forms that change their structure, fields, or presentation based on who's using them or what they've entered.

### When to Use

- **User segments**: power users vs. beginners (show advanced options for power users).
- **Progressive complexity**: start simple, add fields as the user demonstrates they need them.
- **Role-based forms**: different fields for different user roles (admin vs. member).
- **Behavioral adaptation**: if a user consistently skips optional fields, stop showing them.

### Design Principles

Adaptive interfaces are powerful but dangerous. Wroblewski warned about this: when they work well, they improve experience slightly. When they fail, they cause significant confusion ("where did that option go?").

**Safe adaptation patterns:**
- **Progressive disclosure**: show more fields when the user explicitly asks ("+Advanced options"). The user controls the complexity.
- **Role-based field sets**: the entire form changes based on a top-level selection. The user chooses their path.
- **Remembered preferences**: pre-fill based on the user's last session. The user can see and change the defaults.

**Risky adaptation patterns (use with caution):**
- **Auto-hiding fields**: removing fields the user hasn't used recently. This violates user expectations.
- **Reordering fields**: changing the order based on predicted importance. This breaks muscle memory.
- **Auto-selecting options**: choosing a default based on predicted preference. This can be presumptuous.

**If you adapt, always:**
- Make the adaptation visible (don't silently hide things).
- Provide a way to access hidden/simplified options.
- Never remove required fields based on adaptation.
- Test with users who have varying familiarity levels.

---

## Confidence Indicators on AI-Filled Fields

When AI fills or suggests field values, communicate the confidence level so users know where to focus their review.

### Design Pattern

```html
<div class="field field--ai-filled" data-confidence="high">
  <label for="city">City</label>
  <div class="input-wrapper">
    <input type="text" id="city" name="city" value="Springfield"
           aria-describedby="city-confidence">
    <span class="confidence-badge confidence--high"
          aria-hidden="true" title="High confidence">
      <!-- Checkmark icon -->
    </span>
  </div>
  <p id="city-confidence" class="sr-only">
    Auto-filled with high confidence. Review and edit if needed.
  </p>
</div>
```

### Confidence Levels

| Level | Visual | Behavior |
|-------|--------|----------|
| **High** (>90%) | Subtle check icon, normal border | Field is pre-filled, no special attention needed |
| **Medium** (60-90%) | Yellow/amber border, "Review" chip | Field is pre-filled but highlighted for review |
| **Low** (<60%) | Dashed border, "Verify" chip, field may be empty with suggestion below | User should confirm or enter manually |

**Principles:**
- High-confidence fields should feel like normal pre-filled fields — don't add visual noise.
- Medium-confidence fields should draw the eye without alarming.
- Low-confidence fields should essentially be empty with a suggestion offered alongside.
- Never prevent the user from editing any AI-filled field.
- Screen readers should announce the confidence context when the field is focused.
- Show a global indicator: "3 fields were auto-filled. Review highlighted fields."

---

## Multi-Step Forms with Save & Resume

For long, high-stakes forms (applications, onboarding, complex configuration).

### Save Strategies

**Auto-save (recommended):**
- Save on blur (when the user leaves a field) and on step transition.
- Show a subtle "Saved" indicator (timestamp or checkmark).
- Use `localStorage` for client-side drafts, server-side for persistent drafts.
- Handle conflicts: if the user opens the form in two tabs, show a warning.

**Manual save:**
- Provide an explicit "Save draft" button as a secondary action.
- Use when auto-save would create incomplete/invalid records in the database.

### Resume Flow

```
BEHAVIORAL NOTE:
When a user returns to a partially completed form:
1. Show a brief summary: "You have a saved draft from [date]. Pick up where you left off?"
2. Offer: [Continue draft] [Start over]
3. If continuing, navigate to the first incomplete step.
4. Show completed steps as filled/green in the progress indicator.
5. Allow editing of completed steps by clicking back.
```

### Progress Persistence

```html
<!-- Progress indicator showing saved state -->
<nav aria-label="Form progress">
  <ol class="stepper">
    <li class="step step--complete" aria-current="false">
      <a href="#step-1">Personal info</a>
      <span class="step-status">Complete</span>
    </li>
    <li class="step step--current" aria-current="step">
      <span>Employment</span>
      <span class="step-status">In progress</span>
    </li>
    <li class="step step--upcoming" aria-disabled="true">
      <span>Review & submit</span>
    </li>
  </ol>
</nav>
```

---

## Skeleton States & Optimistic UI

### Skeleton Loading

When a form depends on async data (user profile, API-fetched defaults), show a skeleton:

```html
<!-- Skeleton state while loading -->
<div class="field field--loading" aria-busy="true">
  <div class="skeleton skeleton--label" aria-hidden="true"></div>
  <div class="skeleton skeleton--input" aria-hidden="true"></div>
</div>
```

```css
.skeleton {
  background: linear-gradient(90deg, var(--skeleton-base) 25%, var(--skeleton-shine) 50%, var(--skeleton-base) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

.skeleton--label { height: 1rem; width: 30%; margin-bottom: 0.5rem; }
.skeleton--input { height: 2.5rem; width: 100%; }

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

**Principles:**
- Use `aria-busy="true"` on the loading container.
- Replace skeletons with real content as it loads (don't wait for all data).
- Match skeleton shapes to the actual content layout (prevents layout shift).

### Optimistic Submission

For forms where the server response is predictable:
1. Immediately show a success state after the user clicks submit.
2. Send the data to the server in the background.
3. If the server confirms, keep the success state.
4. If the server rejects, roll back to the form with errors and an apology: "Something went wrong. Your data is still here."

Use optimistic UI only when:
- The server success rate is very high (>99%).
- Failure is recoverable (data isn't lost).
- The perceived speed boost matters (real-time apps, mobile).

---

## Dark Mode & Theming

### Respecting System Preference

```css
/* Light mode defaults */
:root {
  --form-bg: #ffffff;
  --form-text: #1a1a1a;
  --form-border: #d1d5db;
  --form-focus: #2563eb;
  --form-error: #dc2626;
  --form-success: #16a34a;
  --form-help: #6b7280;
  --form-disabled-bg: #f3f4f6;
  --input-bg: #ffffff;
  --input-border: #d1d5db;
}

/* Dark mode overrides */
@media (prefers-color-scheme: dark) {
  :root {
    --form-bg: #1a1a1a;
    --form-text: #f3f4f6;
    --form-border: #374151;
    --form-focus: #60a5fa;
    --form-error: #f87171;
    --form-success: #4ade80;
    --form-help: #9ca3af;
    --form-disabled-bg: #1f2937;
    --input-bg: #111827;
    --input-border: #374151;
  }
}
```

### Dark Mode Form Pitfalls

- **Borders over backgrounds**: in dark mode, subtle background differences disappear. Use borders to define input fields.
- **Error colors**: pure red (#ff0000) is harsh on dark backgrounds. Use softer tones (#f87171).
- **Contrast**: re-check all contrast ratios — colors that pass in light mode may fail in dark mode.
- **Focus indicators**: the default browser blue focus ring may not be visible on dark backgrounds. Customize with `--form-focus`.
- **Placeholder text**: already hard to read in light mode, often invisible in dark mode. Increase contrast or avoid relying on placeholders.
- **Autofill styling**: browsers apply a yellow/blue background on autofilled fields that clashes with dark mode. Override with `-webkit-autofill` styles.

---

## Real-Time Collaborative Forms

Forms where multiple users edit simultaneously (team settings, shared documents, collaborative planning).

### When to Suggest

- Team configuration pages (shared workspace settings).
- Collaborative applications (project planning, content creation).
- Forms where input from multiple stakeholders is required.

### Design Principles

- **Presence indicators**: show who's currently viewing/editing the form (avatar pills).
- **Field-level locking**: when one user is actively editing a field, show a lock icon to others with the editor's name.
- **Real-time sync**: changes appear immediately for all users (WebSocket or similar).
- **Conflict resolution**: if two users edit the same field, the last writer wins — but show a notification: "[Name] also edited this field."
- **Activity log**: optionally show a sidebar with recent changes.

### Accessibility Considerations

- Live region announcements for other users' changes should be throttled (don't announce every keystroke).
- Presence indicators need text alternatives (not just colored dots).
- Field locks must be communicated via `aria-readonly` or `aria-disabled` with an explanation.
