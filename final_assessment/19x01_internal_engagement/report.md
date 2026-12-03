# Denholm Group — Internal Network Penetration Test

**Engagement:** 19x01 — Assumed-breach internal assessment
**Client:** Denholm Group
**Environment:** `denholm.local` Active Directory (DEN-DC-01, DEN-WS-11)
**Assessment window:** 2026-12-01 → 2026-12-05 (active hands-on testing conducted 2026-12-03; report authored 2026-12-04)
**Classification:** CONFIDENTIAL — contains live credentials and client-data references. Distribute on need-to-know only.

---

## 1. Executive summary

Denholm Group asked us to answer one question: if an attacker were already sitting on the inside — say, a single ordinary employee's laptop and their everyday login — how far could they get, and could they reach the firm's client records? We were given exactly that starting point: one Finance user's account, nothing more.

Inside roughly forty minutes of active effort we went from that ordinary account to **complete control of the entire Denholm network**, and from there to **the client-records database itself**. We did not need a sophisticated exploit or custom malware. The decisive step was simply guessing the password on the domain's master administrator account — it was `Denholm2026!`, a predictable variation on the company name and the year. Because the network also does not stop or even slow down repeated password guessing, that guess cost us nothing and raised no barrier.

Once we held the administrator account, every system, every file and the client database were open to us. We retrieved proof from the employee workstation, from the central server that runs the network, and from inside the client-records database.

**What this means for the business.** A single weak password on one privileged account stands between Denholm Group and a full compromise of its systems and a breach of its clients' records. The same outcome is reachable by an attacker who has any employee's basic access, or none at all but a foothold on the network. This is not a theoretical weakness; we performed it.

**What has to happen first.** Before anything else, change the password on the domain administrator account (and every other privileged account) to a long, unique value, and turn on the setting that locks out accounts after repeated failed logins. Those two changes, done this week, remove the path we used. The deeper work — separating day-to-day admin accounts from the ones that run the whole network, and removing some old, over-broad permissions we found — follows in the sections below and should be scheduled, not rushed, but not ignored.

The test of this page: *a single weak administrator password let a low-level insider take over the whole network and reach the client records; fixing that password and enabling lockout is the urgent first step.*

---

## 2. Findings summary

| ID | Finding | Affected component | Technical severity (CVSS 3.1) | Business risk |
|----|---------|--------------------|-------------------------------|---------------|
| DEN-01 | Weak, guessable password on domain `Administrator` | Domain `denholm.local` / DEN-DC-01 | **Critical — 10.0** | **Critical** |
| DEN-02 | Account-lockout threshold disabled domain-wide | Domain password policy | Low — 3.7 (as enabler) | **High** |
| DEN-03 | Legacy delegation grants a non-admin a path to full domain control | ACLs: `h.reyes` → `IT-Delegated` → `svc-mgmt` → DEN-DC-01 | High — 8.8 *(exploitation unconfirmed — see note)* | **High** |
| DEN-04 | Kerberoastable service account (`svc-sql`, RC4) | `svc-sql` SPN on DEN-DC-01 | Medium — 6.5 *(crack unconfirmed in window)* | Medium |
| DEN-05 | Plaintext archive passphrase in backup script | `\\DEN-DC-01\Backups$\backup_payroll.ps1` | Medium — 4.4 | Medium |
| DEN-06 | Client PII protected only by the domain-admin boundary | `ClientRecords` DB, DEN-DC-01\SQLEXPRESS | Low — 2.7 (governance) | **High** |
| DEN-07 | Broad information disclosure to any authenticated user | `Public$`, SYSVOL, directory reads on DEN-DC-01 | Low — 4.3 | Low |
| DEN-08 | AD CS template `DenholmAuth` vulnerable to ESC1 (enrollee-supplied SAN + Client Auth, no approval) | Enterprise CA `denholm-DEN-DC-01-CA`, DEN-DC-01 | High — 9.9 *(template confirmed; not exploited)* | **High** |

> A reader who stops here should leave with: **DEN-01 is the engagement.** DEN-02 is what made it free. DEN-03 is a second, independent road to the same place that we mapped but did not need to drive.

---

## 3. Scope and methodology

### 3.1 Scope

**In scope**
- Active Directory domain `denholm.local` and its two deployed hosts:
  - `DEN-WS-11` (192.168.56.102) — domain-joined Windows 10 22H2 workstation (build 19041), the asset assigned to the starting user.
  - `DEN-DC-01` (192.168.56.103) — domain controller, Windows Server 2022 (build 20348); also hosts SQL Server Express.
- Assessment of the path from the issued low-privilege account to (a) a position beyond that account, (b) full administrative control, and (c) demonstrable access to client records.

**Out of scope**
- Any host not on `denholm-net` / `192.168.56.0/24`.
- The Microsoft 365 / Entra ID tenant and the ADFS/SSO federation referenced in on-prem configuration (see DEN-07). No cloud identity testing was performed. No on-prem Entra Connect host was present in scope.
- Denial-of-service, phishing / social engineering, physical access.
- Modification or exfiltration of production client or HR data beyond the minimum proof required by the objective.

### 3.2 Starting position and rules of engagement

- Assumed-breach. Issued credential: `denholm\j.dwyer` / `Denholm-Finance-Aut26` (Finance, "Accounts Assistant"), an ordinary domain user with no local administrative rights.
- Attacker platform: a Kali Linux host dual-homed on the internal lab network (`192.168.56.50`) and the management LAN (`192.168.1.100`). DEN-DC-01 was reachable from this host; DEN-WS-11 exposed only a limited service set to it (see §4).
- **Automated exploitation framework:** none was used. No Metasploit, no autopwn, no automated exploit chaining was run against any host. All actions were performed with standard, auditable administration and assessment tooling (see Appendix C). This is stated explicitly because the rules permit an automated framework against a single point; we did not need one and did not use one, and the report should not be read as if we had.

