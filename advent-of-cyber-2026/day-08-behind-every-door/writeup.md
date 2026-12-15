# Advent of Cyber 2026, Day 8: Behind every Door

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 8.
Difficulty: beginner.
Topic: directory brute-forcing with Gobuster, finding unlinked pages and leaked config files.

## Objective
Find an admin panel on a target site that nobody linked anywhere, and get into it.

## Recon / Enumeration
- The premium AttackBox wouldn't start on my account, so connected through OpenVPN directly instead. Real hiccup, real fix, worth keeping as a habit when the browser AttackBox isn't available.
- Opened the target homepage: normal-looking site, no visible login link anywhere.

## Steps
1. `gobuster dir -u <target> -w /usr/share/wordlists/dirb/common.txt`, directory brute-force using a wordlist of common folder/file names.
2. Result: an admin path came back as a redirect, meaning the folder exists even with nothing linking to it.
3. Visited it, landed on a login page. Found the door, still need the key.
4. Ran Gobuster again with an extension flag (`-x env`) to also try every wordlist name with `.env` appended, since config files sit outside normal wordlist guesses.
5. New result: a config file returned as openly accessible.
6. Visited it directly, it returned raw plaintext credentials for the admin panel.
7. Logged in with those credentials.
8. Flag: `THM{redacted}`

## Where I used help
None on the exploitation path. The only outside step was switching from AttackBox to OpenVPN myself when the premium machine wouldn't boot, that's infrastructure, not a hint toward the answer.

## Key concepts learned
- Directory brute-forcing: automatically trying thousands of folder/file name guesses against a site instead of guessing by hand.
- Dictionary attack (likely names from a wordlist) vs pure brute-force (every combination in order). Dictionary is faster and works often enough.
- Status codes: 200 = found and open, 301 = found but redirects, 403 = found but locked.
- A hidden page with no link is not the same as a protected page.
- `.env` files are a classic leak: meant for an app's own code, not a browser, but if left in a public web folder, they're just another file.
- Real fix: never rely on "hidden" as protection, put a real login in front of anything sensitive, remove leftover config/backup files from production.

## Redo checklist
- [ ] Run a brute-force scan against a fresh target from memory, no copy-pasting the command.
- [ ] Explain dictionary vs pure brute-force in my own words.
- [ ] Try the extension flag on a target unprompted, to catch config/backup files a plain wordlist scan misses.
- [ ] Set up a VPN connection from scratch again without re-reading today's notes.
