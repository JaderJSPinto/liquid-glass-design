# Liquid Glass Implementation Reference

## Core Tokens

Start with project-specific variables and tune from there:

```css
:root {
  --lg-bg: #eef7ff;
  --lg-ink: #102033;
  --lg-muted: rgba(16, 32, 51, 0.68);
  --lg-accent: #5b8cff;
  --lg-accent-2: #70d6ff;
  --lg-tint: rgba(255, 255, 255, 0.34);
  --lg-tint-strong: rgba(255, 255, 255, 0.52);
  --lg-border: rgba(255, 255, 255, 0.62);
  --lg-border-dark: rgba(32, 70, 110, 0.18);
  --lg-shadow: 0 20px 60px rgba(15, 38, 68, 0.22);
  --lg-shadow-tight: 0 10px 30px rgba(15, 38, 68, 0.16);
  --lg-blur: 22px;
  --lg-radius: 22px;
  --lg-radius-sm: 14px;
  --lg-focus: 0 0 0 3px rgba(91, 140, 255, 0.35);
}
```

Use darker tokens when the surrounding UI is dark:

```css
[data-theme="dark"] {
  --lg-bg: #071421;
  --lg-ink: #edf7ff;
  --lg-muted: rgba(237, 247, 255, 0.7);
  --lg-tint: rgba(17, 38, 62, 0.46);
  --lg-tint-strong: rgba(38, 70, 104, 0.58);
  --lg-border: rgba(214, 236, 255, 0.22);
  --lg-border-dark: rgba(0, 0, 0, 0.34);
  --lg-shadow: 0 24px 70px rgba(0, 0, 0, 0.38);
}
```

## Surface Recipe

```css
.lg-surface {
  position: relative;
  overflow: hidden;
  color: var(--lg-ink);
  background:
    linear-gradient(145deg, var(--lg-tint-strong), var(--lg-tint)),
    rgba(255, 255, 255, 0.18);
  border: 1px solid var(--lg-border);
  border-bottom-color: var(--lg-border-dark);
  border-radius: var(--lg-radius);
  box-shadow: var(--lg-shadow);
  backdrop-filter: blur(var(--lg-blur)) saturate(1.35);
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(1.35);
}

.lg-surface::before {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    radial-gradient(circle at 20% 0%, rgba(255, 255, 255, 0.62), transparent 28%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.28), transparent 34%);
  mix-blend-mode: screen;
  opacity: 0.68;
}

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .lg-surface {
    background: rgba(245, 250, 255, 0.94);
  }
}
```

## Controls

```css
.lg-button,
.lg-icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 40px;
  border: 1px solid var(--lg-border);
  border-radius: 999px;
  color: var(--lg-ink);
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.62), rgba(255, 255, 255, 0.28));
  box-shadow: var(--lg-shadow-tight), inset 0 1px 0 rgba(255, 255, 255, 0.56);
  backdrop-filter: blur(16px) saturate(1.25);
  -webkit-backdrop-filter: blur(16px) saturate(1.25);
  transition: transform 160ms ease, box-shadow 160ms ease, background 160ms ease;
}

.lg-button {
  gap: 8px;
  padding: 0 16px;
  font-weight: 650;
}

.lg-icon-button {
  width: 40px;
  padding: 0;
}

.lg-button:hover,
.lg-icon-button:hover {
  transform: translateY(-1px);
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.72), rgba(255, 255, 255, 0.36));
}

.lg-button:focus-visible,
.lg-icon-button:focus-visible,
.lg-input:focus {
  outline: none;
  box-shadow: var(--lg-shadow-tight), var(--lg-focus);
}
```

## Inputs And Search

```css
.lg-input {
  width: 100%;
  min-height: 42px;
  border: 1px solid var(--lg-border);
  border-radius: 999px;
  padding: 0 14px;
  color: var(--lg-ink);
  background: rgba(255, 255, 255, 0.32);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.52);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
}

.lg-input::placeholder {
  color: var(--lg-muted);
}
```

## Backgrounds

Liquid glass needs something to refract. Use restrained image, gradient mesh, or soft color fields behind glass. Avoid decorative blobs. Keep the background stable enough that text remains readable.

```css
.lg-stage {
  min-height: 100%;
  color: var(--lg-ink);
  background:
    radial-gradient(circle at 14% 12%, rgba(112, 214, 255, 0.45), transparent 30%),
    radial-gradient(circle at 84% 8%, rgba(91, 140, 255, 0.34), transparent 28%),
    linear-gradient(145deg, #e8f7ff 0%, #d7ecfb 42%, #eef7ff 100%);
}
```

## Motion

Use small, physical motion. Avoid long, floaty animations on admin pages.

```css
@media (prefers-reduced-motion: reduce) {
  .lg-button,
  .lg-icon-button {
    transition: none;
  }

  .lg-button:hover,
  .lg-icon-button:hover {
    transform: none;
  }
}
```

## Accessibility Checklist

- Use at least 4.5:1 contrast for body text and 3:1 for large text or icons.
- Add solid or stronger tinted backgrounds behind important text when placed over images.
- Keep focus rings visible on every interactive glass control.
- Use disabled states that reduce saturation and opacity but keep labels readable.
- Do not place destructive actions only inside soft glass styling. They need clear color and label treatment.

## Performance Checklist

- Limit full-screen `backdrop-filter`; prefer applying it to bounded panels.
- Avoid blur on hundreds of repeated table/list items.
- Keep animated blur, box-shadow, and filter changes rare.
- Provide `@supports not` fallback.
- Test on mobile hardware when the page has many glass surfaces.
