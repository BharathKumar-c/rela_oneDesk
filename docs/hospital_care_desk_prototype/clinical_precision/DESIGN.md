---
name: Clinical Precision
colors:
  surface: '#121316'
  surface-dim: '#121316'
  surface-bright: '#38393c'
  surface-container-lowest: '#0d0e11'
  surface-container-low: '#1b1b1f'
  surface-container: '#14161B'
  surface-container-high: '#292a2d'
  surface-container-highest: '#343538'
  on-surface: '#e3e2e6'
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#e3e2e6'
  inverse-on-surface: '#303034'
  outline: '#8c909f'
  outline-variant: '#424753'
  surface-tint: '#afc6ff'
  primary: '#afc6ff'
  on-primary: '#002d6c'
  primary-container: '#528dff'
  on-primary-container: '#00275f'
  inverse-primary: '#0059c6'
  secondary: '#c1c7cd'
  on-secondary: '#2b3136'
  secondary-container: '#41474d'
  on-secondary-container: '#b0b6bc'
  tertiary: '#ffb77b'
  on-tertiary: '#4d2700'
  tertiary-container: '#d87802'
  on-tertiary-container: '#432100'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#afc6ff'
  on-primary-fixed: '#001a43'
  on-primary-fixed-variant: '#004398'
  secondary-fixed: '#dde3e9'
  secondary-fixed-dim: '#c1c7cd'
  on-secondary-fixed: '#161c21'
  on-secondary-fixed-variant: '#41474d'
  tertiary-fixed: '#ffdcc2'
  tertiary-fixed-dim: '#ffb77b'
  on-tertiary-fixed: '#2e1500'
  on-tertiary-fixed-variant: '#6d3a00'
  background: '#121316'
  on-background: '#e3e2e6'
  surface-variant: '#343538'
  surface-base: '#0B0C0F'
  surface-elevated: '#1C1F26'
  text-primary: '#E8EAED'
  text-secondary: '#9AA0A6'
  text-tertiary: '#5F6368'
  border-subtle: '#1E2128'
  border-default: '#2A2E36'
  status-open: '#4F8CFF'
  status-progress: '#F59E0B'
  status-resolved: '#22C55E'
  status-closed: '#6B7280'
  status-critical: '#EF4444'
  status-hold: '#A855F7'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 14px
  data-tabular:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 24px
  gutter: 16px
  density-compact: 8px
  density-comfortable: 16px
---

## Brand & Style

This design system is engineered for the high-stakes environment of hospital administration and technical support. The brand personality is **authoritative, precise, and calm**, prioritizing functional clarity over decorative flair. 

The aesthetic follows a **Modern Corporate Minimalism** approach with a dark-mode-first orientation. It avoids visual clutter and physical metaphors like drop shadows, relying instead on a structured hierarchy of surface tones and high-contrast typography. The interface is designed to reduce cognitive load during critical decision-making, evoking a sense of reliability and institutional stability.

## Colors

The color strategy utilizes a tiered "Dark Surface" model. Depth is communicated through increasing lightness of the background hex values rather than shadows. 

- **Base Layer:** Used for the primary application background.
- **Container Layer:** Used for sidebars, cards, and content areas.
- **Elevated Layer:** Used for modals, popovers, and hovered states.

