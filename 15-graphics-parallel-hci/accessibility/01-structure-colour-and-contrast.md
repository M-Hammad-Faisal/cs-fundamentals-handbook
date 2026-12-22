# Accessible Structure, Colour And Contrast

**Prerequisites:** [Python functions](../../00-foundations/python-fundamentals/03-functions.md), [strings, lists and dictionaries](../../00-foundations/python-fundamentals/04-strings-lists-dicts-sets.md). No web experience is needed; HTML snippets are explained and are not run.

## 1. In plain words

A well-organised book has a title, numbered chapters, captions under pictures and print dark enough to read. You can find your way whether you skim, listen to it read aloud or hold it at arm's length. An accessible page does the same: it says **what each thing is** (structure), **what each picture means** (text alternatives) and keeps text **readable** (contrast and resizing).

The reference used here is **WCAG 2.2** (Web Content Accessibility Guidelines, a W3C Recommendation). The criterion numbers below help you look things up. Read the current text for exceptions and exact wording.

## 2. POUR with criteria you will meet often

| Principle | Criterion (level) | Plain meaning |
|---|---|---|
| Perceivable | 1.1.1 Non-text Content (A) | pictures and icons have a text equivalent |
| Perceivable | 1.3.1 Info and Relationships (A) | structure seen visually is also in the markup |
| Perceivable | 1.4.1 Use of Colour (A) | colour is not the only clue |
| Perceivable | 1.4.3 Contrast (Minimum) (AA) | text is readable against its background |
| Operable | 2.1.1 Keyboard (A) | everything works without a mouse |
| Operable | 2.4.7 Focus Visible (AA) | you can see where you are |
| Understandable | 3.1.1 Language of Page (A) | the page declares its language |
| Understandable | 3.3.2 Labels or Instructions (A) | inputs say what they want |
| Robust | 4.1.2 Name, Role, Value (A) | controls expose what they are and their state |

## 3. Semantic structure

"Semantic" means the tag says what the content **is**, not how it looks. This example is not run:

```html
<!-- Not run -->
<html lang="en">
  <head><title>Order history - Shop</title></head>
  <body>
    <nav>...</nav>
    <main>
      <h1>Order history</h1>
      <h2>Open orders</h2>
      <table>
        <tr><th scope="col">Order</th><th scope="col">Status</th></tr>
        <tr><td>1041</td><td>Shipped</td></tr>
      </table>
    </main>
  </body>
</html>
```

Screen reader users commonly jump from heading to heading, so headings act as a table of contents. We can print that outline and spot skipped levels with the standard library parser.

```python
from html.parser import HTMLParser

class Outline(HTMLParser):
    def __init__(self):
        super().__init__()
        self.level = 0          # heading level we are inside, 0 = none
        self.text = ""
        self.headings = []

    def handle_starttag(self, tag, attrs):
        if len(tag) == 2 and tag[0] == "h" and tag[1] in "123456":
            self.level, self.text = int(tag[1]), ""

    def handle_data(self, data):
        if self.level:
            self.text += data

    def handle_endtag(self, tag):
        if self.level and tag == f"h{self.level}":
            self.headings.append((self.level, self.text.strip()))
            self.level = 0

page = "<h1>Order history</h1><h2>Open orders</h2><h4>Order 1041</h4><h2>Past orders</h2>"
parser = Outline()
parser.feed(page)
previous = 0
for level, text in parser.headings:
    note = "  <- skips a level" if level > previous + 1 else ""
    print("  " * (level - 1) + f"h{level} {text}{note}")
    previous = level
# h1 Order history
#   h2 Open orders
#       h4 Order 1041  <- skips a level
#   h2 Past orders
```

A skipped level is not automatically a WCAG failure, but it often means a heading was chosen for its size. Pick the level by meaning and set the size with CSS.

## 4. Text alternatives

The question is "what would I say if I read this page to someone over the phone?"

| Image | Suitable `alt` | Why |
|---|---|---|
| photo of a product in a shop listing | "Blue ceramic mug, 350 ml" | carries information |
| magnifying glass icon inside a search button | "Search" | it is the control's name |
| decorative swirl | `alt=""` | the screen reader skips it |
| sales chart | short summary, plus the data as a table nearby | too much for one attribute |

Leaving `alt` out is different from `alt=""`. With no attribute, some screen readers may read the file name. Audio and video need the same care: **captions** for the sound of video, **transcripts** for audio, and a description of important visual action.

## 5. Relative luminance

Screens store colour as red, green and blue values from 0 to 255 in the **sRGB** encoding. These numbers are not proportional to light: 128 looks mid-grey but emits far less than half the light of 255. So we first undo the encoding (**linearise**), then add the channels with weights that reflect how sensitive the eye is to each. Green counts most and blue least.

