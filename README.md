# redirect-host-allow

People allowing redirects only to known hosts.

Every redirect host is on the allow list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redirect-host-allow
```

Manual:

```bash
cp -r skills/redirect-host-allow ~/.claude/skills/redirect-host-allow
```

## Command

```bash
python skills/redirect-host-allow/scripts/check.py check skills/redirect-host-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
