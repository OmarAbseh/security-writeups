# Advent of Cyber 2026, Day 12: Last Cookie Standing

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 12.
Difficulty: beginner.
Topic: race conditions, exploiting a timing gap to make a one-time action happen multiple times.

## Objective
A portal is supposed to issue exactly one token per report. One report somehow generated several. Task: find out how by exploiting the same timing flaw.

## Recon / Enumeration
- Clicked the issue-token action once: succeeded as expected.
- Clicked it again immediately: rejected, since the report already has a token, confirming the check works fine when requests arrive one at a time.
- Reset the lab before testing concurrency.
- Identified the backend request behind the button and its three-step logic: check if a token already exists, generate the token, mark the report as processed. The bug lives in the gap between steps one and three.

## Steps
1. Used a short Python script (the room's own provided version) with a thread pool firing 10 concurrent POST requests at the same endpoint.
2. Ran it, then refreshed the report and checked the token history: all 10 requests had passed the initial check before the state finished updating, so all 10 generated valid tokens instead of just the first.
3. Flag: `THM{redacted}`

## Where I used help
None on the exploit logic itself, the script is given directly by the room, understanding the concept mattered more than writing it from scratch. Ran it and read the result.

## Key concepts learned
- Race condition: multiple requests interact with the same backend state before it finishes updating, so a check-then-act sequence that looks correct in isolation can still be beaten by timing.
- An AI-assisted classifier recommending an action is not the same as the backend enforcing it safely, the classifier here was a red herring, not the root cause.
- Real fixes: atomic operations, database locking, transactions with uniqueness constraints, and idempotency controls so a repeated request can't create duplicates.
- A handful of concurrent workers is already enough to expose this class of bug, no exotic tooling needed.

## Redo checklist
- [ ] Write the concurrent-request script from scratch without copying today's version.
- [ ] Explain the three-step check→generate→mark sequence and point to exactly where the gap is, without notes.
- [ ] Name all four mitigation categories and give a one-line example of each.
- [ ] Check my own projects for a similar check-then-act pattern.
