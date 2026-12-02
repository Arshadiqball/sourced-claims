---
name: sourced-claims
description: "Every claim is copied from the source notes, including its numbers. Use when writing a brief, a caption, or a paragraph that states facts."
license: MIT
---

# Sourced claims

Every claim is a substring of the notes. A number in a claim must be in the notes.

This is for Writers who need a claim tied to a source note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Claims are copied, not improved.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The form conversion was 40 percent in March.",
  "claims": [
    "The form conversion was 40 percent in March."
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

Show the claims under the notes.

Ask: Ship it, or change it?
