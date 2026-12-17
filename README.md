# soupstack

My personal agent skills, published as used.

These are the live skills from my own setup, not a generalized library.
This is how I currently work, and it will keep changing: skills can be
changed, removed, or added at any time as my workflow evolves. Read a
skill before installing it, expect to adapt it, and see
[My setup](#my-setup) below.

## Skills

- [grilling](skills/grilling/SKILL.md): Interview the user in rounds of
  rigorous questions to stress-test a plan, decision, or idea before
  committing to it. Invoked when the user asks to be grilled. Adapted from
  Matt Pocock's skill of the same name; see
  [CREDITS](skills/grilling/CREDITS).
- [review-loop](skills/review-loop/SKILL.md): Fresh independent review
  before completing changes or opening a PR, or when explicitly requested.
  Implementers address findings against the user's goals and actual
  requirements. Further rounds depend on unresolved consequential
  objections or material risk from subsequent changes.
- [super-review](skills/super-review/SKILL.md): Extensive, phased review
  of a user-specified target, including security triage and reproducible
  issue bundles. Loads only when explicitly requested.
- [super-twins](skills/super-twins/SKILL.md): Always-on main-thread twin
  co-lead skill (subagents load it only when invited as a twin). Gemini
  Neon and GPT Astra form independent views first, decide together, and
  communicate closely throughout the work. Additional cross-lab advisors
  are available on demand.

`super-twins` and `review-loop` compose (implementation under
`super-twins` ends with an independent review). `super-review` is a
separate, much heavier explicit path. `grilling` stands alone.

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
which upstream T3 Code did not have last I checked. `super-review` relies
on that for its Daybreak Blue fallback; without it, `super-review` will be
limited if a provider refusal stops a review.

### Models

Unless a skill or the user specifies a version, named model families mean
the latest available version.

- **Co-leads (`super-twins`):** Gemini Neon (`xhigh`, typically the main
  thread via Antigravity) and GPT Astra (`max`, via Codex) operate as
  equal twin co-leads by default. They investigate independently before
  comparing their conclusions, then stay in frequent contact through
  delivery, including when review uncovers consequential or recurring
  problems.
- **Additional perspectives (`super-twins`, on demand):** Muse Wonder
  Full (`max`, fairly fast for a third opinion) and Claude Mythos (`max`,
  slower but thorough, falling back in order to Claude Fable at `max`,
  Claude Opus at `max` on Claude, or Claude Opus at `high` on Antigravity
  if unavailable or at quota) are consulted when asked or when another
  independent perspective is likely to materially improve the outcome.
- **Reviewer (`review-loop`):** GPT Astra (`xhigh`). OpenAI models are
  strong at digging deep and finding issues, and GPT Astra at `xhigh`
  gives strong review depth and fast turnaround while staying practical
  to run on every change within my included Codex usage limits.

## License

My own material is under the [MIT License](LICENSE). `grilling` is adapted
from Matt Pocock's MIT-licensed work, so his copyright and license notice
apply to his part of it; they are preserved in
[skills/grilling/CREDITS](skills/grilling/CREDITS).
