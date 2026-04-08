# Design System Document: The Bifrost Protocol

## 1. Overview & Creative North Star
**Creative North Star: "The Celestial Sentinel"**

This design system moves away from the sterile, modular "SaaS" look and toward an editorial, otherworldly experience. It is inspired by the transition between realms—where cosmic permanence meets the shifting, ephemeral nature of the Aurora Borealis. 

We achieve a "High-End Editorial" feel by rejecting the standard grid in favor of **intentional asymmetry** and **tonal depth**. The UI should not feel like a collection of boxes, but rather a view through a telescope or a gaze into a dark, starlit pool. We use wide tracking, generous vertical rhythm, and overlapping elements to create a sense of scale that feels both ancient and futuristic.

---

## 2. Colors & Atmospheric Surface
The palette is rooted in the deep void of space (`background: #0a0e14`), punctuated by the "Bifrost Light" of our primary teal and secondary violet.

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through:
1.  **Background Shifts:** Transitioning from `surface` to `surface-container-low`.
2.  **Tonal Transitions:** Using gradients to bleed one section into another.
3.  **Negative Space:** Utilizing the spacing scale to create "implied containers."

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers of obsidian and frosted glass.
*   **Base:** `surface` (#0a0e14)
*   **Secondary Content Areas:** `surface-container` (#151a21)
*   **Elevated Modules:** `surface-container-high` (#1b2028)
*   **Nesting Logic:** Place a `surface-container-lowest` (#000000) card inside a `surface-container-low` section to create a "well" or "inset" effect, suggesting depth without a single drop shadow.

### Signature Textures & The Glass Rule
To capture the "shifting color" vibe, use **Glassmorphism** for floating elements (modals, dropdowns, navigation bars).
*   **Value:** `surface_variant` at 60% opacity with a `24px` backdrop-blur.
*   **Gradients:** Main CTAs must use a linear gradient (135°) from `primary` (#59fdc3) to `primary_container` (#08d29b) to provide a "soul" that a flat hex code cannot achieve.

---

## 3. Typography: The Space Grotesk Scale
Space Grotesk’s geometric quirks provide a "techno-mystical" aesthetic. We lean into extreme scale contrasts to drive the editorial feel.

*   **Display (Lg/Md):** Use for "Hero" moments. Set with `-0.02em` letter spacing. These should often be placed with intentional asymmetry (e.g., left-aligned with a massive right margin).
*   **Headlines:** Used to anchor sections. Pair these with a subtle `secondary` (#b594fc) color for a cosmic tint.
*   **Body (Lg/Md):** Keep `on_surface` (#f1f3fc) at 90% opacity to ensure the text feels integrated into the dark background, rather than floating harshly on top.
*   **Labels:** Always uppercase with `0.1em` letter spacing. This provides a "military-grade" sentinel precision to the mystical theme.

---

## 4. Elevation & Depth
We convey hierarchy through **Tonal Layering** rather than traditional structural lines.

*   **The Layering Principle:** Stack `surface-container` tiers. A `surface-container-highest` element represents the "bridge" (closest to the user), while `surface-dim` represents the "void."
*   **Ambient Shadows:** If a shadow is required for a floating state, use the `on_surface` color at 6% opacity with a `48px` blur. It should look like a glow-cast, not a shadow.
*   **The Ghost Border:** If accessibility requires a stroke, use `outline_variant` at 15% opacity. Never use 100% opaque borders.
*   **Iridescent Accents:** Use a 1px "Top Border" on elevated cards using a `primary` to `secondary` linear gradient at 30% opacity. This mimics a light-catch on a glass edge.

---

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `on_primary` text, `DEFAULT` (4px) roundedness. No border.
*   **Secondary:** Ghost style. No fill, `outline` border at 20% opacity. On hover, transition to 100% `secondary` text color.
*   **Tertiary:** Text only in `primary_dim`. High-tracking uppercase labels.

### Cards & Modules
*   **Rule:** Forbid divider lines. Separate content using `surface_container_low` for the card body and `surface_container_highest` for the header/footer areas.
*   **Interaction:** On hover, cards should subtly shift from `surface_container` to `surface_bright`.

### Input Fields
*   **Style:** Minimalist "Underline" style or a solid `surface_container_lowest` block.
*   **Active State:** The bottom border glows with a `primary` (#59fdc3) 2px line and a soft `3px` outer glow (bloom).

### The "Heimdall" Navigation (Custom Component)
*   A vertical or horizontal bar using the Glassmorphism rule. It should feel detached from the screen edges (floating) with `xl` (12px) roundedness.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use "Aurora Blurs": Large, 300px+ diameter soft circles of `primary` and `secondary` colors at 5% opacity in the background to create atmospheric depth.
*   **Do** embrace wide margins. Let the content breathe like the vacuum of space.
*   **Do** use asymmetrical layouts (e.g., a 2-column grid where the left is 30% and the right is 70%).

### Don’t:
*   **Don’t** use pure white (#FFFFFF). Only use `on_background` (#f1f3fc) to maintain the "Soft White" mystical vibe.
*   **Don’t** use standard "Material Design" shadows. They are too earthy and heavy for this celestial theme.
*   **Don’t** use 90-degree sharp corners. Stick to the `DEFAULT` (4px) or `lg` (8px) scales to keep the "hewn stone/glass" feel.