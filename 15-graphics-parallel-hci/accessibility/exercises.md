# Accessibility: Exercises

These problems go with the [Accessibility lesson](README.md). Try each one before opening its solution.

## Problems

### Accessible Structure, Colour And Contrast

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

def status(ok):
    return "[OK] Saved" if ok else "[ERROR] Email: enter an address such as name@example.com"

# [OK] Saved
# [ERROR] Email: enter an address such as name@example.com

series = {"sales": "#d62728", "returns": "#2ca02c"}
a, b = series.values()
# 1.48
```

</details>

1. Compute the contrast of `#888888` on white. Does it pass AA for normal or large text?
2. A heading is 20 point, not bold, at a ratio of 3.4. Which levels does it pass?
3. Write `alt` text for a "download" arrow icon that is the only content of a link to a yearly report.
4. Blend black text at 50% opacity onto white, then compute the ratio.
5. List the problems in: a `div` styled as a heading, a red-only "required" marker, and an input with only a placeholder.
6. Which background gives more contrast with white text: `#0000ff` or `#ff0000`? Explain with luminance.

<details>
<summary>Solutions</summary>

1. ```python no-run
   r = contrast("#888888", "#ffffff")
   print(round(r, 2), grade(r), grade(r, large=True))
   # 3.54 fail AA
   ```
   It fails for normal text and passes AA for large text.
2. Large text needs 3:1 for AA and 4.5:1 for AAA, so it passes AA only.
3. "Download yearly report". Describe the purpose, not the arrow, and add the file type and size in visible text if useful.
4. ```python no-run
   alpha = 0.5
   blended = tuple(round(alpha * f + (1 - alpha) * b) for f, b in zip(parse("#000000"), parse("#ffffff")))
   hexed = "#" + "".join(f"{v:02x}" for v in blended)
   print(hexed, round(contrast(hexed, "#ffffff"), 2))
   # #808080 3.95
   ```
   Half-transparent black is mid grey and fails for normal text.
5. The heading is not exposed as a heading (1.3.1); colour is the only clue (1.4.1); there is no persistent label (3.3.2). Use `h2`, add the word "required", and add a `label`.
6. ```python no-run
   print(round(contrast("#ffffff", "#0000ff"), 2), round(contrast("#ffffff", "#ff0000"), 2))
   # 8.59 4.0
   ```
   Blue: its luminance (0.0722) is lower than red's (0.2126), so it is further from white.

</details>

### Keyboard, Screen Readers, ARIA And A Tiny Checker

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from html.parser import HTMLParser

def tab_order(elements):
    """elements: (name, natively_focusable, tabindex or None, disabled)"""
    stops = []
    for position, (name, native, tabindex, disabled) in enumerate(elements):
        if disabled or (tabindex is None and not native) or (tabindex is not None and tabindex < 0):
            continue
        key = (0, tabindex, position) if tabindex else (1, 0, position)
        stops.append((key, name))
    return [name for _, name in sorted(stops)]

form = [("logo link", True, None, False), ("name", True, None, False), ("email", True, None, False),
        ("fake button div", False, None, False), ("submit", True, None, False)]
# ['logo link', 'name', 'email', 'submit']

form[2] = ("email", True, 1, False)
# ['email', 'logo link', 'name', 'submit']

class Dialog:
    def __init__(self, opener, controls):
        self.opener, self.controls, self.index = opener, controls, 0
        self.open = True

    def press(self, key):
        if not self.open:
            return self.opener
        if key == "Escape":
            self.open = False
            return self.opener
        step = {"Tab": 1, "Shift+Tab": -1}.get(key, 0)
        self.index = (self.index + step) % len(self.controls)
        return self.controls[self.index]

dialog = Dialog("Delete button", ["Cancel", "Confirm", "Close"])
for key in ["Tab", "Tab", "Tab", "Shift+Tab", "Escape"]:
    print(f"{key:9} -> {dialog.press(key)}")
# Tab       -> Confirm
# Tab       -> Close
# Tab       -> Cancel
# Shift+Tab -> Close
# Escape    -> Delete button

