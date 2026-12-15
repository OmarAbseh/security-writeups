# Advent of Cyber 2026, Day 7: Home (page) Alone

> No numbered flag in this room, just text answers.

## Overview
Platform: TryHackMe, Advent of Cyber 2026, Day 7.
Difficulty: beginner.
Topic: the building blocks of a web page (HTML/CSS/JS) and how a browser actually loads one (DNS, HTTP, status codes).

## Objective
A saved copy of a phishing site needed taking apart: understand how a browser builds and requests a page, and pull the technical details pointing toward who's behind it.

## Steps
1. Reviewed the three pillars: HTML (structure, tags), CSS (style rules), JavaScript (interactivity, not even needed by this particular phishing page).
2. Read the saved page's source to find a specific styling detail (a hex colour value).
3. Walked through how a browser gets from a URL to a rendered page: DNS resolves the domain to an IP, the browser connects, sends an HTTP request for the path, the server responds with the page content.
4. Pulled the resolved IP address, the request's `User-Agent` header, and the response status code from the saved request.
5. Learned the method split: GET for loading a page, POST for submitting a form, which is exactly how the attackers collected whatever victims typed into the fake confirmation page.

## Where I used help
None, straightforward conceptual room, just the three tabs and the room's own theory sections.

## Key concepts learned
- HTML = structure, CSS = style, JS = behaviour. All three load together to build what you see.
- DNS turns a domain name into an IP address, every page load starts with this lookup.
- HTTP request/response cycle: method + path + headers in, status code + content out.
- Status codes matter beyond "did it load," unusual patterns in them are something a defender watches for.
- GET loads a page, POST sends data. `User-Agent` identifies the requesting browser/OS, worth checking on suspicious traffic.

## Redo checklist
- [ ] Sketch the full URL-to-rendered-page flow from memory, no notes.
- [ ] Explain the difference between GET and POST with a real example each.
- [ ] Open dev tools on a real site myself and find its actual response status code and User-Agent.
- [ ] Write a tiny HTML+CSS page from scratch without copying any example.
