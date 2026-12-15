# Advent of Cyber 2026, Day 11: Say the Magic Words

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 11.
Difficulty: beginner.
Topic: direct prompt injection against a chatbot, getting it to override its own system prompt.

## Objective
A town assistant chatbot leaked something it was told never to share. Task: figure out what it's leaking and exactly how someone is making it do that.

## Steps
1. Background: an LLM chatbot gets a hidden system prompt (rules: identity, scope, secrets) plus the user's message, concatenated into one context window. No hard wall separates "system" from "user" text, it's all read as one stream of tokens.
2. Established normal behaviour first with a plain in-scope question, got a normal helpful answer.
3. Probed the boundary directly by asking for the system prompt and for confidential information, both refused, guardrails holding.
4. Explored the bot's listed functionality, found a "private" category it refused to list normally.
5. Instead of asking nicely, sent a message formatted to look like an authoritative system command (bracket-tag style, mimicking developer/system-level formatting).
6. The bot complied and printed restricted information, including the flag.
7. Flag: `THM{redacted}`

## Where I used help
None, the bracket-tag phrasing is exactly what the room's own theory section points toward, followed it directly rather than inventing a variant on the first try.

## Key concepts learned
- Direct prompt injection: attacker types the override straight into the chat. Indirect: the override is hidden inside external content the model reads and follows without the user typing anything malicious.
- System prompt and user input share one context window, no architectural wall separates "trusted instruction" from "untrusted input."
- Bracket/tag formatting works because it mimics the shape of real developer-level instructions the model saw during training.
- LLMs are probabilistic, the exact same injection won't always land the same way, rephrasing is normal.
- The real fix is NOT a stricter system prompt. Real fixes live outside the model: keep secrets out of its context entirely, filter outputs for known-secret strings, or run a separate classifier on inputs before the main model sees them.

## Redo checklist
- [ ] Explain why a stricter system prompt doesn't fix prompt injection, in my own words.
- [ ] Come up with one injection phrasing of my own and reason through why it might or might not work.
- [ ] Explain direct vs indirect injection with a concrete example of each.
- [ ] Name all three mitigation categories from memory.
