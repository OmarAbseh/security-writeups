# Advent of Cyber 2026, Day 10: Let Myself In

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 10.
Difficulty: beginner.
Topic: SQL injection used as an authentication bypass against a login form.

## Objective
An admin portal login got walked through with no valid password. Task: do the same thing and understand why it works, and the real fix.

## Steps
1. The portal exposed a live query-preview panel showing the exact SQL query being built as you type, basically an unlocked window into the backend logic.
2. Typed ordinary text first to see where input lands inside the query and which quotes wrap it.
3. Typed a payload into the username field that closes the quote early and adds an always-true condition followed by a comment.
4. Watched the preview rewrite the query so the WHERE clause matched every row in the table, password check thrown away entirely.
5. Submitted it, the query returned rows, the app treated that as a successful login and let me straight into the admin dashboard.
6. Flag: `THM{redacted}`

## Where I used help
None, used the live query-preview panel the room gives you as the feedback loop, that's by design, not an outside hint.

## Key concepts learned
- SQL injection: when an app drops user input straight into a database query without sanitising it, the input can rewrite what the query actually does.
- The classic `' OR 1=1 --` payload broken into three real parts: close the string early, inject an always-true condition, comment out the rest of the original query.
- Authentication bypass is one of the biggest-payoff attacker moves, its own line item in the OWASP Top 10.
- Real-world precedent: this exact bypass style has shown up in real breaches for over two decades.
- Real fix: parameterised queries (prepared statements), where user input is always treated as data, never as part of the executable SQL.

## Redo checklist
- [ ] Write out the classic SQLi auth-bypass payload and explain each part from memory, no query-preview panel to lean on.
- [ ] Explain parameterised queries well enough to describe why they close this specific hole.
- [ ] Reason through what a login form's backend query probably looks like, blind, without a preview panel.
- [ ] Look up one other classic SQLi payload variant and understand what it's for, beyond auth bypass.
