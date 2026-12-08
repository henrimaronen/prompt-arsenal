---
name: naming-review
description: "Review the names of variables, functions, classes, and other identifiers against Ousterhout's naming rules (A Philosophy of Software Design, ch. 14) and propose concrete renames. Use whenever reviewing code, a diff, a PR, or a file, and whenever the user asks about naming, renaming, readability, or 'is this a good name', even if they don't mention naming explicitly. Code reviews should always include a naming pass."
---

# Naming review

A name is a small piece of documentation. A good one tells the reader what a thing is without making them look at its declaration. A bad one hides bugs: in the Sprite OS, `block` was used for both file blocks and disk blocks, and the resulting data-corruption bug took months to find. This skill checks names so that kind of confusion is caught during review.

## Scope

- **Reviewing a diff or PR:** judge names the change **adds or renames**, plus existing names whose meaning the change alters. Leave untouched code alone unless the user asks.
- **Reviewing a file or snippet:** judge every name in it.

Before judging, read the domain vocabulary (spec, issue, README, puzzle text, surrounding code). Good names reuse the words the domain already uses.

## The test

Read the name with no other context and ask whether a reader could correctly guess:

1. what the thing is or holds, and
2. what it is *not*.

If either answer is no, it's a finding.

## Criteria

- **Vague Name**: could refer to many things (`data`, `result`, `info`, `value`, `tmp`, `status`, `count`, `handle`, `manager`). → Name what it holds or does: `count` → `retryCount`.
- **Imprecise Name**: says something, but not the thing that matters (`blinkStatus` for a visibility flag). → Name the meaning, not the mechanism: `cursorVisible`.
- **Type-not-role Name**: repeats the type instead of the meaning (`numbers`, `strList`, `dict1`). → Use domain words: `ids`, `userEmails`.
- **Inconsistent Name**: one concept with several names (`user`/`account`/`member`), or one name used for several concepts (`block` for file and disk blocks). → One name per concept, and never reuse it for anything else.
- **Non-predicate Boolean**: a boolean that doesn't read as true/false (`flag`, `status`, `check`). → `isX`, `hasX`, `shouldX`, `xEnabled`.
- **Redundant Words**: words that add nothing (`theUser`, `userObject`, `fileData`, `FooClass`). → Drop them.
- **Over-short Name in Wide Scope**: `i`, `x`, `n` used far from the declaration. Short names are fine in a few-line loop. → The wider the scope, the more descriptive the name.
- **Mapping without key/value**: `counts`, `cache`, `lookup` with no hint of what maps to what. → `countsById`, `userById`.
- **Shadowed Built-in**: a name that hides a language built-in (`id`, `list`, `type` in Python). → `id_`, `item_id`.
- **Hard to Pick Name** (design smell): the unit does several things, so no short, precise name fits (`processAndSave`, `handleStuff`). → Report it as a design problem: split the unit rather than just renaming it.

## Rules

- **The repo wins.** Documented conventions (casing, prefixes, abbreviations, language idioms) override these criteria.
- **Findings are judgement calls.** Label them "possible Vague Name", not hard violations. Name length matters less than scope: precision needs grow with how far a name travels.
- **Skip what tooling enforces**, such as casing linters.
- **Every finding needs a concrete rename.** "Unclear name" with no alternative isn't useful to the reader.
- **Mention cross-file impact.** If a rename touches other files (imports, public APIs), say so and offer a lower-impact option such as an import alias.

## Output format

One line per finding, most impactful first:

`file:line` · `oldName` → `suggestedName` · category · one-line reason

End with a one-line verdict: number of findings, or "Names look good" if there are none. Don't invent findings to fill the report.

## Example

Input (`1.py`, puzzle: "find the three IDs that appear most often"):

```python
from data import numbers
counts: dict[int, int] = {}
for number in numbers:
    ...
```

Output:

- `1.py:1` · `numbers` → `ids` · Type-not-role Name · the puzzle calls them IDs (defined in `data.py`; or use `from data import numbers as ids`)
- `1.py:3` · `number` → `id_` · Type-not-role Name · match the collection, avoid shadowing `id()`
- `1.py:2` · `counts` → `id_counts` · Mapping without key/value · say what is counted

3 findings.
