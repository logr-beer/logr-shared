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
- **Dark mode**: Always support. Background: `black`. Text: `white/80`
- **Card style**: `rounded-xl` borders, `px-5 py-5` padding
- **Button style**: `rounded-md` for CTAs, `rounded-full` for pills/tags
- **Links**: `text-amber-500 hover:text-amber-400 transition`
- **Discord CTA**: `bg-[#5865F2] hover:bg-[#4752C4]`
- **Body classes**: `antialiased font-[Figtree] bg-gray-50 dark:bg-black text-black/80 dark:text-white/80 min-h-screen`
