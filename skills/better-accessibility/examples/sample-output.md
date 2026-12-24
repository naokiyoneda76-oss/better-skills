# Sample output — better-accessibility

What this skill produces: an accessibility review of real markup, where every
finding cites the WCAG 2.2 criterion it breaks, plus the fixed markup.
The snippet below is a fictional settings form.

## Before

```html
<div class="settings">
  <span>Email address</span>
  <input type="text" id="email">
  <div class="btn" onclick="save()">Save</div>
  <div class="icon-btn" onclick="closeSettings()">
    <svg><!-- × glyph --></svg>
  </div>
  <p class="hint">We will never share your email.</p>
</div>

<style>
  :focus { outline: none; }
  .hint { color: #9aa0a6; font-size: 12px; } /* on white: 2.6:1 */
</style>
```

## Findings

| # | Problem | WCAG 2.2 criterion |
|---|---------|--------------------|
| 1 | The "Save" control is a `<div>` with a click handler: not focusable, no role, no keyboard operation | 2.1.1 Keyboard; 4.1.2 Name, Role, Value |
| 2 | The close control has no accessible name (icon only, no label) | 4.1.2 Name, Role, Value |
| 3 | The visible "Email address" text is not programmatically associated with the input (no `<label for>`) | 1.3.1 Info and Relationships; 3.3.2 Labels or Instructions |
| 4 | `:focus { outline: none; }` removes the focus indicator with no replacement | 2.4.7 Focus Visible |
| 5 | Hint text `#9aa0a6` on white measures 2.6:1, below the 4.5:1 minimum for text of this size | 1.4.3 Contrast (Minimum) |

## After

```html
<form class="settings">
  <label for="email">Email address</label>
  <input type="email" id="email" name="email" autocomplete="email"
         aria-describedby="email-hint">
  <p class="hint" id="email-hint">We will never share your email.</p>
  <button type="submit">Save</button>
  <button type="button" aria-label="Close settings">
    <svg aria-hidden="true"><!-- × glyph --></svg>
  </button>
</form>

<style>
  /* Browser default focus indicator kept; no outline removal. */
  .hint { color: #5f6368; font-size: 12px; } /* on white: 6.0:1 */
</style>
```

What changed, in the skill's terms: native elements first (`<button>`,
`<label>`) instead of ARIA workarounds; the focus indicator is the browser's
own rather than a custom rebuild; the hint is tied to the field with
`aria-describedby` so it is announced with the control.

---

Sample prepared for this redistribution package (2026-12-24), following the
sample specification recorded when this skill was selected for free release.
The skill itself is by Jakub Krehel — see `../LICENSE` and `../README.md`.
