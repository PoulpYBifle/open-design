---
name: Sovereign Tech
colors:
  surface: '#f7fafd'
  surface-dim: '#d7dadd'
  surface-bright: '#f7fafd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f7'
  surface-container: '#ebeef1'
  surface-container-high: '#e5e8eb'
  surface-container-highest: '#e0e3e6'
  on-surface: '#181c1e'
  on-surface-variant: '#46464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f4'
  outline: '#77767e'
  outline-variant: '#c7c5ce'
  surface-tint: '#585c7d'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#141936'
  on-primary-container: '#7d82a5'
  inverse-primary: '#c0c4ea'
  secondary: '#006a64'
  on-secondary: '#ffffff'
  secondary-container: '#8ef4ea'
  on-secondary-container: '#00716a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#002020'
  on-tertiary-container: '#009393'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dee0ff'
  primary-fixed-dim: '#c0c4ea'
  on-primary-fixed: '#141936'
  on-primary-fixed-variant: '#404564'
  secondary-fixed: '#8ef4ea'
  secondary-fixed-dim: '#71d7ce'
  on-secondary-fixed: '#00201e'
  on-secondary-fixed-variant: '#00504b'
  tertiary-fixed: '#84f4f4'
  tertiary-fixed-dim: '#66d8d8'
  on-tertiary-fixed: '#002020'
  on-tertiary-fixed-variant: '#004f50'
  background: '#f7fafd'
  on-background: '#181c1e'
  surface-variant: '#e0e3e6'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  display-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Sora
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Sora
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
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-md:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1140px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style

This design system is built for a SaaS platform focused on digital sovereignty, mapping, and strategic evaluation. The visual language balances institutional authority with cutting-edge technological precision. It is designed to evoke trust, clarity, and the feeling of "sovereign oversight" for decision-makers.

The style is **Corporate / Modern** with subtle **Minimalist** and **Brutalist** influences.

- **Precision & Data:** Utilizing sharp grids and pixel-inspired motifs that echo the pixelated "Marianne" logo.
- **Institutional Weight:** Strong use of Deep Blue to provide a foundation of stability and professional rigor.
- **Clarity & Simplicity:** High white space utilization and a focused color palette to ensure complex data visualizations remain legible and actionable.
- **Technical Sovereignty:** A "clean-room" aesthetic that feels secure, efficient, and forward-looking.

## Colors

