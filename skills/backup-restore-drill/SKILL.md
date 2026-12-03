---
name: backup-restore-drill
description: "The backup, the restore, and the read-back are done. Use when writing a restore drill, a backup test, or a recovery note."
license: MIT
---

# Backup restore drill

Every required check is marked done.

This is for People proving a backup can be restored. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "backup",
      "done": true
    },
    {
      "id": "restore",
      "done": true
    },
    {
      "id": "readback",
      "done": true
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

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
