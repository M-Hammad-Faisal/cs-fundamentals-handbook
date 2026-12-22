# Lexing: Turning Characters into Tokens, with Good Error Messages

**Prerequisites:** [Automata, languages and grammars](../../01-complexity/theory-of-computation/01-automata-languages-and-grammars.md) (regular expressions). Next: [Parsing into a syntax tree](02-recursive-descent-parsing.md).

## 1. In plain words

A computer cannot run the text `total = total + 1;`. Text is just characters. Before a compiler or interpreter can work out what it means, it splits the text into **words and punctuation**: `total`, `=`, `total`, `+`, `1`, `;`. This is **lexing** (or tokenising). A lexer understands nothing; it only groups characters, like cutting a sentence at the spaces and commas.

The language used throughout is **MiniLang**:

```
name = expr;                       assign (this also creates the variable)
print expr;                        output a value
while expr { ... }                 repeat while the condition is non-zero
if expr { ... } else { ... }       else is optional

expressions: integers, names, parentheses, unary minus,
  + - * / %        (integer arithmetic; / and % follow Python's // and %)
  == != < > <= >=  (the result is 0 or 1)
Line comments start with #.
```

## 2. Error messages that point at the problem

Good compilers are judged on their error messages as much as on their speed. A message needs three things: **what** is wrong, **where** it is (line and column), and a **picture** of the line with a caret under the culprit. We write one reusable exception that every stage can raise.

```python
import re
from collections import Counter
from dataclasses import dataclass

class CompileError(Exception):
    """A problem in the source text, with a position that can be drawn."""
    def __init__(self, message, line, col, source):
        super().__init__(message)
        self.message, self.line, self.col, self.source = message, line, col, source

    def __str__(self):
        lines = self.source.split("\n")
        text = lines[self.line - 1] if self.line <= len(lines) else ""
        pad = "".join("\t" if ch == "\t" else " " for ch in text[: self.col - 1])
        return f"line {self.line}, column {self.col}: {self.message}\n    {text}\n    {pad}^"

print(CompileError("unexpected character '$'", 1, 7, "x = 3 $ 4;"))
# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^
```

The padding copies tab characters from the source line instead of replacing them by one space, so the caret stays under the right character even when the line is indented with tabs. Lines and columns are counted from 1, as editors show them.

## 3. The lexer

The lexer produces **tokens**: a *kind* (number, name, operator), the *text* and the *position*. The shapes of tokens (digits, identifiers, a fixed set of operators) are **regular languages**, so a regular expression is exactly the right tool. We write one pattern with a *named group per token kind*; at each position the regex engine tries the groups in order, and the first that matches wins. Order matters: `==` must be tried before `=`, or `==` would lex as two `=` tokens. The last group matches *any* character, so an unknown character is reported with a position instead of being silently skipped.

```python
@dataclass(frozen=True)
class Token:
    kind: str      # "NUM", "NAME", "EOF", or the text itself for keywords and operators
    text: str
    line: int
    col: int

KEYWORDS = frozenset({"print", "while", "if", "else"})

TOKEN_RE = re.compile(r"""
    (?P<SKIP>[ \t\r]+|\#[^\n]*)             # spaces and comments are thrown away
  | (?P<NEWLINE>\n)
  | (?P<NUM>\d+)
  | (?P<NAME>[A-Za-z_][A-Za-z_0-9]*)
  | (?P<OP>==|!=|<=|>=|[-+*/%<>=(){};,])    # two-character operators first
  | (?P<BAD>.)                              # anything else is an error
""", re.VERBOSE)

def tokenize(source, keywords=KEYWORDS):
    tokens, line, line_start = [], 1, 0
    for m in TOKEN_RE.finditer(source):
        kind, text = m.lastgroup, m.group()
        col = m.start() - line_start + 1
        if kind == "NEWLINE":
            line, line_start = line + 1, m.end()
        elif kind == "SKIP":
            continue
        elif kind == "BAD":
            raise CompileError(f"unexpected character {text!r}", line, col, source)
        elif kind == "NAME":
            tokens.append(Token(text if text in keywords else "NAME", text, line, col))
        elif kind == "NUM":
            tokens.append(Token("NUM", text, line, col))
        else:
            tokens.append(Token(text, text, line, col))
    tokens.append(Token("EOF", "", line, len(source) - line_start + 1))
    return tokens

print([(t.kind, t.text) for t in tokenize("x = 3 + 42;  # note")])
# [('NAME', 'x'), ('=', '='), ('NUM', '3'), ('+', '+'), ('NUM', '42'), (';', ';'), ('EOF', '')]
print([(t.kind, t.line, t.col) for t in tokenize("a <= 1\nb")])
# [('NAME', 1, 1), ('<=', 1, 3), ('NUM', 1, 6), ('NAME', 2, 1), ('EOF', 2, 2)]
try:
    tokenize("x = 3 $ 4;")
except CompileError as err:
    print(err)
# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^
```

