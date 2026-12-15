# Advent of Cyber 2026, Day 9: Next Door Neighbour

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 9.
Difficulty: beginner.
Topic: IDOR (Insecure Direct Object Reference), reading other users' data by changing a number in a URL.

## Objective
A subscriber portal holds private data for an entire town's worth of accounts. Task: log in as a normal user and try the simplest thing an attacker would try first.

## Steps
1. Logged into the portal with provided credentials, landed on an account page.
2. Checked the address bar instead of just the page: it carried a parameter, a name=value pair telling the backend which account to show.
3. Changed that number directly in the URL, pressed enter.
4. A different user's full account page loaded, no extra login, no bypass needed, just a different number.
5. Worked down through lower numbers (oldest accounts = lowest IDs, created in order), reached the lowest id, belonging to a privileged account whose notes contained the flag.
6. Flag: `THM{redacted}`

## Where I used help
None, followed the room's own walkthrough of changing the parameter and reading what came back.

## Key concepts learned
- IDOR: the site uses an identifier straight from the URL to decide what data to return, without checking whether that record actually belongs to the logged-in user.
- Authentication ("who are you?") and authorisation ("are you allowed to have this specific thing?") are two separate checks. This portal did the first and skipped the second entirely.
- Being logged in as somebody is not the same as being allowed to see everybody.
- Enumeration: trying every ID in sequence to pull every record a site has, exactly how real breaches of huge customer databases have happened.

## Redo checklist
- [ ] Spot a parameter in a URL on sight and explain what it controls, without being told to look.
- [ ] Explain authentication vs authorisation out loud with a real-world analogy of my own.
- [ ] Write a short script that would automate the enumeration instead of doing it by hand.
- [ ] Check one place in my own homelab where an ID is exposed in a URL or API call, and verify it's actually authorised.
