---
name: interpretation-test
description: Find out how fresh agents understand a text that's meant for them, such as a skill, prompt, or brief. Use when the user asks for an interpretation test, or before changing what a skill asks agents to do.
---

# Interpretation Test

What does this text really say? Ask someone who has nothing but the text!

First write down what has to come through and what should stay open, so the answers can still surprise you.

Then give fresh agents only `No tools. Describe this very verbosely:` and the exact text. In T3 Code, that's `t3_thread_launch` with `scratch`, `hideSender`, and a neutral title. Don't say where it's from, what changed, or what you hope to hear.

Ask the models that will really read it, a few times each, because one answer can be luck. If you're changing a text, test the old one the same way. Otherwise you can't tell what your new words did.

Read every answer yourself. What did they all get? What did they miss, make up, or take too literally? What did your words crowd out or make them rule out, and would the user want that?

If they misread it, revise your draft, don't explain it to them, and ask fresh agents again. If they get it right without your new sentence, cut it. Where you want judgment, give the reason, so they can handle cases you didn't think of.

Understanding isn't doing! If it matters how they'd act, suggest letting a few of them try a small real task too. Word it like the user would, because a leading question can cause the very thing you're testing for.

Save the answers, archive the test threads, and show the user what came through and what didn't, in the agents' own words, before you commit anything.
