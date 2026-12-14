# Advent of Cyber 2026 — Day 2: Key Under the Mat

> Flags redacted until the event's ranking period ends (31 Dec 2026), per AoC's
> own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 2.
Difficulty: beginner.
Topic: what actually makes a password weak or strong, password managers, MFA.

## Objective
A previous breach got traced back to three accounts using garbage passwords.
Task was to understand why those actually fail and what makes a password
strong, before writing real training on it.

## Recon / Enumeration
No machine here, this one's theory plus a practical site at the end:
- Credential stuffing: a password leaked from one site tried everywhere else.
  This is why reuse is the real danger, one leak opens everything.
- Keyboard walk pattern: stuff like `qwerty`, typed along the keys instead of
  actually random.
- The single biggest factor in password strength: length, more than symbols
  or capitals.

## Steps
1. Worked through the theory: credential stuffing, keyboard walk pattern,
   length as the top factor.
2. Password manager: a vault that generates and stores a unique password per
   account, only the master password needs remembering.
3. MFA: covers you when a password alone gets phished outright, needs a
   second factor from a different category (know / have / are).
4. Solved the three mini challenges on the interactive site at the end.
5. Flags: `THM{redacted}` x3

## Where I used help
None.

## Key concepts learned
- Length beats complexity tricks.
- Credential stuffing is the real-world reason password reuse is dangerous.
- Password manager means remembering exactly one password, ever.
- MFA is the backstop for when the password itself gets stolen.

## Redo checklist
- [ ] Explain credential stuffing vs brute force out loud, unaided.
- [ ] List weak-password traits from memory.
- [ ] Check MFA is actually on for my own real accounts, fix any that aren't.
