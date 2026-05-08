---
name: Youssef Fashion Hub
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#261900'
  on-tertiary-container: '#a17f3b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  h1:
    fontFamily: Epilogue
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  h2:
    fontFamily: Epilogue
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  h3:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
spacing:
  unit: 4px
  container-max: 1440px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-padding: 120px
---

## Brand & Style

The design system is rooted in the "Editorial Minimalism" movement, blending high-end fashion aesthetics with modern functionalism. It targets a discerning audience that values exclusivity, craftsmanship, and a seamless shopping experience. The emotional response is one of prestige and quiet luxury.

- **Minimalism:** Use expansive whitespace to allow high-quality product photography to breathe.
- **High-Fashion Editorial:** Inspired by luxury lookbooks, featuring high-contrast palettes and sharp, architectural layouts.
- **Dynamic Elegance:** Subtle motion and smooth transitions (drawers, fades) reinforce a premium feel.
- **Tactile Precision:** Thin 1px borders and refined gold accents provide a sense of meticulous detailing.

## Colors

The palette is strictly curated to emphasize the products over the interface. 

- **Deep Black & Crisp White:** Form the structural foundation, alternating as primary and background colors depending on the mode.
- **Elegant Gold Accents:** Used sparingly for calls-to-action, active states, and premium markers to signify exclusivity.
- **Neutral Grays:** Utilized for secondary text and subtle borders to maintain a hierarchical balance without introducing distracting hues.

## Typography

Typography in this design system is treated as a graphic element.

- **Headlines:** Epilogue (as a stylistic proxy for high-fashion geometric sans) provides a bold, authoritative voice. Headlines are frequently set in uppercase with tight tracking for a "magazine cover" aesthetic.
- **Body Text:** Inter ensures maximum readability for product descriptions and transactional information. It remains neutral and functional.
- **Hierarchy:** Dramatic scale differences between H1 and body text create a sense of luxury and importance.

## Layout & Spacing

This design system utilizes a **Fixed Grid** philosophy for desktop and a **Fluid Grid** for mobile.

- **Desktop:** 12-column grid with a 1440px max-width. Use generous 64px side margins to isolate the content and evoke a premium storefront feel.
- **Rhythm:** An 8px/4px base unit drives all spacing. Vertical rhythm is expansive; use 120px padding between major homepage sections.
- **Alignment:** Content is generally center-aligned for landing pages, while product grids utilize a rigorous edge-to-edge alignment with 1px dividers.

## Elevation & Depth

Visual hierarchy is achieved through structural layering rather than traditional drop shadows.

- **Tonal Layers:** In light mode, use subtle off-white surfaces (#F9F9F9) to distinguish sections. In dark mode, use deep grays (#121212).
- **Low-Contrast Outlines:** Instead of shadows, use 1px solid borders. For active or hovered states, transition border colors from light gray to Gold or Black.
- **The Slide-Out Drawer:** Use a high-z-index surface for cart and navigation drawers, accompanied by a 40% opacity black overlay on the main content to create focus.
- **Glassmorphism:** Apply a 12px backdrop blur to the sticky navigation bar to maintain context while scrolling through high-contrast imagery.

## Shapes

The shape language is strictly **Sharp (0)**. 

Every UI element—from buttons and input fields to product cards and image containers—features 0px corner radii. This architectural sharpness communicates precision, modernism, and high-fashion sophistication, echoing the clean lines of luxury tailoring.

## Components

- **Buttons:** Primary buttons are solid black (or white in dark mode) with white/black text, uppercase, and no rounding. Secondary buttons utilize a 1px border. The hover state should trigger a subtle Gold border or text color shift.
- **Product Cards:** Card-based grids with no shadows. Images should be aspect-ratio locked (typically 3:4 for fashion). Product titles and prices appear below the image in a minimalist layout.
- **Input Fields:** Sophisticated bottom-border only or 1px stroke fields. Labels should float or use the "label-caps" style. Focus states are indicated by a Gold bottom-border.
- **Slide-out Drawers:** Utilized for "Quick Buy," Cart, and Mobile Menus. Transitions must be smooth, approximately 300ms cubic-bezier.
- **Product Labels (Chips):** Small, rectangular badges for "New In" or "Limited Edition" using the Gold accent color with white text.
- **Breadcrumbs & Pagination:** Minimalist, using Inter at small sizes with 1px lines as separators.