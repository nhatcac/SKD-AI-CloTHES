---
name: Chromatic Intelligence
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
  on-surface-variant: '#4d4732'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f4'
  outline: '#7e775f'
  outline-variant: '#d0c6ab'
  surface-tint: '#705d00'
  primary: '#705d00'
  on-primary: '#ffffff'
  primary-container: '#ffd700'
  on-primary-container: '#705e00'
  inverse-primary: '#e9c400'
  secondary: '#2559bd'
  on-secondary: '#ffffff'
  secondary-container: '#6c98ff'
  on-secondary-container: '#002f76'
  tertiary: '#5e5e5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#dadada'
  on-tertiary-container: '#5f5f5f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffe16d'
  primary-fixed-dim: '#e9c400'
  on-primary-fixed: '#221b00'
  on-primary-fixed-variant: '#544600'
  secondary-fixed: '#dae2ff'
  secondary-fixed-dim: '#b1c5ff'
  on-secondary-fixed: '#001946'
  on-secondary-fixed-variant: '#00419e'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f7fafd'
  on-background: '#181c1e'
  surface-variant: '#e0e3e6'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  button-text:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  canvas-padding: 24px
  stack-gap: 12px
---

## Brand & Style
The brand personality for the design system is energetic, precise, and visionary. It bridges the gap between high-fashion editorial and high-performance technology. The UI must feel like a professional tool—reliable and efficient—while maintaining the creative spark of the garment recognition process.

The chosen style is **Modern Corporate with a Creative Edge**. It utilizes the clarity of Minimalism to handle complex AI data, combined with a high-contrast palette to inject personality. The interface is defined by generous negative space, crisp structural lines, and purposeful motion. It aims to evoke a sense of "augmented creativity," where the user feels empowered by the AI's speed and accuracy.

## Colors
This design system employs a high-energy primary palette balanced by deep corporate tones. 

- **Primary (Vibrant Yellow):** Used for critical action points, drawing tools, and AI detection highlights. It signifies "active" intelligence and creative input.
- **Secondary (Deep Blue):** Used for navigation, structural headers, and primary buttons. It provides the grounding force for the application.
- **Tertiary (Pure Black):** Reserved for high-impact typography and garment classification labels.
- **Canvas/Neutral:** A cool-tinted light grey is used for the application background to ensure the vibrant yellow accents and high-fidelity garment images remain the focal point.

## Typography
The typography strategy creates a clear distinction between creative expression and technical data. 

- **Headlines:** Montserrat provides a bold, geometric presence that feels contemporary and architectural.
- **Body:** Inter is used for all functional text to ensure maximum legibility across dense data views.
- **Technical Labels:** JetBrains Mono is introduced for AI confidence scores, hex codes, and garment metadata, emphasizing the "recognition" and "data-processing" nature of the app.

## Layout & Spacing
The design system utilizes a **fluid grid** with a strictly enforced 4px baseline.

- **Mobile:** A 4-column grid with 16px margins. Drawing tools should be anchored to the bottom for thumb-reachability.
- **Desktop:** A 12-column grid. The central viewport is dedicated to the "Canvas," while prediction results and metadata sit in a fixed-width right-hand drawer (360px).
- **The Canvas:** The canvas area uses dynamic padding to ensure images never touch the edges of the viewport, maintaining a "gallery" feel.

## Elevation & Depth
Depth is achieved through **Tonal Layering** rather than traditional shadows.

- **Level 0 (Canvas):** The base layer is a neutral, non-distracting surface.
- **Level 1 (Panels):** Sidebars and toolbars use a subtle white surface with a 1px solid border (#E1E8ED).
- **Level 2 (Prediction Cards):** Cards containing AI results use a high-contrast white background with a sharp 2px "shadow" of the primary yellow color to denote selection.
- **Overlays:** Drawing tools and floating action buttons use a subtle backdrop blur (12px) when positioned over the canvas to maintain context while ensuring readability.

## Shapes
This design system uses **Soft (0.25rem)** roundedness to maintain a professional, precision-tool aesthetic. 

- **Inputs and Buttons:** 4px radius (Small) for a sharp, technical look.
- **Prediction Cards:** 8px radius (Large) to differentiate content containers from interface controls.
- **Tool Selection:** Active tools in the toolbar are indicated by a 100% circular (pill) background to make them immediately distinguishable from static icons.

## Components

### Drawing Tools
Tools (Pen, Lasso, Segment) are represented by outlined icons. When active, the icon container fills with the Primary Yellow. Interaction indicators (cursors) on the canvas should mirror the selected tool's color and shape.

### Prediction Cards
Cards must display the garment thumbnail, the recognized category (e.g., "Outerwear"), and a JetBrains Mono confidence score (e.g., "98.4%"). The selected card receives a 2px Deep Blue border.

### Buttons
- **Primary:** Deep Blue background with White text. Bold and authoritative.
- **Secondary:** White background with a 2px Deep Blue border.
- **Action/AI:** Primary Yellow background with Black text. Used specifically for "Process Image" or "Analyze" actions.

### Canvas Backgrounds
The canvas supports three modes:
1. **Neutral:** Default soft grey.
2. **Transparent:** Standard 8px checkerboard pattern for PNG workflows.
3. **Contrast:** Deep Blue for light-colored garment isolation.

### Input Fields
Minimalist styling with a bottom-only border that thickens and changes to Deep Blue on focus. Labels are always visible in the `label-code` style.