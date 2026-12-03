# Accessibility reference (WCAG 2.2)

From `modern-web-design` `references/accessibility_guide.md` (freshtechbro/claudedesignskills, MIT). Corrected and trimmed to what `web-design` doesn't already cover in `audit.md`, `harden.md`, `interaction-design.md` and `adapt.md`. Corrections marked **[merged]**; the full list is in `MERGE-LOG.md`.

**Baseline: WCAG 2.2 Level AA.** AAA items are targets where practical, not requirements. **[merged]** The source titled itself "AAA compliance" and mislabeled several levels.

## 1. Quick reference (levels checked against WCAG 2.2)

| Criterion | Level | Requirement |
|---|---|---|
| 1.1.1 Non-text content | A | Text alternatives for meaningful images; `alt=""` for decorative ones |
| 1.3.1 Info and relationships | A | Real headings, lists, tables, labels, landmarks |
| 1.4.1 Use of color | A | Color is never the only signal (add text, icon or pattern) |
| 1.4.3 Contrast (minimum) | AA | 4.5:1 text; 3:1 large text (≥ 24px, or ≥ 18.66px bold) |
| 1.4.4 Resize text | AA | Usable at 200% text zoom |
| 1.4.6 Contrast (enhanced) | AAA | 7:1 text; 4.5:1 large text |
| 1.4.10 Reflow | AA | No two-direction scrolling at 320 CSS px wide |
| 1.4.11 Non-text contrast | AA | 3:1 for UI component boundaries, focus indicators, meaningful graphics |
| 1.4.12 Text spacing | AA | **[merged]** Nothing breaks when *users* set line-height 1.5, paragraph spacing 2×, letter-spacing 0.12em, word-spacing 0.16em. It's a robustness test, not author minimums. |
| 1.4.8 Visual presentation | AAA | Line length ≤ 80 chars, line-height ≥ 1.5 in paragraphs, no justified text |
| 2.1.1 Keyboard | A | Everything works from the keyboard |
| 2.1.2 No keyboard trap | A | Focus can always leave (dialogs trap focus *while open* and release it) |
| 2.3.1 Three flashes | A | Nothing flashes more than 3 times per second |
| 2.3.3 Animation from interactions | AAA | Motion triggered by interaction can be disabled (reduced-motion) |
| 2.4.1 Bypass blocks | A | Skip link or landmarks |
| 2.4.3 Focus order | A | Order follows meaning |
| 2.4.7 Focus visible | AA | Visible focus indicator |
| 2.4.11 Focus not obscured (minimum) | AA | Sticky headers / banners don't hide the focused element |
| 2.4.13 Focus appearance | AAA | Indicator ≥ 2px perimeter-equivalent area, 3:1 change |
| 2.5.5 Target size (enhanced) | AAA | 44×44 CSS px |
| 2.5.8 Target size (minimum) | AA | **[merged]** 24×24 CSS px (or enough spacing). The source gave only the AAA 44px figure and omitted this AA criterion; `web-design` uses 44px as its own standard, which exceeds AA. |
| 3.3.1 Error identification | A | Errors described in text |
| 3.3.2 Labels or instructions | A | Every input has a visible label |
| 3.3.8 Accessible authentication | AA | No cognitive tests to log in; allow paste and password managers |
| 4.1.2 Name, role, value | A | Custom controls expose name, role, state |
| 4.1.3 Status messages | AA | Status updates announced without moving focus |

## 2. Contrast

Check with a real tool (WebAIM Contrast Checker, browser DevTools, Stark). The formula uses WCAG relative luminance with linearization threshold 0.04045. **[merged]** The source's example values were wrong: `#666666` on white is 5.7:1 (not 7.3:1), and `oklch(40% 0 0)` is not `#666666`. Measure every pair; don't trust comments.

Color vision: never red/green as the only difference; test with DevTools > Rendering > Emulate vision deficiencies.

## 3. Keyboard and focus

**Focus styles [merged]:** never remove outlines globally. The source's `*:focus { outline: none }` breaks focus for any element without a custom style.

```css
:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}
/* Only remove the default ring where :focus-visible handles it */
```

**Skip link:**

```html
<a href="#main" class="skip-link">Skip to main content</a>
...
<main id="main" tabindex="-1">...</main>
```

```css
.skip-link {
  position: absolute;
  inset-inline-start: 0.5rem;
  inset-block-start: 0.5rem;
  transform: translateY(-200%);
  padding: 0.5rem 1rem;
  background: var(--color-ink);
  color: var(--color-surface);
  z-index: var(--z-tooltip);
}
.skip-link:focus-visible { transform: none; }
```

**Tab order:** follow the DOM; never `tabindex` > 0; `tabindex="-1"` only for programmatic focus targets.

**Dialogs [merged]:** prefer the native element. It gives focus containment, Escape to close and an inert background.

