---
name: adversarial-review
description: Run a shipped program's adversarial review prompt — or a plan's review prompt before its tickets exist — headless on two model families (Claude and GPT) and collect one findings report from each. Use when the user wants a finished program or a plan reviewed, asks to run the adversarial review on a parent issue, or when another skill needs the two review reports.
---

# /adversarial-review

Run the adversarial review prompt posted on a program's parent issue twice — once on Claude,
once on GPT — headless, in parallel, each in its own throwaway clone. The deliverable is two
independent findings reports. This skill finds; it does not judge, fix, or file anything.
Turning the reports into work is `/findings-to-program`.

## Instructions

### 1. Name the program

Identify the parent issue. The review prompt is the fenced block under the parent's
"Adversarial review prompt" heading (`/plan-to-program` puts it there). Every child must
be closed; a program reviewed half-shipped produces findings about missing work.

**Plan review.** `/plan-to-program` step 3 also uses this skill, on a plan whose parent
exists but whose children do not yet. Its prompt is a file, passed with `--prompt-file`;
with no children the closed-children check passes. The caller merges and acts on the two
reports — this skill still only runs the legs and reports.

### 2. Choose the Claude model

The parent may carry `Recommended review model (Claude leg): …` above the review prompt.
That line was written before any code existed, so check it against what shipped: the
children that were added since, and the size and reach of the diff (`git log` over the
program's commits). Use the strongest tier (Fable) when the program touches an owner
approval, an acceptance or publish gate, or anything that decides a billed run; when it has
four or more children or spans several modules; or when it is a fix program whose last
review found a fatal or major defect. Otherwise the standard tier (Opus). The review runs
once per program, so lean to the stronger model when unsure.

Tell the owner in one line which model you will use and why — and that it differs from
the parent's line, if it does — then pass it as `--claude-model`. The owner's stated
choice wins. The GPT leg takes the project's pinned model; do not pick one.

### 3. Run both legs

```bash
python3 <this skill's directory>/scripts/run_review.py --parent <N> --out <scratch dir>
```

Run it from the checkout under review, in the background: a full review takes tens of
minutes per leg. The script refuses, with the reason, when the prompt is missing, a child
is open, or a CLI is absent. Useful flags:

- `--claude-model` — the model chosen in step 2. `--gpt-model` — only when the project
  pins none. Left out, each is read from the `claude` and `opencode` rows of the project's
  `config/executors.md` when it has one. Never copy a model id from an old record.
- `--post` — also post each report verbatim as a comment on the parent. Use it for a real
  review; leave it off for a trial.
- `--in-place` — review the live checkout instead of clones. Only when the review needs
  files a clone lacks (caches, private data) and no other session is writing there.
- `--legs claude` or `--legs gpt` — one leg, when the other report already exists.
- `--force` — review although children are open; say so when you report.

Both reviewers can run commands — the suite, the CLI, reproductions on throwaway fixtures —
and neither can edit files. A clone keeps their files apart from the owner's work; it is
not a sandbox, so a reviewer may still read outside it (for example, borrow the owner's
virtualenv).

Both legs get the same prompt, verbatim, behind a short preamble that tells the reviewer to
print its report instead of posting it. Neither sees the other's report or this
conversation. Do not add your expectations to the prompt.

### 4. Report

When the script exits, read both reports and tell the owner, per leg: the model, the verdict, the
count of findings by severity, and anything the leg said it had to skip. If a leg failed,
say which and why (its raw log is beside the reports), and ask whether to rerun it or go on
with one — never stand in for a missing leg with a second run of the same family.

Stop there unless the owner asked for more. Do not merge, rank, or dispute the findings
here: that is the synthesis step of `/findings-to-program`, and it reads the two reports
this skill leaves in the output directory (or on the parent, with `--post`).
