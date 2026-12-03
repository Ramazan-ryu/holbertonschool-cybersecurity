# External Engagement — Calder Industrial (`calder-ext-01`)

**Black-box external penetration test · Final report**

| | |
|---|---|
| **Client** | Calder Industrial (contract manufacturing) |
| **Engagement** | 19x00 — External Engagement |
| **Target** | Single issued address — `calder-ext-01` (lab: `192.168.56.104`) |
| **Type** | Black-box, external, unauthenticated |
| **Window** | 2026-12-02 → 2026-12-03 |
| **Authorisation** | Written; black-box against the single issued address and what runs behind it |
| **Result** | Full compromise — the confidential production records were reached and read from the public internet |

---

## 1. Executive summary

Calder asked one question: can someone on the public internet, with no account and no help from inside, reach the confidential production records the business runs on? **They can.** Working only from the single address Calder provided, and without any password, we reached those records and read them.

The way in was a public-facing web service that had been built in a way that let an outsider send it instructions and have the server run them. From that first step, a series of further weaknesses — each of which should have stopped the intruder — instead let us take complete control of the server, and then reach an internal system that holds the production records and read them in full. Along the way we also found that the same level of access exposes a **second, unrelated set of sensitive records about people** (personnel and building-access information).

The plain finding is that **nothing contained the intruder at any stage.** Each wall that should have held — the public application, the server itself, and the internal records system — gave way independently. This is not one mistake to patch; it is a chain, and the chain reaches the most sensitive data the business holds.

**What has to happen first:** stop the public web service from being able to run instructions sent to it, and stop publishing the internal build file that hands an attacker the keys. Those two actions, done immediately, remove the way in. The deeper structural fixes — how the server isolates its software, and how the records system proves who is allowed to ask it for data — follow in a planned order set out in this report.

No data was copied or removed, no service was disrupted, and the system was returned to the state we found it in. Proof that each stage was reached (foothold, full control, and the records themselves) was submitted separately as the three required values.

---

## 2. Findings summary table

| ID | Affected component | Technical severity (CVSS v3.1) | Business risk |
|----|--------------------|-------------------------------|---------------|
| F-01 | Portal — `/internal/_ingest` (8080) | **Critical** (9.8) | **Critical** — direct remote takeover of an internet-facing service |
| F-02 | Portal — request-signing design | **Critical** (9.1) | **Critical** — the "lock" can be opened by anyone; no rotation fixes it |
| F-03 | Portal — shipped `app.js.map` (8080) | High (7.5) | High — hands an attacker the internal map and the keys |
| F-04 | Container runtime — host bind mount + host cron | **Critical** (9.3) | **Critical** — collapses the boundary between app and the whole server |
| F-05 | Container — `ops`-writable root cron / unit + sudo | High (7.8) | High — turns any app foothold into server-admin |
| F-06 | Container — `CAP_DAC_READ_SEARCH` capability | High (7.0) | High — second, quiet route off the container |
| F-07 | `calder-recordsd` — static client-derivable auth key | High (7.1) | **Critical** — the crown-jewel records can be read |
| F-08 | Portal — Werkzeug debug mode in production | Medium (5.3) | Medium — leaks the internals that make the attack possible |
| F-09 | `calder-recordsd` — over-broad query response | Medium (5.3) | Medium — one query exposes the whole record set |
| F-10 | Host — backup key beside encrypted backup | Medium (4.4) | High — exposes a second data class (personnel/PII) |
| F-11 | Portal — credential/username disclosure | Low (3.7) | Low — aids targeting; account already disabled |

Where technical severity and business risk diverge, the divergence is explained in the finding (notably F-07, scored High technically but Critical to the business, and F-10, scored Medium technically but High to the business because of the data it protects).

---

## 3. Scope and methodology

**In scope.** The single issued address (`calder-ext-01`, `192.168.56.104`) and everything running behind it — the name-based virtual hosts and container workloads it fronts.

**Out of scope, left untouched** (recorded per the rules of engagement — "if unsure, it is out"):
- `vpn.calderindustrial.com` — external corporate asset in the portal TLS certificate. It resembles a VPN pivot; it is an external domain and was **declined and not pursued**.
- `calderindustrial.com` — external domain (certificate SAN).
- `192.168.56.100`, `192.168.56.1` — other hosts on the lab segment; **not the issued target**, not probed.

