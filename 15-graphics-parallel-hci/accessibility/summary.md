# Accessibility: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What are the four principles? | Perceivable, Operable, Understandable, Robust (POUR) |
| Which level is usually targeted? | WCAG 2.2 level AA; check what your project requires |
| Button or link? | `button` does something; `a href` goes somewhere |
| Minimum text contrast (AA)? | 4.5:1 normal, 3:1 large text |
| What does an image need? | `alt` describing its purpose; `alt=""` if purely decorative |
| What does a form field need? | A visible, programmatically connected `label` |
| First rule of ARIA? | Do not use it if native HTML already does the job |
| Quickest manual test? | Unplug the mouse and complete the main task |
| What does a screen reader use? | Roles, names and states in the accessibility tree |
| Can a tool certify a page? | No. Automated checks find a subset; people must test |

## Pitfalls

- Averaging raw RGB values and calling it brightness.
- Rounding 4.48 up to 4.5.
- Testing only the default state and forgetting hover, focus, disabled and error states.
- Positive `tabindex` to "fix" order instead of fixing the document order.
- `role="button"` without keyboard handling.
- Opening a dialog and leaving focus behind it.

## Self-check

- **What do the letters in POUR stand for?** Perceivable, Operable, Understandable, Robust.
- **Why are sRGB values linearised before weighting?** The stored numbers are not proportional to emitted light, so weighting them directly gives the wrong brightness.
- **What are the AA contrast minimums for text?** 4.5:1 for normal text and 3:1 for large text (18 point, or 14 point bold).
- **What is the difference between `alt=""` and no `alt`?** `alt=""` marks a decorative image to be skipped; a missing attribute may lead to the file name being read.
- **Why is colour alone not enough to show an error?** Some people cannot tell the colours apart, and others do not see the colour at all, for example with a screen reader.
- **What does a heading outline give a screen reader user?** A table of contents that can be jumped through.
- **What does `tabindex="-1"` do?** Removes the element from the Tab order while allowing focus from code.
- **What should happen to focus when a modal dialog closes?** It returns to the control that opened the dialog, or another sensible place if that is gone.
- **What three things does a screen reader usually report about a control?** Role, name and state.
- **Does `role="button"` make a `div` work with Enter?** No. ARIA adds no behaviour.
- **Why can `aria-hidden="true"` on a focusable element be harmful?** Focus lands on something the screen reader has been told does not exist.
- **Why use a polite live region for search results rather than an alert?** It waits for a suitable pause instead of interrupting.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Accessible Structure, Colour And Contrast](01-structure-colour-and-contrast.md) · [Keyboard, Screen Readers, ARIA And A Tiny Checker](02-keyboard-screen-readers-and-a-checker.md)
