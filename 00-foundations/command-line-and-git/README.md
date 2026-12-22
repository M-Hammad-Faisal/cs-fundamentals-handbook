# Command Line and Git

The command line lets you control a computer by typing, and Git keeps a history of your work so you can go back to it. Every developer uses both daily, and neither needs any prior experience to start.

## Detailed lessons

- [Terminal basics](terminal-basics.md): navigation, files, searching, pipes and redirection, environment variables, permissions, scripts
- [Git basics](git-basics.md): version control, the three areas, `init`, `add`, `commit`, `status`, `diff`, `log`, `.gitignore`, commit messages
- [Branches and merging](git-branches-and-merging.md): what a branch is, merge and fast-forward, resolving conflicts, rebase, branching strategies
- [Undoing mistakes and history](git-undo-and-history.md): `restore`, `amend`, `revert`, `reset`, `reflog`, `stash`, tags, `bisect`
- [GitHub and collaboration](github-collaboration.md): remotes, SSH keys, pull requests, code review, forks, issues, CI

Read them in this order. **Study tip:** keep a terminal open and use a scratch folder. Make mistakes there on purpose (create a conflict, reset, recover with `reflog`) so that nothing is frightening on a real project.

The rest of this page is the concept overview and quick reference.

## 1. In plain words

A graphical app is like ordering from a picture menu: you point at what is offered. The command line is like speaking to the cook: you must know the words, but you can ask for anything, repeat it exactly and write it down for next time.

Git is like the save points in a game. You choose when to save, you label each save, and you can return to any of them.

| Word | Meaning |
|------|---------|
| **Terminal** | The window you type into |
| **Shell** | The program inside it that reads your line and acts on it (for example `bash` or `zsh`) |
| **Command** | A program or built-in action you run by name |
| **Git** | The version control program on your computer |
| **GitHub** | A website that hosts Git repositories and adds collaboration tools |

Git and GitHub are different things. Git works fully without a network.

## 2. Anatomy of a command

```bash
ls -l notes
```

`ls` is the command, `-l` is an **option** (it changes how the command behaves) and `notes` is an **argument** (what to act on). Spaces separate the parts, so a name containing a space needs quotes: `"my notes"`.

## 3. Finding your way around

Files live in folders inside folders, like a tree. Your shell is always "standing" in one of them, the **working directory**, and relative paths start from there.

```bash
pwd                      # where am I?
ls                       # what is here?
mkdir practice           # make a folder
cd practice              # step into it
echo "hello" > a.txt     # create a file containing one line
cat a.txt                # show it
cp a.txt b.txt           # copy
mv b.txt notes.txt       # rename or move
cd ..                    # step back out
```

A path starting with `/` is **absolute** (from the top of the tree). `.` means "here", `..` means "one level up" and `~` means your home folder.

## 4. Pipes: joining small tools

Each command does one small job. A pipe (`|`) feeds the output of one into the input of the next, like stations on an assembly line. `>` sends output to a file (replacing it) and `>>` appends.

```bash
printf 'b\na\nb\n' | sort | uniq -c    # count how often each line appears
```

The same idea written in Python shows what each stage does:

```python
from collections import Counter

lines = "b\na\nb\n".splitlines()
for line, count in sorted(Counter(lines).items()):
    print(count, line)
# 1 a
# 2 b
```

## 5. Git's three areas

Think of posting a parcel. You work on things on your desk, you put the chosen ones in a box, then you seal and label the box.

| Area | What it holds | Moving on |
|------|---------------|-----------|
| **Working folder** | The files as you are editing them | `git add` |
| **Staging area** | The changes chosen for the next commit | `git commit` |
| **Repository** | The permanent history of commits | `git push` (to share) |

```bash
git init
git status                      # what has changed?
git add a.txt                   # choose
git diff --staged               # check what you chose
git commit -m "Add greeting"    # save with a message
git log --oneline               # read the history
```

A **commit** is a snapshot of the whole project plus an author, a date, a message and a link to the previous commit. Git names each one by a hash of its contents. You can compute the name Git gives a file's contents yourself:

```python
import hashlib

content = b"hello\n"
blob = b"blob %d\0" % len(content) + content
print(hashlib.sha1(blob).hexdigest())  # ce013625030ba8dba906f756967f9e9ca394464a
```

Change one byte and the name changes completely, which is how Git notices any change. (This is for the common SHA-1 repository format.)

## 6. Branches

A **branch** is a movable label pointing at a commit. Creating one is cheap: it copies no files. You use it to try something without disturbing `main`, then merge it back.

```bash
git switch -c fix-typo     # create a branch and move to it
git switch main            # go back
git merge fix-typo         # bring the work in
```

If both branches changed the same lines, Git stops with a **conflict** and asks you to choose. That is normal, not damage.

## 7. Undoing things

| Situation | Command | Safe on shared work? |
|-----------|---------|----------------------|
| Throw away unstaged edits | `git restore file` | Local only, and the edits are lost |
| Unstage, keep the edits | `git restore --staged file` | Yes |
| Fix the last commit | `git commit --amend` | Only before pushing |
| Cancel an old commit with a new one | `git revert <commit>` | Yes |
| Move the branch back | `git reset` | Only before pushing |
| Find a commit you "lost" | `git reflog` | Yes (local record) |

## 8. Working with others

A **remote** is another copy of the repository, usually on a server. `git clone` copies it, `git fetch` downloads what is new, `git pull` downloads and integrates it, and `git push` uploads your commits. The usual team flow is: branch, commit, push, open a **pull request**, get a review, let automated checks run, merge.

## 9. Common mistakes

| Mistake | Better |
|---------|--------|
| Running `rm -r` or `rm -rf` without reading the path | Run `pwd` and `ls` first; there is no recycle bin |
| Committing passwords or keys | List secret files in `.gitignore`; if one was pushed, change the secret, since deleting the file leaves it in history |
| Messages such as "changes" or "fix" | Say what changed and why |
| `git add .` without looking | Run `git status` and `git diff --staged` |
| Rewriting history others have pulled | Use `git revert` |
| Copying commands from the web unread | Understand each part first |

## 10. Where it appears in real work

- Servers are often managed with no graphical screen, only a shell.
- CI systems run your tests by executing shell commands on every push.
- Code review happens on pull requests, and releases are commonly marked with Git tags.
- When a bug appears, the history shows which change introduced it and why.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the terminal, the shell and a command? | The terminal is the window, the shell is the program that interprets what you type, a command is a program or built-in you run by name. |
| What do `pwd`, `ls`, `cd ..` do? | Show the current directory; list files; move up one folder. |
| How does a pipe work? | The output of the left command is fed as input to the right command. |
| What is the `PATH`? | The list of folders the shell searches to find a command by name. |
| What is dangerous about `rm -r`? | It permanently deletes a folder and everything inside it, with no recycle bin. |
| What are Git's three areas? | Working folder, staging area and repository. |
| What is a commit? | A snapshot of the project with an author, date, message and link to its parent. |
| What is a branch? | A movable label pointing at a commit. |
| `revert` or `reset` for a pushed commit? | `revert`: it adds a new commit and does not rewrite shared history. |
| How do Git and GitHub differ? | Git is the version control program; GitHub is a service that hosts repositories and supports collaboration. |

Back to the [part overview](../README.md).
