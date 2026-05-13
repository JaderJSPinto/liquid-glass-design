---
name: liquid-glass-design
description: Design and implement polished liquid glass, frosted glass, and glassmorphism interfaces for web apps, WordPress plugins, admin pages, dashboards, landing pages, and prototypes. Use when Codex is asked to make UI look like liquid glass, HyperOS/iOS-style glass, translucent panels, glossy blurred controls, depth-rich mobile UI, glass cards, or premium translucent plugin pages while preserving accessibility, performance, and existing design-system conventions.
---

# Liquid Glass Design

## Purpose

Use this skill to turn a UI into a refined liquid glass interface without copying a specific leaked OS, vendor brand, or screenshot. Treat the reference as an aesthetic direction: translucent depth, soft highlights, refraction-like light, layered blur, and calm motion.

## Workflow

1. Inspect the app context first: framework, existing CSS tokens, component library, WordPress admin constraints, dark/light mode, and target users.
2. Decide whether liquid glass should be the whole visual system or an accent layer. Prefer accents for dense admin tools and full treatment for expressive dashboards, mobile-style views, hero sections, and prototypes.
3. Define tokens before styling components. Use shared CSS variables for blur, tint, border, shadow, radius, highlight, and motion.
4. Build glass as layers, not just opacity: background tint, backdrop blur, thin border, inset highlight, outer shadow, and optional noise/highlight overlay.
5. Validate contrast and usability. Text must stay readable on busy backgrounds; controls must have clear hover, focus, active, disabled, and loading states.
6. Verify performance. Avoid heavy blur on large scrolling areas or many repeated rows. Limit `backdrop-filter` to key surfaces and provide fallback backgrounds.

## Design Rules

- Use glass on meaningful surfaces: app shells, panels, floating toolbars, notifications, search bars, media controls, settings groups, modals, nav rails, and status widgets.
- Avoid glass on every element in dense plugin tables, forms, and long lists. Use quieter solid surfaces for repeated content.
- Keep borders subtle but visible: one light edge for dark backgrounds, one cool shadow edge for light backgrounds.
- Use real spacing and hierarchy. Glass does not replace layout.
- Prefer radii between 12px and 28px for expressive surfaces; use smaller radii when matching WordPress admin or existing enterprise UI.
- Do not rely on blur alone for separation. Combine tint, border, shadow, and spacing.
- Do not copy protected logos, OS branding, screenshots, or vendor-specific UI arrangements. Reinterpret the material language.

## WordPress Plugin Guidance

- Scope all styles under a plugin root class, for example `.astra-ls-admin` or `.my-plugin-page`, so the design does not leak into WordPress admin.
- Keep WordPress notices, core tables, update prompts, and destructive actions recognizable. Restyle containers and surrounding controls before restyling core affordances.
- Respect the admin color scheme where possible by mapping plugin tokens from CSS variables.
- Use glass for plugin dashboards, license status cards, settings panels, activation flows, onboarding, and premium feature previews.
- Prefer normal solid rows for `wp-list-table` style data. If glass is used there, apply it to a containing panel rather than every row.

## Implementation

For detailed CSS tokens and component recipes, read `references/implementation.md`.

When a project needs a quick starter file, copy or adapt `assets/liquid-glass.css`. Always rename the root scope and integrate it with the local build system instead of dropping global CSS into a production app.

## Quality Bar

Before finishing UI work with this skill:

- Check at desktop and mobile widths.
- Check text contrast on the busiest background region.
- Confirm focus rings are visible.
- Confirm reduced motion is respected.
- Confirm fallback styling exists for browsers without `backdrop-filter`.
- For frontend apps, run the app and inspect with the browser when practical.
