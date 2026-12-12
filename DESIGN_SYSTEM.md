# P For Pizza (PFP) — Design System

## 1. Brand Identity
- **Brand Name:** P For Pizza
- **Short Mark / Logo:** **PFP**
- **Inspiration:** Natural pizza ingredients — tomato sauce, melted mozzarella, golden baked crust, oven brown, and fresh basil.

## 2. Color Tokens (`app/globals.css`)

### Light Theme
| Token | Hex | Role |
| --- | --- | --- |
| `--background` | `#FAF7F2` | Warm Alabaster |
| `--foreground` | `#181310` | Deep Espresso |
| `--card` | `#FFFFFF` | Pure White Card |
| `--muted` | `#F1ECE4` | Warm Stone |
| `--muted-foreground` | `#6E5E54` | Oven Taupe |
| `--border` | `#E7DFD5` | Subtle Crust Border |
| `--primary` | `#DF461C` | Neapolitan Brick-Orange |
| `--accent` | `#F59E0B` | Cheddar Amber |
| `--crust` | `#D9A441` | Crust Gold |
| `--basil` | `#2E6F40` | Fresh Basil |

### Dark Theme (`.dark`)
| Token | Hex | Role |
| --- | --- | --- |
| `--background` | `#110E0C` | Deep Charcoal |
| `--foreground` | `#F8F4EE` | Warm Cream Text |
| `--card` | `#1B1613` | Espresso Card |
| `--muted` | `#261F1B` | Dark Roast |
| `--muted-foreground` | `#B8ABA1` | Warm Taupe |
| `--border` | `#332924` | Espresso Border |
| `--primary` | `#F05A28` | Vibrant Brick-Orange |
| `--accent` | `#F59E0B` | Cheddar Amber |

## 3. Typography (`app/layout.js`)
- **Display Font (`--font-chewy` / `.font-display`):** `Chewy` — playful, hand-lettered pizza-shop display font for hero/section headings and the `P For Pizza` logo.
- **UI & Body Font (`--font-jakarta` / `font-sans`):** `Plus Jakarta Sans` — clean, modern sans-serif for subtitles, body copy, forms, buttons, navigation, and dashboards.
- **Interactive Hover Wipe (`.pfp-hover-wipe`):** Smooth left-to-right color sweep on headings and navigation links.

## 4. Signature Animations
- **Hero Pizza (`components/hero/HeroPizzaAnimation.jsx`):** Layered SVG + Framer Motion composition. A 7-slice base pizza rotates continuously (`28s` linear loop) while a natural illustrated hand glides in from outside the composition, grabs the 8th slice from the center-to-rim slot, lifts it away, and resets smoothly. Respects `prefers-reduced-motion`.
- **Loading Pizza (`components/ui/LoadingPizza.jsx`):** Complete 8-slice pizza (no slice missing) rotating continuously (`3.2s` linear loop) ONLY during actual loading states (`app/loading.jsx`, `ProtectedRoute.jsx`, and data-loading states).
- **Skeleton Shimmer (`components/ui/skeleton.jsx` & `.pfp-skeleton`):** Warm cream/orange left-to-right shimmer in light mode and warm oven-brown shimmer in dark mode.
