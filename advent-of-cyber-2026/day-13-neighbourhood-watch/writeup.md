# Advent of Cyber 2026, Day 13: Neighbourhood Watch

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 13.
Difficulty: beginner (SOC fundamentals, no VM/command line needed).
Topic: what a SOC and SIEM actually do, the event → log → alert → incident pipeline, and writing a proper triage hand-off.

## Objective
A town lost power and the SOC is the one thing still watching. Task: learn how logs become alerts, work a real alert end to end, and decide what to escalate versus close.

## Steps
1. Learned the core vocabulary: event (one thing that happened), log (a stored record of events), alert (a detection rule flagging activity for a person to check), incident (a confirmed security problem).
2. Learned host sources (devices themselves) vs network sources (things that watch traffic between devices), and why a SOC needs both.
3. Worked a first alert that sounded alarming on its own, checked it against context (a maintenance schedule), and closed it as expected activity with the reason stated.
4. Worked a second, real alert: built a timeline of a routine update, a known test-account sign-in, then repeated connections to an unapproved destination, followed immediately by a lost heartbeat.
5. Pinned the two things that actually mattered (the unapproved destination contacted repeatedly, and the loss right after), and chose to escalate rather than close or over-claim a confirmed attack.
6. Wrote a hand-off note stating only the observation and the next action, deliberately leaving out who caused it since the evidence didn't support naming anyone.
7. Flag: `THM{redacted}`

## Where I used help
None, theory-and-interface room with no outside hints needed, followed the built-in walkthrough directly.

## Key concepts learned
- The funnel: thousands of events → a detection rule promotes some to alerts → analyst judgement promotes a confirmed alert to an incident. An alert is always a question, never a verdict on its own.
- Host logs tell you what happened on a machine; network logs tell you what travelled between machines. Need both.
- Closing an alert with a stated reason is a real result, not giving up on it.
- A coincidental sign-in around the same time is context pointing where to look, not proof of who did it.
- The hardest discipline: separating what you observed from what you've concluded. Naming an unproven cause sends the next analyst chasing the wrong thread.

## Redo checklist
- [ ] Define event, log, alert, incident from memory, in that exact order.
- [ ] Explain why being logged in as someone doesn't by itself mean an incident happened.
- [ ] Write a hand-off note from scratch on a scenario I invent myself, keeping observation and conclusion strictly separate.
- [ ] Explain host vs network log sources with a real example of each from my own homelab.
