# logr-shared

Shared brand assets, design tokens, and UI components for the Logr project suite.

## Structure

```
brand.json                — Colors, fonts, URLs, metadata
tailwind.snippet.css      — Tailwind theme config and utility class reference

assets/
  favicon.svg             — Favicon (amber beer glass, SVG)
  logo-filled.svg         — Filled beer glass with foam and bubbles
  logo-inline.svg         — Empty glass outline only

components/
  animated-glass.html     — Beer glass SVG with pour animation + bubbles
  animated-glass.css      — CSS animations for the beer glass (keyframes, reduced motion)
  animated-glass-discord.html — Beer glass with Discord logo inside
  nav.html                — Standard navigation bar pattern
  stat-card.html          — Numeric stat card (default + elevated variants)
  api-stats-bar.html      — API traffic stats bar (Open Brewery DB style)
  feature-card.html       — Feature highlight card with icon
  steps.html              — Numbered steps / "How It Works" pattern
```

## Usage

This is a **reference repo**, not a runtime dependency. Copy what you need.

### Assets
```bash
cp ../logr-shared/assets/favicon.svg public/favicon.svg
```

### Animated beer glass
1. Copy the SVG from `components/animated-glass.html` into your template
2. Include `components/animated-glass.css` in your styles (or inline it)
3. Wrap the SVG in a `<div class="group">` — the pour animation triggers on hover
4. For Blade templates, escape `@keyframes` as `@@keyframes`

### Tailwind theme
Copy the `@theme` block from `tailwind.snippet.css` into `resources/css/app.css`.

### Dark mode
Add class-based dark mode for manual toggle support:
```css
@custom-variant dark (&:where(.dark, .dark *));
```

### Font
```html
<link rel="preconnect" href="https://fonts.bunny.net">
<link href="https://fonts.bunny.net/css?family=figtree:400,500,600,700" rel="stylesheet" />
```

## Projects

| Project | Description |
|---------|-------------|
| logr-app | Self-hosted beer tracking app (Laravel/Livewire) |
| logr-pub | Public API, Discord bot, and beer database |
| logr-web | Marketing site at logr.beer |

## Brand rules

- **Primary color**: Amber `#f59e0b` (Tailwind `amber-500`)
- **Font**: Figtree (400, 500, 600, 700) via fonts.bunny.net
- **Logo**: Beer glass SVG — filled version as favicon, can be either for inline use
- **Dark mode**: Always support. Background: `gray-900`. Text: `gray-300`
- **Card style**: `rounded-xl` borders, `px-5 py-5` padding
- **Elevated card style**: `rounded-xl bg-white dark:bg-gray-800 shadow-sm ring-1 ring-gray-200 dark:ring-gray-800`
- **Stat numbers**: Always `text-amber-500` for emphasis
- **Button style**: `rounded-md` for CTAs, `rounded-full` for pills/tags
- **Links**: `text-amber-500 hover:text-amber-400 transition`
- **Discord CTA**: `bg-[#5865F2] hover:bg-[#4752C4]`
- **Body classes**: `antialiased font-[Figtree] bg-gray-50 dark:bg-gray-900 text-gray-700 dark:text-gray-300 min-h-screen`

## Accessibility (A11y)

All text must meet **WCAG AA** contrast requirements: 4.5:1 for normal text, 3:1 for large text (18px+ or 14px+ bold).

### Light mode (bg-gray-50, #f9fafb)

| Use | Class | Ratio | Status |
|-----|-------|-------|--------|
| Body text | `text-gray-700` | 5.5:1 | Pass |
| Headings | `text-gray-900` | 13.1:1 | Pass |
| Secondary text / labels | `text-gray-600` | 4.5:1 | Pass |
| Muted text / sub-labels | `text-gray-500` | 4.6:1 | Pass (barely) |
| Nav links | `text-gray-700` | 5.5:1 | Pass |
| Placeholders | `placeholder:text-gray-400` | N/A | Exempt |
| Primary accent | `text-amber-500` | 3.2:1 | Pass for large/bold text only |

### Dark mode (bg-gray-900, #111827)

| Use | Class | Ratio | Status |
|-----|-------|-------|--------|
| Body text | `text-gray-300` | 9.3:1 | Pass |
| Headings | `text-gray-100` | 15.4:1 | Pass |
| Secondary text / labels | `text-gray-400` | 5.8:1 | Pass |
| Nav links | `text-gray-400` | 5.8:1 | Pass |
| Primary accent | `text-amber-500` | 4.9:1 | Pass |

### Do NOT use (fails contrast)

| Combo | Ratio | Issue |
|-------|-------|-------|
| `text-gray-400` on light bg | 2.9:1 | Fails AA — use `text-gray-500` minimum |
| `text-gray-500 dark:text-gray-600` | — / 2.5:1 | Dark side fails — use `dark:text-gray-400` |
| `text-gray-300` on light bg | 2.1:1 | Fails — never use for readable text |
| `text-gray-600 dark:text-gray-600` | — / 2.5:1 | Dark side fails — use `dark:text-gray-400` |

### Rules

- All `dark:` text classes must be `gray-400` or lighter (numerically lower)
- All light mode text classes must be `gray-500` or darker (numerically higher)
- `text-amber-500` is only AA-compliant when used on large/bold text (stat numbers, headings) — do not use for small body text
- Always pair light and dark classes: `text-gray-600 dark:text-gray-400`, never standalone `text-gray-500` without a dark variant on elements visible in both modes
- Placeholder text (`placeholder:text-gray-400`) is exempt from contrast requirements
