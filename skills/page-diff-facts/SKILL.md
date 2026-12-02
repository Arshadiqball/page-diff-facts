---
name: page-diff-facts
description: "Every fact is copied from page A or page B. Use when comparing a competitor page, a rewrite, or two drafts."
license: MIT
---

# Page diff facts

Each fact is a substring of page A or page B, and the side says which.

This is for People comparing two pages without inventing a feature. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste both pages. Copy facts. Do not add one.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page_a": "We compute the total from the lines.",
  "page_b": "Users type the total.",
  "facts": [
    {
      "side": "a",
      "text": "compute the total from the lines"
    },
    {
      "side": "b",
      "text": "type the total"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the facts and which page they came from.

Ask: Ship it, or change it?
