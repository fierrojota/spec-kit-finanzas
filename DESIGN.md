---
name: Sueldo y Ciclos Finance
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006c4a'
  on-secondary: '#ffffff'
  secondary-container: '#82f5c1'
  on-secondary-container: '#00714e'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#00174b'
  on-tertiary-container: '#497cff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#85f8c4'
  secondary-fixed-dim: '#68dba9'
  on-secondary-fixed: '#002114'
  on-secondary-fixed-variant: '#005137'
  tertiary-fixed: '#dbe1ff'
  tertiary-fixed-dim: '#b4c5ff'
  on-tertiary-fixed: '#00174b'
  on-tertiary-fixed-variant: '#003ea8'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-currency:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.03em
  display-currency-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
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
  tabular-amount-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.01em
  tabular-amount-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system is engineered for personal finance management in Chile, architected specifically around the pay cycle model (*abono a abono*) and the 50-30-20 budgeting framework (50% Necesidades, 30% Deseos, 20% Ahorro/Inversión).

### Brand Identity & Emotional Tenor
- **Tone:** Sovereign, objective, transparent, and grounded. It replaces financial anxiety with operational clarity and calm discipline.
- **Audience:** Chilean professionals, salaried workers, and independent contractors tracking income in Chilean Pesos (CLP) without decimal noise.
- **Aesthetic Direction:** Modern Financial Precision. A balance between functional Swiss minimalism and contemporary fintech clarity. Avoid playful gamification; prioritize high legibility, crisp structural dividers, and strict tabular alignment.

### Design Movement
- **Modern Utilitarian / Crisp Neo-Fintech:** Light canvas base with elevated pure white containers, micro-borders (`#E2E8F0`), high-density data tables, and distinct semantic category zoning.

## Colors

The palette delivers strict semantic meaning to eliminate ambiguity across financial states, pay cycles, and budget categories.

### Primary Role & Structure
- **Primary Canvas & Text (`#0F172A` - Slate 900):** Primary deep ink for dominant values, primary headlines, active navigation states, and solid primary actions.
- **Surface Grounds:**
  - Base App Canvas: `#F8FAFC` (Slate 50)
  - Card & Container Surface: `#FFFFFF` (Pure White)
  - Muted Inactive Wells & Metric Backdrops: `#F1F5F9` (Slate 100)
  - Structural Dividers & Outlines: `#E2E8F0` (Slate 200)

### 50-30-20 Budget Allocations
- **50% Necesidades (Fixed Essentials):** `#2563EB` (Cobalt/Blue 600) with `#EFF6FF` (Blue 50) tint for tags and row fills.
- **30% Deseos (Discretionary & Lifestyle):** `#8B5CF6` (Violet 500) paired with `#F59E0B` (Amber 500) accents. Tint surface: `#F5F3FF` (Violet 50).
- **20% Ahorro & Inversión (Savings & Future):** `#059669` (Emerald 600) with surface tint `#ECFDF5` (Emerald 50).

### Status & Balance Diagnostics
- **Positive Balance / Income Added:** `#059669` (Emerald 600).
- **Cycle Warning / Approaching Limit / Over Budget:** `#D97706` (Amber 600) with `#FFFBEB` background. Going over a group cap is a warning, never an error (constitution, principles III and IX).
- **Overdraft / Critical Outflow:** `#DC2626` (Red 600) with `#FEF2F2` background.

## Typography

Typography prioritizes tabular numerical reading and clear typographic hierarchy.

### Font Roles
- **Display & Headings:** `Plus Jakarta Sans` provides a contemporary, geometric frame that remains disciplined and sharp at heavier weights.
- **Interface & Numerical Data:** `Inter` handles all UI labels, inputs, transaction tables, and balance readouts.

### Chilean Currency & Tabular Number Rules
- Always activate tabular figures (`font-variant-numeric: tabular-nums;` / `tnum`) for all amounts, metrics, budget bars, and table data.
- **CLP Formatting Standard:**
  - Never display decimal places.
  - Use periods (`.`) as thousand separators (e.g., `$1.450.000`, `$320.000`, `$45.990`).
  - Prefix with `$`, placed tight against the initial numeral without space.
  - Negative amounts display the minus symbol before the currency glyph: `-$125.000`.

## Layout & Spacing

The interface applies a responsive fluid grid bounded by structural maximum widths to preserve metric density and data scanning speed.

### Grid & Canvas Structure
- **Max Width:** Desktop views constrain to `1280px` maximum viewport container.
- **Desktop (>= 1024px):** 12-column grid with `1.5rem` (`24px`) gutters and `2rem` (`32px`) margins. Sidebar nav takes 3 fixed columns or `260px`, leaving 9 flexible data columns.
- **Tablet (768px - 1023px):** 8-column layout with `1rem` (`16px`) gutters and `1.5rem` margins. Metrics split into 2x2 grids.
- **Mobile (< 768px):** 4-column layout with `1rem` margins and `0.75rem` gutters. Horizontal scrolling reserved exclusively for segmented filter chips and quick cycle selectors.

