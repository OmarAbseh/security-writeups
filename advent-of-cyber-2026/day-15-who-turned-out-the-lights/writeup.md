# Advent of Cyber 2026, Day 15: Who Turned Out the Lights?

> Flag redacted until the event's ranking period ends (31 Dec 2026), per
> AoC's own rule against sharing answers during the live event.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 15.
Difficulty: beginner.
Topic: network traffic analysis with Wireshark, reading a packet capture to find an attacker's footprint.

## Objective
A SOC recorded every packet crossing the network in the final minutes before a blackout. Task: open that capture in Wireshark, filter out the noise, and follow the attacker's traffic back to how they cut the power.

## Steps
1. Practiced first on a harmless training capture: learned the three Wireshark panes (packet list, packet details, packet bytes), and the key packet-list columns (source, destination, protocol, info).
2. Applied a display filter (`http`) to narrow the capture down to just HTTP traffic, without deleting anything, just hiding what doesn't match.
3. Used Follow → HTTP Stream to read a full request/response conversation reassembled as plain text, rather than piecing fragments together by hand.
4. Filtered further for login attempts specifically, found a rejected attempt and a successful one, and read the successful request's `Authorization` header, base64 (encoding, not encryption), decoded automatically by Wireshark into plain credentials.
5. Opened the real capture from the incident. Found the attacker's distinctive `User-Agent` header, a dead giveaway since it didn't try to look like a real browser at all.
6. Followed the attacker's stream, found the page they hit to cut the power, and read the decoded `Authorization` header for the credentials they used.
7. Flag: `THM{redacted}`

## Where I used help
None, practiced the exact same workflow (filter → follow stream → read decoded header) on the training file first, then applied it unchanged to the real capture.

## Key concepts learned
- A packet is one small "envelope" of data with a source and destination; big transfers split across many packets and reassemble at the other end.
- A pcap is a raw, unsummarised recording of every packet in a time window, the closest thing to CCTV footage a defender has for a network.
- Display filters narrow a huge capture down to only what matters without discarding anything from the underlying file.
- Follow Stream reassembles a full conversation into plain readable text instead of forcing you to read scattered fragments by hand.
- `Authorization` headers are often base64, which is encoding for safe transport, not encryption, no password or key needed to reverse it.
- A `User-Agent` string is one of the easiest ways to spot attacker traffic mixed into normal traffic.
- The same exact workflow scales from a tiny practice file to a real incident capture, that repeatability is the actual skill.

## Redo checklist
- [ ] Open a fresh pcap in Wireshark and apply a display filter from memory, no notes.
- [ ] Use Follow HTTP Stream on a real capture and explain what it's doing under the hood.
- [ ] Decode a base64 string by hand to prove I understand it's encoding, not encryption.
- [ ] Practice spotting a non-browser User-Agent in a mixed capture without being told one is there.
