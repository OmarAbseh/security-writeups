# Advent of Cyber 2026 — Day 1: Who's Home?

> Flag redacted until the event's ranking period ends (31 Dec 2026), per AoC's
> own rules against sharing answers during the live event. Will be filled in
> after.

## Overview
- Platform: TryHackMe, Advent of Cyber 2026, Day 1.
- Difficulty: beginner.
- Topic: operating system user accounts, standard vs administrator privileges,
  and using account/log tools to find an account that shouldn't exist.

## Objective
A phishing email convinced an entire town to take an unplanned "holiday,"
leaving one workstation effectively unattended overnight. The task: use
account management tools and the system's event log to work out which
account on that machine is illegitimate, then disable it.

## Recon / Enumeration
- Listed every account on the machine via the OS's account manager, and
  separately listed who belongs to the Administrators group — the group that
  grants full control over the machine, not just the account name.
- Filtered the event log for account-creation events to see which accounts
  were created, when, and by whom.
- Filtered the event log for successful-logon events, narrowed to the exact
  window the building was supposed to be empty, to see who was actually
  active during that time.

## Steps
1. Built a suspect list from the two log filters: everyone who created an
   account during the window, and everyone who logged in during it.
2. Checked available internal communications (an onboarding note, a backup
   schedule, an out-of-office message) against each suspect to see who had a
   legitimate reason to be there.
3. Three of the four suspects had a clean, corroborated explanation. One did
   not — and it had been created using the machine's built-in administrator
   account, which a separate internal note said should never be in active
   use.
4. Disabled that one account through the account manager (flip "account
   disabled," apply).
5. Flag: `THM{redacted}`

Optional extension in the room: tracing the compromise back further leads to
the same phishing email that emptied the whole town in the first place — the
account misuse was a consequence of a successful phish, not a separate
technical exploit.

## Where I used help
None. Worked through account/group enumeration, the two event-log filters,
and the alibi cross-check without a walkthrough or hint.

## Key concepts learned
- Privilege is determined by group membership (e.g. an Administrators group),
  not by an account's name or how it looks.
- Built-in administrative accounts are meant to sit dormant. Activity on one
  is itself a strong signal, independent of who's behind it.
- Two event-log event types cover most of this kind of triage: account
  creation, and successful logon — the "what appeared" and "who was active"
  views.
- Logon type (interactive / service / remote) matters for triage: a service
  account logging in on its normal schedule is noise, a remote human-style
  logon during a window nobody should be active is signal.
- An anomaly in a log isn't proof by itself — corroborating it against
  independent evidence (a schedule, a message) is what separates "suspicious
  but explained" from "suspicious and actionable."
- The root cause here was social engineering, not a technical flaw. Account
  hygiene caught the symptom; the actual prevention is user awareness.

## Redo checklist
- [ ] Redo the account/group + event-log triage from a blank machine, timed, no notes.
- [ ] Recall the two relevant event IDs and the three logon types from memory before checking.
- [ ] Explain, unaided, why a dormant built-in admin account suddenly active is itself a red flag — before knowing who created what.
- [ ] Given a fresh set of suspect accounts and loose evidence, sort "explained" from "unexplained" without this example to lean on.
