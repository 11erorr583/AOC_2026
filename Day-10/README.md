# TryHackMe — Let Myself In (Day 10)

A walkthrough and reference README documenting the **SQL Injection** room on TryHackMe (`sqli-aoc2026-doaaxahwpp`), covering authentication bypass methods, classic tautology payloads, parameterized queries, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Let Myself In |
| **Room URL** | `https://tryhackme.com/room/sqli-aoc2026-doaaxahwpp` |
| **Topic** | Authentication Bypass & SQL Injection |
| **Progress** | 100% Completed |
| **Source File** | `10 th room .docx` |

## Learning Objectives

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

## Classic Authentication Bypass Techniques

- **Default or weak credentials:** Leftover accounts like `admin` / `admin` that were never changed.
- **Logic flaws:** Browsing directly to a page that skips login checks, or tampering with a value like `isAdmin=false`.
- **Session and token tricks:** Guessing, replaying, or forging the cookie or token the app uses to track sessions.
- **SQL injection:** Feeding login form input that rewrites the backend database query so the query approves access anyway.

## How the Payload Works

Using `' OR 1=1 --` in the username box rewrites the normal query:

```sql
-- Normal login query
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';

-- Injected login query
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

- `username = ''`: The opening `'` closes the username string early, leaving it empty.
- `OR 1=1`: `1=1` is always true (a tautology); joining it with `OR` makes the entire `WHERE` condition true.
- `-- ' AND password = ''`: `--` starts a SQL comment, causing the database to ignore everything after it—including the password check.

## Defense: Parameterised Queries

Using **parameterised queries** (also known as **prepared statements**) treats user input strictly as data rather than executable SQL code. An input like `' OR 1=1 --` is stored/matched as a literal string rather than altering query logic.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What type of vulnerability allows an attacker to manipulate SQL queries through user input? | `SQL Injection` |
| What is the flag displayed on the admin dashboard after successfully bypassing the login? | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| What type of SQL query defence treats user input as data rather than executable code? | `Parameterised Queries` |
| In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line? | `Comment` |

## Recommended Next Room

- *SQL Injection Introduction*
