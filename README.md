# forwarding-address-note

Renters sending the address the deposit should reach.

The street number in the note is the one on your form.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/forwarding-address-note
```

Manual:

```bash
cp -r skills/forwarding-address-note ~/.claude/skills/forwarding-address-note
```

## Command

```bash
python skills/forwarding-address-note/scripts/check.py check skills/forwarding-address-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
