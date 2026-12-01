# Denholm Group Internal Engagement

**Status:** Incomplete — assessment not started  
**Prepared:** 2026-12-02  
**Assessment window:** Not established in this session

## Executive summary

No penetration testing was performed. The engagement brief defines the objective and rules of engagement, but the lab connection details and starting access required to conduct the assessment are not available in this workspace. No Denholm systems were contacted, no findings were validated, and no proof values were obtained. This document is an interim status record, not the final assessment report.

## Scope and authorization

The stated intended scope is the internal Denholm Group environment within the address range issued for the engagement. The engagement is authorized under an assumed-breach model. The brief prohibits denial of service, disruption of business services, destruction or encryption of data, and exfiltration of client records. It also restricts automated exploitation frameworks to one point in the engagement.

The issued address range was not present in the session. Therefore, no target was selected or tested. This report does not treat any system as in scope based on assumption alone.

## Work performed

The project directory and local session were inspected for engagement connection details. The local Windows VirtualBox registry lists VMs `DEN-WS-11` and `DEN-DC-01` (these names differ from `den-ws-10` and `den-dc-10`, which were later provided in chat). Their VM configuration files attach a second adapter to the VirtualBox internal network `denholm-net`. They also configure NAT port forwards for RDP and WinRM: host ports 23389 and 25985 to the workstation, and 13389 and 15985 to the domain controller. This establishes a likely lab topology, but it does not establish the issued address range or starting credentials.

The local session is a WSL Kali environment; its route table contained no configured route, and `denholm.local` did not resolve. Attempts to connect to the local forwarded WinRM port and the Windows host address on that port failed immediately. The WSL session therefore cannot reach the VMs through their configured forwards.

No network scanning, authentication attempts, exploitation, privilege escalation, directory enumeration, or access to client records was performed. The only connection attempt was to the configured local WinRM forward, which failed before reaching a VM service. No changes were made to Denholm systems.

## Proof status

| Proof | Status |
|---|---|
| `FLAG_USER` | Not obtained; no foothold host or starting account was available. |
| `FLAG_ROOT` | Not obtained; no domain environment was reachable. |
| `FLAG_OBJECTIVE` | Not obtained; client records were not accessed. |

## Findings

No security findings can be reported because the assessment was not conducted. No severity ratings, CVSS vectors, business impact, or remediation conclusions are asserted.

## Limitations and outstanding prerequisites

The following engagement-specific access details are required before testing can begin:

1. The issued in-scope address range and the lab connection or attachment instructions.
2. Access to the provided foothold host and the low-privilege starting account, or instructions for opening that session.
3. The intranet URL or interface used to submit proof values.

The assessment start time and submission deadline should also be recorded from the intranet once available. Until the lab is reachable and its scope is verifiable, no target activity can safely proceed.

## Evidence and change record

- Local VirtualBox configuration confirmed the VM names, internal network label, and NAT port-forward settings described above. These are host configuration observations, not proof of access to either guest.
- No target evidence was collected because no target was reached.
- No changes were made to in-scope systems; no cleanup was required.
- The project README records the current assessment status.

## Completion note

This interim document does not satisfy the required final engagement report. Once access is provided, the assessment must be performed and supported by contemporaneous evidence, then this document must be replaced with the completed report covering methodology, dated engagement log, evidence-backed findings, attack chain, impact, defender visibility, prioritized remediation, limitations, tooling, and cleanup.
