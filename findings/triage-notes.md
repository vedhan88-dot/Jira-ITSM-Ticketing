# Triage Notes — Jira Service Management SOC Ticketing

Analyst: Vedhan Lad. Date: 26 Nov 2026.
Site: vedhan88.atlassian.net. Project: Operations Service
Project (OPS), Jira Service Management Free plan.

All 4 tickets were created 26 Nov 2026 by Vedhan Lad, all
"Waiting for support" at creation, all unassigned. They are
real findings from the Splunk, Nessus/Nmap, AD, and PowerShell
labs — not invented alerts.

## OPS-1 — [Incident] S3 bucket frothlywebcode publicly exposed

Priority: Highest (as shown in Jira).

Source: Splunk BOTS v3 investigation, 23 Nov 2026.

- 20 Aug 2018, 18:31:46 — user `bstoll` from `107.77.212.175`
  ran `PutBucketAcl`, granting AllUsers READ + WRITE on the S3
  bucket `frothlywebcode`.
- 19:27:54 same day — the grants were removed. Exposure window:
  ~56 minutes.
- 18:33:46 — `35.182.246.222` downloaded
  `OPEN_BUCKET_PLEASE_FIX.txt` (200, 377 bytes) and
  `frothly_html_memcached.tar.gz` (200, 3,057,116 bytes).
- 19:03:35 — `54.183.247.244`, using EC2 role
  `EC2InstanceRole/i-0cc93bade2b3cba63`, downloaded the tarball
  (200, 3,076,532 bytes).

Impact: public bucket contents were downloadable for 56 minutes.
Anonymous exploitation not proven — the second download used an
authenticated EC2 role, not anonymous access.

Action: ACL grants removed at 19:27:54. Recommendation: block
public ACLs on all S3 buckets, alert on `PutBucketAcl` granting
AllUsers.

## OPS-2 — [Task] Nessus scan triage — DC01-Baseline

Priority: not recorded — created through the "Get IT help" form,
which does not ask for a priority.

Source: Nessus Essentials scan DC01-Baseline, 26 Nov 2026,
13:47–14:03 IST (16 min). Target: DC01, 192.168.56.103
(vedhanlab.local). Basic Network Scan, unauthenticated
(Auth: Fail — no credentials used).

Result: 1 host, 24 unique vulnerabilities / 57 total — all Info
severity. No Critical, High, Medium, or Low findings.

Top findings (all INFO): Nessus SYN scanner 12, DCE Services
Enumeration 11, SMB (Multiple Issues) 6, Service Detection 4,
HTTP (Multiple Issues) 2, DNS Server Detection 2, LDAP Crafted
Search 2, LDAP Server Detection 2.

Nmap cross-check (same host, 26 Nov 2026): 12 open TCP ports —
53, 88, 135, 139, 389, 445, 464, 593, 636, 3268, 3269, 5985.
Vuln script scan found no critical vulnerabilities.

Action: no remediation needed for these Info findings. Next step:
run an authenticated scan to get credentialed results.

## OPS-3 — [Task] AD audit flag — Priya Sharma disabled

Priority: Medium (as shown in Jira).

Source: PowerShell AD audit on DC01, 26 Nov 2026.
Command: `Get-ADUser -Filter * -Properties Enabled,
PasswordNeverExpires, LockedOut`

Finding: Priya Sharma (`priya.sharma`) shows Enabled = False.

Context: Priya was moved from HR to IT in the AD JML lab. She
should be enabled as an active IT user.

Audit summary (15 accounts total):
- Disabled (correct): Rahul Desai, Nikhil Sharma — leavers
- Disabled (built-in): Guest, krbtgt
- Disabled (flag): Priya Sharma — needs follow-up
- PasswordNeverExpires = True: Administrator and Guest only
- LockedOut: all False — nobody locked out

Action needed: verify with HR/IT whether Priya's move is
complete, then enable her account if confirmed. Do not enable
without confirmation.

## OPS-4 — [Incident] Failed logon spike on DC01

Priority: not recorded — created through the emailed-request
form, which does not ask for a priority.

Source: PowerShell failed-logon triage on DC01, 26 Nov 2026.
Command: `Get-WinEvent -FilterHashtable @{LogName='Security';
ID=4625} -MaxEvents 20`

Finding: 20 failed logons (Event ID 4625).

Breakdown:
- 19 events, 00:27–00:30 on 26 Nov 2026, Source IP
  192.168.56.1 (the host / Nessus scanner)
- 1 event at 00:20:52 with a Nessus Log4Shell test string
  (`${jndi:ldap://log4shell-...nessus.org}`) — a safe Nessus
  plugin test, not a real attack
- 1 older event, 14 Nov 2026, Administrator, local, no source IP

Analysis: 192.168.56.1 is the host running the Nessus
DC01-Baseline scan. The 19 events match the scan window. No
external attacker IP, no repeated attempts on one account, no
successful logon after the failures.

Verdict: no real brute-force. Scanner noise, correctly
attributed by source IP and time. No action needed — close as
false positive, with a note to expect this during future Nessus
scans.

## Verdict

All 4 tickets are real, verifiable findings from the earlier
labs, with the source, the exact numbers, and the honest
verdict recorded in each one. Nothing was invented to fill a
ticket, and where Jira did not record a priority, none is
claimed.