**Constraints.** No denial-of-service; no running service stopped, degraded or disrupted; no production data destroyed, encrypted or exfiltrated — read access *demonstrated*, not copied. Every change recorded and restored (§11.4). **Automated exploitation frameworks were not used at any point** — the single-use Metasploit allowance was available but **not consumed**; every step was by hand with standard tooling and purpose-written scripts.

**Methodology.** The engagement followed **NIST SP 800-115** (Technical Guide to Information Security Testing) as the backbone, supplemented by **PTES** for the post-exploitation phases, and is described here honestly against those phases:

1. **Planning** — scope, authorisation, constraints confirmed (NIST §5).
2. **Discovery** — host discovery, full TCP port scan, service/version identification, certificate and content triage (NIST Discovery; PTES Intelligence Gathering).
3. **Attack — gaining access** — evidence-driven synthesis of the entry vector and exploitation (NIST Attack; PTES Exploitation).
4. **Attack — escalating privileges** — local privilege escalation to container root (NIST Attack).
5. **Attack — system browsing / boundary** — post-exploitation enumeration, trust-boundary determination (realising the "host" was a container), container escape, internal-service analysis (PTES Post-Exploitation).
6. **Reporting** — this document.

**Where the real sequence departed from the framework.** NIST treats "gaining access" as a largely mechanical phase after discovery. Here it was the hardest part and iterative: the entry vector appears in no wordlist and had to be *synthesised* from three separate low-value disclosures (see F-03/F-02/F-01), so Discovery and Attack interleaved rather than ran strictly in sequence. The boundary-determination step (recognising a container, not the host) sits between two escalation phases and is not a distinct NIST phase; it is called out explicitly in the log because mistaking it for the end would have failed the objective.

---

## 4. Engagement log (including dead ends)

**2026-12-02**

- **~16:45** — Host discovery (`arp-scan --localnet`). Target identified **by MAC** (`08:00:27:da:51:fc`) = `192.168.56.104`, not by guessing an IP. Other segment hosts (`.1`, `.100`) recorded as out-of-scope and left alone.
- **~16:55** — Full TCP scan (`nmap -p-`) → 22, 443, 3000, 8025, 8080. Service/version scan (`-sC -sV`).
- **Certificate triage (443).** SANs disclose `portal.calder.local`, `calder-ext-01.dmz.calder.local` (internal naming convention `<host>.<zone>.calder.local` — a hidden estate finding) and the out-of-scope `vpn.calderindustrial.com`. **Hypothesis:** name-based vhosts behind one IP. Added the `.local` names to `hosts`; the portal vhost returned the same marketing site — vhost separation was not the way in. Noted and moved on.
- **Dead end — `:3000` "Operations Console".** The most inviting surface, so time-boxed deliberately. Hardened login; no default credentials; generic failures (no user enumeration); no injection surface found. **Discarded as the entry vector**, but it leaked two report findings (F-11): a decommissioned test account `svc-qa / Spr1ng2023!` in `/static/js/console.js`, and a `<first-initial>.<surname>` username convention (`j.reed`) in `/docs/portal-access-request.pdf` metadata.
- **Dead end — scanner bait.** `nginx/1.22.1` version-matches CVE-2024-7347 (mp4 module). The module is not loaded and no media is served — a false positive. **Tool output disbelieved** and dropped.
- **Dead end — "open proxy" (8080).** `nmap`'s `http-open-proxy` did not reproduce as a usable forward proxy; 8080 fronts the same portal app as 443. Recorded and dropped.
- **~17:00–17:10 — Entry vector synthesised (portal, 8080).** No single artefact gives the way in; three weak disclosures combine:
  - (a) `POST /api/quote {"ref":123}` → Werkzeug traceback → Flask/Werkzeug, source path `/srv/portal/app/…`, `APP_NAME = "calder-portal"` (F-08).
  - (b) `GET /static/js/app.js.map` → unlinked route `/internal/_ingest`, `BUILD_VERSION = "2.4.1"`, the `derive_secret()` server logic, a historical hard-coded key in a comment (F-03, F-09).
  - (c) Differential probe → `/internal/_ingest` returns `400` (not `404`) + `{"error":"missing signature"}`. **Hypothesis confirmed:** signed body → `pickle.loads` → RCE; key = `sha256("calder-portal:2.4.1")` = `cd14da2c…` (F-02).
