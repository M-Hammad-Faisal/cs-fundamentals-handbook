# Keyboard, Screen Readers, ARIA And A Tiny Checker

**Prerequisites:** [Accessible structure, colour and contrast](01-structure-colour-and-contrast.md), [classes](../../00-foundations/python-fundamentals/07-classes-first-look.md). HTML and JavaScript here are not run; the Python is.

## 1. In plain words

Using a page by keyboard is like walking through a building along one marked path: each press of Tab takes you to the next door. A screen reader is a guide who reads the sign on each door: what it is, what it is called and whether it is open. If the path skips a door, or a door has no sign, that visitor is stuck.

## 2. Focus order

Browsers build the Tab order from the document order of focusable elements: links with `href`, buttons, inputs, selects, text areas and anything with a `tabindex`.

| `tabindex` | Effect |
|---|---|
| not set | native controls are focusable in document order; a `div` is not |
| `0` | focusable, in document order |
| `-1` | focusable only from code (or a click), not by Tab |
| positive | visited **before** all others, in number order; almost always a mistake |

```python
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
print(tab_order(form))
# ['logo link', 'name', 'email', 'submit']

form[2] = ("email", True, 1, False)
print(tab_order(form))
# ['email', 'logo link', 'name', 'submit']
```

The `div` is never reached, and one positive `tabindex` made the email box jump the queue. Related WCAG 2.2 criteria: 2.1.1 Keyboard (A), 2.1.2 No Keyboard Trap (A), 2.4.3 Focus Order (A), 2.4.7 Focus Visible (AA). Never remove the outline without a replacement:

```css
/* Not run */
:focus-visible { outline: 3px solid #005fcc; outline-offset: 2px; }
```

A **skip link** at the top ("Skip to main content") lets keyboard users jump past long navigation (2.4.1 Bypass Blocks, A).

## 3. Dialogs and focus management

When a modal dialog opens, focus should move into it, Tab should stay inside, Escape should close it, and focus should return to the button that opened it. Staying inside is fine because there is a clear way out; being unable to leave at all is a keyboard trap. This simulation shows the wrapping:

```python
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
```

In a real page, prefer the native `dialog` element opened with `showModal()`, which handles much of this. Test it in the browsers you support.

## 4. Accessible names

The browser computes a **name** for each element. A simplified order for common controls is: `aria-labelledby`, then `aria-label`, then the native source (a `label`, `alt` or the text inside), then `title`. The full algorithm has more rules.

```python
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
```

The visible text should be part of the name (2.5.3 Label in Name, A), otherwise someone using voice control says "click Save" and nothing happens. Link text should make sense on its own or with its context: "Download the invoice", not "click here".

## 5. ARIA cautions

ARIA only changes the accessibility tree. This is not run:

```html
<!-- Not run. Announced as a button, but Tab skips it and Enter does nothing -->
<div role="button">Save</div>

<!-- Not run. The repair needs focus and key handling, which button gives free -->
<div role="button" tabindex="0" onclick="save()" onkeydown="keyToClick(event)">Save</div>

<!-- Not run. Best -->
<button type="button" onclick="save()">Save</button>

<!-- Not run. A disclosure: the state must change with the panel -->
<button aria-expanded="false" aria-controls="filters">Filters</button>
<div id="filters" hidden>...</div>
```

| ARIA feature | Good use | Typical misuse |
|---|---|---|
| `aria-label` | naming an icon-only button | replacing visible text with different words |
| `aria-hidden="true"` | hiding decorative icons | hiding something that still receives focus |
| `aria-expanded` | state of a disclosure or menu | never updating it |
| `role="status"` / `aria-live="polite"` | announcing "3 results found" | announcing every keystroke |
| `role="alert"` | urgent errors | routine messages, which interrupt the user |

Status messages that do not move focus should still be announced (4.1.3, AA). Add the live region to the page first, then change its text; regions inserted already full may not be announced.

For complex widgets (tabs, comboboxes, trees) the W3C's ARIA Authoring Practices guide describes expected key behaviour. It is guidance, not a guarantee that every screen reader supports each pattern.

## 6. What a screen reader hears

We can turn markup into a rough transcript. Real screen readers differ in wording and have several reading modes; this only shows the principle.

```python
from html.parser import HTMLParser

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
print("\n".join(reader.lines))
# heading level 1, Basket
# 1 item
# button
# button, Remove mug
# Pay now
```

The first button is heard only as "button", and "Pay now" sounds like ordinary text although it is clickable.

## 7. A tiny checker

