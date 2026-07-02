# Changelog

All notable changes to the formcraft skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-05-23

### Added

#### Core Features
- **Unified Form Generation & Audit Mode**: Single intelligent interface that detects context and adapts between generating new forms and auditing existing ones
- **Depth Dial**: Three operational modes (Quick, Guided, Deep) allowing developers to choose their learning and detail level
  - **Quick**: Opinionated defaults for rapid iteration and internal tools
  - **Guided**: Default mode with clarifying questions and inline annotations for learning
  - **Deep**: Comprehensive design consultation for production-critical forms
- **CSS Strategy Auto-Detection**: Intelligent scanning for Tailwind, CSS Modules, Styled Components, and vanilla CSS patterns with semantic HTML fallback

#### Form Design Capabilities
- Expert-level form generation for multiple contexts: signup, checkout, onboarding, settings, data entry, wizards, and surveys
- Semantic HTML-first approach with proper form hierarchy (`<form>`, `<fieldset>`, `<legend>`, `<label>`, `<input>`)
- Production-ready accessibility attributes (ARIA, autocomplete, proper `for` associations)
- Modern UX patterns including:
  - Label alignment optimization based on completion speed research
  - Inline validation with progressive feedback
  - Strategic progressive disclosure for complex forms
  - Error recovery patterns with intelligent focus management

#### Audit & Review
- Comprehensive form auditing identifying UX problems ranked by impact (Critical, High, Medium, Low)
- Validation of:
  - Accessibility compliance (label associations, ARIA attributes, semantic structure)
  - UX best practices (field reduction, validation timing, error messaging)
  - Interaction patterns (progressive disclosure, submission states, error recovery)
- Actionable recommendations with explanations and tradeoffs

#### Documentation & Guidance
- Detailed annotation system explaining non-obvious design decisions inline in generated forms
- Behavioral notes providing framework-agnostic implementation guidance
- Design rationale and accessibility checklists for deep-dive audits
- Recommendation lists for form evolution and optimization

### Documentation
- Comprehensive README explaining skill purpose and target audience
- Detailed SKILL.md documentation including:
  - Unified workflow explanation
  - Depth dial modes and signal detection
  - CSS strategy auto-detection algorithm
  - Complete output structure with real-world examples
- Reference guides for core and modern form patterns

### Target Users
- Backend engineers and platform developers building user-facing forms
- Full-stack developers without deep UX/design training
- Teams shipping internal tools requiring rapid form development
- Developers working on public-facing forms requiring high usability standards

### Known Limitations
- Initial release focuses on standard form patterns; highly specialized domain-specific forms may require manual refinement
- CSS generation follows detected patterns; custom design systems may need additional customization
- Deep dives require clear user context; ambiguous requirements may need clarification

---

[1.0.0]: https://github.com/fauverism/formcraft/releases/tag/v1.0.0
