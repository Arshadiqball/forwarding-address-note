---
name: forwarding-address-note
description: "Checks a forwarding note against the address you wrote down. Use when giving a landlord a forwarding address."
license: MIT
---

# Forwarding address

The street number in the note is the one on your form.

This is for Renters sending the address the deposit should reach. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Forwarding address 75 Maple Road from 2026-02-01.",
  "anchor": "forwarding address",
  "fact": "Maple Road",
  "draft": "My forwarding address is 75 Maple Road, starting 2026-02-01."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