Some problems can be found mechanically. The checker below reads the markup once, collects facts and reports at the end, because a `label` may come after its input.

```python
from html.parser import HTMLParser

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
```

And the repaired page reports nothing:

```python
good = """<html lang="en"><head><title>Sign up</title></head><body>
<h1>Sign up</h1>
<h2>Details</h2>
<img src="hero.png" alt="">
<label>Name <input type="text"></label>
<input type="email" id="mail"><label for="mail">Email</label>
<button><img src="go.png" alt="Create account"></button>
<a href="/help">Help with signing up</a>
</body></html>"""
print(check(good))
# []
```

## 8. What the checker cannot see

It cannot judge whether `alt="photo"` is meaningful, whether the focus order makes sense, whether styles hide the focus outline, or whether a script updates `aria-expanded`. It also only sees static markup, not what JavaScript builds later.

```python
poor = """<html lang="en"><head><title>x</title></head><body>
<img src="chart.png" alt="image"><a href="/r">click here</a></body></html>"""
print(check(poor))
# []
```

Both problems are real and both pass. A sensible routine:

1. Run an automated tool (established tools cover many more rules).
2. Complete the main tasks with the keyboard only.
3. Zoom to 200% and check a narrow window.
4. Try a screen reader, such as the one built into your operating system.
5. Include disabled people in usability testing, and pay them for their time.

## 9. What changes in real systems

- **Single-page apps** change content without loading a page: update the title, move focus to the new heading and announce the change.
- **Component libraries** can get keyboard behaviour right once for everyone, or wrong once for everyone. Test them.
- **Continuous integration** can fail a build on new violations, so old debt does not grow.
- **Mobile apps** have their own accessibility interfaces with the same ideas of role, name and state.
- **Third-party widgets** (chat, payment, maps) are part of your page from the user's point of view.

## 10. Common mistakes

- Positive `tabindex` to "fix" order instead of fixing the document order.
- `role="button"` without keyboard handling.
- Opening a dialog and leaving focus behind it.
- Hiding content visually while it remains focusable.
- Adding `aria-label` to elements that cannot be named, such as a plain `div`, where it may be ignored.
- Believing "no errors" from a tool means "accessible".

## 11. Two real-world examples (illustrative)

**Example 1: The unreachable menu.** A shop's category menu opened on mouse hover only. Keyboard users could not reach most products. Turning each heading into a `button` with `aria-expanded`, closing on Escape, solved it.

**Example 2: Silent search.** A search page replaced its results without reloading. Screen reader users heard nothing and pressed the button repeatedly. A polite status region reading "12 results" told them it had worked.

## 12. Practice

1. Give the Tab order for: link A, button B with `tabindex="-1"`, input C, `div` D with `tabindex="0"`, button E with `tabindex="2"`.
2. Extend the dialog idea: what should happen if the dialog has only one control?
3. An icon button shows a bin. Write the HTML so it has a good name.
4. Why does the checker process labels at the end?
5. Add a rule to `check` that reports links whose text is "click here".
6. Name three things to test manually that the checker cannot find.

<details>
<summary>Solutions</summary>

1. ```python
   items = [("A", True, None, False), ("B", True, -1, False), ("C", True, None, False),
            ("D", False, 0, False), ("E", True, 2, False)]
   print(tab_order(items))
   # ['E', 'A', 'C', 'D']
   ```
2. Tab keeps focus on it, and Escape still closes the dialog.
   ```python
   one = Dialog("Help button", ["Close"])
   print(one.press("Tab"), one.press("Escape"))
   # Close Help button
   ```
3. `<button type="button" aria-label="Delete draft"><svg aria-hidden="true">...</svg></button>` (not run). Visible text is better when there is room.
4. A `label for="x"` may appear after the input, so the pairing is only known once the whole page is read.
5. ```python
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

## 13. Check yourself

1. What does `tabindex="-1"` do?
2. What should happen to focus when a modal dialog closes?
3. What three things does a screen reader usually report about a control?
4. Does `role="button"` make a `div` work with Enter?
5. Why can `aria-hidden="true"` on a focusable element be harmful?
6. Why use a polite live region for search results rather than an alert?
7. What can automated checkers not decide?

<details>
<summary>Answers</summary>

1. Removes the element from the Tab order while allowing focus from code.
2. It returns to the control that opened the dialog, or another sensible place if that is gone.
3. Role, name and state.
4. No. ARIA adds no behaviour.
5. Focus lands on something the screen reader has been told does not exist.
6. It waits for a suitable pause instead of interrupting.
7. Meaning and quality, such as whether text alternatives or focus order make sense.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
