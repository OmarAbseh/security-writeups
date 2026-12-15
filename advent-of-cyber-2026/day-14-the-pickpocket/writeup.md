# Advent of Cyber 2026, Day 14: The Pickpocket

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 14.
Difficulty: beginner.
Topic: info-stealer malware, how it lifts browser-saved passwords, and the three habits that defeat it.

## Objective
A small, unremarkable program had been quietly lifting saved browser passwords across a whole network. Task: understand what it is, watch a safe stand-in version do exactly what it did, and learn what stops it.

## Steps
1. Reviewed the malware family: virus, worm, trojan, ransomware, spyware/info stealer, adware, each with a plain-English definition.
2. Learned why browser-saved passwords are an easy target: encrypted at rest, but the decryption key sits on the same machine, since the browser needs it to auto-fill. A program running as the user can just ask for that key the same way the browser does.
3. Contrast: a password manager's vault is also a file on disk, but its master password only exists in the user's head, never stored on the machine, so a stolen vault file is a locked box with no key.
4. Ran a safe stand-in info-stealer tool against a practice machine's fake browser-saved logins. It dumped every saved login in plain text in seconds, no vault, no master password, nothing in its way.
5. Found the flag hidden in the dumped output.
6. Pointed the same tool at a password-manager vault instead, got nothing back, the vault was locked behind a master password never stored on the machine.
7. Flag: `THM{redacted}`

## Where I used help
None, this is a guided safe-sandbox room, both commands are given directly as the exercise itself.

## Key concepts learned
- Info stealers need the user to run them first, so their whole job is tricking someone into doing that: cracked/"free" software, fake download sites, malicious ads, email attachments.
- "There's no such thing as free software, only software where you haven't spotted the price yet."
- A password manager fixes the browser-saved-password attack because the thing that unlocks the vault never gets stored on the machine at all.
- The three real habits that stop this class of attack: use a password manager (and clear what's already in the browser), turn on MFA, be careful what gets downloaded.
- Honest caveat: neither defence is magic alone, some advanced stealers can still catch a typed master password or hijack a session, which is why all three habits matter together.

## Redo checklist
- [ ] Name all six malware types with one-line definitions, no table to check against.
- [ ] Explain why browser password encryption doesn't actually stop a local info stealer, in plain language.
- [ ] Check whether my own daily-driver browser has any saved passwords right now, and clear them if it does.
- [ ] Confirm MFA is actually on for every account that supports it.
