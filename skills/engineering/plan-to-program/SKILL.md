---
name: plan-to-program
description: Turn a concluded plan discussion into an issue-tracker program — parent spec, ratified decision register, a two-family adversarial review of the plan before any ticket exists, blocked child tickets, plus implementation and adversarial-review prompts posted on the parent. Use when the user wants a settled plan turned into issues, a program, or a set of blocked tickets ready for agents to pick up.
---

# /plan-to-program

Turn the plan agreed in this conversation into a GitHub issue program — parent spec,
ratified decision register, a plan review on two model families, blocked child tickets —
plus an implementation prompt and an adversarial review prompt posted on the parent.

Input: the current conversation (a concluded plan discussion). Tracker: GitHub via `gh`;
triage label `ready-for-agent`. Do not re-open decisions the conversation already settled.
This command ends when the issues and prompts are published. The plan review legs of
step 3 are the only sessions it launches — never an implementation session or the
program's final adversarial review.

## Instructions

### 1. Parent spec

Run the `to-spec` skill to synthesize the conversation into a spec (no interview) and
publish it as the parent issue.

### 2. Decision register

Collect every decision the plan leaves open, then split by consequence:

- **Broad** (canon-level, cross-cutting, or hard to reverse): ask the owner now, with
  concrete options and a recommendation; wait for ratification before publishing children.
- **Narrow** (bounded to one ticket): embed the exact question in that child's body and
  label the child `may-ask-owner` (create the label if it doesn't exist in the repo), so
  the owner knows to run it interactively, never headless.

Append the ratified decisions to the parent body as a lettered register (`D1`, `D2`, …;
pick the next unused letter series if prior programs already used `D`). Implementation
sessions implement to the register and never re-litigate it.

### 3. Plan review — before any child exists

A plan is cheapest to fix before it becomes tickets. Review the published spec and register
adversarially on two model families (Claude and GPT), then refine them.

**The plan review prompt.** Write one, dedicated to this plan and standalone (≤600 words,
same contract as step 5's prompts). It names the goal, quotes the register, and asks the
reviewer to:

- List the **premises** the plan rests on — facts about the code, the data, a tool, a
  model's ability, a cost — and check each one cheaply against the repo (read the code,
  run a command, a quick reproduction) instead of trusting the spec. A premise a child
  builds on that nobody has verified is at least `major`.
- For each premise only a measurement can settle, say whether the plan proves it before
  building on it, and propose the cheapest test that would: staged, cheapest first, with
  the bar and the stop rule written down before anything runs, escalating to a costlier
  test only when the cheaper one leaves the question open.
- Run a **pre-mortem**: the program shipped and missed its goal — name the likeliest ways.
- Check the register: decisions that contradict each other or the repo's canon (ADRs,
  agent rules), and decisions the spec leaves open without saying so.
- Check the shape: work the goal needs that no part of the plan covers, and any part too
  big for one fresh session.
- Report findings, not fixes, ranked `fatal | major | minor | watch`, each with its
  evidence and the realistic situation in which it would bite. "Sound as written" is a
  valid verdict — do not manufacture findings.

**Run it** with the `adversarial-review` skill (read it now): its script with
`--parent <parent> --prompt-file <file> --post`, both legs, each in a throwaway clone. Pick
the Claude leg's model by step 6's review rule. If a leg cannot run, say so and ask the
owner whether to go on with one — never stand in for it with a second run of the same
family.

**Refine.** Merge the two reports into one list — one row per distinct defect, with the leg
that raised it — and check every row against the repo yourself. A row you cannot confirm
is marked **not reproduced**, with what you tried, and goes no further. Give each confirmed
row one disposition:

- **amend** — change the spec. An unproven premise becomes a first child: the cheapest
  staged measurement, with its stop rule, that blocks every child building on it. A
  missing piece becomes part of the plan.
- **ask** — it touches a ratified decision or opens a broad one: put it to the owner with
  options and a recommendation, and amend the register in place on their answer.
- **reject** — say why.

Every reproduced `fatal` or `major` is **amend** or **ask**. Edit the parent body, then
append a `## Plan review` section: the legs and their models, the disposition table, and
what changed. The owner may waive this step for a small, low-stakes plan; record the
waiver in that section instead.

### 4. Child tickets — the one human gate

Run the `to-tickets` skill against the spec: vertical tracer-bullet children with explicit
blocking edges. Size each child so a fresh implementation session — child body + register +
the code zones and tests it names — stays well under the ~100k-token warning line
(`docs/references/prompting-and-context-guide.md`, CE-2); split a child rather than let it
sprawl, and bundle trivial related items rather than minting micro-issues. The skill's
breakdown quiz is the only human gate: wait for owner approval, then publish the children
under the parent with native blocking relationships and `ready-for-agent`.