### Rhythm & Density
- Component spacing defaults to an 8pt base unit scale (`0.25rem`, `0.5rem`, `1rem`, `1.5rem`, `2.5rem`).
- Financial metrics and cycle progress strips maintain tight vertical cohesion (`space-xs` to `space-sm`) between values and descriptors to allow immediate vertical comparison.

## Elevation & Depth

This design system avoids high-blur drop shadows and heavy skeuomorphic bevels, adopting a calibrated, architectural depth system built on low-contrast structural borders and subtle atmospheric elevation.

### Surface Hierarchy
1. **Base Layer (L0):** `#F8FAFC`. Background frame for app navigation, screen containers, and empty canvas margins.
2. **Card Surfaces (L1):** `#FFFFFF`. Bounded by a 1px solid border in `#E2E8F0` and an ultra-subtle tinted shadow: `box-shadow: 0 1px 3px 0 rgba(15, 23, 42, 0.04), 0 1px 2px -1px rgba(15, 23, 42, 0.02)`.
3. **Floating Overlays & Menus (L2):** `#FFFFFF` surfaces for modals, account switchers, and dropdowns. Bound by `#CBD5E1` borders with elevated grounding: `box-shadow: 0 10px 15px -3px rgba(15, 23, 42, 0.08), 0 4px 6px -4px rgba(15, 23, 42, 0.03)`.

### Depth Principles
- Visual hierarchy is established via **tonal distinction** and **border containment** rather than floating blur effects.
- Wells, category breakdowns, and inset calculation regions use sunken backgrounds (`#F1F5F9`) with no shadow.

## Shapes

The interface balances sharp fiscal accuracy with modern ergonomics using level-2 balanced roundedness.

### Corner Radius System
- **Core Elements (0.5rem / 8px):** Input controls, buttons, table cell selections, notification banners, and status badges.
- **Cards & Data Wells (1rem / 16px):** Primary content modules, salary cycle summaries, 50-30-20 visualizers, and transaction panels.
- **Modals & Drawers (1.5rem / 24px):** Large container surfaces and bottom sheets on mobile.
- **Chips & Metric Trackers:** Fully rounded / pill (`9999px`) reserved specifically for category pills (e.g., `50% Necesidad`) and cycle tags.

## Components

### 1. Cycle Tracker & Salary Cycle Bar
- **Salary Cycle Counter:** Displays days remaining until the next scheduled income deposit (*Días para el próximo abono*).
- **Cycle Strip:** Horizontal segmented timeline showing current day position between salary credit dates (e.g., "Día 18 de 30").
- Primary value rendered in `display-currency`, with supporting percentage of total cycle consumed.

### 2. 50-30-20 Progress Visualizer
- **Multi-segment Distribution Bar:** Height `12px` or `16px`, container background `#E2E8F0`, with segmented fills:
  - 50% Necesidades: `#2563EB`
  - 30% Deseos: `#8B5CF6`
  - 20% Ahorro: `#059669`
- Hover/tap reveals isolated card with allotted amount vs. spent amount in CLP, remaining quota, and deviation indicator.

### 3. Cards & Metric Tiles
- **Default Card:** White surface, `1px solid #E2E8F0`, radius `1rem`, internal padding `1.5rem`.
- **Hero Cycle Card:** Houses "Disponible Real del Ciclo" (Safe-to-spend). Highlights the residual balance after subtracting fixed pending bills and savings deductions.

### 4. Transaction Tables & Lists
- **Columns:** Date, Merchant/Detail, Category Badge, 50-30-20 Allocation, Amount (CLP).
- **Alignment:** Labels and descriptors aligned left; amounts always aligned right with tabular figures.
- **Row Styling:** Hover background `#F8FAFC`, bottom border `1px solid #F1F5F9`. Fixed row height `56px` to maintain visual scan stability.

### 5. Buttons & Controls
- **Primary Button:** `#0F172A` background, `#FFFFFF` text, `0.5rem` radius, bold `Inter` 14px. Hover: `#1E293B`.
- **Secondary Button:** Surface `#FFFFFF`, border `1px solid #E2E8F0`, text `#0F172A`. Hover: `#F8FAFC`.
- **Category Quick-Select Buttons:** Compact pill chips toggling filter states with subtle tinted backgrounds matching the category color.

### 6. Inputs & Money Entry Fields
- CLP entry inputs feature a fixed, non-editable `$` prefix. Auto-formats thousands separators in real-time as user types (ignoring commas and decimals).
- Focus state: `2px solid #2563EB` ring with zero outline displacement.

### 7. Badges & Warning Banners
- **Overdraft/Peligro:** `#FEF2F2` background, `#DC2626` text, `1px solid #FCA5A5` border.
- **Cycle Shift/Atención:** `#FFFBEB` background, `#D97706` text, `1px solid #FCD34D` border.
- **Categorization Pills:** Strict height `24px`, padding `0 10px`, uppercase `label-sm` font weight.
