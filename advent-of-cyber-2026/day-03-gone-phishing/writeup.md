# Advent of Cyber 2026 — Day 3: Gone Phishing

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 3.
Difficulty: beginner.
Topic: how phishing actually works, the red flags, running the checks on a
real inbox.

## Objective
An entire town fell for the same phishing email, nobody broke in
technically, everyone just believed a message. Task: understand why that
works on basically anyone, learn to spot it by eye, then prove it by working
through a real inbox and calling each message real or fake.

## Recon / Enumeration
- Phishing's category: social engineering, tricking a person into acting
  instead of breaking into software.
- The lever used most: urgency, rushing the target so they don't think.
- Phishing targets humans, not machines.
- A real 2016 case came up as an example: a campaign staffer got a fake
  security alert, the person checking it meant to flag it as fake but a typo
  flipped the verdict, and that one mistake led to a real breach. Nothing
  technically clever about it, the check just failed at the human step.

## Steps
1. Worked through the setup questions: social engineering, urgency, humans.
2. Learned the 5 red flags: real sender address vs display name, lookalike
   domains (a single swapped character is enough), masked links, urgency and
   pressure, generic greetings. Also: good grammar proves nothing anymore,
   AI writes clean phishing too.
3. Learned the check order: verify the source, then the destination, then
   the request. Hover a link before clicking. For anything unexpected and
   urgent, confirm through a second channel you already trust, not contact
   info from the message itself.
4. Ran all 5 checks against a real inbox exercise, message by message.
5. Flag: `THM{redacted}`

## Where I used help
None.

## Key concepts learned
- Display name is just a label, means nothing. The real address matters.
- Lookalike domains can be one character off and still pass a glance.
- Hovering shows the real link destination before clicking.
- Not every urgent email is fake, not every polished one is real. Judge the
  sender and destination, not the tone.
- Second-channel verification is the move for unexpected urgent requests.

## Redo checklist
- [ ] Spot a lookalike domain from a made-up example without hints.
- [ ] Explain the check order (source → destination → request) unaided.
- [ ] Run the same 5 checks for real next time something urgent lands in my own inbox.
