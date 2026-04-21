# Design System Specification: The Architectural Monolith

## 1. Overview & Creative North Star
**Creative North Star: The Architectural Monolith**
This design system is built to evoke the precision of master carpentry and the clarity of high-end glazing. We are moving away from the "template" aesthetic of the 2020s toward a "2026 Modern" editorial feel. This is achieved through **intentional asymmetry**, high-contrast typography scales, and a layout that breathes through massive negative space. 

The experience should feel like a curated architectural gallery—authoritative, silent, and premium. We break the grid by allowing elements to overlap slightly, mimicking the way light and shadow interact with physical structures.

## 2. Colors & Tonal Depth
The palette is rooted in an obsidian void, utilizing high-energy accents to guide the user's eye through the "architectural" space.

### The Palette
- **Primary Background:** `surface` (#131313) / `surface-container-lowest` (#0E0E0E)
- **The Core Accent:** `primary-container` (#FF6B00) – This is our "High-Energy Orange." Use it sparingly for maximum impact.
- **Surface Hierarchy:** 
    - `surface-container-low` (#1C1B1B)
    - `surface-container` (#201F1F)
    - `surface-container-high` (#2A2A2A)

### The "No-Line" Rule
Sectioning must **never** be defined by 1px solid borders. Boundaries are created through background color shifts. To separate a testimonial section from a gallery, transition from `surface` to `surface-container-low`. This creates a sophisticated "carved" look rather than a "pasted" look.

### The "Glass & Gradient" Rule
To elevate the UI beyond flat design:
- **Glassmorphism:** Floating navigation bars or modal overlays must use `surface-variant` at 60% opacity with a `24px` backdrop-blur. 
- **Signature Textures:** Main Action buttons should utilize a subtle linear gradient from `primary` (#FFB693) to `primary-container` (#FF6B00) at a 135-degree angle to add "soul" and dimension.

## 3. Typography
We utilize a high-contrast pairing to reflect both technical precision and human readability.

| Level | Token | Font | Size | Case | Tracking |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Space Grotesk | 3.5rem | Sentence | -0.02em |
| **Headline** | `headline-lg` | Space Grotesk | 2.0rem | Sentence | -0.01em |
| **Title** | `title-lg` | Manrope | 1.375rem | Sentence | 0 |
| **Body** | `body-lg` | Manrope | 1.0rem | Sentence | 0 |
| **Label** | `label-md` | Manrope | 0.75rem | Uppercase | 0.1em |

**Editorial Direction:** Use `display-lg` for hero statements, allowing the text to overlap imagery or transition zones to create depth. Space Grotesk provides a "blueprint" feel, while Manrope ensures the technical details of window specs remain legible.

## 4. Elevation & Depth
In this system, depth is a physical property. We use **Tonal Layering** instead of shadows wherever possible.

- **The Layering Principle:** Place a `surface-container-high` card on a `surface-container-low` background. The delta in brightness creates a natural "lift."
- **Ambient Shadows:** For floating elements (e.g., a "Request Quote" modal), use a shadow with a 64px blur, 0px offset, and 6% opacity of the `on-surface` color (#E5E2E1). This mimics natural light dispersion through a window.
- **The Ghost Border:** If a boundary is required for accessibility, use the `outline-variant` (#5A4136) at 20% opacity. It should be felt, not seen.

## 5. Components

### Buttons (Energy CTAs)
- **Primary:** Background: `primary-container` gradient. Text: `on-primary-fixed` (#351000). Shape: `md` (0.375rem).
- **Secondary:** Background: Transparent. Border: `Ghost Border`. Text: `on-surface`.
- **Interaction:** On hover, the primary button should "glow" by increasing the shadow spread of a tinted orange shadow.

### Cards (The Material Showcase)
- **Style:** No borders. Background: `surface-container-low`.
- **Image:** Full-bleed at the top with a subtle 4px corner radius (`lg`).
- **Spacing:** Use 32px (`2rem`) internal padding to maintain the "High-End Editorial" feel.

### Input Fields (The Precision Input)
- **Style:** Minimalist. Only a bottom border using `outline-variant` at 40% opacity.
- **Active State:** The bottom border transforms into a 2px `primary-container` (Orange) line. Label shifts to `label-sm` and moves above the line.

### Imagery & Media
- All architectural imagery must be high-contrast with deep blacks to blend into the `surface-container-lowest` background. 
- Use **Asymmetrical Cropping**: One side of the image should be flush with the screen edge, while the other respects the container margin.

## 6. Do's and Don'ts

### Do:
- **Do** use `display-lg` typography as a decorative element, partially obscured or overlapping sections.
- **Do** use `surface-container-highest` for small "Overline" labels (e.g., "COLLECTION 2026") to create a pill-like tag without a stroke.
- **Do** leverage whitespace as a functional element to separate disparate ideas.

### Don't:
- **Don't** use pure white (#FFFFFF). Use `on-surface` (#E5E2E1) to keep the "obsidian" mood intact.
- **Don't** use standard 1px dividers. If you need to separate content, use a 48px vertical gap.
- **Don't** use rounded corners above `0.75rem`. This system is about "Precise Line Work"—excessive roundness kills the architectural authority.
