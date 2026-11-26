# Jira Service Management — SOC Ticketing

Home lab, not employment. A free Jira Service Management site
used the way a real SOC / service desk uses it: every alert and
finding from my other labs becomes a ticket, with a priority,
a status, and a written triage — instead of living only in a
chat log or a screenshot.

Site: `vedhan88.atlassian.net`
Project: Operations Service Project (OPS) — the project Jira
created automatically on signup. Free plan, no card.

## Tickets created (26 Nov 2026)

All 4 are in the OPS project, all "Waiting for support" at
creation, all reported by Vedhan Lad, all unassigned.

| Key | Type | Summary | Priority |
|---|---|---|---|
| OPS-1 | Incident | S3 bucket frothlywebcode publicly exposed — AllUsers READ/WRITE for 56 minutes | Highest |
| OPS-2 | Task | Nessus scan triage — DC01-Baseline: 24 vulnerabilities, all Info, no Critical/High | — |
| OPS-3 | Task | AD audit flag — Priya Sharma disabled after HR to IT move, should be enabled | Medium |
| OPS-4 | Incident | Failed logon spike on DC01 — 20x Event 4625, confirmed Nessus scan noise, no brute-force | — |

Priority is shown where Jira recorded it. OPS-2 and OPS-4 were
created through the "Get IT help" / emailed-request form, which
does not ask for a priority — so no priority is claimed for them.

## What each ticket is

### OPS-1 — S3 bucket exposed (Splunk BOTS v3 case)
20 Aug 2018, 18:31:46 — `bstoll` from `107.77.212.175` ran
`PutBucketAcl`, granting AllUsers READ + WRITE on
`frothlywebcode`. Grants removed 19:27:54 — exposure ~56 minutes.
External downloads during exposure: `35.182.246.222` at 18:33:46
and `54.183.247.244` (EC2 role) at 19:03:35. Anonymous
exploitation not proven — the second download used an
authenticated EC2 role.

### OPS-2 — Nessus scan triage
Nessus Essentials, DC01-Baseline, 26 Nov 2026, 13:47–14:03 IST,
target 192.168.56.103, unauthenticated. 24 unique / 57 total
vulnerabilities, all Info — no Critical, High, Medium, or Low.
Nmap cross-check: 12 open TCP ports, no critical vulns.

### OPS-3 — Priya Sharma disabled (AD audit flag)
PowerShell AD audit on DC01, 26 Nov 2026: 15 accounts.
Priya Sharma (`priya.sharma`) shows Enabled = False, but she was
moved HR→IT and should be enabled. Rahul Desai and Nikhil Sharma
disabled is correct (leavers). PasswordNeverExpires = True for
Administrator and Guest only. LockedOut: all False.
Action: verify the move, then enable — do not enable without
confirmation.

### OPS-4 — Failed logon spike (PowerShell triage)
20 failed logons (Event ID 4625) on DC01, 26 Nov 2026. 19 from
192.168.56.1 (the host / Nessus scanner) at 00:27–00:30, one
Nessus Log4Shell test string at 00:20:52, one older Administrator
failure from 14 Nov 2026. Verdict: no real brute-force — scanner
noise, close as false positive.

## Structure

- `findings/triage-notes.md` — full notes for all 4 tickets
- `screenshots/` — Queues list showing all 4 tickets, plus
  OPS-1 and OPS-3 ticket detail

## Tools

Jira Service Management, Free plan, at
`vedhan88.atlassian.net`. No install, no VM, no licence.
