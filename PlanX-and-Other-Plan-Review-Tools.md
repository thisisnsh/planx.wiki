# PlanX and other plan-review tools

```bash
npm install --global @thisisnsh/planx
```

This page exists because "review your agent's plan before it runs" is now a
category with several real tools in it, and picking between them is easier with
an honest description than with four landing pages. PlanX is one option. It is
not the right one for everyone, and the sections below say where it is not.

Details of other tools were accurate when written and are worth checking against
their own docs before you decide.

## The short version

| | Where you review | Install | Also reviews code | Sharing |
| --- | --- | --- | --- | --- |
| **PlanX** | Terminal | `npm i -g @thisisnsh/planx` | No — plans only | No, local files |
| **Plannotator** | Browser UI, VS Code, Obsidian, Bear | `curl \| bash`, or a Claude Code plugin | Yes — diffs and PRs | Yes, web + team |
| **Agent plan mode** | In the agent | Built in | n/a | No |
| **A markdown file** | Your editor | Nothing | n/a | Via git |

## Agent plan mode

The one you already have. Claude Code's plan mode, and its equivalents, make the
agent research first and gate on accept/reject.

**Choose it when** the change is small enough to review in one read and you are
building it in the session you planned it in. That is a large share of all work,
and adding an artifact to it is overhead.

**Its limit** is that the plan is a message: not addressable, not comparable
across revisions, gone when the session is, and approvable only as a whole.
[Plan mode vs. a reviewable plan](Plan-Mode-vs-a-Reviewable-Plan) works this
through properly.

PlanX is not an alternative to plan mode — it starts where plan mode's gate
ends, and the skill exits plan mode before it does anything else.

## A markdown file in the repo

Have the agent write `PLAN.md`, review it in your editor, commit it, tell the
agent to build it. No tool at all.

**Choose it when** the plan should be part of the repository's history — a
migration other people need to read, or a decision worth keeping next to the
code. Git gives you diffs and review for free, and your editor is better at
editing text than any TUI.

**Its limits** are that nothing connects the file to the agent. There is no
recorded session to resume with your comments still in context, no notion of
"the version I approved" that a build command can refer to, and the comments you
leave are prose the agent has to interpret rather than feedback anchored to
lines. You are also now maintaining a file in a repository that does not
otherwise want it.

PlanX is that workflow with the plumbing attached: the store outside the repo,
the version number as the unit of approval, and the hand-off back into the
session that wrote it.

## Plannotator

The closest thing to a direct comparison, and a genuinely good tool. Open
source, installs with `curl -fsSL https://plannotator.ai/install.sh | bash`, and
also ships as a Claude Code plugin. It hooks the agent at plan time, opens a
visual UI where you annotate the plan inline, tracks revisions with diffs, and
feeds structured feedback back to the agent. It works with Claude Code, Codex,
Gemini CLI, Copilot CLI and others.

It does two things PlanX does not do at all:

- **Code and PR review.** `/plannotator-review` takes a GitHub PR or GitLab MR
  URL, and it annotates code diffs, files and documents — not just plans. PlanX
  reviews plans and stops there.
- **Editor and browser surfaces, and sharing.** A web interface, VS Code,
  Obsidian and Bear integrations, and reviews you can share with a team. PlanX
  is a terminal program writing local files; there is nothing to share but the
  files.

**Choose Plannotator if** you want one review layer across plans, diffs and pull
requests; if you would rather annotate in a visual UI or inside your editor than
in a terminal; or if the review is something a colleague needs to see.

**Choose PlanX if** you would rather not leave the terminal — no browser tab, no
editor context switch, the review in the same window as the agent; if you want
the plan to be a versioned file on disk that a build command refers to by
number; or if you want to plan in one agent and build in another, with PlanX
resuming the original session, replaying its launch flags, and carrying your
feedback into it. See [Hand-offs](Hand-offs) and
[Resuming a build](Resuming-a-Build).

The two also differ in shape. Plannotator is broad — a review layer over
everything an agent produces. PlanX is narrow — the plan, the versions of it,
and the approval. Which is better depends entirely on whether you want one tool
for the whole surface or one tool that does this part properly.

## What is actually particular to PlanX

Not a feature list; the four things that are hard to get elsewhere.

**The version number is the unit of approval.** You approve `v3`, and `revise`,
`execute` and `show` all refuse to default to `latest` — because a plan can gain
a version between your review and the command, and defaulting is how an agent
ends up building something nobody read. See
[Versions and diffs](Versions-and-Diffs).

**Resuming, not re-prompting.** PlanX records the session id *and* the launch
line, and replays both — so revising continues the conversation that did the
research, with `--model opus --add-dir ../shared` and everything else the tab
was granted. See [Resuming a build](Resuming-a-Build).

**Cross-agent by construction.** The plan is a file, so Claude Code can plan and
Codex can build. The hand-off is a plan id and a version. See
[Custom agents](Custom-Agents).

**A review built for long plans.** `space` folds the section under the cursor,
`h` folds every comment at once, `j` jumps between them, and the diff collapses
unchanged runs. A 400-line plan stays walkable. See [Reviewing](Reviewing).

## What PlanX does not do

Stated plainly, so nobody installs it expecting them:

- No code review, no diff review, no pull request review.
- No web UI, no editor integration, no way to share a review with a colleague.
- No hook that intercepts the agent — you invoke the skill, the agent stops, you
  open the review.
- Nothing hosted. Plans are local files in `~/.planx` and stay there.

## Next

- [Why review an agent's plan](Why-Review-an-Agents-Plan) — the case for doing
  this at all.
- [Installation](Installation) — if you want to try it.
- [FAQ](FAQ) — short answers to the rest.