Keywords are lexed as names first and then *reclassified*, so `whilex` is a name, not `while` followed by `x`. The comment `# note` and all spaces vanish here, which is why the parser never has to think about them. The final **EOF** token gives the parser a clean "end of input" to point at instead of running off the end of a list. (The `,` is lexed although MiniLang itself does not use it; extensions do.)

## 4. Experiments: longest match, order and keywords

The rule most lexers follow is **maximal munch**: at each position take the longest token that fits. Python's `re` does not do this for alternations; it takes the **first** alternative that matches. So you must list longer operators first. Watch what goes wrong otherwise:

```python
text = "a<=b==c"
print(re.findall(r"<|=|<=|==|\w+", text))
# ['a', '<', '=', 'b', '=', '=', 'c']
print(re.findall(r"<=|==|<|=|\w+", text))
# ['a', '<=', 'b', '==', 'c']
print([t.text for t in tokenize("whilex while iffy if")])
# ['whilex', 'while', 'iffy', 'if', '']
print([t.kind for t in tokenize("whilex while iffy if")])
# ['NAME', 'while', 'NAME', 'if', 'EOF']
print([t.text for t in tokenize("12abc")])
# ['12', 'abc', '']
```

The first line splits `<=` into `<` and `=`. The last line is a real edge case: `12abc` lexes as a number followed by a name, with no error. The *parser* rejects it later with a confusing message. Many languages make the lexer reject a number that runs straight into a letter.

Counting tokens is often the first useful analysis a tool performs:

```python
program = "i = 1; while i <= 10 { i = i + 1; }  # count"
counts = Counter(t.kind for t in tokenize(program) if t.kind != "EOF")
print(len(tokenize(program)) - 1)
# 16
print(sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))[:4])
# [('NAME', 4), ('NUM', 3), (';', 2), ('=', 2)]
```

## 5. Why regular expressions are enough, and where they stop

A token never nests: a number is digits, a name is letters and digits. Recognising such shapes needs only finite memory, which is exactly what a **finite automaton** has, and a regular expression is a compact way to write one. Brackets that must balance cannot be checked this way, so that job belongs to the parser.

| Task | Lexer or parser? | Why |
|------|------------------|-----|
| recognise `123`, `total`, `<=` | lexer | fixed shape, no nesting |
| drop spaces and comments | lexer | they carry no meaning in MiniLang |
| check that `(` has a matching `)` | parser | needs unbounded memory (a stack) |
| check that `x` was assigned before use | semantic analysis | needs knowledge of the whole program |

## 6. What changes in real systems

- **The lexer gets harder.** String escapes, nested comments, Unicode identifiers, numbers with underscores, and in Python-like languages **indentation tokens** (`INDENT` and `DEDENT`, generated by the lexer from leading spaces). A preprocessor may rewrite text before lexing at all.
- **Context can matter.** In C, whether a name is a type changes how a statement parses, so lexer and parser cooperate; in JavaScript `/` can start a regular expression or mean division.
- **Spans, not points.** Production lexers store a start and end offset per token so that errors can underline whole words.
- **Lossless tokens.** Formatters and refactoring tools keep comments and whitespace attached to tokens so they can be written back.
- Python exposes its own lexer as the standard `tokenize` module.

## 7. Common mistakes

- Lexing the shorter operator first: `=` before `==`, `<` before `<=`.
- Treating keywords as separate regex rules, so that `whilex` or `iffy` lex wrongly. Lex a name, *then* check whether it is a keyword.
- Dropping the position of a token and then being unable to say where an error is.
- Counting columns from 0 in some places and from 1 in others, or ignoring tabs when drawing the caret.
- Letting an unknown character vanish silently (no catch-all rule), so `x = 3 $ 4;` becomes a puzzling parse error later.
- Using `re.match` once on the whole input and ignoring where it stopped.

## 8. Two real-world examples

**Example 1: The version string that split.** A configuration tool read values such as `1.2.3` with a lexer that had a rule for decimals before a rule for version strings. `1.2.3` came out as the number `1.2` followed by `.3`, and the error appeared far from the cause. Putting the longer, more specific rule first fixed it.

**Example 2: The comment that was not a comment.** A script stripped comments with a regular expression that deleted everything after `#`, including a `#` inside a quoted string. A real lexer matches the string token first, so the `#` inside it is never seen as the start of a comment.

## 9. Practice

