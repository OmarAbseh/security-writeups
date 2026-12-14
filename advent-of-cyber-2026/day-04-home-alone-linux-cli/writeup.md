# Advent of Cyber 2026 — Day 4: /home Alone

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 4.
Difficulty: beginner.
Topic: basic Linux CLI, moving around a filesystem, reading files, checking
what's running.

## Objective
An old, forgotten test machine turns up during an inventory check, still
responds to old credentials. Task: SSH in and figure out what it is and
what's actually running on it, using nothing but basic terminal commands.

## Recon / Enumeration
SSH'd in with the provided credentials.
- `pwd` — confirm where I am in the filesystem.
- `ls`, `ls -l`, `ls -a` — what's in the directory, details, hidden files.
- `whoami` — confirm the logged-in user.
- `hostname` — the machine's name on the network.
- `uptime -p` — how long it's been running, turned out to be over a year,
  completely unattended.
- `cat <file>` — read a short note left on the machine.
- `lsb_release -a` — which distro is installed.
- `free -h` and `df -h` — memory and disk, human-readable units. Disk was
  running low.
- `systemctl status <service>` — checked a specific service, found a web
  server still active.

## Steps
1. `cd` into the web server's default content directory to see what it's
   actually serving.
2. Found a bash script sitting there instead of a webpage.
3. `cat <script> | less` — piped it into a pager to read it properly.
4. Turned out to be a simple keyword pattern-matcher, an old forgotten side
   project.
5. Looked for the flag with grep. First attempt used lowercase and missed it
   (grep is case-sensitive by default), retried with the right casing.
6. Flag: `THM{redacted}`

## Where I used help
None, but worth noting the grep miss honestly: first search used the wrong
casing and came back empty. Small mistake, real lesson on grep being
case-sensitive.

## Key concepts learned
- `pwd`, `ls`, `whoami`, `hostname` are the basic orientation commands for
  any machine I didn't set up, use them first, every time.
- A system with a year-plus uptime nobody's watching is exactly the kind of
  thing that shows up during a breach. Abandoned infrastructure is still
  infrastructure.
- `free -h` / `df -h` with human-readable flags is what's actually useful at
  a glance, not raw byte counts.
- `systemctl status <service>` shows what's quietly still running on a box
  even if nobody's touched it in a year.
- grep is case-sensitive, use `-i` when the exact casing isn't known.
- Piping into `less`, and using `/pattern` inside it to jump to a hit, beats
  scrolling a long file manually.

## Redo checklist
- [ ] List the 5 orientation commands from memory before touching a new machine.
- [ ] Explain out loud why a forgotten-but-running service matters, before even finding what it does.
- [ ] Default to `grep -i` when the exact casing of a search term isn't known.
- [ ] Practice `less` search (`/pattern`) to jump to a hit instead of scrolling.