def accessible_name(el, texts_by_id):
    if el.get("aria-labelledby"):
        return " ".join(texts_by_id[i] for i in el["aria-labelledby"].split())
    for source in ("aria-label", "label", "content", "title"):
        if el.get(source, "").strip():
            return el[source].strip()
    return ""

ids = {"h": "Shipping address", "f": "Street"}
examples = [
    ("button", {"content": "Save"}),
    ("button", {"content": "X", "aria-label": "Close dialog"}),
    ("textbox", {"aria-labelledby": "h f", "label": "ignored"}),
    ("button", {}),
]
for role, el in examples:
    print(f"{role}: {accessible_name(el, ids) or '(no name)'}")
# button: Save
# button: Close dialog
# textbox: Shipping address Street
# button: (no name)

class Transcript(HTMLParser):
    ROLES = {"h1": "heading level 1", "h2": "heading level 2", "a": "link", "button": "button"}

    def __init__(self):
        super().__init__()
        self.lines, self.stack, self.hidden = [], [], 0

    def handle_starttag(self, tag, attrs):
        a = dict(attrs)
        if a.get("aria-hidden") == "true" and tag != "img":
            self.hidden += 1
            self.stack.append((tag, "hidden", "", ""))
        elif tag == "img":
            if a.get("alt"):
                self.lines.append(f"image, {a['alt']}")
        elif tag in self.ROLES:
            self.stack.append((tag, self.ROLES[tag], a.get("aria-label", ""), ""))

    def handle_data(self, data):
        text = data.strip()
        if not text or self.hidden:
            return
        if self.stack:
            tag, role, label, so_far = self.stack[-1]
            self.stack[-1] = (tag, role, label, (so_far + " " + text).strip())
        else:
            self.lines.append(text)

    def handle_endtag(self, tag):
        if self.stack and self.stack[-1][0] == tag:
            _, role, label, text = self.stack.pop()
            if role == "hidden":
                self.hidden -= 1
            else:
                self.lines.append(f"{role}, {label or text}".rstrip(", "))

page = """<h1>Basket</h1><img src="d.png" alt=""><p>1 item</p>
<button><span aria-hidden="true">x</span></button>
<button aria-label="Remove mug"><span aria-hidden="true">x</span></button>
<div onclick="pay()">Pay now</div>"""
reader = Transcript()
reader.feed(page)
# heading level 1, Basket
# 1 item
# button
# button, Remove mug
# Pay now

class Checker(HTMLParser):
    def __init__(self):
        super().__init__()
        self.problems, self.labels_for, self.inputs, self.ids = [], set(), [], []
        self.named = []            # open links and buttons: [tag, has_name, line]
        self.in_label = 0
        self.lang = self.title = False
        self.last_heading = 0

    def report(self, line, message):
        self.problems.append((line, message))

    def handle_starttag(self, tag, attrs):
        a, line = dict(attrs), self.getpos()[0]
        if "id" in a:
            if a["id"] in self.ids:
                self.report(line, f"duplicate id '{a['id']}'")
            self.ids.append(a["id"])
        aria = bool(a.get("aria-label") or a.get("aria-labelledby"))
        if tag == "html":
            self.lang = bool(a.get("lang"))
        elif tag == "title":
            self.title = True
        elif tag == "img":
            if "alt" not in a:
                self.report(line, "img without alt")
            elif a["alt"] and self.named:
                self.named[-1][1] = True
        elif tag == "label":
            self.in_label += 1
            if a.get("for"):
                self.labels_for.add(a["for"])
        elif tag in ("input", "select", "textarea") and a.get("type") not in ("hidden", "submit", "button"):
            self.inputs.append((line, a.get("id"), aria or self.in_label > 0))
        elif tag in ("a", "button"):
            self.named.append([tag, aria, line])
        elif len(tag) == 2 and tag[0] == "h" and tag[1].isdigit():
            if int(tag[1]) > self.last_heading + 1:
                self.report(line, f"heading jumps from {self.last_heading} to {tag[1]}")
            self.last_heading = int(tag[1])
        if a.get("tabindex", "0").lstrip("-").isdigit() and int(a.get("tabindex", "0")) > 0:
            self.report(line, "positive tabindex")
        if "onclick" in a and tag not in ("a", "button", "input") and ("role" not in a or "tabindex" not in a):
            self.report(line, f"clickable {tag} is not a keyboard control")

    def handle_data(self, data):
        if self.named and data.strip():
            self.named[-1][1] = True

    def handle_endtag(self, tag):
        if tag == "label":
            self.in_label -= 1
        elif self.named and self.named[-1][0] == tag:
            _, has_name, line = self.named.pop()
            if not has_name:
                self.report(line, f"{tag} has no accessible name")