### 5. Author the two prompts

Write both prompts against `docs/references/prompting-and-context-guide.md`: standalone
fresh-session briefs (HO-8), tiered context loading (CE-3/CE-4), explicit success criteria
and stopping rules (PR-1), an escape hatch (PR-8). Target ≤800 words each.

A design or measurement child — the premise tests from step 3 among them — gets a
dedicated prompt of its own, posted as a comment on that child; say in the implementation
prompt which children carry one, so a generic implementation session never tries to ship
code for them.

**Implementation prompt** — verbatim-runnable, one child per fresh session:

- Names the repo, the parent issue, the program's purpose, and the register as binding —
  no reliance on chat history.
- Task selection: read the parent (spec + register + child list); the task is the
  lowest-numbered OPEN child whose blockers are all CLOSED; if none qualifies, comment
  that on the parent and stop. State the selected child and a one-sentence reason before
  touching anything.
- If the selected child carries `may-ask-owner`, surface its embedded question to the
  owner and wait — never guess an owner decision.
- Context loading, tiered: child body → register → `CLAUDE.md` → `CONTEXT.md` → only the
  code/doc zones the child names plus their seam tests. No whole catalogs, no unrelated
  ADRs.
- Implement with the `implement` skill (TDD at the child's named seams), test external
  behavior only, docs updated in the same change (CLAUDE.md § Keep Documentation Current).
- "Blocked" is a valid outcome: comment the concrete blocker on the child and stop —
  never improvise around a ratified decision.
- Finish: `/code-review` and fix what it finds; full suite green (never skip, xfail, or
  weaken an existing test to pass); commit directly to `main` referencing the child; push
  to `origin main` (the pre-push hook must pass — never bypass it); close the child with a
  summary comment: what shipped, commit hash, suite count, any residue. Then stop —
  exactly one child per session.

**Adversarial review prompt** — run in a fresh session after all children ship:

- Findings, not fixes: edits nothing, closes nothing; deliverable is ONE ranked findings
  report posted as a comment on the parent.
- Dedicated to this program, never a generic checklist: it names this program's goal, its
  register entries, and the specific reproductions that would show each one broken.
- Runnable headless by either model family, in a fresh clone: `/adversarial-review` runs
  it once on Claude and once on GPT, and `/findings-to-program` synthesizes the two
  reports. So it says how to set up and run the suite from a clean clone rather than
  naming a path only the owner's checkout has, and marks any harness-only step "if
  available".
- Verifies the program goal end-to-end, not the diffs alone: re-attack shipped code with
  fresh reproductions; never trust closing comments.
- Checks the decision register was honored exactly, no fix regressed a neighbor, and
  instruction surfaces agree with the mechanisms they describe.
- Runs the project's full test suite itself, plus any repo-specific checks the project's
  agent rules (CLAUDE.md / AGENTS.md) name.
- Ranks findings `fatal | major | minor | polish | watch`, each with a concrete
  reproduction, evidence, and the realistic situation in which it would bite — or a plain
  statement that it needs a hand-edited or otherwise unlikely state. "Verified clean" is a
  valid verdict — do not manufacture findings.
- Ends with what was verified by running it, what was only read, what could not be
  checked and why, and an explicit verdict against the program goal.

### 6. Recommend a model

A recommendation, never binding, with a one-line reason each time:

- **Each child:** post `Recommended model (not binding): …` as a comment on the child. The
  strongest tier (for Claude, Fable) only where it clearly beats the standard one (Opus):
  open design, a measurement whose plan can waste a billed run, reading noisy results.
  Build-to-spec, lookup and mechanical work get the standard tier.
- **The review:** one line directly above the adversarial review prompt,
  `Recommended review model (Claude leg): …`. The strongest tier when the program touches
  an owner approval, an acceptance or publish gate, or anything that decides a billed run;
  when it has four or more children or spans several modules; or when it is a fix program
  whose last review found a fatal or major defect. Otherwise the standard tier. The review
  runs once per program, so lean to the stronger model when unsure.

This is a guess made before any code exists. `/adversarial-review` re-checks it against the
shipped diff, so do not treat it as settled.

### 7. Deliver

Post both prompts as one comment on the parent issue, then print them in chat with a link
to the parent. Done when: parent + register + the plan review section + approved children are
published, each child carries its model line, and the prompts are posted and printed.
