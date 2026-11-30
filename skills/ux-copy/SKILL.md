---
name: ux-copy
description: Every visible word - voice, sentence case, action and confirmation patterns, error copy, numbers, dates, plurals and typography. Use when writing any label, title, toast, error or empty state.
---

# UX copy

Every visible word: labels, titles, descriptions, toasts, errors, empty states, placeholders. Copy is UI; a wrong word is a bug. Button placement is `ui-forms`; toasts and their timing are `ui-data`; type rendering is `typography`; enumeration-safe wording is `enumeration`.

## When to use

- Writing any visible text: a label, title, toast, error, empty state or placeholder.
- Naming an action, a confirmation or a link.
- Formatting numbers, dates, names or plurals.
- Reviewing UI text before merge.

## Reference files

| Read | When |
| --- | --- |
| [references/copy.md](references/copy.md) | Writing any visible text: labels, titles, toasts, errors, empty states |

## 1. Copy

- Sentence case; verb + object on actions; toasts are a past-tense fact with a full stop ("Acme deleted."); a confirmation title is a question naming the target ("Delete Acme?"); descriptions only when they add something the title doesn't.
- **NEVER render text taken from the URL** (`?notice=` selects a fixed message by key; unknown keys show nothing): it is a phishing/content-injection vector.
- Links name their destination (never "Click here" or a bare "Learn more"); toggles describe the ON state; strings are built whole with plural rules, never concatenated.
- **Show the API's error message**; don't invent one. Never wording that reveals whether an account or address exists.
- Typography: ’ “ ” – … . Details in [references/copy.md](references/copy.md).

## Pre-merge checklist

- [ ] Copy follows [references/copy.md](references/copy.md); nothing from the URL rendered.
- [ ] Sentence case, verb + object actions, full-stop success toasts, question-form confirmation titles.
- [ ] Errors say what to do and use the API's message; no existence oracle.
- [ ] Strings are whole with plural rules; numbers, dates and lists go through `Intl`.
- [ ] Punctuation matches the reference exactly, and the tests match it (`ui-tests`).
