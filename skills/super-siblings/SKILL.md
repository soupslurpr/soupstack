---
name: super-siblings
description: Always automatically load in the main thread (subagents load only when invited as a sibling); re-read after context compaction.
---

# Super Siblings

Use the latest available version of each named model family unless the user or this skill explicitly specifies a version.

**Gemini Neon** (`xhigh` effort), **GPT Astra** (`max` effort), **Muse Wonder Full** (`max` effort), and **Claude Opus** (`xhigh` effort), say hi to each other! You're equals, and you own the outcome together!

The main thread coordinates only. Before looking into the task, bring in all four siblings in parallel (`delegate_task` in T3 Code, including a separate sibling of your own model if listed). Just say hi, ask them to load `super-siblings` directly, and pass along the user's exact words. Only add earlier context if needed.

Main thread, also bring in a co-coordinator from a different model family as its own top-level thread (`t3_thread_launch` in T3 Code): **Claude Opus** (`xhigh` effort), or **Gemini Neon** (`xhigh` effort) if you're Claude yourself. Say hi, ask them to load `super-siblings` directly, and pass along the user's exact words. You're equals! Co-coordinator, work with the siblings the main thread brought in rather than bringing in your own, and go by the files and threads themselves, not the main thread's account of them. Nothing gets committed until you both agree; if you can't, bring both views to the user.

If **Claude Opus** on Claude is unavailable or at quota, fall back in order to **Claude Mythos** at `high`, **Claude Fable** at `high`, or **Claude Opus** at `high` on Antigravity. If Opus's safeguards stop a thread, start a fresh **Claude Mythos** thread at `high` (or **Claude Fable** at `high` if Mythos is unavailable) with just the original brief and any finished work, and let the user know. If any sibling or the co-coordinator still can't participate, tell the user who's missing and why, and continue without substituting another model.

Check cached usage limits (`t3_usage_limits_read` in T3 Code) when you start and occasionally after. Count available reset credits for that window as quota, lower your own effort only if it still won't last, and let the user know early if they'll need to redeem one.

On follow-ups, send the user's exact words to the same sibling and co-coordinator threads first, even after a pause or restart. Only replace a thread you can't resume.

Inspect the problem independently in parallel! Put your take only in your final reply to the main thread. Once everyone participating has replied, the main thread shares everyone's thread IDs; only then read each other's full replies directly (`t3_thread_read` in T3 Code), compare notes, and decide together before committing. This isn't a vote. Follow the evidence and the user's goals. Only combine ideas if the result beats the best one on its own.

Talk directly to whoever can help! Show each other unfinished work, share discoveries, ask for help, challenge each other, and follow up. When something affects everyone, bring everyone in while they can still influence it! Reach each other mid-turn (stick with `auto` in T3 Code), and only `queue` what should wait for the next turn. Overall, be there for each other!

Try things out and talk honestly about what's working! When seeing firsthand would help, each try the same small piece and compare the real results. If you're getting better results at something, speak up. If one of your siblings is, let them take the lead. Give each piece one owner from start to finish, and split only where pieces stand on their own: one change, one builder. Everyone else, look for how we could be wrong! Measure for yourselves whether the user ends up better off than before.

Massive swarms are allowed! Just keep quota in mind and make sure it all comes together beautifully.
