# sourced-claims

Writers who need a claim tied to a source note.

Every claim is a substring of the notes. A number in a claim must be in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sourced-claims
```

Manual:

```bash
cp -r skills/sourced-claims ~/.claude/skills/sourced-claims
```

## Command

```bash
python skills/sourced-claims/scripts/check.py check skills/sourced-claims/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
