# TryHackMe — I Am Home Alone (Day 23)

A walkthrough and reference README documenting the **AWS Security** room on TryHackMe (`awssecurity-aoc2026-cjajq5u42z7vccr`), covering AWS IAM enumeration, assuming roles (`sts:AssumeRole` / Switch Role), reading objects from S3 buckets, and invoking an AWS Lambda function test event.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | I Am Home Alone |
| **Room URL** | `https://tryhackme.com/room/awssecurity-aoc2026-cjajq5u42z7vccr` |
| **Topic** | Cloud Security, AWS IAM, S3 & Lambda |
| **Last Captured Progress** | 71% |
| **Source File** | `234r room.docx` |

## Learning Objectives

- Enumerate IAM users, policies, and roles from the AWS Console
- Understand what IAM role assumption ("Switch Role") does and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function

## Attack / Walkthrough Chain

1. **IAM Enumeration:** Found `6` IAM users and inspected `TempUserPolicy`, which allowed `sts:AssumeRole` on `PowerPlantAuditRole`.
2. **S3 Discovery (`PowerPlantAuditRole`):** Read objects in `wareville-powerplant-vault-980637429072`:
   - `password.txt` → `TechoWasHere99`
   - `ops-access.txt` → pointed to second role `PowerPlantOpsRole`
3. **Role Switch & Lambda Execution (`PowerPlantOpsRole`):** Tested Lambda function `PowerPlantUnlock` with JSON payload:
   ```json
   {"password": "TechoWasHere99"}
   ```
   Received `status: "ACCESS GRANTED"` with all 5 components unlocked and flag `THM{th3_f1n4l_sh0wd0wn}`.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| How many IAM users are there in total in this account? | `6` |
| What is the name of the first role you found? | `PowerPlantAuditRole` |
| What is the access code you found inside the vault? | `TechoWasHere99` |
| What is the name of the second role, the one found in the vault file? | `PowerPlantOpsRole` |
| Flag returned by `PowerPlantUnlock` Lambda function | `THM{th3_f1n4l_sh0wd0wn}` |
