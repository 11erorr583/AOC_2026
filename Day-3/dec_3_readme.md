# TryHackMe — Gone Phishing (DEC-3)

A walkthrough and reference README documenting the **Phishing Awareness** room on TryHackMe (`phishing-aoc2026-o2380uhfet`), covering social engineering fundamentals, psychological persuasion levers, five key phishing red flags, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Gone Phishing |
| **Room URL** | `https://tryhackme.com/room/phishing-aoc2026-o2380uhfet` |
| **Topic** | Phishing Awareness & Social Engineering |
| **Last Captured Progress** | 77% (Verdict Challenge Completed) |
| **Source File** | `DEC-3.docx` |

---

## Task 1 — Home Alone in Wareville

McSkidy wakes up on December 1st to an empty Wareville. An interactive phishing check introduces a fake **"You've won a prize!"** popup (claiming a prize with a retail value of `$1,999` and a ticking countdown timer).

### What Gave the Phishing Attempt Away

1. **The source** — Real TryHackMe prizes appear in your dashboard, not inside a task.
2. **The urgency** — Countdown timers are a pressure tactic, not a feature of real prize draws.
3. **The ask** — Any prize requiring you to "confirm your details" is a red flag.

---

## Task 2 — Phishing Is Persuasion, Not Hacking

Phishing is a scam delivered electronically—usually by email—that tricks a person into clicking a link, typing a password, or approving a payment. Because it defeats a busy, trusting human rather than cracking software or firewalls, it is a form of **social engineering**.

Just like a con artist wearing a maintenance uniform in a hotel lobby persuades staff to hold the door instead of picking a lock, attackers target human judgment.

### Three Psychological Persuasion Levers

| Lever | How the Wareville Email Used It | Why It Works |
| :--- | :--- | :--- |
| **Authority** | Claimed to come from the reader's own employer | People tend to comply with requests that appear to come from someone in charge |
| **A tempting offer** | Promised a fully paid December off | A generous, unexpected gift lowers our guard and makes us want it to be real |
| **Urgency** | Pressured readers to act before the offer disappeared | Time pressure pushes people to react instead of pausing to verify |

### Verified Q&A

- **Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?**  
  `social engineering`
- **The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?**  
  `urgency`
- **The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets _____ rather than machines?**  
  `people`

---

## Task 3 — Reading the Red Flags

When an attacker fakes your employer, rushes you, and dangles a prize, the message leaves fingerprints. Watch for these five red flags:

1. **Real sender versus display name** — Anyone can set a display name like `TBFC HR`. Always expand or check the actual email address behind the label; a mismatch is your first red flag.
2. **Lookalike domains** — Attackers register domains resembling legitimate ones at a glance:
   - Character swaps: `wareviIle.thm` (capital `I` instead of lowercase `l`) vs. `wareville.thm`
   - Added words: `wareville-hr.thm`
   - Dropped letters: `warevile.thm`
3. **Masked links** — Display text does not guarantee the destination. A button labeled *"Confirm my holiday"* can point anywhere.
4. **Urgency and pressure** — Messages like *"Act today or lose your paid December off"* are designed to stop you from thinking. Real organizations rarely demand immediate action in minutes.
5. **Generic greetings** — *"Dear Customer"* instead of your name often signals a mass campaign sent to thousands of people at once.

> **Modern Note on AI & Grammar:** Bad spelling is no longer a reliable indicator of a scam. Attackers now use AI to write flawless, personalized messages, so clean grammar does not prove an email is safe.

---

## Task 4 — The Verdict

Classifying every message correctly in the Wareville inbox ("You Held The Line") reveals the flag:

| Challenge | Flag |
| :--- | :--- |
| **Wareville Inbox Verdict** | `THM{wareville_mcskidy_last_line_of_defense}` |

### Recommended Next Rooms

The room suggests continuing with:
- *Phishing Basics*
- *Phishing Analysis Fundamentals*
- *Phishing Emails in Action*

---

## Key Takeaways

- Treat phishing as **social engineering** aimed at human judgment, not just technical flaws.
- Pause whenever a message combines **authority**, a **tempting offer**, and **urgency**.
- Verify the **real sender address**, inspect **domains** for subtle lookalikes, and check where **masked links** actually lead before clicking.
- Do not rely on spelling or grammar mistakes alone to spot scams.