```html
<dialog id="contact" aria-labelledby="contact-title">
  <h2 id="contact-title">Contact</h2>
  ...
  <button type="button" data-close>Close</button>
</dialog>
```

```js
const dialog = document.getElementById('contact');
const opener = document.querySelector('[data-open-contact]');
opener.addEventListener('click', () => dialog.showModal());
dialog.querySelector('[data-close]').addEventListener('click', () => dialog.close());
dialog.addEventListener('close', () => opener.focus());   // return focus
```

Without `<dialog>`: move focus in on open, set `inert` on the rest of the page, close on Escape, return focus to the trigger on close.

**Composite widgets** (tabs, listbox, menus in apps): arrow keys move within, Tab leaves; Home/End jump. **[merged]** Site navigation is links plus disclosure buttons, not `role="menu"`; reserve menu roles for application-style menus.

## 4. Screen readers

- Use native landmarks (`header`, `nav`, `main`, `aside`, `footer`). **[merged]** Adding `role="banner"` etc. to them is redundant. Label repeated landmarks (`<nav aria-label="Footer">`).
- Icon-only buttons need an accessible name (`aria-label` or visually hidden text); icons inside labeled buttons get `aria-hidden="true"`.
- **Live regions [merged]:** `role="status"` (polite) for progress and results; `role="alert"` (assertive) for errors that need attention now. Don't add `aria-live` on top of those roles. The region must exist in the DOM before its text changes.
- **Disclosure / accordion:** a `button` inside the heading, `aria-expanded`, `aria-controls`, panel toggled with `hidden`. `role="region"` on panels only when there are few (≤ 6).
- **Tabs:** `role="tablist"`, `tab` with `aria-selected` and `aria-controls`, `tabpanel` with `aria-labelledby`; every referenced `id` must exist; arrow keys between tabs.
- **Alt text:** describe content or function, not "image of"; keep it short; complex images get a visible or linked long description. **[merged]** `longdesc` is obsolete; `role="presentation"` is redundant on `alt=""` images.

## 5. Forms

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email" required
       aria-describedby="email-hint" aria-invalid="false">
<p id="email-hint">We only use it to reply.</p>
<p id="email-error" class="error" hidden>Enter an email address like name@example.com.</p>
```

On error: set `aria-invalid="true"`, show the error, add its id to `aria-describedby` (keep the hint id too), and move focus to the first invalid field on submit. Mark required fields visibly in text ("required"); the `required` attribute already exposes it, so `aria-required` is redundant on native inputs.

## 6. Mobile and zoom

- **[merged]** Viewport: `<meta name="viewport" content="width=device-width, initial-scale=1">`. Don't set `maximum-scale` or `user-scalable=no`.
- Don't rely on hover; offer alternatives to complex gestures (multi-finger, long-press, drag).
- Enlarge small hit areas with padding or a positioned `::before` (the parent needs `position: relative`).

## 7. Motion

Use a tiered reduced-motion approach (remove large movement, keep meaning) rather than a global kill switch. **[merged]** The source's blanket `* { animation-duration: 0.01ms !important }` also breaks loading indicators and JS that waits for `animationend`. Details: the `web-motion-performance` skill (`reduced-motion.md`); `web-design` motion rules.

Avoid by default for vestibular safety: large parallax, continuous rotation, big zooms, perspective swings.

## 8. Testing

**Automated** (catches roughly a third of issues): axe DevTools, Lighthouse, WAVE; CLI:

```bash
npx pa11y https://example.com
npx @axe-core/cli https://example.com
```

**Manual checklist:**
- [ ] Tab through everything; visible focus; logical order; nothing hidden behind sticky bars
- [ ] Enter / Space activate; Escape closes; arrows inside widgets
- [ ] 200% zoom and 320px width: no loss, no sideways scroll
- [ ] Text-spacing override (1.4.12) doesn't clip text
- [ ] Contrast of text, controls, focus rings
- [ ] Color-vision emulation
- [ ] Reduced motion on: meaning kept, large motion gone
- [ ] Screen reader pass: headings list, landmarks, form errors, live updates

**Screen reader keys** (VO = Control + Option):

| Reader | Toggle | Headings | Other |
|---|---|---|---|
| VoiceOver (macOS) | Cmd + F5 | VO + Cmd + H | Rotor: VO + U |
| NVDA (Windows) | Ctrl + Alt + N | H | Landmarks: D; read all: Insert + Down |
| JAWS (Windows) | - | H | Headings list: Insert + F6; links list: Insert + F7 |

**[merged]** Dropped from the source: font recommendations (Inter, Roboto, Open Sans, Lora, Comic Sans claim); fonts are chosen in `web-design` `brand.md`. Atkinson Hyperlegible is a reasonable option when legibility is the brief.