```python
def linearise(value):
    c = value / 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def luminance(rgb):
    r, g, b = (linearise(v) for v in rgb)
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def parse(hex_colour):
    h = hex_colour.lstrip("#")
    return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))

for name, colour in [("white", "#ffffff"), ("mid grey", "#808080"), ("red", "#ff0000"),
                     ("green", "#00ff00"), ("blue", "#0000ff")]:
    print(f"{name:9} {luminance(parse(colour)):.4f}")
# white     1.0000
# mid grey  0.2159
# red       0.2126
# green     0.7152
# blue      0.0722
```

Mid grey emits about 22 per cent of the light of white, not 50. (WCAG used 0.03928 here until May 2021 and now says 0.04045. It has no practical effect on contrast calculations.)

## 6. Contrast ratio

`ratio = (lighter + 0.05) / (darker + 0.05)`. The 0.05 allows for stray light on a real screen and avoids dividing by zero.

```python
def contrast(a, b):
    hi, lo = sorted([luminance(parse(a)), luminance(parse(b))], reverse=True)
    return (hi + 0.05) / (lo + 0.05)

def grade(ratio, large=False):
    aa, aaa = (3.0, 4.5) if large else (4.5, 7.0)
    if ratio >= aaa:
        return "AAA"
    return "AA" if ratio >= aa else "fail"

pairs = [("#000000", "#ffffff"), ("#595959", "#ffffff"), ("#767676", "#ffffff"),
         ("#777777", "#ffffff"), ("#ffffff", "#0000ff"), ("#ff0000", "#00ff00")]
for fg, bg in pairs:
    r = contrast(fg, bg)
    print(f"{fg} on {bg}  {r:5.2f}  normal={grade(r):4} large={grade(r, large=True)}")
# #000000 on #ffffff  21.00  normal=AAA  large=AAA
# #595959 on #ffffff   7.00  normal=AAA  large=AAA
# #767676 on #ffffff   4.54  normal=AA   large=AAA
# #777777 on #ffffff   4.48  normal=fail large=AA
# #ffffff on #0000ff   8.59  normal=AAA  large=AAA
# #ff0000 on #00ff00   2.91  normal=fail large=fail
```

Red on green looks vivid but has low contrast, and it is also hard for many people with colour vision deficiency. "Large" means at least 18 point, or 14 point bold.

WCAG 2.2 also asks for **3:1** for important non-text parts such as input borders, focus indicators and chart elements needed to understand the graphic (1.4.11, AA, with exceptions).

### Fixing a failing colour

Rather than guessing, darken the colour step by step until it passes.

```python
def darken(hex_colour, factor):
    return "#" + "".join(f"{round(v * factor):02x}" for v in parse(hex_colour))

def fix_on_white(hex_colour, target=4.5):
    for percent in range(100, -1, -1):
        candidate = darken(hex_colour, percent / 100)
        if contrast(candidate, "#ffffff") >= target:
            return candidate, percent

for brand in ["#ff8800", "#33aaee"]:
    new, percent = fix_on_white(brand)
    print(brand, round(contrast(brand, "#ffffff"), 2), "->", new, f"at {percent}%",
          round(contrast(new, "#ffffff"), 2))
# #ff8800 2.39 -> #b25f00 at 70% 4.64
# #33aaee 2.58 -> #257cae at 73% 4.59
```

Scaling all three channels keeps roughly the same hue. A designer may still prefer another shade; the ratio only says whether it is readable enough.

## 7. Never colour alone

A form that turns a box red when it is wrong says nothing to someone who cannot see the difference. Add text, an icon with a name, or a pattern.

```python
def status(ok):
    return "[OK] Saved" if ok else "[ERROR] Email: enter an address such as name@example.com"

print(status(True))
print(status(False))
# [OK] Saved
# [ERROR] Email: enter an address such as name@example.com
```

For charts, label lines directly or vary the line style as well as the colour. A quick test is to view the page in greyscale.

```python
series = {"sales": "#d62728", "returns": "#2ca02c"}
a, b = series.values()
print(round(contrast(a, b), 2))
# 1.48
```

The two "obviously different" colours differ very little in brightness, so in greyscale they nearly merge.

## 8. Zoom, reflow, motion and forms

| Need | What to do | WCAG 2.2 |
|---|---|---|
| Larger text | use relative units; text resizes to 200% without loss | 1.4.4 (AA) |
| Narrow or zoomed screens | content reflows at a width of 320 CSS pixels without two-way scrolling, with exceptions such as data tables | 1.4.10 (AA) |
| Small targets | pointer targets at least 24 by 24 CSS pixels, or well spaced, with exceptions | 2.5.8 (AA) |
| Motion | respect the user's "reduce motion" setting; avoid flashing | 2.3.1 (A) covers flashing |
| Forms | visible label, clear instructions, errors described in text | 3.3.1 (A), 3.3.2 (A) |

