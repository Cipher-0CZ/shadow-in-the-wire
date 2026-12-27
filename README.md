# Shadow in the Wire

A museum-grade cyber security hacking game. One engraved artwork, one huge headline, and a working terminal.

**Play it:** https://cipher-0cz.github.io/shadow-in-the-wire/

Best played on a PC or laptop — the terminal needs fast typing, and the engraving deserves a big screen.

## The game

You are a hired penetration tester. Each of the 10 missions asks the same thing: exfiltrate the data file before you are traced or time runs out.

1. **Recon** — discover subdomains and ports (`subfinder`, `httpx`, `nmap`)
2. **Foothold** — get in through a vulnerability, a weak password, or a forgotten file
3. **Privilege escalation** — become root via sudo, SUID, cron, or a password left in a file
4. **Exfiltrate** — take the loot from `/root` (from mission 5, it sits in a separate internal database you pivot to over SSH)
5. **Bonuses** — wipe the logs and stay under 25% detection

Defenses escalate as you climb: IDS from mission 3, a WAF from mission 4, rate limiting, and honeypots waiting in the final missions.

## Systems

- ~45 working terminal commands with Tab completion and history
- Detection meter that rises with noisy actions; a blue team that sweeps, rotates passwords, and kills your session at 60%
- Timer, budget, tool shop, XP, skill points, reputation, achievements
- 3 difficulty modes, progress saved in localStorage
- Multiple solution paths per mission

## Design

Inspired by [ryoku.dev](https://ryoku.dev): near-black and warm cream, hairline borders, an ornamental serif headline overlapping artwork that is **engraved live in your browser** with canvas linework, and small colored "museum label" annotations that cycle over the piece. Color is rationed so every reveal pops.

Single self-contained HTML file. No libraries, no CDNs.

## Missions

The First Gate · Shadow Market · The Clinic · The University · The Shipping Line · The Bank · The Power Station · The News Agency · The Research Lab · Orion Citadel

---

Built by [Cipher-0CZ](https://github.com/Cipher-0CZ) — a high-school student learning cyber security. All targets, companies, and data in the game are fictional.
