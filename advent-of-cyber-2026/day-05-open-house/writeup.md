# Advent of Cyber 2026, Day 5: Open House

> No flag redaction needed here, this room has no THM{} flag, just text answers.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 5.
Difficulty: beginner.
Topic: OSINT, open source intelligence, finding what a target has already handed you for free.

## Objective
A phishing email fooled an entire town in one morning, too personal to be random. Task: look at the target's public website the way an attacker would and find out what's sitting in plain sight.

## Recon / Enumeration
- Opened the target's public homepage, clicked around, found a staff page: names, job titles, work emails, all public. That alone gives an attacker the email naming pattern, enough to reach anyone in the building.
- Checked `robots.txt` at the site root. It's a text file telling search engines which pages not to index, public and readable by anyone, and "don't index this" is not "you can't visit this."
- The `Disallow:` line pointed at a path with no link to it anywhere else on the site. Visited it directly.

## Steps
1. The hidden page had a PDF, an old report, sitting there for download.
2. `curl <url> > report.pdf`, downloaded it from the terminal.
3. `exiftool report.pdf`, every file carries metadata. The `Author` field came back as a username, not a real name.
4. `apt install sherlock`, a tool for checking a single username against hundreds of sites at once (username pivoting).
5. The username turned up right there on the same hidden page already found, next to a real name and a short bio.
6. End result: a name, a face, a job title, an email format, a bio, enough to write a convincing phishing email, none of it behind a login.

## Where I used help
None. Ran this solo, just the room's own theory sections on robots.txt, metadata, and username reuse as I went.

## Key concepts learned
- OSINT = Open Source Intelligence, legal on every individual step, which is exactly what makes it dangerous: the target never knows anyone looked.
- A staff page is useful for readers and a shopping list for attackers at the same time.
- `robots.txt` is a polite request to search engines, not a lock.
- Every file carries metadata by default, run a metadata tool before publishing anything, or it leaks who made it.
- People reuse usernames across platforms for years, one leaked username becomes a thread that unravels into every other account tied to a real person.
- The real defence against OSINT isn't a patch, it's knowing what you put online and stripping metadata before publishing.

## Redo checklist
- [ ] Find and read a real site's `robots.txt` from scratch, explain what `Disallow:` means before visiting the path.
- [ ] Run a metadata tool on a downloaded file without being told to, as a reflex.
- [ ] Explain the difference between "hidden" (not linked) and "protected" (needs a login) without hesitating.
- [ ] Actually run a username-pivoting tool once, even though I found this one without it.
