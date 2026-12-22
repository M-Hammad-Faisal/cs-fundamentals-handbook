# Professional Practice: Ethics, Privacy, Licences, Maintenance And Economics

**Prerequisites:** [Engineering practice](engineering-practice.md). Both the CS2023 curriculum and the SWEBOK guide treat these as part of the discipline, not as extras.

## 1. In plain words

Knowing how to build something is half the job. The other half is deciding whether and how you *should*, keeping it working for years, and spending effort where it pays. A builder follows safety rules, keeps the drawings for the next person and does not spend a fortune on a shed.

## 2. Ethics

Professional bodies publish codes of conduct; the [ACM Code of Ethics](https://www.acm.org/code-of-ethics) is a widely cited one. Read the original. In day-to-day work, ask:

| Question | Example |
|----------|---------|
| Who can be harmed, including people who never use it? | A scoring system that rejects applicants |
| Would the people affected be surprised? | An app reading contacts it does not need |
| Is what I am saying about it true? | Calling untested software "secure" |
| Who can stop or correct it? | An appeal route for an automated decision |

If you find a serious problem: write it down with evidence, raise it with your team, then escalate through the routes your organisation has.

## 3. Privacy

Laws differ by country (the EU's GDPR is one well-known example), so ask a qualified person about obligations. The engineering habits travel well: collect only what you need, keep it only as long as you need it, restrict who reads it, and keep it out of logs.

```python
import hashlib, hmac

def pseudonym(email, key):
    return hmac.new(key, email.lower().encode(), hashlib.sha256).hexdigest()[:12]

key = b"demo-key-keep-real-keys-in-a-secret-store"
print(pseudonym("Sam@example.com", key) == pseudonym("sam@example.com", key))   # True
record = {"email": "sam@example.com", "password": "hunter2", "plan": "free"}
safe = {k: v for k, v in record.items() if k in {"plan"}}
print(safe)   # {'plan': 'free'}
```

A pseudonym is **not** anonymous: whoever holds the key can link it again. Listing the fields you allow is safer than listing the ones you block.

## 4. Licences

Code on the internet is not free to use unless a licence says so.

| Family | Examples | In short |
|--------|----------|----------|
| Permissive | MIT, BSD, Apache-2.0 | Use widely; keep the notices (Apache-2.0 also addresses patents) |
| Copyleft | GPL, AGPL | Distributing (and for AGPL, offering over a network) can require sharing your source |
| No licence | a repository with no LICENSE file | You generally have no permission to reuse it |

This is a simplification, not legal advice. Check your employer's policy before adding a dependency or pasting code, including code an AI tool produced.

## 5. Maintenance

Most software is changed long after it is first written. The ISO/IEC 14764 standard groups maintenance as **corrective** (fix defects), **adaptive** (the environment changed), **perfective** (improve) and **preventive** (reduce future trouble). To change code you do not understand, first pin down what it does now:

```python
def legacy_shipping(weight):
    if weight <= 0: return 0
    if weight < 5: return 40
    return 40 + (weight - 5) * 7

pinned = {w: legacy_shipping(w) for w in (0, 1, 4, 5, 8)}
print(pinned)   # {0: 0, 1: 40, 4: 40, 5: 40, 8: 61}

def shipping(weight):
    if weight <= 0:
        return 0
    return 40 + max(0, weight - 5) * 7

print(all(shipping(w) == v for w, v in pinned.items()))   # True
```

These **characterisation tests** record behaviour, right or wrong, so a refactor cannot change it unnoticed. See [refactoring safely](engineering-practice.md).

## 6. Engineering economics

Effort is money and time. Compare what a change costs with what it saves, and be honest that both are estimates.

```python
def break_even_months(build_hours, saved_hours_per_month, upkeep_hours_per_month):
    net = saved_hours_per_month - upkeep_hours_per_month
    return None if net <= 0 else build_hours / net

print(break_even_months(80, 12, 2))   # 8.0
print(break_even_months(80, 3, 4))    # None
```

The second automation never pays for itself. Also see [prioritisation and technical debt](../04-oop/estimation-and-technical-debt/02-prioritisation-and-technical-debt.md).

## 7. Mentoring and influence

As scope grows, more of your effect comes through other people: review code to teach, write decisions down with their reasons, give credit, and ask before advising.

## 8. Common mistakes

- Treating ethics as someone else's department.
- Copying code with no licence.
- Logging whole request bodies, secrets and all.
- Rewriting old code before recording what it does.
- Counting the cost to build and forgetting the cost to keep.

## 9. Two real-world examples (illustrative)

**Example 1:** a debug log added during an outage kept full payment requests for months. The fix was an allow-list of loggable fields and a retention limit.

**Example 2:** a team rewrote a report job from scratch and lost a rounding rule that finance relied on. Characterisation tests would have shown it.

## 10. Practice

1. Which maintenance type is upgrading to a new Python version?
2. A repository has no licence. May you copy a function into your product?
3. 40 hours to build, saves 6 hours a month, upkeep 1. Months to break even?
4. Why is a hashed email address still personal data in many cases?
5. Name one question to ask before automating a decision about people.
6. What should a characterisation test assert when the current behaviour looks wrong?

<details>
<summary>Solutions</summary>

1. Adaptive.
2. Not without permission.
3. 40 / (6 - 1) = 8.
4. The same address always gives the same value, so it can be matched and often guessed.
5. How can someone affected contest it?
6. The current behaviour; raise the suspected bug separately.

</details>

## Sources

- [ACM Code of Ethics](https://www.acm.org/code-of-ethics): professional conduct
- [CS2023 knowledge areas](https://csed.acm.org/knowledge-areas/): ethics and the profession as part of the curriculum
- [SWEBOK Guide v4.0 topics](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics): professional practice, economics and maintenance areas
- [GDPR Article 5](https://gdpr-info.eu/art-5-gdpr/): data minimisation, storage limitation, security
- [GDPR Recital 26](https://gdpr-info.eu/recitals/no-26/): pseudonymised data is still personal data
- [MIT License](https://opensource.org/license/mit): keeping notices
- [BSD 3-Clause License](https://opensource.org/license/bsd-3-clause): keeping notices
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0): notices and patent grant
- [GNU AGPL v3](https://opensource.org/license/agpl-v3): source obligations for network use, compared with the GPL
- [Licensing a repository, GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository): what having no licence means
- [Software maintenance, Wikipedia](https://en.wikipedia.org/wiki/Software_maintenance): the four ISO/IEC 14764 types

Back to [Career path](README.md).
