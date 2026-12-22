# Semantic Analysis and Interpreters

A parser only proves that a program is grammatical. **Semantic analysis** checks that it makes sense, and an **interpreter** gives it meaning by running the tree.

## Detailed lessons

- [A tree-walking interpreter](01-tree-walking-interpreter.md): environments, control flow, runtime errors, closures as a faster form
- [Symbol tables and static checks](02-symbol-tables-and-static-checks.md): definite assignment, scopes, a first type check, linting

The rest of this page is the concept overview and quick reference.

## 1. Where this sits

```
 text -> tokens -> syntax tree -> semantic checks -> interpret it, or compile it
```

Parsing is like checking a sentence's grammar. Semantic analysis is like checking that it is sensible. Interpreting is doing what it says.

## 2. Interpreting a tree

A tree is evaluated from the leaves up. Here a node is a tuple and the **environment** is a dictionary.

```python
def evaluate(node, env):
    match node:
        case int():
            return node
        case str():
            return env[node]
        case (op, a, b):
            x, y = evaluate(a, env), evaluate(b, env)
            return {"+": x + y, "*": x * y, "-": x - y}[op]

print(evaluate(("+", "a", ("*", 2, 3)), {"a": 4}))
# 10
```

Statements change the environment:

```python
def execute(stmts, env, out):
    for s in stmts:
        match s:
            case ("set", name, expr):
                env[name] = evaluate(expr, env)
            case ("print", expr):
                out.append(evaluate(expr, env))
            case ("while", cond, body):
                while evaluate(cond, env):
                    execute(body, env, out)
    return out

loop = [("set", "n", 4), ("set", "f", 1),
        ("while", "n", [("set", "f", ("*", "f", "n")), ("set", "n", ("-", "n", 1))]),
        ("print", "f")]
print(execute(loop, {}, []))
# [24]
```

## 3. Symbol tables and scope

A **symbol table** records each name and facts about it: has it a value, what type is it, where was it declared. Nested scopes form a stack of tables. With **lexical scoping** a name refers to the closest enclosing declaration in the source text.

```python
scopes = [{"x": "global x", "y": "global y"}, {"x": "inner x"}]

def lookup(name):
    for table in reversed(scopes):
        if name in table:
            return table[name]

print(lookup("x"), "|", lookup("y"), "|", lookup("z"))
# inner x | global y | None
```

## 4. Static versus dynamic checks

| Check | Static (before running) | Dynamic (while running) |
|-------|------------------------|------------------------|
| Undefined name | reports every suspicious path | reports only the path taken |
| Types | compile error | error at the offending operation |
| Division by a non-constant zero | usually cannot know | trap |
| Cost | paid once | paid on every run |

## 5. Flow-sensitive analysis

Definite assignment combines branches by **intersection** (true on every path), while a "might be assigned" analysis would use **union**.

```python
before = {"a"}
then, orelse = before | {"b", "c"}, before | {"b"}
print(sorted(then & orelse), sorted(then | orelse))
# ['a', 'b'] ['a', 'b', 'c']
```

## 6. Common mistakes

- Trusting the parser to catch meaning errors.
- Using union where intersection is needed.
- Forgetting to leave a scope.
- Running untrusted programs without step and memory limits.
- Using `eval` as an interpreter for user input.

## 7. Where you meet this

Compilers, type checkers (mypy, tsc), linters, IDE red underlines, template and rule engines, spreadsheet formulas and shell interpreters.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is semantic analysis? | Rejecting well-formed but meaningless programs |
| What is a symbol table? | A record of names and what is known about them |
| What is an interpreter? | A program that executes a syntax tree (or bytecode) directly |
| What is an environment? | The mapping from names to current values |
| What is definite assignment? | A value is assigned on every path to the use |
| How do branches combine? | Intersection for "certainly", union for "possibly" |
| What is shadowing? | An inner declaration hides an outer one with the same name |
| Why keep a simple interpreter? | It is the reference for testing a compiler |

Back to the [part overview](../README.md).
