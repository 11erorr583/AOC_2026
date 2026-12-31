# TryHackMe — The PickPocket (Day 14)

A walkthrough and reference README documenting the **Malware Awareness** room on TryHackMe (`malwareawareness-aoc2026-593d0lb1e31`), covering common malware myths, how info stealers lift browser-saved passwords, protective habits, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | The PickPocket |
| **Room URL** | `https://tryhackme.com/room/malwareawareness-aoc2026-593d0lb1e31` |
| **Topic** | Malware Awareness & Info Stealers |
| **Progress** | 100% Completed |
| **Source File** | `14 room.docx` |

## Learning Objectives

- Understand what malware is, and the myths that let it succeed
- Recognize the main types of malware and how they differ
- See how an info stealer lifts the passwords saved in your web browser
- Learn the everyday habits that stop it: a password manager, MFA, and careful downloads
- Watch a safe stand-in info stealer at work, and see a password manager shut it down

## Common Malware Myths Debunked

- **"I'd know if my computer was infected."** — Usually not. Successful malware stays hidden and keeps your computer working normally.
- **"It only happens if you visit dodgy websites."** — Ordinary-looking downloads, email attachments, and ads on normal websites can carry it.
- **"Antivirus means I'm completely safe."** — Antivirus is a safety net, not a force field. Your habits matter just as much.
- **"It's only a problem for big companies."** — Everyday people are targeted constantly because their passwords, bank logins, and accounts are valuable.

## Info Stealer Lab (`peek-passwords.sh`)

Running `./peek-passwords.sh` recovered 4 browser-saved logins (`mail.wareville.thm`, `bank.wareville.thm`, `shop.wareville.thm`, and `forum.wareville.thm`), exposing the flag inside `b.baubles`'s entry on `shop.wareville.thm`. Running `./peek-passwords.sh --target vault` against `/home/ubuntu/vault/vanfreez` stole **nothing**.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What should you use instead of your browser to store your passwords? | `Password Manager` |
| What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in? | `Multi-Factor Authentication` |
| The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same _____ as the passwords. | `Computer` |
| Is a cracked copy of expensive software a safe way to save money? (`Yea`/`Nay`) | `Nay` |
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| When you pointed the tool at the password manager vault, what did it manage to steal? | `Nothing` |
