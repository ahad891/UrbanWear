---
name: Monochrome Urbanist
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
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e1dfdf'
  on-secondary-container: '#626263'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1c1c'
  on-tertiary-container: '#838484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e4e2e2'
  secondary-fixed-dim: '#c7c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#464747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: metropolis
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: metropolis
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: metropolis
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: metropolis
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: metropolis
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  button:
    fontFamily: metropolis
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 80px
---

## Brand & Style

The design system is rooted in the "Urbanist Minimalist" aesthetic. It targets a sophisticated, fashion-forward audience that values clarity, architectural structure, and high-end street style. The brand personality is "Urban, Stylish, and Minimalist," evoking a sense of curated exclusivity and timeless modernity.

The visual direction leans heavily into **Minimalism** with a touch of **High-Contrast** editorial flair. It uses expansive whitespace to let high-quality product photography take center stage. The style is characterized by sharp edges, a monochromatic foundation, and a strict adherence to a geometric grid. This approach ensures the interface feels like a luxury digital lookbook rather than a standard storefront.

## Colors

The palette is strictly curated to emphasize the "Urban Wear" monochromatic identity. 

- **Primary (#000000):** Used for typography, primary call-to-actions, and structural borders.
- **Secondary (#707070):** A sophisticated mid-tone grey for secondary information, meta-data, and placeholder states.
- **Tertiary (#F5F5F5):** A soft architectural "off-white" used for sectional backgrounds and subtle contrast against pure white.
- **Neutral (#FFFFFF):** The base for the canvas, ensuring maximum legibility and a clean, airy feel.

Functional accents (Success, Error) should be used sparingly and desaturated to maintain the high-end monochromatic atmosphere.

## Typography

The typography system is "architectural"—relying on geometric sans-serifs with varying weights to create hierarchy. 

- **Metropolis** is the primary display face, chosen for its clean, geometric construction that mirrors urban signage and modern architecture. Large headlines should utilize tight tracking for a premium feel.
- **Inter** serves as the utilitarian workhorse for body copy and product descriptions, ensuring maximum readability across all screen densities.
- **Labeling** uses uppercase Metropolis with increased letter-spacing to denote categories, navigation items, and secondary actions, echoing the "WEAR YOUR STYLE" tagline in the brand logo.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop to maintain the integrity of the editorial compositions, transitioning to a fluid model for mobile devices.

- **Desktop (1440px+):** A 12-column grid with wide 64px outer margins. This creates a "frame" effect around the content, reinforcing the high-end gallery feel.
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 20px margins.

Spacing is generous. Large vertical gaps (`stack-lg`) are used between sections (e.g., between the Hero and Featured Products) to create a rhythm of "breathing room." Content is aligned to the grid, but asymmetrical layouts are encouraged for blog and about pages to maintain a designer aesthetic.

## Elevation & Depth

This design system eschews traditional shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**.

- **Surfaces:** Depth is created by placing white containers on top of the Tertiary (#F5F5F5) background. 
- **Borders:** Instead of shadows, use 1px solid borders in Primary (#000000) for active states or Secondary (#D1D1D1) for inactive/subtle grouping.
- **Photography:** Depth is primarily conveyed through the shadows within product photography. UI elements should remain flat to allow the 3D nature of the clothes and models to provide the tactile feel.
- **Interactions:** Use "Lift" effects sparingly—transitioning a border from light grey to black on hover is the preferred method of showing focus.

## Shapes

The shape language is strictly **Sharp (0)**. 

In keeping with the architectural and minimalist urban theme, all buttons, input fields, images, and cards must have 90-degree corners. This evokes a sense of precision, structural integrity, and high-fashion "edge." Avoid any rounded corners, even for checkboxes or tags, to maintain a consistent, uncompromising aesthetic.

## Components

### Buttons
- **Primary:** Solid black background, white uppercase text. No border. Sharp corners.
- **Secondary:** Ghost style. 1px black border, black uppercase text, transparent background.
- **Tertiary:** Text only with a 1px underline that expands on hover.

### Cards (Product & Blog)
- **Product Card:** Image-first. The price and title sit below the image in Metropolis. No container border; let the image define the space.
- **Blog Card:** Uses a 2:3 aspect ratio for images. Date and Category tags use the `label-caps` style.

### Input Fields
- Underline-only or 1px stroke around the entire field. Floating labels are discouraged; use `label-caps` above the field.

### Navigation
- Global header is sticky with a white background and a subtle 1px bottom border. 
- Menu items use `label-caps` with a black "dot" or underline indicator for the active page.

### Interactive Checklist
- For the functional requirements (Home, Products, About, Blog), checkboxes should be custom-styled as sharp squares. When checked, they fill with a solid black "X" or a solid black block.

### Featured Components
- **Editorial Hero:** Full-width bleed images with `display-lg` typography overlaid or centered.
- **Product Filter:** A minimalist sidebar or top-bar using typography-based triggers rather than bulky dropdown containers.