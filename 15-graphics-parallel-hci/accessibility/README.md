# Accessibility

Accessibility means that people with different bodies, senses, devices and situations can use what you build. Most of it is ordinary good engineering, decided early, rather than a special feature added at the end.

## Detailed lessons

- [Accessible structure, colour and contrast](01-structure-colour-and-contrast.md): POUR, semantic HTML, text alternatives, forms, and computing contrast ratios in Python
- [Keyboard, screen readers, ARIA and a tiny checker](02-keyboard-screen-readers-and-a-checker.md): focus order, accessible names, ARIA cautions, dialogs, and a checker built on `html.parser`

The rest of this page is the concept overview and quick reference.

## 1. Who it is for

Think of a building with a ramp beside the stairs. Wheelchair users need it, and it also helps someone with a pram, a delivery trolley or a sprained ankle. Software is the same: a change made for one group usually helps many.

| Situation | Permanent example | Temporary or situational example | What helps |
|---|---|---|---|
| Seeing | blindness, low vision, colour vision deficiency | glare on a phone screen | screen reader support, zoom, contrast, not relying on colour |
| Hearing | deafness, hearing loss | a noisy train | captions, transcripts, visual alerts |
| Moving | tremor, paralysis, limb difference | a broken arm, holding a baby | keyboard support, large targets, voice control |
| Thinking | dyslexia, attention or memory differences | tiredness, stress | plain language, clear steps, helpful errors |
| Seizures and balance | photosensitive epilepsy, vestibular disorders | motion sickness | no rapid flashing, reduced motion |

**Assistive technology** is the software or hardware people use to operate a computer in their own way: screen readers, screen magnifiers, switch devices, voice control, braille displays.

## 2. POUR: the four principles

The **Web Content Accessibility Guidelines (WCAG)** from the W3C group their requirements under four principles. This page refers to **WCAG 2.2**. Check the current text before relying on any detail.

| Principle | Question to ask | Example failure |
|---|---|---|
| **Perceivable** | Can every user sense the information? | an image of a chart with no text alternative |
| **Operable** | Can every user work the controls? | a menu that opens only on mouse hover |
| **Understandable** | Is it clear what happens and what went wrong? | an error that says only "invalid" |
| **Robust** | Can browsers and assistive technology interpret it? | a `div` styled as a button that exposes no role |

Each requirement ("success criterion") has a level: **A** (the minimum), **AA** (the level policies often name, for example the 2024 United States ADA rule for state and local government, which asks for WCAG 2.1 AA; check which applies to you) and **AAA** (stricter, not expected for whole sites).

## 3. Semantic HTML comes first

A native element brings behaviour for free. This HTML is an illustration and is not run:

```html
<!-- Not run. Works with keyboard and screen reader without extra code -->
<button type="button">Save</button>

<!-- Not run. Looks similar, but is not focusable and is announced as plain text -->
<div class="btn" onclick="save()">Save</div>
```

Use `h1` to `h6` for headings, `nav`, `main` and `footer` for regions, `ul` for lists, `table` with `th` for tabular data, `a href` for going somewhere and `button` for doing something.

## 4. Keyboard and focus

Many people never use a mouse. Everything clickable must be reachable with Tab (or arrow keys inside a widget) and usable with Enter or Space. The element that will receive the next key press has **focus**, and it must be visibly marked.

| Key | Usual meaning |
|---|---|
| Tab / Shift+Tab | next / previous focusable element |
| Enter | follow a link, press a button, submit a form |
| Space | press a button, tick a checkbox |
| Arrow keys | move inside radio groups, menus, tabs |
| Escape | close a dialog or popup |

## 5. Screen readers and accessible names

A screen reader does not look at pixels. It reads the **accessibility tree**, a structure the browser builds from your markup, where each node has a **role** (button, heading, link), a **name** ("Save"), and sometimes a **state** (checked, expanded). A control with no name is announced as just "button", which is useless.

## 6. Contrast is arithmetic

Contrast compares the **relative luminance** (brightness as the eye weighs it) of two colours. The ratio runs from 1 (identical) to 21 (black on white).

