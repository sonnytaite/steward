---
name: convene
description: Group work instead of a pipeline — for a question that deserves deliberation, run three to five framings of the same strong model concurrently on one shared workspace, let them read and answer each other, add a dissenter the group cannot persuade, consolidate with the disagreement trail kept, have a fresh read-only checker test the citations and coverage, then gate. Run "/steward:convene <question>" for assessments, reviews, triage calls and research questions; never for execution loops.
argument-hint: "<question> [--lenses a,b,c] [--rounds 1|2] [--context path,path]"
---

# /steward:convene: deliberation as group work

Read `${CLAUDE_PLUGIN_ROOT}/steward/handbook.md` § Convene. This is the Navier-Stokes lesson at small scale: keep roles as permission boundaries, drop the sequencing, work on a shared object, keep one critic the group cannot persuade, verify outside the group, gate with a person.

## 0. Bounds

Five framings at most, two rounds at most, eight file reads per framing, one dissenter, one consolidation, one check. If the question is really an execution task (write code, draft the document, run the pipeline), say so and decline: convene is for deliberation points.

## 1. Workspace

Create `<scratchpad>/convene-<slug>/` with:

- `question.md`: the question verbatim, what a good answer looks like, and the bounds.
- `context.md`: the relevant pages. Find them with Grep/Glob over the vault wiki and the research repo (respect the shield: skip pages whose frontmatter carries `do-not-syndicate`, and truncate any page at a body marker line). Eight pages at most, paths cited.
- `framings.md`: the lenses. Default to three chosen for the question (for example: evidence, cost, risk; or clinician, engineer, union; or for, against, what-would-change-my-mind). `--lenses` overrides.

## 2. Round one (independent, parallel)

Spawn one `general-purpose` agent per framing **in a single message** so they run concurrently. Each gets: the workspace path, its lens, the instruction to read `question.md` and `context.md` only (plus at most eight files it chooses), and to write `round1-<lens>.md`: its answer, its three strongest claims each with a citation, and the one thing that would change its mind. It must not read other framings' files in round one.

## 3. Round two (they read each other)

If `--rounds 2` (default): spawn the same framings again, each told to read all `round1-*.md`, then write `round2-<lens>.md`: what it now concedes, what it still disputes and why, and a revised answer. This is the messaging step; keep it to one round.

## 4. Dissenter (the critic the group cannot persuade)

Spawn the `steward-dissenter` agent (read-only) with the workspace. Its only job is to argue that the emerging consensus is wrong: the strongest counter-case, the claim with the weakest citation, the assumption everyone shared. It writes nothing; it returns text you save as `dissent.md`.

## 5. Consolidate

You (the doer) write `consolidated.md`: the answer, the disagreement trail (who conceded what, what stays disputed), the dissenter's strongest point and whether it survives, every claim with its citation, and what would change the answer. No claim without a path. Keep it under a page.

## 6. Check (citations and coverage, outside the group)

Spawn the `steward-checker` agent (read-only) with the workspace. Tell it to read `question.md`, `context.md` and `consolidated.md` only. It has not seen the rounds or the dissent, so it meets the answer the way a reader will. It opens each cited source and returns three lists: claims the cited source does not support, places where the answer disagrees with itself, and relevant facts in the pages that the answer does not use. Save what it returns as `check.md`.

Then amend `consolidated.md` once:

- **Citation finding:** correct the claim to what the source says, cite the right source, or cut the claim. Do not keep a claim because it is probably true.
- **Internal conflict:** resolve it, or state it under the disagreement trail.
- **Unused fact:** use it where it changes the answer. Otherwise list it under a `Not used` heading with one line on why.
- Add a `Check` line at the end: how many claims were checked, how many findings, and what changed.

One pass. The checker is not run again on the amended answer. If its verdict is `return` and the sources cannot repair the claim, say so at the gate and let the person decide.

## 7. Gate

Present the amended `consolidated.md` in conversation, leading with the answer and stating the checker's verdict. Ask (AskUserQuestion): **keep as a candidate** (copy to the vault's `surfaces/_inbox/` with provenance `convene://<slug>` so /weave can triage it), **act** (only if the action is inside the vault or research repo and reversible), or **drop**. Log with `rails/steward.py log --event convene --detail "<slug>: <verdict>"`.

## Guardrails

- Same model for every framing; diversity is in the lens, not the weights.
- The dissenter is read-only and is never one of the framings.
- The checker is read-only, is never one of the framings or the dissenter, and is the same model tier as the framings. It is not given the round files, the dissent or the doer's reasoning.
- Nothing shielded enters the workspace.
- Say the token cost at the end: N framings × rounds is N× a single answer, plus the dissenter and the checker, and that is the price of the disagreement trail.
