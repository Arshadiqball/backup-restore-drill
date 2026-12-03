# backup-restore-drill

People proving a backup can be restored.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/backup-restore-drill
```

Manual:

```bash
cp -r skills/backup-restore-drill ~/.claude/skills/backup-restore-drill
```

## Command

```bash
python skills/backup-restore-drill/scripts/check.py check skills/backup-restore-drill/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
