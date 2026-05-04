---
name: Academic Excellence System
colors:
  surface: '#faf8ff'
  surface-dim: '#d9d9e5'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3fe'
  surface-container: '#ededf9'
  surface-container-high: '#e7e7f3'
  surface-container-highest: '#e1e2ed'
  on-surface: '#191b23'
  on-surface-variant: '#434655'
  inverse-surface: '#2e3039'
  inverse-on-surface: '#f0f0fb'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#faf8ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ed'
typography:
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-question:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: '1.6'
  body-standard:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Public Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
  label-small:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1120px
  gutter: 24px
---

## Brand & Style

This design system is built to evoke a sense of academic rigor, clarity, and professional reliability. The brand personality is grounded and authoritative, yet accessible, catering to students and professionals who value structured learning environments. 

The aesthetic follows a **Modern Corporate** style with a strong emphasis on **Minimalism**. It utilizes expansive white space to reduce cognitive load during assessment. The visual language relies on a disciplined card-based architecture that separates content into digestible modules, ensuring that the interface remains secondary to the educational content it serves.

## Colors

The palette is anchored by a Deep Blue primary color to instill trust and intelligence. Emerald Green is reserved for success states and progress indicators, while Amber provides a high-visibility accent for warnings or timed elements.

The background uses a cool-toned off-white to prevent eye strain during long sessions. Primary text utilizes a near-black slate for maximum contrast and legibility, while secondary text is reserved for metadata and instructional hints to establish a clear visual hierarchy.

## Typography

This design system uses a dual-font strategy. **Inter** is employed for headings to provide a clean, geometric structure that feels modern and authoritative. **Public Sans** is selected for body and label text for its high readability and institutional clarity, ensuring that complex questions remain legible at various sizes.

Headings should use tight tracking and ample line height to maintain a "journal-like" sophistication. Question text is weighted at 500 (Medium) to distinguish it from instructional or decorative body copy.

## Layout & Spacing

The system utilizes a **Fixed Grid** philosophy for desktop views, centering content within a 1120px container to keep information within the user's primary field of vision. A strict 4px baseline grid ensures vertical rhythm across all components.

Layouts are organized using a 12-column system. Cards should typically span 8 columns for central content (like quiz questions) or 4 columns for sidebar elements (like progress trackers). Margin and padding should be generous—favoring `xl` spacing for section headers and `lg` spacing for card internals to maintain the minimalist aesthetic.

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layers**. The background remains flat, while interactive content is elevated on cards. 

- **Level 0 (Flat):** Page background (#f8fafc).
- **Level 1 (Card):** White surfaces (#ffffff) with a subtle shadow (0px 2px 8px rgba(0,0,0,0.06)).
- **Level 2 (Hover/Active):** Increased shadow depth (0px 4px 12px rgba(0,0,0,0.1)) to indicate interactivity.

Avoid heavy borders or harsh shadows. Depth should feel natural and light, mimicking paper layers in a professional workspace.

## Shapes

The design system uses a **Rounded** shape language to soften the academic environment, making it feel more approachable while remaining professional. 

- **Standard Elements:** Buttons and Input fields use an 8px (0.5rem) radius for a modern, refined look.
- **Containers:** Large cards and informational containers use a 12px (0.75rem) radius to clearly define boundaries and distinguish themselves from smaller interactive elements.
- **Selection States:** Radio buttons and checkboxes follow standard conventions but utilize a 4px inner radius for checkboxes to match the system's roundedness.

## Components

### Buttons
Primary buttons utilize the Deep Blue background with white text. Secondary buttons should use a ghost style (border only) or a light blue tint. 8px corner radius is mandatory.

### Cards
The core of the platform. Use a 12px corner radius and Level 1 elevation. Cards should have a minimum internal padding of 24px (lg spacing).

### Quiz Inputs
- **Radio Options:** Large-format cards with subtle borders. When selected, the border should transition to Primary Deep Blue with a light blue background tint.
- **Input Fields:** 8px radius with a 1px border (#e2e8f0). Focus states must use a 2px primary blue outline.

### Progress Indicators
Linear bars with a 100% rounded cap. Use Emerald Green to denote completion and Deep Blue for current progress.

### Feedback Toasts
Alerts should appear in the top right corner. Use Emerald Green for "Correct" feedback and Error Red for "Incorrect" or "Warning" states, maintaining the 8px corner radius and Level 2 elevation.