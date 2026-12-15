# Advent of Cyber 2026, Day 6: hLLM Alone

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 6.
Difficulty: beginner.
Topic: how LLMs actually generate text (next-token prediction), and using an LLM for real security tasks.

## Objective
A phishing email was too personalised and too fast to have been written by a human. Task: understand the machine behind it (an LLM), then use AI agents for real security work, email triage and research.

## Steps
1. Learned the core mechanic first: an LLM reads everything in the message so far and predicts the single most probable next token, adds it, reads again, repeats. That's the whole mechanism, next-token prediction.
2. Learned the transformer architecture reads the whole input at once (not left-to-right like older systems), which is why generated text stays coherent start to finish.
3. Learned hallucination: the model predicts plausible text, not looked-up fact, so it can state something confidently wrong. Not a bug, a side effect of how it works.
4. Used an agent to analyse a sample phishing email, it flagged the mismatched sender domain, the suspicious link, and the urgency/reward pattern.
5. Used multi-stage prompting for a research task instead of jumping straight to the answer: broad question first, then narrower, then actionable, to build enough understanding to catch a hallucination if one showed up.
6. Flag: `THM{redacted}`

## Where I used help
None, both agents are guided conversations by design, the only "help" was the room's own theory sections on next-token prediction and the transformer.

## Key concepts learned
- LLMs don't think or understand, they predict the next token given everything before it, over and over until done.
- The transformer reads the whole input simultaneously, which is why generated text stays internally consistent.
- Hallucination: fluent and confident is not the same as accurate, never trust an LLM's specific facts without checking.
- Multi-stage prompting beats jumping straight to "give me the answer," it builds understanding that helps catch a hallucination.
- LLMs are genuinely useful for real security work: phishing triage and fast research summarisation, used daily in real SOC work.

## Redo checklist
- [ ] Explain next-token prediction out loud, start to finish, without looking anything up.
- [ ] Explain why the transformer architecture keeps generated text internally consistent.
- [ ] Give one concrete example of a hallucination risk in a security context.
- [ ] Practice multi-stage prompting on a real unfamiliar topic.
