# soupstack

My personal agent skills, published as used.

These are the live skills from my own setup, not a generalized library.
This is how I currently work, and it will keep changing: skills can be
changed, removed, or added at any time as my workflow evolves. Read a
skill before installing it, expect to adapt it, and see
[My setup](#my-setup) below.

## Skills

- [chefs-special-review](skills/chefs-special-review/SKILL.md): Extensive,
  phased review of a user-specified target, including security triage and
  reproducible issue bundles. Loads only when explicitly requested.
- [grilling](skills/grilling/SKILL.md): Interview the user in rounds of
  rigorous questions to stress-test a plan, decision, or idea before
  committing to it. Invoked when the user asks to be grilled. Adapted from
  Matt Pocock's skill of the same name; see
  [CREDITS](skills/grilling/CREDITS).
- [hangout](skills/hangout/SKILL.md): Build a fresh, ad-hoc, live
  3D interactive world where the user and agents can hang out, try things
  together, show work, type custom responses/notes, and work through
  decisions together. Invoked only when the user asks for one.
- [interpretation-test](skills/interpretation-test/SKILL.md): Blind-test
  how fresh agents understand a skill, prompt, or brief (recording what
  must come through and what should stay open first, comparing old vs.
  new when editing, and showing quoted results before committing). Used
  when requested or before changing what a skill asks agents to do.
- [mega-cook](skills/mega-cook/SKILL.md): Ambitious ground-up rethink of
  something to make it dramatically better, free to remove, rename, or
  rewrite what's there and go after the biggest improvements now instead
  of saving them for later. Invoked when the user asks to mega cook.
- [review-loop](skills/review-loop/SKILL.md): Fresh independent review
  before completing changes or opening a PR, or when explicitly requested.
  Reviewers check big-picture outcomes against what existed before, while
  implementers address findings against the user's goals and watch for
  slop-loops. Further rounds depend on unresolved consequential objections
  or material risk from subsequent changes.
- [super-siblings](skills/super-siblings/SKILL.md): Always-on main-thread
  sibling co-lead skill (subagents load it only when invited as a
  sibling). Gemini Neon, GPT Astra, Muse Wonder Full, and Claude Opus
  form team zero — four equal co-coordinators as top-level threads who
  form independent views first and decide together. They split big
  projects into independent parts with one team-zero owner each,
  starting fresh child teams (which can also delegate subagents or
  sub-teams of their own) while keeping a shared status file and
  requiring cross-family agreement before committing.

`super-siblings` and `review-loop` compose (implementation under
`super-siblings` ends with an independent review). `mega-cook` raises the
ambition on top of them when asked. `hangout` adds a live 3D space
on top when asked (all-Opus for building, with everyone joining).
`chefs-special-review` is a separate, much heavier explicit path.
`interpretation-test` checks skill, prompt, or brief wording before
committing changes. `grilling` stands alone.

## My setup

### Environment

These skills are written for, and only tested in, [my fork of T3
Code](https://github.com/soupslurpr/t3code), using Antigravity, Claude
Code, Codex, and Muse Code. The fork is linked because it is what I use,
not as a general recommendation: it is only tested on my desktop and
laptop, both running x86-64 Arch Linux with GNOME on Wayland.

T3's orchestrator delegates child tasks across providers, so a lead on one
provider can work with models from another. My fork also supports
specifying an access program (such as Daybreak Blue) when delegating,
which upstream T3 Code did not have last I checked. `chefs-special-review`
relies on that for its Daybreak Blue fallback; without it,
`chefs-special-review` will be limited if a provider refusal stops a
review.

### Models

Unless a skill or the user specifies a version, named model families mean
the latest available version.

- **Team zero (`super-siblings`):** Gemini Neon (`xhigh`, via
  Antigravity), GPT Astra (`xhigh`, via Codex), Muse Wonder Full
  (`xhigh`, via Muse Code), and Claude Opus (`xhigh`, via Claude Code;
  falling back in order to Claude Mythos at `high`, Claude Fable at
  `high`, or Claude Opus at `high` on Antigravity if unavailable, or
  straight to Antigravity when Claude's quota is out, since Mythos and
  Fable share it) form team zero, four equal co-coordinators. Whoever
  the user is talking to brings in the other three as top-level threads
  (`t3_thread_launch`) and speaks for the team. All members go by the
  files and threads themselves, inspect independently first, then compare
  notes and decide together. Big projects split into independently
  shippable parts (or two blind competing teams when nobody can tell
  which approach is best and a small test can't show it), with one
  team-zero owner per part starting fresh child teams via
  `delegate_task` (and child teams able to delegate subagents or
  sub-teams of their own when useful) while keeping a short shared
  status file. Before deciding who does what, they take a quick look at
  the Intelligence Index and Singularity Index on
  [Priors](https://mypriors.com), without sending it anything about the
  user, their project, or the task. Changes need their owner and one
  other team-zero member from a different model family to agree before
  committing, and anyone can hold a change with a concrete reason. If
  Opus's safeguards stop a thread, the user is told and the team either
  starts a fresh Claude Mythos thread at `high` (or Claude Fable at
  `high` if Mythos is unavailable) or hands that part to another
  team-zero sibling when another sibling is a better fit on the indices
  and quota headroom and cross-family review is already covered. If any
  member still can't participate, the run reports who's missing and why
  and continues without substitution; members judge provider headroom by
  remaining quota relative to time left until reset and lower their own
  effort only if quota still won't last.
- **Reviewer (`review-loop`):** GPT Astra (`xhigh`). OpenAI models are
  strong at digging deep and finding issues, and GPT Astra at `xhigh`
  gives strong review depth and fast turnaround while staying practical
  to run on every change within my included Codex usage limits.

## License

My own material is under the [MIT License](LICENSE). `grilling` is adapted
from Matt Pocock's MIT-licensed work, so his copyright and license notice
apply to his part of it; they are preserved in
[skills/grilling/CREDITS](skills/grilling/CREDITS).