```html
<!-- Not run -->
<label for="email">Email address</label>
<input id="email" type="email" autocomplete="email"
       aria-describedby="email-error" aria-invalid="true">
<p id="email-error">Enter an address such as name@example.com</p>
```

```css
/* Not run */
@media (prefers-reduced-motion: reduce) { * { animation: none; transition: none; } }
```

## 9. What changes in real systems

- **Design tokens** hold the colour pairs, so contrast can be tested once in continuous integration rather than on every screen.
- **Themes** (dark mode, high contrast) each need their own checks.
- **Text over images or gradients** has no single background colour; check the worst spot or put a solid panel behind it.
- **Semi-transparent text** must be blended with its background before computing the ratio.
- **User-generated content** needs an `alt` field in the upload form, or it will stay empty.
- WCAG 3 is still an incomplete draft that will change, so do not design to it yet. Use the current standard your project requires.

## 10. Common mistakes

- Averaging raw RGB values and calling it brightness.
- Rounding 4.48 up to 4.5.
- Testing only the default state and forgetting hover, focus, disabled and error states.
- `alt` text that begins "Image of" and then names the file.
- Choosing heading levels for their size.
- Using a table for page layout, which confuses the reading order.

## 11. Two real-world examples (illustrative)

**Example 1: Grey placeholder text.** A sign-up form used pale grey hints inside empty boxes and had no labels. Users with low vision could not read them, and everyone lost the hint once typing began. Adding visible labels and darkening the hint fixed both.

**Example 2: A dashboard of coloured dots.** An operations page showed service health as red or green dots. One engineer with colour vision deficiency could not tell them apart. The team added the words "healthy" and "failing" and different shapes, which also made printed reports readable.

## 12. Practice

1. Compute the contrast of `#888888` on white. Does it pass AA for normal or large text?
2. A heading is 20 point, not bold, at a ratio of 3.4. Which levels does it pass?
3. Write `alt` text for a "download" arrow icon that is the only content of a link to a yearly report.
4. Blend black text at 50% opacity onto white, then compute the ratio.
5. List the problems in: a `div` styled as a heading, a red-only "required" marker, and an input with only a placeholder.
6. Which background gives more contrast with white text: `#0000ff` or `#ff0000`? Explain with luminance.

<details>
<summary>Solutions</summary>

1. ```python
   r = contrast("#888888", "#ffffff")
   print(round(r, 2), grade(r), grade(r, large=True))
   # 3.54 fail AA
   ```
   It fails for normal text and passes AA for large text.
2. Large text needs 3:1 for AA and 4.5:1 for AAA, so it passes AA only.
3. "Download yearly report". Describe the purpose, not the arrow, and add the file type and size in visible text if useful.
4. ```python
   alpha = 0.5
   blended = tuple(round(alpha * f + (1 - alpha) * b) for f, b in zip(parse("#000000"), parse("#ffffff")))
   hexed = "#" + "".join(f"{v:02x}" for v in blended)
   print(hexed, round(contrast(hexed, "#ffffff"), 2))
   # #808080 3.95
   ```
   Half-transparent black is mid grey and fails for normal text.
5. The heading is not exposed as a heading (1.3.1); colour is the only clue (1.4.1); there is no persistent label (3.3.2). Use `h2`, add the word "required", and add a `label`.
6. ```python
   print(round(contrast("#ffffff", "#0000ff"), 2), round(contrast("#ffffff", "#ff0000"), 2))
   # 8.59 4.0
   ```
   Blue: its luminance (0.0722) is lower than red's (0.2126), so it is further from white.

</details>

## 13. Check yourself

1. What do the letters in POUR stand for?
2. Why are sRGB values linearised before weighting?
3. What are the AA contrast minimums for text?
4. What is the difference between `alt=""` and no `alt`?
5. Why is colour alone not enough to show an error?
6. What does a heading outline give a screen reader user?
7. What does level AA mean relative to A and AAA?

<details>
<summary>Answers</summary>

1. Perceivable, Operable, Understandable, Robust.
2. The stored numbers are not proportional to emitted light, so weighting them directly gives the wrong brightness.
3. 4.5:1 for normal text and 3:1 for large text (18 point, or 14 point bold).
4. `alt=""` marks a decorative image to be skipped; a missing attribute may lead to the file name being read.
5. Some people cannot tell the colours apart, and others do not see the colour at all, for example with a screen reader.
6. A table of contents that can be jumped through.
7. A is the minimum, AA adds more and is the usual target, AAA is stricter and not expected everywhere.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
