# Contributing

Thank you for reading the handbook. The most useful thing you can do is tell me where it is **wrong or confusing**.

## Report a problem

Open an [issue](../../issues/new/choose) and say which page and what is wrong: a mistake in an explanation, code that does not run, an output comment that does not match, a broken link, or a sentence you had to read three times. A short note is enough.

## Suggest a topic

Check the [roadmap](ROADMAP.md) first; the "Ideas for later" table lists what is planned. If your idea is not there, open an issue describing who it would help and what they should be able to do afterwards.

## Send a fix

Small fixes (typos, a clearer sentence, a corrected comment) can go straight to a pull request. For a new lesson, open an issue first so we can agree on scope.

Every page follows the same shape (see the [quality bar](ROADMAP.md) and [`tools/README.md`](tools/README.md)):

- A topic folder holds `README.md`, `exercises.md` and `summary.md`. Exercises are `## Problems` plus collapsible solutions; summaries are `## Key facts`, `## Pitfalls` and an optional `## Self-check`.
- Code blocks must run. Mark a block that cannot run on its own with ` ```python no-run `.
- Run the output of every `print(...)  # value` comment before you trust it.

Before opening a pull request, run these from the repository root (the same checks run in CI):

```bash
pip install -r tools/requirements-check.txt
python tools/normalize_topics.py      # then again with --check
python tools/build_index.py           # then again with --check
python tools/check_links.py
python tools/check_code_blocks.py     # takes a few minutes; pass page paths to check only some
```

Never hand-edit `INDEX.md`, `revision/PROGRESS.md` or the generated blocks in the READMEs: the scripts rebuild them.