def check(html):
    c = Checker()
    c.feed(html)
    c.close()
    if not c.lang:
        c.report(1, "html element has no lang")
    if not c.title:
        c.report(1, "page has no title")
    for line, ident, named in c.inputs:
        if not named and ident not in c.labels_for:
            c.report(line, "form field has no label")
    return sorted(c.problems)

bad = """<html><head></head><body>
<h1>Sign up</h1>
<h3>Details</h3>
<img src="hero.png">
<input type="text" id="name" placeholder="Name">
<input type="email" id="mail"><label for="mail">Email</label>
<button><img src="go.png" alt=""></button>
<a href="/help"></a>
<div onclick="send()" tabindex="3">Send</div>
</body></html>"""
for line, message in check(bad):
    print(f"line {line}: {message}")
# line 1: html element has no lang
# line 1: page has no title
# line 3: heading jumps from 1 to 3
# line 4: img without alt
# line 5: form field has no label
# line 7: button has no accessible name
# line 8: a has no accessible name
# line 9: clickable div is not a keyboard control
# line 9: positive tabindex

good = """<html lang="en"><head><title>Sign up</title></head><body>
<h1>Sign up</h1>
<h2>Details</h2>
<img src="hero.png" alt="">
<label>Name <input type="text"></label>
<input type="email" id="mail"><label for="mail">Email</label>
<button><img src="go.png" alt="Create account"></button>
<a href="/help">Help with signing up</a>
</body></html>"""
# []

poor = """<html lang="en"><head><title>x</title></head><body>
<img src="chart.png" alt="image"><a href="/r">click here</a></body></html>"""
# []
```

</details>

1. Give the Tab order for: link A, button B with `tabindex="-1"`, input C, `div` D with `tabindex="0"`, button E with `tabindex="2"`.
2. Extend the dialog idea: what should happen if the dialog has only one control?
3. An icon button shows a bin. Write the HTML so it has a good name.
4. Why does the checker process labels at the end?
5. Add a rule to `check` that reports links whose text is "click here".
6. Name three things to test manually that the checker cannot find.

<details>
<summary>Solutions</summary>

1. ```python no-run
   items = [("A", True, None, False), ("B", True, -1, False), ("C", True, None, False),
            ("D", False, 0, False), ("E", True, 2, False)]
   print(tab_order(items))
   # ['E', 'A', 'C', 'D']
   ```
2. Tab keeps focus on it, and Escape still closes the dialog.
   ```python no-run
   one = Dialog("Help button", ["Close"])
   print(one.press("Tab"), one.press("Escape"))
   # Close Help button
   ```
3. `<button type="button" aria-label="Delete draft"><svg aria-hidden="true">...</svg></button>` (not run). Visible text is better when there is room.
4. A `label for="x"` may appear after the input, so the pairing is only known once the whole page is read.
5. ```python no-run
   class LinkText(HTMLParser):
       def __init__(self):
           super().__init__()
           self.inside, self.bad = False, 0
       def handle_starttag(self, tag, attrs):
           self.inside = self.inside or tag == "a"
       def handle_data(self, data):
           self.bad += self.inside and data.strip().lower() == "click here"
       def handle_endtag(self, tag):
           if tag == "a":
               self.inside = False
   lt = LinkText()
   lt.feed(poor)
   print(lt.bad)
   # 1
   ```
6. Whether alternative text is meaningful, whether focus order and visibility work, and whether dynamic changes are announced.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Accessible Structure, Colour And Contrast](01-structure-colour-and-contrast.md) · [Keyboard, Screen Readers, ARIA And A Tiny Checker](02-keyboard-screen-readers-and-a-checker.md)