The **Primary Accent (#4F8CFF)** is reserved strictly for interactive elements and active indicators to maintain high signal-to-noise ratios. Semantic colors are used exclusively for ticket status and system alerts, ensuring that a "Critical" status (#EF4444) is immediately identifiable against the neutral monochromatic backdrop.

## Typography

The typographic system is built for legibility and data density. 

1. **Primary Interface:** 'Inter' is used for all UI labels, headings, and body copy to ensure a modern, neutral, and highly readable experience.
2. **Technical Data:** 'JetBrains Mono' is employed for Ticket IDs, timestamps, and log data. This distinction helps users quickly scan for specific identifiers.
3. **Numerical Integrity:** For data tables and dashboards, always enable **tabular figures** (monospaced numbers) to ensure columns of figures align vertically, aiding in rapid comparison of values.
4. **Hierarchy:** Use font weight (600 for headings, 400 for body) and color (Primary vs. Secondary text) rather than drastic size changes to maintain a compact, enterprise-grade layout.

## Layout & Spacing

This design system uses a **Fluid Grid** with fixed-width sidebars. The primary content area expands to accommodate complex data tables and multi-pane views common in helpdesk workflows.

- **Grid:** A 12-column grid is used for dashboard layouts, while ticket details typically use a 2-column "Master-Detail" or 3-pane "Navigation-List-Detail" reflow pattern.
- **Rhythm:** A 4px baseline grid governs all spacing. 
- **Density:** High-density layouts are preferred for ticket queues (8px vertical padding), while "Comfortable" spacing (16px) is reserved for settings and form-heavy configuration screens.
- **Breakpoints:**
  - **Desktop (1440px+):** Full 3-pane visibility.
  - **Tablet (768px - 1439px):** Sidebar collapses to icons; detail view may overlay the list.
  - **Mobile (<767px):** Single-pane view with bottom navigation or drawer-based menus.

## Elevation & Depth

Elevation is achieved strictly through **Tonal Layering**. Shadows are prohibited to maintain a clean, architectural look.

1. **Level 0 (Base):** #0B0C0F - The canvas background.
2. **Level 1 (Surface):** #14161B - Main content cards, sidebar, and navigation headers. These should have a `1px solid #1E2128` border.
3. **Level 2 (Elevated):** #1C1F26 - Modals, dropdown menus, and hover states for list items. These should have a `1px solid #2A2E36` border.
4. **Interactive States:** Instead of shadow, active elements use a subtle inner glow or a 2px left-accent border using the Primary color (#4F8CFF).

## Shapes

The shape language balances professional rigidity with modern approachability. 

- **Standard UI Elements:** Buttons, input fields, and cards utilize a **0.5rem (8px)** corner radius.
- **Small Components:** Badges, tags, and checkboxes use a **0.25rem (4px)** radius for a sharper, more precise look.
- **Avatars:** Strictly circular (100% radius) to differentiate human actors from functional UI components.
- **Interactive Indicators:** Active states on navigation or tabs use a pill-shaped indicator (full radius) for high visibility.

## Components

### Buttons
- **Primary:** Background #4F8CFF, Text #FFFFFF. No shadow.
- **Secondary:** Background #1C1F26, Border 1px #2A2E36, Text #E8EAED.
- **Ghost:** No background or border. Text #9AA0A6. Becomes #E8EAED on hover with #14161B background.
- **Danger:** Border 1px #EF4444, Text #EF4444. Solid #EF4444 background only for destructive confirmations.

### Data Tables
- **Styling:** Zebra-striping using #14161B (odd) and #0B0C0F (even).
- **Headers:** Sticky headers with #1C1F26 background and 1px bottom border. Text in Label-SM (JetBrains Mono).
- **Cells:** Vertical alignment "Middle". 12px horizontal padding.

### Status Pills
- **Style:** Subtle, low-opacity background derived from the semantic color (e.g., 15% opacity) with a 100% opacity text color. 
- **Typography:** Use `label-sm` (JetBrains Mono) for status text to distinguish it from content.

### Form Inputs
- **Default State:** Background #0B0C0F, Border 1px #2A2E36, Text #E8EAED.
- **Focus State:** Border 1px #4F8CFF, no outer glow.
- **Validation:** Error states use #EF4444 for borders and helper text.

### Navigation
- **Sidebar:** Width 260px. Background #14161B. Uses high-contrast icons (20x20px) and #9AA0A6 text. Active state uses #4F8CFF for icon/text and a 3px left-aligned vertical bar.
- **Top Header:** Height 64px. Background #14161B with a #1E2128 bottom border. Contains breadcrumbs and global search.