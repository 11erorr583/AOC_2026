# TryHackMe — Unwrap the Evidence (Day 17)

A walkthrough and reference README documenting the **Digital Forensics** room on TryHackMe (`digitalforensics-aoc2026-0h4ar6ed8`), covering magic byte repair, EXIF metadata and GPS geolocation, `binwalk` inspection, and extracting a password-protected hidden ZIP archive.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Unwrap the Evidence |
| **Room URL** | `https://tryhackme.com/room/digitalforensics-aoc2026-0h4ar6ed8` |
| **Topic** | Digital Forensics, Magic Bytes, EXIF & Steganography |
| **Progress** | 100% Completed |
| **Source File** | `17th room.docx` |

## Learning Objectives

- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file

## Key Forensics Steps

1. **Magic bytes repair:** Restored the JPEG header `FF D8 FF` on `grid_dump` to recover the image (`OPERATION-BLACKOUT`).
2. **EXIF metadata (`exiftool`):**
   - `exiftool -DateTimeOriginal grid_dump` → `2026:12:15 03:47:22`
   - `exiftool -c "%.6f" -GPSPosition grid_dump` → `51.507400 N, 0.127800 W` (`London`, UK)
3. **Hidden archive extraction (`binwalk` & `unzip`):**
   - `binwalk grid_dump` revealed an embedded encrypted **ZIP** archive at offset `600587` (`0x92A0B`) containing `orders.txt`.
   - Extracted `orders.txt` using the password `bl4ck0ut`.
   - Recovered note: `GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power`

## Verified Q&A

| Question | Answer |
| :--- | :--- |
| What is the full magic byte signature (in hex) you restored to revive the evidence file? | `FF D8 FF` |
| What did the bandits name this operation? | `OPERATION-BLACKOUT` |
| What is the original date and time the `grid_dump` photo was taken? | `2026:12:15 03:47:22` |
| Paste the GPS coordinates into a mapping service. Which city do they point to? | `London` |
| What password did you find hidden inside the image? | `bl4ck0ut` |
| According to the `binwalk` output, what type of file is hidden inside the image? | `ZIP` |
| According to the recovered note, what is the IP address of the GET Bandits' control server? | `10.10.13.37` |
| According to the note, what must be disabled to restore the power? | `grid lockout` |