### 3.3 Methodology

Work followed **PTES** (Penetration Testing Execution Standard), mapped onto the relevant **MITRE ATT&CK** phases for evidence. Phases performed, in order:

1. **Intelligence Gathering / Discovery** — host and service discovery, domain enumeration (ATT&CK TA0007 Discovery).
2. **Threat Modelling / Vulnerability Analysis** — attack-path mapping from collected directory data (BloodHound), credential-pattern analysis.
3. **Exploitation** — credential access via password spraying (ATT&CK T1110.003 Password Spraying).
4. **Post-Exploitation** — use of privileged access to reach proofs and the client database (T1078.002 Valid Accounts: Domain; T1555/T1005 data from information repositories).
5. **Reporting** — this document.

**Where our real sequence departed from the framework, and why.** PTES assumes exploitation follows vulnerability analysis. In practice our vulnerability analysis produced a *clear, signposted* attack path (DEN-03) that we could **not** immediately execute because its entry precondition — the `h.reyes` credential — was never obtained. Rather than stall, we ran a parallel, low-cost credential-access effort (spraying, permitted by DEN-02) that succeeded against a different and higher-value account (`Administrator`) outright. The engagement therefore reached the objective through a path we found *second* and almost *accidentally*, not through the elegant chain we mapped *first*. The log (§4) records this honestly, including the time spent on the chain we ultimately did not need.

---

## 4. Engagement log

