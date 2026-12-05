# CTF Writeups

My walkthroughs for CTF and penetration-testing practice rooms. Each room has its own folder with a full writeup and screenshots.

## TryHackMe

- [**SQ1: The Unwinnable Game**](SQ1-The-Unwinnable-Game) — web → root. Forged a client-side score to open the prize vault, used OS command injection for a foothold as `relay`, re-derived a predictable password to move laterally to `operator`, then abused a root-run maintenance script (SUID shell) to escalate to `root`.
