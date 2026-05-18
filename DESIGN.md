---
name: Premium Scholastic Commerce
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
  secondary: '#a04100'
  on-secondary: '#ffffff'
  secondary-container: '#fe6b00'
  on-secondary-container: '#572000'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1b1b'
  on-tertiary-container: '#848484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#ffdbcc'
  secondary-fixed-dim: '#ffb693'
  on-secondary-fixed: '#351000'
  on-secondary-fixed-variant: '#7a3000'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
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
    lineHeight: '1.5'
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  button-text:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style
The design system is anchored in **High-End Utilitarianism**. It targets the modern student who values both academic rigor and aesthetic precision. The visual language balances the authority of a legacy brand with the kinetic energy of contemporary streetwear.

The style is **Minimalist and High-Contrast**. By utilizing a restricted palette of deep blacks and pure whites, the system allows product photography to lead the narrative. The "Shopify-style" luxury is achieved through expansive whitespace, razor-sharp typography, and a "less is more" approach to decorative elements. The emotional response should be one of confidence, efficiency, and aspiration.

## Colors
This design system uses a stark, high-contrast palette. **Primary Black (#000000)** is used for all structural elements, primary text, and core branding. **Pure White (#FFFFFF)** provides the canvas, ensuring the interface feels airy and premium.

**Accent Orange (#FF6B00)** is reserved strictly for high-conversion moments: Call-to-Action buttons, price highlights, and limited-time notifications. This vibrant pop creates an immediate focal point against the monochrome background. For dark mode, surfaces are inverted to deep charcoals and blacks, while the accent orange remains consistent to maintain brand recognition and conversion optimization.

## Typography
The typography strategy pairings create a "Digital Editorial" feel. **Montserrat** is utilized for headings and display text; its geometric construction conveys modern luxury and strength. Headlines should always use a bold weight to anchor the page.

**Inter** handles all functional and body text. Its high x-height and neutral character ensure maximum legibility for product descriptions and technical specifications. Use `label-bold` for metadata like category tags or "In Stock" indicators, employing uppercase styling to differentiate functional UI from narrative content.

## Layout & Spacing
The layout follows a **Fixed-Width Grid** on desktop (1280px max) to maintain a controlled, gallery-like feel, and a **Fluid Grid** on mobile. The system is built on a strict 8px baseline power-of-two scale.

On desktop, a 12-column grid with 24px gutters is standard. Product listings should typically span 3 or 4 columns (4-up or 3-up layouts). For mobile, the grid collapses to 2 columns for product feeds to maximize image visibility, with 16px side margins. Use `stack-lg` (48px) for separating major page sections to maintain the minimalist aesthetic of "breathable" luxury.

## Elevation & Depth
Depth is communicated through **Tonal Layers** and **Ambient Shadows**. Instead of heavy shadows, the system uses "High-Definition" shadows—very low opacity (4-8%) with a large blur radius—to make product cards appear as if they are floating slightly above a white surface.

In Light Mode, use a 1px border (#E5E5E5) for containers, which transitions to a subtle shadow on hover to indicate interactivity. In Dark Mode, depth is achieved by lifting surfaces with slightly lighter fills (e.g., #1A1A1A on #000000) rather than using shadows, which are less visible on dark backgrounds.

## Shapes
The shape language is "Soft-Modern." All primary containers, buttons, and input fields utilize a **0.5rem (8px)** corner radius. This softens the high-contrast color palette, making the brand feel approachable despite its premium positioning.

Larger components, like hero banners or featured product cards, can scale up to **1rem (16px)** for a more distinct, lifestyle-oriented appearance. All icons should feature rounded caps and corners to match the UI's geometry.

## Components
- **Buttons:** 
  - *Primary:* Accent Orange background, white text, bold weight. No border. On hover, darken the orange slightly.
  - *Secondary:* Black background, white text. Used for "Add to Cart" when the primary CTA is reserved for "Buy Now."
  - *Ghost:* Transparent with a 2px black border. Used for secondary navigation or "View Details."

- **Product Cards:** Must feature a minimalist white background or a very light grey background for the product image. Typography is left-aligned. The price is displayed in `label-bold` using the Accent Orange color.

- **Input Fields:** 1px solid black border by default. On focus, the border thickness increases to 2px. Labels are always `label-bold` and placed above the field.

- **Chips/Badges:** Used for "New Arrival" or "Sustainable." These are small, pill-shaped with a black background and tiny white uppercase text.

- **Lists:** Clean, horizontal rules (1px #E5E5E5) separating items with generous 16px vertical padding. Use Montserrat for list headers to maintain the premium hierarchy.