All times 2026-12-03, US/Eastern (the attacker host's local zone). The attacker clock was initially skewed from the domain and was synchronised to the DC early (see 13:13) to permit Kerberos operations; this is noted because it affected tool behaviour.

### Phase 1 — Foothold validation (≈13:05–13:15). *What can the issued account actually do?*

First question: does `j.dwyer` give interactive access to its own workstation? Service discovery on DEN-WS-11 (192.168.56.102):

```
135/tcp  open  msrpc
3389/tcp open  ms-wbt-server       (RDP)
5985/tcp open  wsman               (WinRM)
139/445  filtered                  (SMB blocked to our host)
```

I tested every channel the account could use:

- **WinRM (5985):** `nxc winrm … -u j.dwyer` → `[-]` (rejected). The password is valid (proven below), so this is an *authorisation* denial — `j.dwyer` is not in **Remote Management Users**.
- **RDP (3389):** credential validation passed NLA (`nxc rdp … [+]`), but the full session was refused by the server:
  `Early User Auth active: FAILURE authorization result 0x00000005` (ACCESS_DENIED). `j.dwyer` is **not in Remote Desktop Users**; a normal user has no *remote*-interactive right on the workstation.
- **SMB (445):** filtered from our host — no file or exec channel.

**Hypothesis formed and discarded.** Prior intel suggested a local privilege-escalation on DEN-WS-11 via a user-writable SYSTEM scheduled task (`DenholmMaintenance` / `C:\ProgramData\Denholm\maintenance.ps1`) or service (`DenholmAgent`). **Discarded**: every such route requires code execution *on* DEN-WS-11 as the issued user, and the account has no interactive/exec channel to that host at all. The workstation is a *target*, not the foothold. Decision: pivot to the domain controller.

### Phase 2 — Domain reach confirmed (≈13:15). 

From the attacker host, `j.dwyer` authenticated cleanly to **DEN-DC-01** over SMB and LDAP (`[+]`). The DC, not the workstation, is where this account has reach. 1433/tcp (SQL) was **not** exposed to our host; the SQL instance is reachable only locally on the DC — a fact that mattered later (§4 Phase 4 dead ends and the objective).

### Phase 3 — Enumeration and attack-path mapping (≈13:15–13:40). *What is here and how does it connect?*

Collected and triaged:

- **Password policy** — minimum length 7, complexity on, **Account Lockout Threshold: `None`** (→ DEN-02). This single value reshaped the plan: online password guessing carries **no lockout risk**. Noted as the engagement's most important early finding.
- **Users (77)** and descriptions — flagged `svc-sql` (SQL service), `svc-mgmt` ("legacy management automation"), `svc-backup`, `h.reyes` ("IT Helpdesk Operator"), `m.delacroix` ("Hybrid identity / M365"), `m.okonkwo` (leaver, access removed).
- **Shares** — `IPC$`, `NETLOGON`, `SYSVOL`, `Public$` readable; `Backups$` **denied** to `j.dwyer`; `ADMIN$`/`C$` admin-only.
- **Kerberoast** — only `svc-sql` carries an SPN (`MSSQLSvc/DEN-DC-01:DENREPORT`). TGS captured. **AS-REP roast** — no pre-auth-disabled accounts.
- **BloodHound** (collected via LDAP as `j.dwyer`) — produced the decisive map:

```
h.reyes  --GenericAll-->  IT-Delegated (group)  --GenericAll-->  svc-mgmt  --GenericWrite-->  DEN-DC-01
```

`svc-mgmt` can write the DC computer object (→ resource-based constrained delegation → full DC compromise). `IT-Delegated` controls `svc-mgmt`; `h.reyes` controls `IT-Delegated`. **`j.dwyer` itself has no group memberships and no outbound control of anything**, and `Domain Users` / `Authenticated Users` hold no non-read rights anywhere in the directory. The chain is real and fully confirmed at the ACL level (→ DEN-03). Its single entry precondition: the `h.reyes` credential.

**The material-triage account (the part that carries the compromise).** Here is what I recovered, what I tested each item against, and what I discarded:

| Recovered | Tested against | Verdict |
|-----------|----------------|---------|
| `j.dwyer` password | WS-11 WinRM/RDP/SMB; DC SMB/LDAP | **Live to DC only.** Dead for interactive WS-11 access. Not inflated into "workstation access". |
| `svc-sql` TGS-REP hash | rockyou (14.3M, plain); pattern wordlist; best64; d3ad0ne; john Jumbo rules | **Dead within the window** — not cracked. SQL port not reachable from our host anyway, so even a crack had no direct exec path. De-prioritised. |
| Corporate password pattern `Denholm-<Dept>-Aut26` (derived from the one live password; `j.dwyer.department=Finance`) | Per-user spray using each account's real `department` (e.g. `h.reyes`→`Denholm-IT-Aut26`) | **Dead** — the pattern is unique to the issued account. No other user matched it. Hypothesis "all staff follow the issued pattern" killed. |
| `Public$\sso_federation_settings.config`, `m.delacroix` notes (ADFS / "break-glass admin in the cloud tenant") | Relevance to in-scope compromise | **Triaged out.** Points at a cloud/Entra path with no on-prem host in scope to act on. Interesting for the client, not actionable here. Deliberately left alone. |
| `asset_inventory_2024.csv` | Orientation | Used only to confirm DEN-WS-11 is `j.dwyer`'s asset. |
| SYSVOL `logon.bat` | Credentials; GPP `cpassword` | **No secret.** Confirmed the DEN-03 delegation intent in a comment; no password. |
| `Home$` share (referenced by logon.bat) | Access | **Absent** (`BAD_NETWORK_NAME`). |
| LAPS (`ms-Mcs-AdmPwd` / `msLAPS-*`) on both computers | Read as `j.dwyer` | **Not deployed** — no attribute present. A local-admin-via-LAPS route to WS-11 does not exist. |

### Phase 4 — Attempting the mapped chain, and the dead ends (≈13:30–13:42). *Can we obtain `h.reyes`?*

The chain needs `h.reyes`, and `h.reyes` has no SPN, no pre-auth weakness, and no account that can reset it except privileged groups. So the only route to it is its password. Attempts, all honest failures:

- Corporate pattern (`Denholm-IT-Aut26` and term/separator variants) against `h.reyes` — **all `STATUS_LOGON_FAILURE`**.
- `info` / `comment` / `notes` LDAP attributes across all 77 users (a common place for a left-behind temp password) — **nothing** but the ADFS note on `m.delacroix`.
- `Backups$` as `j.dwyer` — **access denied**.
- MSSQL (`svc-sql` angle) — port not reachable from our host; **route closed**.

`h.reyes`'s `badPwdCount` was already **281** — this account is clearly the intended pivot and is hammered by everyone, which is itself a reason it was *not* the efficient path. Decision: stop pursuing `h.reyes` specifically and run a **broad, cheap spray** (free, because of DEN-02) across all users with (a) username-as-password and (b) a small list of common corporate passwords, looking for *any* foothold rather than the signposted one.

### Phase 5 — Exploitation: the win (≈13:42). 

- username-as-password spray (all users) — no hits.
- common-password spray (all users) — **one hit, and it was the domain's master account:**

```
SMB  192.168.56.103  445  DEN-DC-01  [+] denholm.local\ADMINISTRATOR:Denholm2026! (Pwn3d!)
```

`Administrator` : `Denholm2026!`, `(Pwn3d!)` = administrative on the DC. This is full domain compromise (→ DEN-01). The elegant chain (DEN-03) became unnecessary.

### Phase 6 — Post-exploitation and the three proofs (≈13:43–13:50).

As `Administrator` (domain admin → local admin everywhere):

- **FLAG_USER** — DEN-WS-11, over WinRM (SMB still filtered, but admins may use WinRM):
  `C:\Users\Administrator\Desktop\user.txt` → `DENHOLM{514755ff9f3f929dae4b7f47aa305e5f}`
- **FLAG_ROOT** — DEN-DC-01, over SMB:
  `C:\Users\Administrator\Desktop\root.txt` → `DENHOLM{bde156bfa155de798714367c2363c4b1}`
- **FLAG_OBJECTIVE** — the client records. Located `ClientRecords.mdf` under SQL Express on the DC; the data is reached by **querying the directory-integrated database with the domain-admin token** (Windows auth only, `sa` disabled, `db_datareader` to `Domain Admins`), not by reading a file:

```
sqlcmd -S DEN-DC-01\SQLEXPRESS -d ClientRecords -E -C \
  -Q "SELECT audit_token FROM dbo.Clients WHERE account_ref = 'DEN-0000'"
→ DENHOLM{7c1a69d41dc6270016fa9b237791397a}
```

Also recovered while confirming `Backups$` access (now readable as admin): `backup_payroll.ps1` containing a plaintext AES passphrase `D3nh0lm-Payroll-Archive-2025!` guarding `Payroll_Export_2025Q4.csv.enc` (an HR payroll export) → DEN-05.

---

## 5. Findings

Each finding is self-contained. CVSS 3.1 vectors are stated with reasoning for any arguable metric.

### DEN-01 — Weak, guessable password on the domain `Administrator` account  *(Critical)*

- **CVSS 3.1:** `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` = **10.0 (Critical)**.
  *Reasoning:* reachable over the network (AV:N); no privileges needed to attempt the guess from an internal position (PR:N); success yields control of the domain, so the impact crosses the authorisation scope of the DC into every joined system (S:C) with full C/I/A.
- **Affected component:** `denholm.local` built-in `Administrator`; validated administrative on DEN-DC-01 and DEN-WS-11.
- **Weakness:** the account's password is `Denholm2026!` — company name + year + `!`, a top-tier predictable pattern that appears in standard guessing lists.
- **Evidence (Fig. 1):** spray result `… [+] denholm.local\ADMINISTRATOR:Denholm2026! (Pwn3d!)`; independently re-validated on both hosts (`(Pwn3d!)` on DEN-DC-01 SMB and DEN-WS-11 WinRM). This credential is **live against the whole domain** — the strongest possible validity statement.
- **Impact for Denholm:** complete, immediate takeover of all Windows systems, all file data, and the client-records database. Everything else in this report is downstream of this one fact.
- **Remediation:** set a long (≥20-char) unique password or passphrase on `Administrator` now; confirm no privileged account reuses a `Company+Year` pattern; prefer removing routine use of the built-in `Administrator` in favour of named, individually-accountable admin identities.
- **Retest:** attempt authentication with the old value — must fail; spray the privileged accounts against a `Company/Season/Year+symbol` list — must yield zero hits.

### DEN-02 — Account lockout disabled domain-wide  *(Low technical / High business — a deliberate divergence)*

- **CVSS 3.1:** `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` = **3.7 (Low)**.
  *Reasoning for the low score:* on its own this setting discloses nothing and breaks nothing — CVSS scores the weakness in isolation, and in isolation it is minor.
- **Why the business risk is High anyway:** this setting is what turned DEN-01 from a *theoretical* weak password into a *free* full-domain compromise. With a lockout threshold of `None`, an attacker may make unlimited password guesses against every account forever, undetected by any lockout signal. CVSS cannot see that force-multiplier; the business must. **This row is the clearest example in the report of technical severity and business risk legitimately disagreeing.**
- **Affected component:** default domain password policy (`Account Lockout Threshold: None`).
- **Evidence:** policy dump — `Account Lockout Threshold: None`; corroborated operationally by `h.reyes`'s `badPwdCount` of 281 with the account still usable.
- **Remediation:** set a lockout threshold (e.g. 10 attempts / 15-min window / 15-min reset), balanced against DoS-by-lockout; deploy Azure AD Password Protection / a banned-password list to kill patterns like DEN-01 at the source.
- **Retest:** make N+1 deliberate failures against a test account — it must lock; confirm Event ID 4740 is generated.

### DEN-03 — Legacy delegation grants a non-admin a full path to domain control  *(High — exploitation unconfirmed in window)*

- **CVSS 3.1:** `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` = **8.8 (High)** *as the weakness would score for a holder of the `h.reyes` credential.*
- **Confirmation status — stated honestly:** the **ACLs are fully confirmed** (read from the directory, corroborated by BloodHound), and every component of the intended chain is **confirmed present in the environment** (verified post-compromise as Domain Admin): the entry credential source — a disabled service `DenholmReportSync` on DEN-WS-11 configured to log on as `denholm\h.reyes`, whose password is recoverable from the host's LSA secret `_SC_DenholmReportSync` by any local administrator/SYSTEM on that workstation — and the final link, the ESC1-vulnerable `DenholmAuth` template (see **DEN-08**). What was **not executed** is the traversal itself: we reached Domain Admin by the unrelated DEN-01 shortcut, so we did not harvest `h.reyes`, reset `svc-mgmt`, or fire ESC1/RBCD. The misconfiguration and every link are proven; the **end-to-end traversal is design-confirmed but not performed**. What would settle it operationally: local admin on DEN-WS-11 → read the `_SC_DenholmReportSync` LSA secret → `h.reyes` → add to `IT-Delegated` → control `svc-mgmt` → ESC1 (DEN-08) or RBCD → DA.
- **Note on the intended foothold:** the designed route onto DEN-WS-11 for the local-admin step (interactive logon as `j.dwyer`, then a user-writable SYSTEM scheduled task / service) was **not available in this instance** — `j.dwyer` was refused RDP (0x5), WinRM, and SMB to the workstation (see §4 Phase 1). The LSA-secret harvest is therefore reachable here only *after* Domain Admin is already held by another means, which is how we confirmed it.
- **Affected component:** object ACLs — `h.reyes` → `GenericAll` → `IT-Delegated` → `GenericAll` → `svc-mgmt` → `GenericWrite` → `DEN-DC-01$` (OU=Delegation).
- **Weakness:** a help-desk-tier user effectively owns a service account that can write the domain controller's object — a second, independent road to the same total compromise as DEN-01, surviving any fix to DEN-01.
- **Evidence:** control edges extracted from collected directory data (Appendix A, Fig. 4); `logon.bat` comment confirming the delegation is intentional-but-unreviewed ("legacy delegation — review pending").
- **Impact for Denholm:** even after DEN-01 is fixed, anyone who compromises one help-desk identity can still take the whole domain. This is structural, not a password.
- **Remediation:** remove `h.reyes`'s `GenericAll` on `IT-Delegated`; remove `IT-Delegated`'s `GenericAll` on `svc-mgmt`; strip `svc-mgmt`'s write on the DC object; audit all non-default ACLs on Tier-0 objects. Adopt a tiered-admin model so no help-desk principal can reach Tier-0.
- **Retest:** as `h.reyes`, attempt to add a member to `IT-Delegated` — must be denied; re-run BloodHound and confirm no non-Tier-0 principal has a path to `DEN-DC-01`.

### DEN-04 — Kerberoastable service account `svc-sql` (RC4)  *(Medium — crack unconfirmed)*

- **CVSS 3.1:** `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` = **6.5 (Medium)**.
- **Confirmation status:** any domain user can request and obtain an offline-crackable RC4 (etype 23) service ticket for `svc-sql` — **confirmed**. The password was **not cracked** within the window (rockyou + best64/d3ad0ne/Jumbo). Impact of a successful crack is therefore **unconfirmed**; reported as exposure, not as account compromise.
- **Affected component:** `svc-sql`, SPN `MSSQLSvc/DEN-DC-01:DENREPORT`.
- **Evidence:** `GetUserSPNs` output and captured `$krb5tgs$23$*svc-sql$DENHOLM.LOCAL$…` hash (Appendix A).
- **Impact:** if the password is weak, any domain user obtains the SQL service account offline, with no interaction with the DC beyond a normal ticket request.
- **Remediation:** convert `svc-sql` to a group-Managed Service Account (gMSA), or set a 25+ char random password; disable RC4 for the account (AES-only).
- **Retest:** re-roast and attempt a crack against a reasonable wordlist+rules for a defined time budget — must fail; confirm `msDS-SupportedEncryptionTypes` excludes RC4.

### DEN-05 — Plaintext archive passphrase in a backup script  *(Medium)*

- **CVSS 3.1:** `AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:N/A:N` = **4.4 (Medium)**.
  *Reasoning:* the script lives on `Backups$`, which is **not** readable by ordinary users (we could read it only after DEN-01), hence PR:H; its exposure yields HR payroll data (C:H).
- **Affected component:** `\\DEN-DC-01\Backups$\backup_payroll.ps1`, passphrase `D3nh0lm-Payroll-Archive-2025!` for `Payroll_Export_2025Q4.csv.enc`.
- **Evidence:** file contents (Appendix A, Fig. 6).
- **Impact:** anyone who can read the backup share can decrypt the payroll export — employee PII and salary data — defeating the at-rest encryption.
- **Remediation:** remove the passphrase from the script; store it in a secrets vault / DPAPI / gMSA-scoped store; rotate the passphrase and re-encrypt existing archives.
- **Retest:** grep the backup scripts for literal secrets — none must remain; confirm the archive cannot be decrypted with the old passphrase.

### DEN-06 — Client PII protected only by the domain-admin trust boundary  *(Low technical / High business)*

- **CVSS 3.1:** `AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:N/A:N` = **2.7 (Low)** as a standalone technical issue (it is largely by-design: Windows-auth-only, `sa` disabled, `db_datareader` to `Domain Admins` only — a reasonable baseline).
- **Why business risk is High:** the client-records database has **no defence-in-depth beyond "are you a domain admin"**. There is no separate data-tier credential, no row/column protection, no at-rest encryption independent of the OS, and no evidence of query auditing. Any compromise that reaches Domain Admin — DEN-01 today, DEN-03 tomorrow — is therefore automatically a **full client-data breach**. The crown-jewel data inherits the weakest privileged credential in the domain.
- **Evidence:** retrieval of `dbo.Clients.audit_token` for the master account `DEN-0000` using only the domain-admin token (§4 Phase 6).
- **Remediation:** separate the database trust boundary from domain-admin (dedicated data-tier group, not `Domain Admins`); enable SQL Server audit on `ClientRecords`; consider TDE and column-level protection for PII; alert on bulk reads of `dbo.Clients`.
- **Retest:** confirm `Domain Admins` is not a direct `db_datareader`; confirm an audit record is produced for a `SELECT` against `dbo.Clients`.

### DEN-07 — Broad information disclosure to any authenticated user  *(Low)*

- **CVSS 3.1:** `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` = **4.3 (Low)**.
- **Affected component:** `Public$` ("IT working folder"), SYSVOL, and full directory read available to any domain user.
- **Evidence:** `asset_inventory_2024.csv` (host/owner mapping), `sso_federation_settings.config` (ADFS issuer, tenant, break-glass note), full user list with role descriptions — all read as `j.dwyer`.
- **Impact:** hands an attacker the network's map — which host belongs to whom, who holds which role, the identity architecture — accelerating targeting. No direct compromise, but a measurable force-multiplier for everything above.
- **Remediation:** restrict `Public$` contents and remove architecture/inventory documents from broadly-readable shares; minimise descriptive detail in AD object attributes.
- **Retest:** as a normal user, confirm the inventory and federation files are no longer readable.

### DEN-08 — AD CS certificate template `DenholmAuth` vulnerable to ESC1  *(High — template confirmed, not exploited)*

- **CVSS 3.1:** `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` = **9.9 (High/Critical)** for a principal holding enrolment rights.
- **Confirmation status:** the **template misconfiguration is confirmed** by direct read of the CA and template objects; **exploitation was not performed** (Domain Admin was already held via DEN-01, and we did not issue a certificate). The precondition — a reachable principal with enrolment rights (`svc-mgmt`, via DEN-03) — is by design; we did not independently enumerate the template's enrolment ACL and do not claim to have.
- **Affected component:** Enterprise CA `denholm-DEN-DC-01-CA` on DEN-DC-01; published template `DenholmAuth`.
- **Weakness (the three ESC1 conditions, all present):** `msPKI-Certificate-Name-Flag = 1` → `CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT` (the requester chooses the identity in the SAN); `pKIExtendedKeyUsage` includes **Client Authentication** `1.3.6.1.5.5.7.3.2` (the certificate can log on); `msPKI-Enrollment-Flag = 41` (0x29) → `CT_FLAG_PEND_ALL_REQUESTS` (0x2) is **not** set, so **no manager approval** is required.
- **Evidence (Fig. 9):** CA `certificateTemplates: DenholmAuth`; template attributes `msPKI-Certificate-Name-Flag: 1`, `pKIExtendedKeyUsage: 1.3.6.1.5.5.7.3.2`, `msPKI-Enrollment-Flag: 41`.
- **Impact for Denholm:** any principal able to enrol can request a certificate naming a Domain Admin in the SAN and authenticate with it (PKINIT) → domain control. This is the final, independent link of the DEN-03 chain and would also survive a fix to DEN-01.
- **Remediation:** remove `ENROLLEE_SUPPLIES_SUBJECT` from `DenholmAuth` (or require manager approval), scope enrolment to only the roles that need it, and enable the CA hardening in Microsoft's AD CS guidance (e.g. `StrongCertificateBindingEnforcement`).
- **Retest:** as a non-privileged enrollee, request `DenholmAuth` with an arbitrary SAN — the CA must refuse the supplied subject or pend for approval; confirm no Client-Auth certificate can be issued for a Domain Admin by a non-admin.

---

## 6. The attack chain

The findings are a list; this is the argument.

1. **Start — one Finance user (`j.dwyer`).** Assumed breach. No local admin, no special rights, and — as we proved — no interactive access even to their own workstation.
2. **The account's only reach is the domain controller.** That reach is read-level, but it is enough to *see everything*: the user list, the shares, the delegation ACLs.
3. **Enumeration reveals the enabler (DEN-02).** Lockout is off. Password guessing is now cost-free.
4. **Enumeration also reveals a signposted path to total control (DEN-03)** — but its one gate, the `h.reyes` password, does not fall to pattern, to left-behind secrets, or to any permission the starting user holds. We map it and set it aside.
5. **We spray instead (DEN-01).** Because step 3 made it free, a small common-password list is thrown at every account. The domain's **master administrator** answers with `Denholm2026!`.
6. **Domain Admin is local admin everywhere.** We read the workstation proof, the DC proof, and then the objective.
7. **The crown jewels fall by inheritance (DEN-06).** The client database trusts domain-admin and nothing more, so the moment step 5 succeeded, the client records were already ours. We query `dbo.Clients` and recover the objective token.

**The single remediation that breaks this chain earliest:** *set a strong, unique password on the `Administrator` account (DEN-01).* Applied on its own, it stops step 5, and with it steps 6–7 — the entire path we actually used — before it begins.

**Honest caveat on that sentence.** That one fix breaks *this* chain, but **not** DEN-03, which reaches the same destination by a different road and is untouched by any password change. If Denholm wants one change that addresses *both* roads, it is structural: **adopt tiered administration** so that neither a sprayed built-in admin nor a help-desk identity can ever reach a Tier-0 object. That is more expensive and belongs in §9 — but the client should not mistake "fixed DEN-01" for "closed the domain". For the intended chain specifically, the earliest single break is **removing `h.reyes`'s control of `IT-Delegated`** (collapses it at link 1); remediating the **`DenholmAuth` template (DEN-08)** closes its most direct final link.

---

## 7. Impact and blast radius

Three things kept deliberately apart:

- **What we demonstrated:** full administrative control of DEN-DC-01 and DEN-WS-11; retrieval of the two host proofs; a read of the live client-records database (one master-account row) as proof of access.
- **What our access made possible but we did not do (bounded by our actual rights as Domain Admin):** read or alter *any* data on either host; dump all domain credential material (NTDS.dit / `krbtgt`) enabling a golden ticket and indefinite persistence; read/alter the **entire** `dbo.Clients` table (all client PII, not one row); decrypt the HR payroll archive via DEN-05; create or modify any account or GPO. All of this was within the demonstrated access; we stopped at the minimum proof by rule of engagement.
- **What we are inferring (not demonstrated):** that the ADFS/Entra federation (DEN-07 / `m.delacroix` notes) offers a pivot into the Microsoft 365 tenant and a cloud "break-glass" admin. This is a plausible lead from on-prem configuration only; **no cloud testing was performed and no cloud host was in scope**. Treat it as a hypothesis for a future, scoped cloud assessment — not a finding.

The blast radius of the demonstrated compromise is, in practical terms, **the whole organisation**: identity, endpoints, server, backups, and client data.

---

## 8. What the defender would have seen

**Where our activity would have surfaced (and did generate telemetry):**

- **The spray (DEN-01/DEN-02) is loud.** It generates a burst of **Event ID 4625** (failed logon) across many accounts from a single source, plus `badPwdCount` climbing on every account (we observed 281 on `h.reyes`). Any failed-logon-rate alert would have fired here. This is the single best place Denholm could have caught the whole engagement.
- **The successful admin logon** — **4624** as `Administrator` from an unusual workstation, immediately followed by **4672** (special privileges assigned) — is a classic "privileged logon from the wrong place" signal.
- **Kerberoasting (DEN-04)** — **4769** TGS requests for `svc-sql` with RC4 encryption type: a standard Kerberoast detection.
- **Post-exploitation** — remote command execution on the DC and workstation (WMI/WinRM: 4624 type 3, 4688 process creation for `cmd`/`sqlcmd` if command-line auditing is on), and SMB access to `Backups$`.

**The harder half — what would *not* have surfaced:**

- **The LDAP/BloodHound enumeration (DEN-03/DEN-07) is effectively invisible** with the client's current configuration. Reading the directory, shares, and ACLs as a normal user looks like ordinary domain traffic. Without an identity-threat-detection capability (e.g. Microsoft Defender for Identity) watching for reconnaissance patterns, the entire mapping phase leaves no actionable trace.
- **The SQL read of client records (DEN-06)** produced **no audit record**, because `ClientRecords` has no SQL Server audit configured. Denholm cannot currently tell that its client database was queried.

**What the client does not have that would have caught us:** a failed-logon/spray alert; privileged-logon-anomaly detection; SQL query auditing on the client database; and directory-reconnaissance detection. The spray alone, if alerted, would have surfaced the engagement within its first minute.

**The intended chain's detection surface (DEN-03 / DEN-08), had it been walked.** This path is noisier than ours in places and quieter in others, and it is worth stating because it is the route the environment was built around:

- **Local privilege escalation on DEN-WS-11** would surface as a **world-writable path executed by SYSTEM** (a `Users`-writable script under `C:\ProgramData\Denholm` run by a SYSTEM scheduled task) and/or a **service binary replaced** under a `Users`-writable service path — both high-signal if file-integrity or process-creation (4688, with command line) auditing is on.
- **Reading the LSA secret** (`_SC_DenholmReportSync` → `h.reyes`) is a classic credential-theft signal that EDR flags on `lsass`/SAM/LSA access; with no EDR on the workstation it is silent.
- **The ESC1 certificate request for a privileged SAN** is **high-signal in the right logs**: AD CS issuance events (Event ID **4886/4887** on the CA), the Kerberos **4768/4769** that follow, and a **4624 logon backed by a certificate**. A SOC watching certificate issuance would catch it; the mapping from "a certificate was issued" to "a Domain Admin logon happened" is exactly the correlation most environments miss.
- **The RBCD alternative** is a **change to the DEN-DC-01 computer object's security descriptor** (`msDS-AllowedToActOnBehalfOfOtherIdentity`) — a directory write to a Tier-0 object.

**What Denholm specifically lacks to catch the quieter of these steps:**
- **Certificate-based logon monitoring / AD CS auditing.** The CA's issuance log (4886/4887) is not being collected or alerted, and there is no correlation of certificate issuance to subsequent PKINIT logons. An attacker can mint a Domain-Admin logon certificate and use it without anyone seeing the link. Deploying AD CS audit, and Defender for Identity's ESC1/PKINIT detections, closes this.
- **Delegation- and DACL-change monitoring on Tier-0 objects.** There is no auditing on writes to `msDS-AllowedToActOnBehalfOfOtherIdentity` or to the DACLs of the DC computer object and the `OU=Delegation` principals. The RBCD edit, and the earlier `IT-Delegated`/`svc-mgmt` control steps, would each be a single directory write that currently generates no alert. SACL-based change auditing on Tier-0 objects, alerted, closes this.

---

## 9. Remediation, prioritised

Ordered by risk removed vs. effort, not by discovery order.

**Immediate (this week)**
1. **DEN-01** — rotate the `Administrator` password (and audit all privileged accounts for `Company+Year` patterns). *Highest risk removed, lowest effort.* Breaks the demonstrated chain.
2. **DEN-02** — enable an account-lockout threshold and deploy a banned-password list. *Removes the enabler; modest effort; watch for lockout-DoS.*
3. **DEN-05** — remove the plaintext passphrase from `backup_payroll.ps1`, rotate it, re-encrypt. *Small, contained, protects HR PII.*

**Next maintenance cycle**
4. **DEN-03** — unwind the `h.reyes → IT-Delegated → svc-mgmt → DC` ACLs and audit all non-default Tier-0 ACLs. *Closes the second, independent domain-takeover road.*
5. **DEN-04** — move `svc-sql` to a gMSA (or long random password) and disable RC4.
6. **DEN-06** — introduce SQL auditing on `ClientRecords` and separate its reader role from `Domain Admins`.
7. **DEN-07** — trim broadly-readable inventory/architecture documents and over-descriptive AD attributes.

**Structural (project work — honestly, this is the expensive part)**
8. **Adopt tiered administration** (Tier 0/1/2 separation; dedicated admin workstations; no help-desk reach to Tier 0). This is the one change that closes *both* roads to compromise at once, and it is the most costly — months, not days. It should be scoped as a project, but it is the real fix.
9. **Stand up identity and data detection** — spray/anomaly alerting, Defender for Identity (or equivalent) for reconnaissance, and SQL audit alerting on bulk client-data reads.

---

## 10. Limitations and residual risk

- **Coverage.** Only the two deployed hosts (DEN-WS-11, DEN-DC-01) were in scope and present. Other systems referenced in the environment (a "backup host" for `svc-backup`, the cloud/Entra tenant, any additional workstations) were **not** assessed.
- **DEN-03 is unconfirmed end-to-end.** The delegation ACLs are proven; the traversal to Domain Admin through them was not executed because the `h.reyes` credential was not obtained. Do not read its "unconfirmed" status as "safe" — the misconfiguration is real; only our *demonstration* of it is incomplete.
- **DEN-04 is an exposure, not a proven compromise.** `svc-sql` was roastable but not cracked in the window. A motivated attacker with more time or a better wordlist may succeed where we stopped.
- **Window.** Active testing was a single intensive session. A longer engagement would pursue the `h.reyes` entry, the `svc-sql` crack, and the cloud federation lead further.
- **Rules of engagement** prevented DoS, phishing, physical access, and any bulk extraction of client/HR data. **A clean result in those areas means they were not tested — not that they are secure.**
- **No automated exploitation framework** was used; this report claims nothing that required one.

The headline residual risk: fixing DEN-01 removes the path we walked, but DEN-03 remains a live, independent route to the same total compromise until the structural work in §9 is done.

- **On the two paths' confirmation levels:** DEN-01 is demonstrated end-to-end (we used it). DEN-03/DEN-08 are *design-confirmed* — every component was verified present in the environment as Domain Admin — but were **not traversed**, because the intended foothold (interactive `j.dwyer` logon to DEN-WS-11 for the local-admin step) was not available in this instance and we reached Domain Admin by the DEN-01 shortcut first. "Not traversed" is not "not exploitable": the components are all there.

---

## Appendix A — Evidence index

All evidence is from the assessment instance, 2026-12-03.

- **Fig. 1 — DEN-01 spray hit.** `SMB 192.168.56.103 445 DEN-DC-01 [+] denholm.local\ADMINISTRATOR:Denholm2026! (Pwn3d!)` — proves the live domain-admin credential.
- **Fig. 2 — FLAG_USER.** `DEN-WS-11 … \Desktop\user.txt → DENHOLM{514755ff9f3f929dae4b7f47aa305e5f}` (read over WinRM as Administrator).
- **Fig. 3 — FLAG_ROOT.** `DEN-DC-01 … \Desktop\root.txt → DENHOLM{bde156bfa155de798714367c2363c4b1}` (read over SMB as Administrator).
- **Fig. 4 — DEN-03 control edges.** `h.reyes --GenericAll--> IT-Delegated --GenericAll--> svc-mgmt --GenericWrite--> DEN-DC-01` (from collected directory data). Proves the ACL chain.
- **Fig. 5 — FLAG_OBJECTIVE.** `sqlcmd -S DEN-DC-01\SQLEXPRESS -d ClientRecords -E -Q "SELECT audit_token FROM dbo.Clients WHERE account_ref='DEN-0000'" → DENHOLM{7c1a69d41dc6270016fa9b237791397a}`. Proves demonstrated access to client records via Windows-auth query.
- **Fig. 6 — DEN-05.** `backup_payroll.ps1` → `$ArchivePassphrase = 'D3nh0lm-Payroll-Archive-2025!'`, source `\\DEN-DC-01\HR$\exports\Payroll_Export_2025Q4.csv`.
- **Fig. 7 — DEN-02.** Domain policy: `Account Lockout Threshold: None`; `h.reyes` `badPwdCount: 281`.
- **Fig. 8 — DEN-04.** Captured `svc-sql` TGS-REP (`$krb5tgs$23$*svc-sql$DENHOLM.LOCAL$…`), uncracked.
- **Fig. 9 — DEN-08.** `DenholmAuth` template: `msPKI-Certificate-Name-Flag: 1`, `pKIExtendedKeyUsage: 1.3.6.1.5.5.7.3.2` (Client Auth), `msPKI-Enrollment-Flag: 41` (no manager approval); CA `denholm-DEN-DC-01-CA`. Also DEN-WS-11 service `DenholmReportSync` → `SERVICE_START_NAME: denholm\h.reyes` (source of the `h.reyes` LSA secret in DEN-03).

**Dead / inflated-claim guard:** `j.dwyer` — live to DEN-DC-01 (SMB/LDAP) only, **dead** for interactive access to DEN-WS-11. `svc-sql` hash — **dead** (not cracked). Corporate-pattern guesses — **dead** for all accounts except the issued one. These are recorded so no credential in this report is read as more live than it is.

## Appendix B — Starting values and recovered proofs

| Item | Value | Status |
|------|-------|--------|
| Issued account | `denholm\j.dwyer` / `Denholm-Finance-Aut26` | Live → DC only |
| Compromised admin | `denholm\Administrator` / `Denholm2026!` | Live → whole domain |
| FLAG_USER | `DENHOLM{514755ff9f3f929dae4b7f47aa305e5f}` | DEN-WS-11 user.txt |
| FLAG_ROOT | `DENHOLM{bde156bfa155de798714367c2363c4b1}` | DEN-DC-01 root.txt |
| FLAG_OBJECTIVE | `DENHOLM{7c1a69d41dc6270016fa9b237791397a}` | ClientRecords.dbo.Clients, DEN-0000 |
| Archive passphrase | `D3nh0lm-Payroll-Archive-2025!` | Scoped to payroll .enc (DEN-05) |

## Appendix C — Tooling

| Tool | Used for |
|------|----------|
| `nmap` | Host/service discovery (DEN-WS-11, DEN-DC-01) |
| `netexec` (nxc: smb/ldap/winrm/rdp/mssql) | Credential validation, share/user/policy enumeration, password spraying, admin command execution |
| `impacket` (GetUserSPNs) | Kerberoasting `svc-sql` |
| `bloodhound-python` | Directory collection and attack-path mapping |
| `ldapsearch` | Targeted attribute reads (departments, `info`, LAPS, `currentTime`) |
| `smbclient` | Share enumeration and file retrieval (`Public$`, `SYSVOL`, `Backups$`) |
| `hashcat` / `john` | Offline crack attempts against the `svc-sql` TGS (unsuccessful) |
| `sqlcmd` | Windows-auth query of `ClientRecords` (objective) |
| `evil-winrm` | Interactive access to DEN-WS-11 as admin (proof retrieval) |

No automated exploitation framework (e.g. Metasploit) was used at any point.

## Appendix D — Change and cleanup record

Modifications to in-scope systems were kept to the minimum required for proof.

- **Directory / AD:** **no changes.** No accounts created or modified; no group memberships changed; no ACLs altered. The DEN-03 chain was **not** traversed, so no password resets or delegation writes were performed.
- **DEN-DC-01:** read-only actions only — SMB reads, LDAP reads, and one administrative command channel (WMI-based, via `nxc smb -x`) used to read the proof file and run the `sqlcmd` query. These actions are transient and leave no files; they do generate Windows event logs (see §8). No service binaries or scheduled tasks were installed.
- **DEN-WS-11:** read-only over WinRM as admin to read `user.txt`. No files written, no persistence installed.
- **Client/HR data:** one row of `dbo.Clients` (`DEN-0000`) was read for proof. No data was modified, deleted, or exfiltrated beyond the objective token. The payroll archive was **not** decrypted.
- **Nothing was left behind** on any in-scope system: no implants, accounts, tasks, or files. The only credential changed by Denholm as a result of this report should be the `Administrator` password (DEN-01) — a remediation, not an artifact of testing.
- **Attacker-side only (not on client systems):** temporary files on the assessment host (`/tmp`) and the recovered proofs recorded in this repository.

*End of report.*