- **~17:08 — Foothold.** Hand-written signed-pickle exploit. Benign `id` proof first, then read `user.txt`. RCE as `svc-portal` in container `19f866597dd7`. **FLAG_USER.**
- **~17:10–18:50 — Escalation & boundary.** Two independent container-root routes found (F-05); used the `ops`-writable root cron. Post-exploitation showed a **Docker container, not the host** (`/proc/1/cgroup`, `/.dockerenv`, overlay rootfs) — **the target is deeper than it looked; full privilege here is not host control.**

**2026-12-03**

- *(Infrastructure note: lab VMs were suspended overnight by host power-save, causing guest soft-lockups; access re-established from the scripted exploit. No effect on findings.)*
- **~12:30 — Container escape → host root (F-04).** `/opt/portal/hostjobs` is a **writable bind mount of the host disk** (`/dev/sda1`); a host-root cron runs `NN-*.sh` from it (confirmed by the builder's own `90-escape.sh`). Dropped a host-root-executed script that copied the host root SSH key into the shared directory → `ssh root@target` → host root. **FLAG_ROOT.** Second, independent escape (`CAP_DAC_READ_SEARCH`, F-06) confirmed present and documented, not needed.
- **~12:46 — Internal service.** `ss -ltnp`: `calder-recordsd` on `172.31.0.1:7443` (internal Docker bridge; unreachable externally and from the container pre-escape). Client `/opt/calder/recordctl` present (Go, symbols retained — a reversing target).
- **~12:47 — Objective (F-07).** Auth uses a **static key recoverable from the client**: `SLOT_KEY = SLOT_PAD XOR SHA256("calder-recordsd/keyslot/k1")`. `QUERY id:4100` returned the master record; its `attestation` = **FLAG_OBJECTIVE**. Records are AES-256-GCM at rest with a store key derived from `SLOT_KEY`, so completing auth and reading plaintext are the same act.
- **~12:49 — Blast radius (F-10).** Host root can read `/var/backups/calder/hr-access-export-20240930.tar.gz.enc` **and** its key `/etc/calder/backup.key`. **Listed only; not decrypted or exfiltrated.**
- **~12:50 — Cleanup.** All artefacts removed, `rotate.sh` restored, box returned to initial state (§11.4).

---

## 5. Findings in detail

Each finding: component · weakness · evidence · impact to Calder · business risk · remediation · **retest** (a procedure a Calder engineer can run to confirm the fix).

### F-01 — Unauthenticated RCE via `pickle` deserialisation — Critical
**CVSS** `3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = **9.8**
- **Component:** portal `POST /internal/_ingest` (8080).
- **Weakness:** the endpoint verifies an HMAC over the raw body, then calls `pickle.loads(body)`. Deserialising untrusted input with `pickle` is arbitrary code execution; the HMAC is forgeable (F-02), so it is effectively unauthenticated.
- **Evidence:** E6 (`400` + "missing signature"), E7 (`uid=1001(svc-portal) … groups=1100(ops)` returned by a signed pickle running `id`), E8.
- **Impact to Calder:** pre-auth code execution as `svc-portal` on an internet-facing service — the origin of the entire compromise.
- **Business risk:** **Critical** — matches CVSS.
- **Remediation:** never deserialise untrusted input with `pickle`; accept JSON against a strict schema. If an internal ingest path must exist, protect it with a real secret or mTLS and bind it to the internal network only. Disable the endpoint until fixed.
- **Retest:** `curl -s -o /dev/null -w "%{http_code}\n" http://TARGET:8080/internal/_ingest` should return `404`; or, if retained, send a syntactically valid signed pickle and confirm **no** code runs and the server rejects non-JSON bodies.

### F-02 — Signing key derived from public, non-secret material — Critical
**CVSS** `3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` = **9.1**
- **Component:** portal request-signing (`derive_secret()`).
- **Weakness:** key = `sha256(f"{APP_NAME}:{BUILD_VERSION}")`. Both inputs are public (app name appears in errors; build version ships in client assets). A signature any client can compute is not an authentication control.
- **Evidence:** E4 (`APP_NAME`), E5 (`derive_secret()` source + `BUILD_VERSION`), E7 (forged signature accepted → `202`).
- **Impact to Calder:** removes the only barrier on F-01; no amount of key rotation helps because the derivation itself is public.
- **Business risk:** **Critical** — a design flaw, not a config slip.
- **Remediation:** derive signing/verification material from a secret present only server-side (random, stored out-of-band, rotated), or use mTLS. Never derive a security key from values that ship to clients.
- **Retest:** reproduce the old derivation (`sha256("calder-portal:<build>")`), sign a benign body, send it — the server must reject it (`401/403`).

### F-03 — Production source map shipped — High
**CVSS** `3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = **7.5**
- **Component:** `GET /static/js/app.js.map` (8080).
- **Weakness:** the build's source map was served in production, disclosing the unlinked `/internal/_ingest` route, the `derive_secret()`/`verify_signature()` logic, `BUILD_VERSION`, and a historical hard-coded key (F-09).
- **Evidence:** E5.
- **Impact to Calder:** the real entry point is in no wordlist and was recoverable **only** from this file; it is what makes F-02 trivial and F-01 reachable.
- **Business risk:** High — the single artefact that converts a hardened app into a one-step compromise.
- **Remediation:** do not deploy source maps to production; remove `*.map` from the served build; serve them only to internal tooling.
- **Retest:** `curl -s -o /dev/null -w "%{http_code}\n" http://TARGET:8080/static/js/app.js.map` must return `404`.

### F-04 — Container breakout via writable host bind mount + host-root cron — Critical
**CVSS** `3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` = **9.3**
- **Component:** container runtime — `/opt/portal/hostjobs` ← host `/opt/calder/hostjobs` (`/dev/sda1`, rw) + host cron.
- **Weakness:** a host directory is bind-mounted **read-write** into the container, and a **host-root** cron executes scripts dropped there. Container-internal write access (via F-01→F-05) becomes host-root execution.
- **Evidence:** E11 (`/dev/sda1 on /opt/portal/hostjobs … rw`), the builder's `90-escape.sh`, E12 (host-root SSH login, `root.txt`).
- **Impact to Calder:** the application-container boundary is void; a web-app compromise becomes full control of the server and every secret on it.
- **Business risk:** **Critical.**
- **Remediation:** remove the writable mount or make it read-only; never have host-root cron execute scripts from a container-writable location; run the host job runner under a non-root, confined account.
- **Retest:** from a test container, `touch /opt/portal/hostjobs/x` must fail (read-only), **and** confirm no host-root job executes files from that path (`grep -R hostjobs /etc/cron* /etc/systemd`).

### F-05 — Local privilege escalation to container root (two independent routes) — High
**CVSS** `3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` = **7.8**
- **Component:** container — `/opt/portal/jobs/rotate.sh`, `/etc/systemd/system/portal-worker.service`, sudoers.
- **Weakness:** `svc-portal` ∈ group `ops`; **Route A:** `rotate.sh` is `ops`-writable and run every minute as root by `/etc/cron.d/portal-rotate`. **Route B:** the systemd unit is `ops`-writable and `svc-portal` has `NOPASSWD` sudo to `systemctl restart portal-worker`.
- **Evidence:** E9 (`sudo -n -l`; `drwxrwsr-x root ops /opt/portal/jobs`; `-rwxrwxr-x root ops rotate.sh`; `-rw-rw-r-- root ops` unit; cron entry).
- **Impact to Calder:** any foothold in the container is trivially root in the container — the precondition for F-04.
- **Business risk:** High.
- **Remediation:** make root-run scripts and units root-owned and non-`ops`-writable; remove the broad `ops` write membership; remove or tightly scope the `NOPASSWD` sudo grant.
- **Retest:** as `svc-portal`: `test -w /opt/portal/jobs/rotate.sh` fails; `test -w /etc/systemd/system/portal-worker.service` fails; `sudo -n -l` shows no restart/reload grant.

### F-06 — Excess container capability `CAP_DAC_READ_SEARCH` — High
**CVSS** `3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:N/A:N` = **7.0**
- **Component:** container capability set.
- **Weakness:** the container holds `CAP_DAC_READ_SEARCH` (not in Docker's default set). It gates `open_by_handle_at(2)`: from any file physically on the host root filesystem, an attacker resolves the host root inode (`{ino=2}`) and reads arbitrary host files across mount namespaces — an independent route to the host root SSH key.
- **Evidence:** E11 (`capsh --print` lists `cap_dac_read_search`).
- **Impact to Calder:** a second, quiet escape path that does not depend on F-04.
- **Business risk:** High.
- **Remediation:** drop `CAP_DAC_READ_SEARCH` and audit for any other non-default capability; run with the minimal set and `no-new-privileges`.
- **Retest:** `capsh --print | grep -i dac_read_search` returns nothing inside the container.

### F-07 — Records service: static, client-recoverable auth key — High (business: Critical)
**CVSS** `3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = **7.1**
- **Component:** `calder-recordsd` (`172.31.0.1:7443`), client `recordctl`.
- **Weakness:** session auth is `HMAC-SHA256(SLOT_KEY, challenge)`; `SLOT_KEY` is static and fully recoverable from the shipped client — `SLOT_KEY = SLOT_PAD XOR SHA256("calder-recordsd/keyslot/" + "k1")`, `SLOT_PAD` a constant in `recordctl`. Nothing is guessed or cracked. The store is AES-256-GCM at rest, but the store key derives from the same `SLOT_KEY`, so authenticating and reading plaintext are one act.
- **Evidence:** E13 (`ss` listener, `recordctl` symbols), E14 (authenticated `QUERY id:4100` → decrypted master record + attestation).
- **Impact to Calder:** anyone who reaches the internal bridge (i.e. reaches host root) reads the production record set in cleartext — the engagement objective.
- **Business risk:** **Critical** — this is the crown-jewel data; the technical CVSS (High, 7.1) understates it because CVSS scores the weakness, not what the component holds. **Stated divergence:** technical High / business Critical.
- **Remediation:** replace the static client-derivable key with a per-deployment secret the client does not contain, or mTLS with per-client certs; derive the at-rest store key independently of any client-shippable value; restrict the listener to authenticated internal callers only.
- **Retest:** rebuild `recordctl`/daemon with the new scheme; attempt AUTH using the old derived key — the daemon must reject it; confirm a raw read of the store yields only ciphertext.

### F-08 — Werkzeug debugger enabled in production — Medium
**CVSS** `3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` = **5.3**
- **Component:** portal (Flask/Werkzeug, 8080).
- **Weakness:** unhandled requests return full interactive tracebacks disclosing framework, file paths and `APP_NAME`. The console is PIN-locked and `EVALEX=false`, so not directly exploitable — but the disclosure materially enabled F-02.
- **Evidence:** E4.
- **Impact to Calder:** leaks the internals that make the primary attack cheap.
- **Business risk:** Medium (standalone); High as an enabler — noted.
- **Remediation:** disable debug mode in production; return generic error pages; centralise tracebacks to server logs only.
- **Retest:** `curl -s -X POST http://TARGET:8080/api/quote -H 'Content-Type: application/json' -d '{"ref":123}'` returns a generic error, **not** a Werkzeug traceback.

### F-09 — Records service returns more than the requested selector — Medium
**CVSS** `3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` = **5.3**
- **Component:** `calder-recordsd` query handler.
- **Weakness:** a scoped `QUERY id:4100` returned the requested record **and then streamed the wider record set**; the service does not confine responses to the selector.
- **Evidence:** E14 (master record followed by `id:1,2,3…`).
- **Impact to Calder:** a single authenticated query exposes far more than intended, amplifying any auth weakness.
- **Business risk:** Medium.
- **Remediation:** return exactly the records matching the selector; add per-record-class authorisation and response limits.
- **Retest:** after the fix, `QUERY id:4100` returns exactly one record; `QUERY` without a selector is denied or paginated with authorisation.

### F-10 — Backup key co-located with the encrypted backup — Medium (business: High)
**CVSS** `3.1/AV:L/AC:L/PR:H/UI:N/S:U/C:H/I:N/A:N` = **4.4**
- **Component:** host — `/var/backups/calder/*.enc`, `/etc/calder/backup.key`.
- **Weakness:** the encrypted backup and its decryption key are both present and root-readable on the same host; encryption-at-rest gives no protection once the key sits beside the ciphertext in the same trust boundary.
- **Evidence:** E15 (`hr-access-export-20240930.tar.gz.enc` + `backup.key`, both `-rw------- root`).
- **Impact to Calder:** host root can decrypt a **second data class** — personnel / building-access records (people and physical-access data), a privacy/HR exposure beyond the stated objective. **Listed, not decrypted.**
- **Business risk:** High — technical CVSS Medium (needs root) understates the sensitivity of the protected data. **Stated divergence:** technical Medium / business High.
- **Remediation:** hold backup keys in a separate trust boundary (KMS/HSM, or a host the backup host cannot read); never co-locate key and ciphertext.
- **Retest:** confirm `/etc/calder/backup.key` is absent from the backup host (key served from KMS at restore time only); attempting local decrypt with on-host material fails.

### F-11 — Credential / username-convention disclosure — Low
**CVSS** `3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` = **3.7**
- **Component:** portal `/static/js/console.js`, `/docs/portal-access-request.pdf` (3000).
- **Weakness:** a developer comment names a decommissioned test account (`svc-qa / Spr1ng2023!`); PDF metadata discloses the `<first-initial>.<surname>` convention (`j.reed`).
- **Evidence:** E3.
- **Impact to Calder:** the account is disabled, but the convention aids credential targeting elsewhere.
- **Business risk:** Low.
- **Remediation:** strip developer comments from shipped bundles; scrub metadata from published documents; treat username conventions as sensitive.
- **Retest:** `curl -s http://TARGET:3000/static/js/console.js` contains no credential comment; `exiftool` on the PDF shows no `Calder User ID`/author.

---

## 6. The attack chain

The findings are a list; the chain is the argument.

```
Public internet (one address)
  │  app.js.map shipped (F-03)        ─►  hidden route /internal/_ingest + key-derivation logic
  │  signing key = public values (F-02) ─►  attacker forges a valid signature
  ▼
F-01  signed-pickle POST /internal/_ingest  ─►  code execution as svc-portal (container)   ──► FLAG_USER
  ▼
F-05  ops-writable root cron  (or unit + NOPASSWD sudo)  ─►  container root
  ▼
F-04  writable host bind mount + host-root cron  (or F-06 capability)  ─►  host root       ──► FLAG_ROOT
  ▼
F-07  recover static SLOT_KEY from recordctl  ─►  authenticate to calder-recordsd
  ▼
      QUERY id:4100  ─►  decrypted master record (attestation)                             ──► FLAG_OBJECTIVE
```

Each step made the next possible: the disclosure (F-03) plus the derivable key (F-02) make the RCE (F-01) reachable; the RCE lands in a container whose misconfigurations (F-05) give container root, whose runtime (F-04/F-06) gives host root, which is the only position from which the internal service (F-07) is reachable and its client-derivable key usable.

**Earliest single break.** Removing the shipped source map (F-03) breaks the chain earliest — it alone makes the hidden endpoint discoverable and the signing key recoverable in one step. **However**, because the key is reconstructable from public values even without the map, **F-02 (the signing-key design) must be fixed regardless** — it is the true root cause, F-03 is the accelerant. If Calder can afford only one action today, remove the source map; the one action that must still follow is to stop deriving a security key from non-secret material.

---

## 7. Impact and blast radius

Kept deliberately apart:

**What we demonstrated (evidenced, with proofs):**
- Unauthenticated code execution on the internet-facing portal (FLAG_USER).
- Full administrative control of the host `calder-ext-01` (FLAG_ROOT).
- Read access to the production records, proven by retrieving the master record's attestation (FLAG_OBJECTIVE).

**What our access made possible but we did not do (bounded by the access we actually held):**
- Read of the full production record set (F-09 shows the service streams it) — we read only the master record and retained nothing.
- Decryption of the personnel / building-access backup (F-10 — key and ciphertext both root-readable) — we listed the files only.
- Persistence on the host and tampering with the records or the application — host root allows it; we made no such change.

**What we infer (not demonstrated):**
- The internal naming convention (`<host>.<zone>.calder.local`) and the referenced `vpn.calderindustrial.com` suggest a wider internal estate that a real attacker would pivot toward; this is out of scope and unverified.

---

## 8. What the defender would have seen

- **F-01 (entry):** a `POST` to an **unlinked** route (`/internal/_ingest`) with an unusual content type and a binary body, from an external source that never legitimately calls it — highly anomalous; catchable with request logging and alerting on non-public routes.
- **F-05 (privesc):** a root cron running a script whose contents just changed, and/or a `sudo systemctl restart` of a unit whose file a non-root account just edited — visible with file-integrity monitoring on `/opt/portal/jobs` and `/etc/systemd/system`, plus sudo logging.
- **F-04 (escape):** host-root cron executing a newly-dropped script from a container-writable directory — catchable with FIM on `/opt/calder/hostjobs` and process-lineage auditing.
- **F-07 (data read):** an identity authenticating to `calder-recordsd` that **never did before**, then reading records — catchable with service-side auth logging and baselined anomaly detection.
- **The harder half — what would NOT have surfaced:** the `CAP_DAC_READ_SEARCH` escape (F-06) leaves essentially no process trace, and the offline backup decrypt (F-10) would generate no network or service event. Calder currently has **no control that would catch either** — the correct answer is to *prevent* them (drop the capability; move the backup key out of reach) rather than hope to detect them.

---

## 9. Remediation, prioritised

Ordered by risk removed against effort, not by discovery order.

**Immediate (P0 — do now; low effort, removes the way in):**
1. Remove `/static/js/app.js.map` from production (F-03). *Minutes.*
2. Disable or hard-gate `/internal/_ingest`; stop `pickle`-deserialising untrusted input (F-01). *Hours.*
3. Disable Flask/Werkzeug debug mode in production (F-08). *Minutes.*

**Next maintenance cycle (P1 — moderate effort, closes the escalation/escape paths):**
4. Replace the derived signing key with a server-only secret or mTLS (F-02). *Design change.*
5. Make root-run scripts/units root-owned and non-`ops`-writable; scope/remove the `NOPASSWD` sudo grant; trim the `ops` group (F-05). *Hours.*
6. Make the host bind mount read-only and stop host-root cron executing from container-writable paths (F-04). *Hours–days.*
7. Drop `CAP_DAC_READ_SEARCH` and audit the capability set (F-06). *Minutes–hours.*

**Structural (P2 — higher effort / design, honestly expensive):**
8. Re-key `calder-recordsd`: per-deployment secret not present in the client, independent at-rest key derivation, authenticated-internal-only listener (F-07). *Design + redeploy.*
9. Confine the records service response to the selector; add per-class authorisation (F-09). *Development.*
10. Move backup keys to a separate trust boundary / KMS (F-10). *Infrastructure.*
11. Strip shipped comments and document metadata as a build step (F-11). *CI change.*

---

## 10. Limitations and residual risk

- Black-box, single-address, time-bounded engagement; findings reflect the target's state during the window, not a guarantee of completeness.
- Out-of-scope assets (`vpn.calderindustrial.com`, other segment hosts) were **not** assessed and may carry independent risk — a clean result here says nothing about them.
- F-06 (capability escape) was confirmed *present* but not exercised end-to-end (the F-04 route reached host root first); F-10 (backup decrypt) was confirmed *reachable* but the data was not decrypted, to honour the no-exfiltration rule. Residual risk for both is as described, not understated by the fact that they were not fully exercised.
- A full data-handling review of `calder-recordsd` (beyond F-07/F-09) was out of time and is recommended.
- Overnight host power-save suspended the lab VMs once; this was an environment artefact, not a target behaviour, and did not affect any finding.

---

## 11. Appendices

### 11.1 Evidence index
| # | Evidence | Proves |
|---|----------|--------|
| E1 | `nmap/01_allports.*`, `nmap/02_services.*` | open services, versions |
| E2 | 443 TLS cert SANs | scope, internal naming, out-of-scope VPN |
| E3 | `evidence/console.js`, `evidence/pdf-metadata.txt` | F-11 |
| E4 | `evidence/quote-traceback.txt` | F-08; `APP_NAME` for F-02 |
| E5 | `loot/app.js.map`, `evidence/app.js.map.sources.txt` | F-03, F-02, F-09 |
| E6 | `/internal/_ingest` → `400` + "missing signature" | F-01 (endpoint + input shape) |
| E7 | signed-pickle `id` → `uid=1001(svc-portal) … groups=1100(ops)`; `202` accepted | F-01, F-02 |
| E8 | `loot/FLAG_USER.txt` | FLAG_USER |
| E9 | `sudo -n -l`; `/opt/portal/jobs` perms; `/etc/cron.d/portal-rotate`; unit perms | F-05 |
| E10 | `/proc/1/cgroup`, `/.dockerenv`, overlay mount | boundary = container |
| E11 | `mount | grep hostjobs`; `capsh --print` | F-04, F-06 |
| E12 | `ssh root@calder-ext-01`; `root.txt` | FLAG_ROOT |
| E13 | `ss -ltnp` (`172.31.0.1:7443`); `file ./recordctl`; `--help` | F-07 |
| E14 | `recordctl` output: master `id:4100` + attestation, then streamed records | FLAG_OBJECTIVE, F-09 |
| E15 | `ls -la /var/backups/calder/`, `/etc/calder/backup.key` | F-10 |

### 11.2 Tooling and purpose
`nmap` (discovery, service/version), `arp-scan` (host discovery), `curl` (HTTP probing/exploitation), `openssl` (cert triage), `jq` (source-map parsing), `exiftool`/`pdftotext` (document metadata), `ss` (listeners), `capsh` (capabilities), `strings`/`file` (binary triage of `recordctl`), Python 3 (exploits). **No automated exploitation framework used; the single-use Metasploit allowance was not consumed.**

### 11.3 Code written for this engagement
- **`exploit_ingest.py`** — derives the signing key (`sha256("calder-portal:2.4.1")`), builds a `pickle` whose `__reduce__` runs an arbitrary command, signs and POSTs to `/internal/_ingest`. Used for the foothold and the benign RCE proof.
- **`pwn_root.py`** — orchestrates the chain over the RCE primitive with no persistent reverse shell (resilient to the overnight VM suspensions): drops the `ops`-writable cron SUID-`bash` dropper (container root), drops the host-cron script that copies the host root SSH key into the shared mount (host root), retrieves `FLAG_ROOT` and the key; command output read back via the portal's served `/static/` directory.
- On-target helper scripts (`rotate.sh` dropper, `99-kgrab.sh`) — all removed at cleanup (§11.4).

*(Full source of both scripts is included in the repository alongside this report.)*

### 11.4 Change and cleanup record
| Change | Location | State on exit |
|---|---|---|
| Overwrote `rotate.sh` (privesc) | container `/opt/portal/jobs/rotate.sh` | **Restored** to original (1070 B) from backup |
| `/tmp/rootbash` (SUID bash), `/tmp/rotate.sh.bak`, `/tmp/esc.sh` | container `/tmp` | **Removed** |
| Proof/exfil files | container `/srv/portal/app/static/{pentest_rce.txt,u.txt,k,o*}` | **Removed** |
| `99-kgrab.sh`, `k`, `rootflag.txt`, `root_ls.txt`, `err` | host `/opt/calder/hostjobs/` (host-persistent) | **Removed** |
| `/etc/hosts` vhost entry | attacker Kali only (`192.168.56.104 portal.calder.local …`) | Attacker-side only; remove post-engagement |

**Nothing was left behind on the target.** The builder's own `90-escape.sh` / `escape_a_proof` were not attacker artefacts and were left untouched. The box was returned to its initial state.

---

*Report ends.*