The palette is rooted in **Bleu Profond (#0B102D)**, representing sovereignty and depth. This is contrasted with a spectrum of teals and aquas that signify technology and digital flow.

- **Primary (Bleu Profond):** Used for navigation, high-level headers, and foundational UI elements to ground the experience.
- **Secondary (Émeraude):** The primary action color for buttons, progress indicators, and active states.
- **Tertiary (Aqua Clair):** Used for subtle backgrounds, secondary data points, and soft highlights.
- **Accent (Corail):** Reserved for high-priority call-outs, notifications, and specific data focal points to provide immediate visual contrast.
- **Neutral (Gris Clair):** The canvas color for the application, ensuring a soft, low-strain background for data-heavy interfaces.

## Typography

This system employs a dual-font strategy to separate brand identity from functional utility.

- **Sora (Headlines):** A geometric sans-serif that brings a modern, technological character to the interface. It should be used for all titles, display data, and card headers to reinforce the "Tech Sovereign" identity.
- **Inter (Body & UI):** A highly legible, neutral grotesque typeface used for all functional text, inputs, data tables, and long-form content. Its utilitarian nature ensures that user focus remains on the information rather than the vessel.

**Hierarchy Rules:**

- Use Bold (700) sparingly for Display levels.
- Use SemiBold (600) for UI labels to ensure accessibility against colored backgrounds.
- Maintain a consistent 1.5x line-height for body text to improve readability in data-dense layouts.

## Layout & Spacing

The layout follows a **Fluid Grid** model based on an **8px base unit**.

- **Grid:** A standard 12-column grid is used for desktop layouts. On mobile, this reflows to a single column with 16px side margins.
- **Density:** The design system prioritizes a "Professional Density"—tight enough to show significant data on one screen, but with enough whitespace (8px and 16px increments) to prevent visual fatigue.
- **Containers:** Content is typically housed in "Surface Containers" (cards) that align with the 12-column grid.
- **Alignment:** All elements should snap to the 8px grid to mirror the pixelated aesthetic of the brand logo.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surface Tiers:** The background uses the neutral `Gris Clair`. Secondary containers (cards) use pure white (#FFFFFF) to pop forward.
- **Borders:** Instead of deep shadows, use 1px borders in `neutral-200` (#E2E8F0) to define sections.
- **Shadows:** When necessary (e.g., Modals or Dropdowns), use "Ambient Shadows"—extremely soft, blurred shadows with very low opacity (5-10%) to suggest a slight lift without breaking the clean, flat aesthetic.
- **Interaction Depth:** Hover states on interactive cards should utilize a subtle "lift" effect (moving from a 1px border to a very soft shadow).

## Shapes

The shape language is **Soft**, balancing the rigidity of the pixel-grid with the approachability of a modern SaaS tool.

- **Corner Radius:** Standard components (buttons, inputs) use a 4px (0.25rem) radius.
- **Large Components:** Cards and containers use 8px or 12px (rounded-lg) for a more distinct structural look.
- **Data Pixels:** Decorative elements and specific data visualization markers should use 0px (sharp) corners to reference the pixelated Marianne logo, creating a "Tech-Sovereign" signature style.

## Components

## Implémentation v1

Le socle UI Mapnum est implémenté dans `packages/ui` avec des composants React possédés par Mapnum. L'app privée Vite consomme ces composants et expose les tokens Tailwind v4 dans `apps/app/src/styles.css`.

- Tailwind v4 est chargé via `@tailwindcss/vite`.
- Les composants `packages/ui` sont inclus dans la compilation Tailwind via `@source "../../../packages/ui/src"`.
- Les fonts sont self-hosted avec `@fontsource`, sans appel runtime à Google Fonts.
- Inter est chargé pour l'UI/body en latin `400`, `500`, `600`, `700`.
- Sora est chargé pour les titres en latin `600`, `700`.
- Les composants complexes s'appuient sur Radix primitives pour l'accessibilité clavier.
- Les icônes viennent de `lucide-react`.

Lot livré :

- `Button`, `Input`, `Select`, `Checkbox`, `Dialog`, `Tabs`, `Table`, `Card`.
- `Badge`, `StatusBadge`, `DataClassificationBadge`.
- `AuditTimeline`, `EmptyState`, `ErrorState`.

Règles d'usage :

- Une seule action primaire par zone.
- États couleur toujours accompagnés d'un label texte.
- Les composants génériques restent dans `packages/ui`.
- Les composants métier restent dans les features de `apps/app`.
- Aucun exemple UI ne doit demander, stocker ou afficher de secret.

### Buttons

- **Primary:** Solid `Émeraude` (#008880) with white text. 4px rounded corners.
- **Secondary:** Outlined `primary-500` with 1px border. Used for non-primary actions.
- **Ghost:** No background or border; uses `Bleu Profond` for text. Used for utility actions in toolbars.

### Inputs

- **Text Fields:** 1px `neutral-300` border, `Inter` Medium for labels. Focus state uses a 2px `Émeraude` border.
- **Search:** Includes a leading icon from the "pixel-outline" icon set.

### Cards

- White background, 1px `neutral-200` border, 8px corner radius.
- Header sections within cards should use a light `neutral-50` fill to separate the title from the data content.

### Data Visualization

- **Charts:** Use the primary palette (Teal, Aqua, Coral) for series.
- **Heatmaps:** Use the pixel-grid style—square cells with varying opacities of `Émeraude`.
- **Status Badges:** Small, pill-shaped markers using semantic colors with 10% opacity backgrounds and 100% opacity text.

### Navigation

- **Sidebar:** `Bleu Profond` (#0B102D) background with semi-transparent white icons. Active states should use an `Aqua Clair` left-border indicator.

## Provenance

Formalized by Open Design from candidate c97aac06-86b6-4bb3-9a3a-4948d4b0e0bc.
