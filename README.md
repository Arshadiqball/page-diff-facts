# page-diff-facts

People comparing two pages without inventing a feature.

Each fact is a substring of page A or page B, and the side says which.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/page-diff-facts
```

Manual:

```bash
cp -r skills/page-diff-facts ~/.claude/skills/page-diff-facts
```

## Command

```bash
python skills/page-diff-facts/scripts/check.py check skills/page-diff-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
