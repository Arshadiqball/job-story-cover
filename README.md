# job-story-cover

People checking a story against the required words.

Every required term is in the note or listed as a gap.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/job-story-cover
```

Manual:

```bash
cp -r skills/job-story-cover ~/.claude/skills/job-story-cover
```

## Command

```bash
python skills/job-story-cover/scripts/check.py check skills/job-story-cover/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