1. Add `true` and `false` as keywords and show that `truest` is still a name.
2. Add string literals such as `"hi # there"` (no escapes) as a `STRING` token. Show that the `#` inside is not treated as a comment.
3. Make the lexer reject a number immediately followed by a letter (`12abc`) with a `CompileError`.
4. Write `describe(source)` that returns each token as `line:col text`.
5. Extend comments with block comments `/* ... */` that may span lines, keeping line numbers correct.
6. Write `bracket_check(tokens, source)` that reports the first unmatched bracket, using a stack over the tokens.

<details>
<summary>Solutions</summary>

1. Pass a larger keyword set; no regex change is needed.

   ```python
   toks = tokenize("true truest false", KEYWORDS | {"true", "false"})
   print([t.kind for t in toks])
   # ['true', 'NAME', 'false', 'EOF']
   ```

2. Add a `STRING` group before `BAD` (and before `SKIP` would also work, since a string starts with a quote, not `#`).

   ```python
   STRING_RE = re.compile(r'(?P<STRING>"[^"\n]*")|' + TOKEN_RE.pattern, re.VERBOSE)
   print([(m.lastgroup, m.group()) for m in STRING_RE.finditer('print "hi # there"; # real')
          if m.lastgroup != "SKIP"])
   # [('NAME', 'print'), ('STRING', '"hi # there"'), ('OP', ';')]
   ```

3. Add a group for the bad shape before `NUM`.

   ```python
   STRICT_RE = re.compile(r"(?P<BADNUM>\d+[A-Za-z_]\w*)|" + TOKEN_RE.pattern, re.VERBOSE)

   def check_numbers(source):
       for m in STRICT_RE.finditer(source):
           if m.lastgroup == "BADNUM":
               raise CompileError(f"bad number {m.group()!r}", 1, m.start() + 1, source)

   try:
       check_numbers("x = 12abc;")
   except CompileError as err:
       print(err)
   # line 1, column 5: bad number '12abc'
   #     x = 12abc;
   #         ^
   ```

   (This short version assumes a single line; inside `tokenize` you would use the tracked line and column.)

4. ```python
   def describe(source):
       return [f"{t.line}:{t.col} {t.text}" for t in tokenize(source) if t.kind != "EOF"]

   print(describe("a = 1;\n  print a;"))
   # ['1:1 a', '1:3 =', '1:5 1', '1:6 ;', '2:3 print', '2:9 a', '2:10 ;']
   ```

5. Replace each block comment by the same number of newlines, then lex as usual.

   ```python
   def strip_blocks(source):
       return re.sub(r"/\*.*?\*/", lambda m: "\n" * m.group().count("\n") or " ", source, flags=re.S)

   print([(t.text, t.line) for t in tokenize(strip_blocks("a /* one\ntwo */ b"))])
   # [('a', 1), ('b', 2), ('', 2)]
   ```

   The column of text after a comment on the same line shifts; a real lexer handles the comment as a token so offsets stay exact.

6. ```python
   def bracket_check(source):
       pairs, stack = {")": "(", "}": "{"}, []
       for t in tokenize(source):
           if t.kind in ("(", "{"):
               stack.append(t)
           elif t.kind in pairs:
               if not stack or stack.pop().kind != pairs[t.kind]:
                   return CompileError(f"unmatched {t.text!r}", t.line, t.col, source)
       if stack:
           t = stack[-1]
           return CompileError(f"{t.text!r} is never closed", t.line, t.col, source)

   print(bracket_check("while (x { y = 1; }"))
   # line 1, column 7: '(' is never closed
   #     while (x { y = 1; }
   #           ^
   print(bracket_check("{ (1) }"))
   # None
   ```

</details>

## 10. Check yourself

1. What does a lexer produce?
2. Why is a regular expression enough to write one?
3. Why must a lexer try `==` before `=`?
4. Why should it have a catch-all rule for unknown characters?
5. How are keywords usually recognised?
6. What is the EOF token for?
7. What three things should an error message carry?

<details>
<summary>Answers</summary>

1. A list of tokens, each with a kind, the matched text and a position.
2. Token shapes (digits, names, a fixed set of symbols) form regular languages, which need only finite memory; nesting is something the lexer does not need to handle.
3. The first matching alternative wins, so with `=` first, `==` would be lexed as two `=` tokens.
4. It turns unknown characters into an error with a line and column, instead of letting them disappear or cause a confusing failure later.
5. They are lexed as names and then reclassified if the text is in the keyword set.
6. It gives the parser a definite "end of input" to report, rather than running past the end of the list.
7. What is wrong, where (line and column), and a picture of the line with a caret.

</details>

[Back to Languages and Compilers](../README.md)
