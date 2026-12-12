# P For Pizza (PFP) — Design System

## 1. Brand Identity
- **Brand Name:** P For Pizza
- **Short Mark / Logo:** **PFP**
- **Inspiration:** Natural pizza ingredients — tomato sauce, melted mozzarella, golden baked crust, oven brown, and fresh basil.

## 2. Color Tokens (`app/globals.css`)

### Light Theme
| Token | Hex | Ingredient Inspiration |
| --- | --- | --- |
| `--background` | `#FFF4E5` | Dough Cream |
| `--foreground` | `#2D180E` | Roasted Crust / Espresso |
| `--card` | `#FFFBF4` | Melted Mozzarella Cream |
| `--muted` | `#FBE8D0` | Toasted Dough |
| `--muted-foreground` | `#6B3A1E` | Oven Brown |
| `--border` | `#EED3B3` | Golden Crust Border |
| `--primary` | `#C94B16` | Burnt Orange / Tomato Sauce |
| `--accent` | `#F47B20` | Pizza Orange |
| `--crust` | `#D9A441` | Crust Gold |
| `--basil` | `#3F7D33` | Basil Green |

### Dark Theme (`.dark`)
| Token | Hex | Inspiration |
| --- | --- | --- |
| `--background` | `#140D09` | Deep Oven Charcoal |
| `--foreground` | `#FDF2E4` | Warm Cream Text |
| `--card` | `#1F140E` | Roasted Oven Brown |
| `--muted` | `#2D1D14` | Dark Crust |
| `--muted-foreground` | `#D4B499` | Warm Wheat |
| `--border` | `#3E281B` | Deep Crust Border |
| `--primary` | `#E25F1B` | Glowing Pizza Orange |
| `--accent` | `#F47B20` | Pizza Orange |

## 3. Typography (`app/layout.js`)
- **Display Font (`--font-fredoka` / `.font-display`):** `Fredoka` (weights 500, 600, 700) — used for Hero headings, section headings, auth card titles, and the `PFP` / `P For Pizza` logo.
- **UI & Body Font (`--font-jakarta` / `font-sans`):** `Plus Jakarta Sans` (weights 400–800) — used for subtitles, body copy, forms, buttons, navigation, and dashboard tables.
- **Monospace (`--font-geist-mono`):** `Geist Mono`.

## 4. Signature Animations
- **Hero Pizza (`components/hero/HeroPizzaAnimation.jsx`):** Layered SVG + Framer Motion composition. A 7-slice base pizza rotates continuously (`28s` linear loop) while a natural illustrated hand glides in from outside the composition, grabs the 8th slice from the center-to-rim slot, lifts it away, and resets smoothly. Respects `prefers-reduced-motion`.
- **Loading Pizza (`components/ui/LoadingPizza.jsx`):** Complete 8-slice pizza (no slice missing) rotating continuously (`3.2s` linear loop) ONLY during actual loading states (`app/loading.jsx`, `ProtectedRoute.jsx`, and data-loading states).
- **Skeleton Shimmer (`components/ui/skeleton.jsx` & `.pfp-skeleton`):** Warm cream/orange left-to-right shimmer in light mode and warm oven-brown shimmer in dark mode.
