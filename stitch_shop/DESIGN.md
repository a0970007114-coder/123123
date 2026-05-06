---
name: Noodle Hearth
colors:
  surface: '#f4faff'
  surface-dim: '#cbdde7'
  surface-bright: '#f4faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e7f6ff'
  surface-container: '#dff1fb'
  surface-container-high: '#d9ebf5'
  surface-container-highest: '#d4e5ef'
  on-surface: '#0d1e25'
  on-surface-variant: '#574235'
  inverse-surface: '#23333a'
  inverse-on-surface: '#e2f3fd'
  outline: '#8b7263'
  outline-variant: '#dec1af'
  surface-tint: '#964900'
  primary: '#964900'
  on-primary: '#ffffff'
  primary-container: '#f57c00'
  on-primary-container: '#572800'
  inverse-primary: '#ffb786'
  secondary: '#5f5f4f'
  on-secondary: '#ffffff'
  secondary-container: '#dfdec9'
  on-secondary-container: '#626251'
  tertiary: '#835500'
  on-tertiary: '#ffffff'
  tertiary-container: '#d29028'
  on-tertiary-container: '#4b2f00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc6'
  primary-fixed-dim: '#ffb786'
  on-primary-fixed: '#311300'
  on-primary-fixed-variant: '#723600'
  secondary-fixed: '#e5e3ce'
  secondary-fixed-dim: '#c9c7b3'
  on-secondary-fixed: '#1c1c0f'
  on-secondary-fixed-variant: '#474838'
  tertiary-fixed: '#ffddb4'
  tertiary-fixed-dim: '#ffb954'
  on-tertiary-fixed: '#291800'
  on-tertiary-fixed-variant: '#633f00'
  background: '#f4faff'
  on-background: '#0d1e25'
  surface-variant: '#d4e5ef'
typography:
  headline-xl:
    fontFamily: beVietnamPro
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: beVietnamPro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.25'
  headline-md:
    fontFamily: beVietnamPro
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: beVietnamPro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: beVietnamPro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is built to evoke the steaming, aromatic atmosphere of a neighborhood noodle shop. The brand personality is grounded in hospitality, authenticity, and warmth, bridging the gap between a traditional Taiwanese eatery and a modern digital experience. 

The aesthetic follows a **Modern-Traditional Fusion** style. It utilizes the clean layouts of minimalism but softens them with organic textures and a tactile feel reminiscent of high-quality food editorial photography. The emotional goal is to stimulate appetite and create a sense of belonging, as if the user is walking into a well-lit, familiar shop. Large-scale photography of fresh ingredients and glossy noodles should serve as the primary visual anchor, while the UI provides a quiet, supportive frame.

## Colors

The color palette centers on **Warm Orange (#F57C00)**, a hue scientifically associated with appetite stimulation and vitality. This serves as the primary action color for buttons, highlights, and critical brand moments. 

To balance the intensity of the orange, the background uses **Creamy White (#FFFDE7)** instead of a sterile pure white. This off-white base provides a soft, paper-like warmth that feels more organic and inviting. Typography is set in **Dark Charcoal (#37474F)** to ensure high legibility while avoiding the harshness of pure black. A tertiary **Amber (#FFB74D)** is used for secondary accents, such as rating stars or seasonal tags, maintaining the monochromatic warmth of the brand.

## Typography

This design system utilizes **Be Vietnam Pro** for its Latin characters due to its friendly, contemporary curves and exceptional legibility in hospitality contexts. For Traditional Chinese characters, **Noto Sans TC** is the mandatory pairing, ensuring that the "Love Noodles Shop" (愛麵Shop) name and menu items feel modern yet accessible.

Headlines should be bold and tight to create a sense of confidence. Body text utilizes a generous line height (1.6) to ensure comfort during long menu browsing sessions. Label styles use slightly increased letter spacing and a heavier weight to differentiate metadata (like price or spice levels) from narrative descriptions.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** system for desktop to maintain an editorial, magazine-like feel, while transitioning to a fluid model for mobile devices. A 12-column grid is used for the web, with generous 24px gutters to allow the photography breathing room.

Spacing follows an 8px rhythmic scale. Vertical stacks use larger increments (32px or 48px) between menu categories to create clear visual "chapters," while internal component spacing (e.g., text within a card) stays tight at 8px or 16px to maintain grouping logic.

## Elevation & Depth

To maintain the "Modern-Traditional" vibe, the design system avoids heavy shadows in favor of **Tonal Layers**. Depth is primarily communicated through subtle shifts in background color—using a slightly darker cream (#F9F5D7) for containers against the main background.

When physical elevation is required (such as for a "floating" cart button or an active menu card), use **Ambient Shadows**. These should be extremely soft, using a 10-15% opacity of the Dark Charcoal color with a large blur radius (16px to 24px) to mimic the soft overhead lighting of a well-designed restaurant. No harsh borders should be used; instead, use 1px strokes in a slightly darker cream tone to define boundaries without breaking the warm aesthetic.

## Shapes

The shape language is defined by **Rounded (0.5rem)** corners. This specific radius is chosen to feel "friendly" and "approachable" without becoming juvenile or overly "bubbly." 

Larger containers, like food cards or promotional banners, should use the `rounded-lg` (1rem) or `rounded-xl` (1.5rem) tokens to emphasize the soft, welcoming nature of the brand. Buttons and input fields should remain at the standard 0.5rem to maintain a sense of structural integrity and modern precision.

## Components

### Buttons
Primary buttons use the Warm Orange fill with white text. They should feel substantial, with generous horizontal padding. Secondary buttons use a Charcoal outline or a subtle Cream fill.

### Cards
The "Menu Card" is the hero component. It should feature a top-aligned image with a slight zoom effect on hover. Content inside the card should be left-aligned, with the price emphasized in a bold label style.

### Chips
Use chips for food tags like "Spicy," "Vegetarian," or "Chef's Choice." These should have a very light orange background with a darker orange text to stand out without competing with the primary CTA.

### Input Fields
Forms should feel "quiet." Use a Cream background that is one step darker than the page background, with a 1px border that turns Warm Orange on focus.

### Additional Components
- **Noodle Gauge:** A custom visual indicator for noodle thickness or texture (Soft, Al Dente, Firm).
- **Steaming Iconography:** Subtle, animated SVG icons for hot dishes to add a layer of "freshness" to the UI.
- **Photo Gallery Grids:** Asymmetric layouts for showcasing the "Shop Vibe" and local neighborhood atmosphere.