# Liquid Glass Design

Reusable implementation notes, CSS starters, and a Codex skill for building polished liquid glass interfaces in web pages, dashboards, and WordPress plugin admin screens.

This project is inspired by modern frosted and liquid glass UI systems, but it is not a clone of any vendor theme, operating system, leaked design, or brand.

## What's Included

- `assets/liquid-glass.css`: starter CSS tokens and reusable glass components.
- `references/implementation.md`: practical implementation guide with recipes, accessibility checks, and performance guidance.
- `skill/SKILL.md`: Codex skill that can be installed locally and invoked as `$liquid-glass-design`.

## Best Use Cases

- WordPress plugin dashboards
- License activation and account pages
- Settings panels
- Premium feature previews
- Floating toolbars and search bars
- Web app dashboards
- Mobile-inspired admin interfaces
- Landing page sections that need a premium translucent look

For dense tables, logs, long forms, and repeated rows, use the glass treatment around the container instead of applying blur to every row.

## Quick CSS Usage

Copy `assets/liquid-glass.css` into your project, then scope it under your own app or plugin root class before production use.

Example WordPress admin wrapper:

```html
<div class="wrap my-plugin-admin lg-stage">
  <section class="lg-surface">
    <h1>License Manager</h1>
    <p>Your license is active and synced.</p>
    <button class="lg-button">Manage license</button>
  </section>
</div>
```

For WordPress plugins, avoid global selectors. Prefer a root namespace:

```css
.my-plugin-admin .lg-surface {
  /* glass styles */
}
```

## Install The Codex Skill

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse -Force ".\skill" "$env:USERPROFILE\.codex\skills\liquid-glass-design"
```

Then ask Codex:

```text
Use $liquid-glass-design to redesign this WordPress plugin admin page with a liquid glass UI.
```

## Design Principles

- Use glass as a material system, not just opacity.
- Combine tint, blur, border, inset highlight, shadow, and spacing.
- Preserve readability on busy backgrounds.
- Keep WordPress admin affordances recognizable.
- Respect reduced motion.
- Provide fallbacks for browsers without `backdrop-filter`.
- Avoid copying vendor UI, logos, brand language, or leaked screenshots.

## Accessibility And Performance

Before shipping, check:

- Text contrast on the busiest background.
- Focus rings on all interactive controls.
- Mobile layout and touch targets.
- Reduced motion behavior.
- Browser fallback for `backdrop-filter`.
- Scroll performance on pages with many surfaces.

## License

MIT