```python
def luminance(hex_colour):
    channels = [int(hex_colour[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    linear = [c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4 for c in channels]
    return 0.2126 * linear[0] + 0.7152 * linear[1] + 0.0722 * linear[2]

def contrast(a, b):
    hi, lo = sorted([luminance(a), luminance(b)], reverse=True)
    return (hi + 0.05) / (lo + 0.05)

for fg in ["#000000", "#767676", "#777777", "#ff0000"]:
    print(fg, round(contrast(fg, "#ffffff"), 2))
# #000000 21.0
# #767676 4.54
# #777777 4.48
# #ff0000 4.0
```

In WCAG 2.2 level AA, normal text needs at least **4.5:1** and large text (at least 18 point, or 14 point bold) at least **3:1**. Note that `#777777` fails at 4.48: do not round up.

## 7. ARIA: a sharp tool

**WAI-ARIA** adds roles, names and states to markup. It changes what assistive technology hears, and nothing else: it adds no keyboard behaviour and no styling.

1. Use a native HTML element if one does the job.
2. Do not override the meaning of native elements without a strong reason.
3. Every custom control must work from the keyboard.
4. Never put `aria-hidden="true"` on something that can receive focus.
5. Keep states such as `aria-expanded` in step with what is on screen.

Wrong ARIA is often worse than none, because it makes promises the page does not keep.

### A five-minute first check

Try this on any page you have built, before reaching for a tool.

| Step | What to do | What should happen |
|---|---|---|
| 1 | Press Tab from the top of the page | you can always see where focus is, and the order follows the layout |
| 2 | Complete the main task with the keyboard only | nothing needs a mouse, and you never get stuck |
| 3 | Zoom the browser to 200% | text grows and nothing is cut off or overlapping |
| 4 | View in greyscale | errors, links and chart lines are still distinguishable |
| 5 | Read the headings and link texts alone | they still make sense without the surrounding text |
| 6 | Submit a form with a mistake in it | the message says which field is wrong and how to fix it |

Passing these six steps does not mean the page conforms to WCAG. Failing any of them means there is real work to do.

Write down what you checked and what you did not, so the next person knows.

## 8. Common mistakes

- Removing the focus outline for looks without providing another visible style.
- Using placeholder text as the only label: it disappears when you type.
- Showing errors or status by colour alone.
- Writing `alt="image"` or a file name instead of the purpose of the picture.
- Treating an automated checker's pass as proof: tools find only some problems.
- Leaving accessibility to the end, when the structure is expensive to change.

## 9. Where it appears in real systems

Public sector websites, banking, education and workplace software are commonly covered by accessibility laws or procurement rules; which ones apply depends on the country, so check. Operating systems ship screen readers and magnifiers, component libraries advertise keyboard and ARIA behaviour, and teams run automated checks in continuous integration alongside manual testing with the keyboard and a screen reader.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/): principles, levels, success criteria, contrast and size thresholds, relative luminance
- [Using ARIA](https://www.w3.org/TR/using-aria/): the rules of ARIA use
- [ARIA Authoring Practices: Read Me First](https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/): wrong ARIA can be worse than none
- [Accessible Name and Description Computation 1.2](https://www.w3.org/TR/accname-1.2/): order of name sources and roles that cannot be named
- [WAI tutorial: decorative images](https://www.w3.org/WAI/tutorials/images/decorative/): empty alt and file names being read
- [WAI: selecting evaluation tools](https://www.w3.org/WAI/test-evaluate/tools/selecting/): automated tools cannot decide accessibility
- [WebAIM screen reader user survey 11](https://webaim.org/projects/screenreadersurvey11/): navigating by headings
- [MDN: accessibility tree](https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree): roles, names and states
- [MDN: tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/tabindex): tabindex values and why to avoid positive ones
- [MDN: dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog): showModal and Escape
- [MDN: ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions): create the region before updating it
- [W3C: WCAG 3 introduction](https://www.w3.org/WAI/standards-guidelines/wcag/wcag3-intro/): WCAG 3 is an incomplete draft
- [ADA.gov: 2024 web rule fact sheet](https://www.ada.gov/resources/2024-03-08-web-rule/): an example of a law naming WCAG 2.1 AA

Back to the [part overview](../README.md).
