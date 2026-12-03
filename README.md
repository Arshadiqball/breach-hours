# breach-hours

People stating how fast a breach notice goes out.

The hour count is the number in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/breach-hours
```

Manual:

```bash
cp -r skills/breach-hours ~/.claude/skills/breach-hours
```

## Command

```bash
python skills/breach-hours/scripts/check.py check skills/breach-hours/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
