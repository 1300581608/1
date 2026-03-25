```markdown
# Design System Strategy: The Juicy Editorial

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Hyper-Vibrant Social Curator."** 

This system rejects the "sterile tech" look in favor of an aesthetic that feels "juicy," energetic, and intensely tactile—inspired by the high-velocity, visual-first nature of Xiaohongshu. We are moving away from the safe, muted palettes of the past toward a "Pop-Editorial" style. This is achieved through intentional asymmetry, overlapping elements that mimic physical scrapbooking, and a radical commitment to hyper-rounded geometry. The goal is to make every screen feel like a curated, shareable moment rather than a utility.

## 2. Colors: Tonal Depth & "No-Line" Logic
We utilize a high-contrast palette where **Berry Pink** drives the energy, **Sun-kissed Mango** provides warmth, and **Fresh Matcha** acts as a refreshing counterpoint.

### The "No-Line" Rule
To maintain a premium, editorial feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined through background shifts or tonal transitions. 
*   **Implementation:** Place a `surface-container-low` section directly against a `surface` background to create a clean, modern break without the "boxed-in" feel of traditional UI.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like scoops of gelato in a bowl.
*   **Nesting:** Use the surface-container tiers (`lowest` to `highest`) to define importance. An inner card should use `surface-container-highest` while sitting on a `surface-container-low` parent. This creates a soft, organic depth that feels "plump" and inviting.

### The "Glass & Gradient" Rule
Flat colors are for utilities; "Juicy" experiences require light.
*   **Signature Textures:** Apply subtle linear gradients (e.g., `primary` to `primary-container`) on hero CTAs to give them a 3D, "lickable" quality.
*   **Glassmorphism:** For floating navigation or overlays, use `surface` colors at 80% opacity with a `20px` backdrop-blur. This allows the vibrant brand colors to bleed through the interface, softening the edges of the experience.

## 3. Typography: The Bold & The Readable
The typography strategy pairs the expressive personality of **Plus Jakarta Sans** with the high-function readability of **Be Vietnam Pro**.

*   **Display & Headlines (Plus Jakarta Sans):** Used for "Pop" moments. These should be bold and tightly tracked. Use `display-lg` for hero statements to create a high-fashion editorial impact.
*   **Body & Labels (Be Vietnam Pro):** This modern sans-serif ensures that even at small sizes (`body-sm`), the energetic brand doesn't sacrifice usability.
*   **Hierarchy Note:** Use extreme scale differences. Pair a `display-md` headline with a `label-md` uppercase caption to create the "Social-Media Ready" editorial contrast.

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "software-like" for this brand. We use **Tonal Layering** to achieve lift.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. The slight shift in brightness provides a natural, soft lift.
*   **Ambient Shadows:** If a floating element is required (e.g., a "Add to Cart" FAB), use a shadow with a `32px` blur and `6%` opacity. Crucially, the shadow color must be a tint of `on-surface` (`#492137`), not pure black, to keep the shadows feeling warm and integrated.
*   **The "Ghost Border" Fallback:** If accessibility requires a border, use `outline-variant` at **15% opacity**. Never use a 100% opaque border.

## 5. Components: Softness & Energy

### Buttons
*   **Primary:** High-energy `primary` background with `on-primary` text. Use `full` (9999px) roundness.
*   **Secondary:** `secondary-container` with a subtle "Glass" blur effect.
*   **Interaction:** On tap/hover, the button should scale (1.05x) rather than just changing color, emphasizing the "Juicy" tactile nature.

### Chips (Flavors & Tags)
*   **Styling:** Use `full` roundness and `surface-container-high`. 
*   **Social Tags:** For "Trending" or "New" tags, use a gradient of `tertiary` to `tertiary-container` to pop against the pink background.

### Cards & Lists
*   **The No-Divider Rule:** Forbid 1px dividers. Use `1.5rem` (`6`) or `2rem` (`8`) vertical spacing from the Spacing Scale to separate content items.
*   **Asymmetric Layouts:** On product lists, offset every second card by `1rem` vertically to create a rhythmic, scrapbook-style flow.

### Input Fields
*   **Styling:** Pills, not boxes. Use `full` roundness and `surface-container-low` backgrounds. Labels should be `label-md` and placed with a `0.5rem` (`2`) inset from the left.

### Featured Component: The "Gelato Scoop" Carousel
A bespoke component for flavor browsing. Cards should have `xl` (3rem) corner radius, featuring large-scale `display-sm` typography that overlaps the edge of the card, breaking the grid and creating a high-energy social feel.

## 6. Do's and Don'ts

### Do:
*   **Do** use `full` roundness on almost everything to maintain the "Lush" friendly vibe.
*   **Do** overlap images and text to create a sense of depth and curated "chaos."
*   **Do** use the `Mango` and `Matcha` colors as vibrant accents against the `Berry Pink` primary surfaces.

### Don't:
*   **Don't** use black text. Always use `on-surface` (`#492137`) for a softer, premium deep-plum contrast.
*   **Don't** use sharp corners. Even `0.5rem` is too sharp; stick to `1rem` (`DEFAULT`) as your absolute minimum.
*   **Don't** use "Empty Space"—use "Active Space." If an area feels empty, fill it with a subtle `surface-tint` organic shape or a large, low-opacity brand element.