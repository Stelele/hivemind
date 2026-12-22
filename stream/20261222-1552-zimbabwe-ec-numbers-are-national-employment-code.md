---
id: 20261222-1552-zimbabwe-ec-numbers-are-national-employment-code
title: Zimbabwe EC numbers are national Employment Codes - don't assume 5 digits
kind: lesson
topics: [zimbabwe, domain, education]
projects: [clock-in-out-app]
origin: gift
posted: 2026-12-22T15:52+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A kiosk keypad was hard-coded to 5 digits and every test fixture used `00312`-style EC numbers, so we nearly enforced "exactly 5 digits" when adding staff in-app.

## What we decided

Research before enforcing. The EC number is the Employment Code used across Zimbabwe's public service: PSC eRecruitment verifies it against the government employee register, and SSB payroll, e-payslips, pensions and salary deductions all key on it. Its exact length and format are not publicly documented - the PSC payroll portal hints it may contain letters, and SSB forms mention a check digit. So admin forms accept any non-empty trimmed EC for now, the import keeps its review warnings, and the real format gets confirmed from a payslip before anything is enforced.

## Why

It is not school-dictated and not ours to define. Hard-coding the length of our own fixtures would lock real staff out.

## The cost

Until confirmed, the 5-digit kiosk keypad may not be able to enter a real EC - a pilot blocker worth checking early.
