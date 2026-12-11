# SC-200 Security Operations Lab: A Least-Privilege Walkthrough

A hands-on, 15-lab walkthrough aligned to the **Microsoft SC-200 (Security Operations Analyst)** skills outline, built on a Microsoft 365 E5 tenant, Microsoft Sentinel, and Microsoft Defender XDR. Every lab was designed around one rule: **do each task as the lowest-privileged identity that can do it**.

This repository is both a guide and a record. Each lab lists what was built, the commands and queries used, the problems hit, and the evidence that it worked.

> **Status honesty:** the progress table below only shows a lab as complete when evidence exists in `evidence/`. Anything partial or skipped is labeled as such, and the gaps are listed in [Known gaps](#known-gaps-and-limitations).

---

## Contents

1. [What this repo demonstrates](#what-this-repo-demonstrates)
2. [Lab flow](#lab-flow)
3. [Environment and licensing](#environment-and-licensing)
4. [Least-privilege persona model](#least-privilege-persona-model)
5. [Cost guardrails](#cost-guardrails)
6. [Evidence and redaction rules](#evidence-and-redaction-rules)
7. [Progress and proof](#progress-and-proof)
8. [The labs](#the-labs)
9. [Troubleshooting log](#troubleshooting-log)
10. [Reference sheets](#reference-sheets)
11. [Exam alignment](#exam-alignment)
12. [Known gaps and limitations](#known-gaps-and-limitations)
13. [Cleanup](#cleanup)

---

## What this repo demonstrates

- Standing up a SOC lab: identity and RBAC, Sentinel workspace, Defender portal onboarding, endpoint onboarding.
- Detection engineering: custom detections in Defender XDR and scheduled, NRT, TI, and anomaly rules in Sentinel.
- Automation: notifications, playbooks using managed identities, automation rules and their ordering.
- Incident response across workloads, with a T1/T2 split and a full audit trail.
- Investigation in Microsoft 365: Purview Audit, eDiscovery, Microsoft Graph activity logs.
- Threat hunting in Defender XDR and on the Sentinel platform (summary rules, data lake, notebooks, MCP).
- Honest troubleshooting: real errors, root causes, and fixes (see the [log](#troubleshooting-log)).

## Lab flow

```mermaid
flowchart LR
  P1["Phase 1: Foundation (Labs 1-4)"] --> P2["Phase 2: Detection and automation (Labs 5-7)"]
  P2 --> P3["Phase 3: Incident response (Labs 8-11)"]
  P3 --> P4["Phase 4: Threat hunting (Labs 12-13)"]
  P4 --> P5["Phase 5: Integration (Labs 14-15)"]
```

Each lab depends on the previous one. Labs 6 and 7 reuse the KQL from Lab 5, Lab 8 uses the rules and automation from Labs 6 and 7, and the capstone (Lab 14) uses everything.

## Environment and licensing

| Component | Detail |
|---|---|
| Tenant | Microsoft 365 E5 (trial) |
| Azure | Subscription with one resource group, `rg-soc-lab`, holding all lab resources |
| SIEM | Microsoft Sentinel on Log Analytics workspace `law-soc-lab`, onboarded to the Defender portal |
| Endpoint | Windows 10 22H2 VM in VMware, onboarded to Defender for Endpoint by local script |
| Other VMs | Kali Linux (attacker or simulation machine, isolated network); Ubuntu Server (planned for Syslog/CEF, see Lab 4) |
| Host | 16 GB RAM, so VMs are run selectively |

### The licensing lesson (read this first)

The lab began on **Office 365 E5**, which does **not** include Defender for Endpoint, Defender for Identity, full Defender for Cloud Apps, or Entra ID P2 (PIM and Identity Protection). The Endpoints menu simply never appeared, and no amount of permissions work fixed it. Moving to **Microsoft 365 E5** resolved it.

| Area | In M365 E5 | Needs more |
|---|---|---|
| Defender XDR (Endpoint P2, Office 365 P2, Identity, Cloud Apps) | Yes | Devices to onboard; a domain controller for Defender for Identity |
| Entra ID P2 (PIM, Identity Protection) | Yes | Licensed test users |
| Purview Audit (Premium), eDiscovery (Premium) | Yes | Auditing enabled; data to find |
| Microsoft Sentinel | Not a license; Azure billing per GB | Azure subscription, workspace, Contributor on a resource group |
| Defender for Cloud workload plans | No | Azure subscription; billed per resource |
| Security Copilot | Check current inclusion | SCU capacity; verify current allocation |

To check what a tenant really has, open the **Microsoft 365 admin center > Billing > Your products** (or the **Entra admin center > Entra ID > Licenses > All products**) and read the product name exactly: **Microsoft 365 E5** versus **Office 365 E5**. Then open a licensed user's **Licenses** tab and confirm the service plans you need (for example Microsoft Defender for Endpoint Plan 2) are present and switched on, and that the subscription status is **Active**, not expired or in a grace state.

## Least-privilege persona model

All daily work uses cloud-only test identities, one browser profile each. Global Administrator is used only for one-time setup, and every use is recorded in the elevation log.

| Persona | Purpose | Roles |
|---|---|---|
| `lab-admin` | One-time setup, break-glass | Global Administrator |
| `soc-t1` | Triage | Security Reader; Defender unified RBAC read-only; Sentinel Reader |
| `soc-t2` | Investigate and respond | Security Operator (PIM eligible); Sentinel Responder; Playbook Operator; Defender response and live response permissions |
| `soc-eng` | Detections and automation | Security Administrator (PIM eligible); Sentinel Contributor; Logic App Contributor on the playbook resource group |
| `soc-hunter` | Hunting | Security Reader; Sentinel Reader; read access to advanced hunting |
| `compliance-investigator` | Purview | Audit Reader; scoped eDiscovery Manager |
| `victim-user` | Simulation target | Standard user, MFA registered |

Principles applied throughout:

- Start read-only and add permissions; record each addition and why.
- Prefer PIM eligible assignments (with justification and short activation) over permanent roles.
- Scope Azure roles to `rg-soc-lab`, never the subscription.
- Use managed identities or scoped service principals for automation, never personal connections.
- Four permission planes exist and do not substitute for each other: **Entra roles**, **Azure RBAC** (Sentinel, Logic Apps), **Defender XDR unified RBAC**, and **Purview role groups**.

Persona creation (portal only):

1. Sign in to the **Entra admin center** as `lab-admin`. Go to **Entra ID > Users > All users > New user > Create new user**.
2. On **Basics**, set the user principal name (for example `soc-t1`), a display name, and a password. Leave **Account enabled** ticked.
3. On **Properties**, set **Usage location**. A license cannot be assigned without it.
4. Skip the **Assignments** tab. Roles are assigned later so each can be active or eligible.
5. Repeat for each persona, or use **Users > Bulk operations > Bulk create** with the downloadable CSV template. A CSV holds initial passwords, so keep it local, delete it afterwards, and never commit it.
6. Assign licenses once instead of per user: **Entra ID > Groups > New group** (a security group such as `lab-soc-personas`), open it, go to **Licenses**, assign Microsoft 365 E5, then add the personas as members. Group-based licensing needs Entra ID P1 or higher. Confirm on one user's **Licenses** tab after a few minutes.
7. Sign in to each account in its own browser profile and complete the forced password change and MFA registration.

## Cost guardrails

- One resource group (`rg-soc-lab`) so everything is deletable in one action.
- An Azure budget with email alerts at low thresholds, created **before** any billable resource.
- A free trial can convert to pay-as-you-go automatically, so the subscription is treated as billable from day one.
- VMs are deallocated when idle. Logic Apps, Defender for Cloud plans, data lake and notebook sessions are turned off when not in use.
- The Graph activity log diagnostic setting is high volume, so it is switched off after the exercise.

## Evidence and redaction rules

Proof lives in `evidence/lab-NN/` as screenshots, exported queries, and short notes. Suggested layout:

```
.
├── README.md
├── evidence/
│   ├── lab-01/
│   ├── lab-02/
│   └── ...
├── queries/            (optional: saved .kql files)
└── journal/            (optional: per-lab journal pages)
```

**Never commit any of the following. Redact screenshots before upload:**

- Tenant name or domain, tenant ID, subscription ID, resource IDs
- Real email addresses and UPNs (use `user@contoso.example` style placeholders in text)
- Public IP addresses, device names that identify your host, serial numbers
- Passwords, secrets, tokens, onboarding packages (the Defender onboarding `.cmd` contains tenant-specific material), service principal output
- Request IDs and correlation IDs from error pages

Use a blur or solid box, not a light highlight. Check the image metadata too. If a secret ever reaches a commit, rotating it matters more than rewriting history.

## Progress and proof

Legend: ✅ completed with evidence · 🟡 partial · ⬜ not yet evidenced. Update the status and the evidence link when you add screenshots.

| Lab | Topic | Status | Evidence |
|---|---|---|---|
| 1 | Identity and RBAC | ✅ | `evidence/lab-01/` |
| 2 | Sentinel workspace, Defender portal, data tiers | ✅ | `evidence/lab-02/` |
| 3 | Endpoint onboarding and Defender for Endpoint configuration | ✅ | `evidence/lab-03/` |
| 4 | Data ingestion | ✅ |  Native connectors done; Arc/AMA/DCR work pending | `evidence/lab-04/` |
| 5 | KQL fundamentals and table selection | ✅ | `evidence/lab-05/` |
| 6 | Detections | ✅ | `evidence/lab-06/` |
| 7 | Automation | ✅ | `evidence/lab-07/` |
| 8 | Multi-workload incident triage and response | ✅ | `evidence/lab-08/` |
| 9 | Endpoint investigation and response | ✅ | `evidence/lab-09/` |
| 10 | Microsoft 365 investigation | ✅ | `evidence/lab-10/` |
| 11 | Sentinel incident handling | ✅ | `evidence/lab-11/` |
| 12 | Hunting in Defender XDR | ✅ | `evidence/lab-12/` |
| 13 | Hunting on the Sentinel platform | ✅ | `evidence/lab-13/` |
| 14 | Capstone scenario | 🟡 | `evidence/lab-14/` |
| 15 | Gap audit and readiness | ⬜ | `evidence/lab-15/` |

---

## The labs

Each lab has the same shape: **goal**, **what was built**, **key steps**, **queries and commands**, **gotchas**, **evidence checklist**, and **reflection**. Write the reflection in your own words. It is the part that shows understanding.

### Phase 1: Foundation

#### Lab 1: Identity and RBAC

**Goal:** build the persona model and understand the four separate permission planes.

**Built:** seven identities, PIM eligible assignments for `soc-t2` and `soc-eng`, Defender unified RBAC custom roles (`SOC-T1-ReadOnly`, `SOC-T2-Response`, `SOC-Eng`), and Azure RBAC scoped to `rg-soc-lab`.

**Key steps:**
1. Create and license the personas (portal steps above), register MFA in separate browser profiles.
2. Configure PIM (Entra admin center, Identity governance) with justification, MFA on activation, and short activation windows.
3. Activate unified RBAC for the Endpoints and Security operations workloads, then create the custom roles.
4. Create `rg-soc-lab` and assign Azure roles at that scope only.

**Gotchas:**
- A role in one plane grants nothing in another. A one-page task-to-plane table is the most reusable artifact from this lab.
- Sentinel roles: Reader, Responder, Contributor, Playbook Operator (run), Automation Contributor (lets automation rules run playbooks), Logic App Contributor (edit playbooks).
- Once unified RBAC is active, the older **Settings > Endpoints > Permissions > Roles** page is no longer where permissions are managed.

**Evidence checklist:**
- [ ] Persona list (redacted)
- [ ] PIM eligible assignment and an activation with justification
- [ ] `soc-t1` denied an action it should not have
- [ ] Permission map table

**Reflection:** which role lets an analyst run playbooks on incidents but not create analytics rules, and why does an automation rule need a second permission?

#### Lab 2: Sentinel workspace, Defender portal onboarding, data tiers

**Goal:** stand up Sentinel and work in the unified Defender experience.

**Built:** `law-soc-lab` with Sentinel enabled, onboarded to the Defender portal, Azure roles from Lab 1 applied, a cloned workbook, SOC optimization reviewed.

**Key steps:**
1. Create the workspace in `rg-soc-lab`, enable Sentinel, note any free-trial ingestion end date.
2. Assign Sentinel roles at the resource group, verify with Check access.
3. Connect the workspace in the Defender portal (one-time, as admin), then confirm the analyst personas see only what their roles allow.
4. Inspect table plans and retention, review SOC optimization, clone a workbook.

**Gotchas:**
- Tiers differ in capability, not just price: Analytics tier supports alerting and fast queries, the data lake tier is low-cost long-term storage, and XDR tier data has its own default retention.
- Interactive retention and total retention are different settings.
- Verify the current Azure portal retirement date for Sentinel and which features differ between portals.

**Evidence checklist:**
- [ ] Workspace overview and onboarding confirmation
- [ ] Table plan and retention screen
- [ ] Workbook clone

**Reflection:** where does each table's data live, how long is it queryable, and which tier can drive analytics rules?

#### Lab 3: Endpoint onboarding and Defender for Endpoint configuration

**Goal:** get a device reporting and configure its protection and automation.

**Built:** a Windows 10 VM onboarded by local script, device groups with different automation levels, ASR rules in audit mode, advanced features reviewed.

**Key steps:**
1. Snapshot the VM, then Settings > Endpoints > Device management > Onboarding (Windows 10 and 11, Local Script), run the `.cmd` as administrator, confirm in **Services** (`services.msc`) that *Windows Defender Advanced Threat Protection Service* is **Running**.
2. Run the detection test command shown on the onboarding page and confirm the alert.
3. Create device groups (`Lab-Workstations`, `Lab-Servers`), set different automation levels, tag the VM, test ordering.
4. Apply ASR rules in audit mode (below), then review Advanced features and automated attack disruption settings.
5. In unified RBAC, scope `SOC-T2-Response` to these device groups.

**ASR in audit mode on a standalone VM (no scripting):**

On Windows 10 Pro or Enterprise, use the Local Group Policy Editor:

1. In the VM, press Win+R and run `gpedit.msc`.
2. Go to **Computer Configuration > Administrative Templates > Windows Components > Microsoft Defender Antivirus > Microsoft Defender Exploit Guard > Attack Surface Reduction**.
3. Open **Configure Attack surface reduction rules**, select **Enabled**, then click **Show...** beside the options.
4. Add one row per rule: the rule's GUID as **Value name**, and **2** as **Value** (0 = disabled, 1 = block, 2 = audit).

| Rule | GUID |
|---|---|
| Block credential stealing from the Windows local security authority subsystem (lsass.exe) | `9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2` |
| Block executable content from email client and webmail | `be9ba2d9-53ea-4cdc-84e5-9b1eeee46550` |
| Block all Office applications from creating child processes | `d4f940ab-401b-4efc-aadc-ad5f3c50688a` |

Confirm the GUIDs against Microsoft's ASR rules reference before relying on them.

5. Click OK, then restart the VM or let policy refresh.

Verify without a shell: open **Event Viewer > Applications and Services Logs > Microsoft > Windows > Windows Defender > Operational** and look for event **1122** (audited) or **1121** (blocked). In the Defender portal, run `DeviceEvents | where ActionType startswith "Asr"` in advanced hunting.

**Gotchas:**
- A standalone VM onboarded by local script usually cannot receive ASR policy from the portal (policy delivery needs Intune or security settings management), so the local Group Policy editor is used here and the portal route is studied separately.
- Device group matching is in order; unmatched devices fall to the default group.
- Always audit before block.

**Evidence checklist:**
- [ ] Device in Assets > Devices
- [ ] Detection test alert
- [ ] Device groups with automation levels
- [ ] Group Policy ASR setting and an audit event (ID 1122)

**Reflection:** what does each automation level do to remediation, and where does an approval request appear?

#### Lab 4: Data ingestion (partial)

**Goal:** bring varied sources into Sentinel and know which connector fits which source.

**Completed:** native connectors for Microsoft Defender XDR, Entra ID (sign-in and audit logs), Office 365, and Azure Activity (policy-based). All five verification queries returned rows.

```kusto
SigninLogs | take 10
AuditLogs | take 10
OfficeActivity | take 10
AzureActivity | take 10
DeviceProcessEvents | take 10
```

**Pending:** AMA with data collection rules, Syslog and CEF, Windows Security Events, threat indicators, custom tables with DCR transformations.

**Why pending:** Azure Monitor Agent runs only on Azure VMs or Azure Arc-enabled servers, so a VMware VM must be Arc-enabled first. Interactive onboarding failed with Entra error 530035 (see the [troubleshooting log](#troubleshooting-log)). The planned fix is a scoped service principal, created in the portal:

1. **Entra admin center > Entra ID > App registrations > New registration.** Name it `sp-arc-onboard`, single tenant, no redirect URI.
2. Open it, go to **Certificates & secrets > New client secret**, set a short expiry, and copy the secret value immediately. It is shown once and must never be committed.
3. In the Azure portal, open `rg-soc-lab` > **Access control (IAM) > Add role assignment**, choose **Azure Connected Machine Onboarding**, and assign it to `sp-arc-onboard`. Scope it to the resource group only.
4. Generate the onboarding command from **Azure Arc > Machines > Add/Create > Add a machine**, choosing the service principal option. The Arc agent installs on the Linux VM, which has no graphical installer, so this one step is a pasted command in the VM's terminal. If you want no shell at all, create the VM in Azure from the portal instead (billable, so deallocate it when idle), which skips Arc entirely.
5. Delete the app registration and its secret after onboarding.

**Key concepts:** the **DCR** (what to collect, where to send), the **DCR association** (which machine), and the **agent** (what collects) are three different things. CEF lands in `CommonSecurityLog`, generic Syslog in `Syslog`. Transformations run at ingestion and cannot recover dropped data. Defender XDR tables are queryable in advanced hunting without ingestion, and are ingested to extend retention, join with other sources, or alert from Sentinel.

**Evidence checklist:**
- [ ] Connector status screens
- [ ] The five queries returning rows
- [ ] (When done) Heartbeat, Syslog and CommonSecurityLog rows; DCR and association; custom table

**Reflection:** given a firewall that emits CEF, describe the chain from device to table, and what changes if it cannot reach a Linux forwarder.

### Phase 2: Detection and automation

#### Lab 5: KQL fundamentals and table selection

**Goal:** become fast and accurate in KQL before building detections.

**Built:** a table cheat sheet, and six queries. After review, the corrected versions are:

```kusto
// 1. Top five users by sign-ins (use top, not take, after summarize)
SigninLogs
| where TimeGenerated > ago(7d)
| summarize SignIns = count() by UserPrincipalName
| top 5 by SignIns desc

// 2. Sign-ins from a country the user has not used before (baseline + anti-join)
let baseline = SigninLogs
    | where TimeGenerated between (ago(7d) .. ago(1d))
    | distinct UserPrincipalName, Location;
SigninLogs
| where TimeGenerated > ago(1d) and ResultType == "0"
| join kind=leftanti baseline on UserPrincipalName, Location
| project TimeGenerated, UserPrincipalName, Location, IPAddress, AppDisplayName

// 3. Encoded PowerShell with the account
DeviceProcessEvents
| where Timestamp > ago(7d)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine contains "-enc"
| summarize Runs = count(), FirstSeen = min(Timestamp), LastSeen = max(Timestamp),
            SampleCommands = make_set(ProcessCommandLine, 3)
    by DeviceName, AccountName

// 4. Cross-table timeline: filter each side, project common columns, then union
let targetUser = "user@contoso.example";
union
  (SigninLogs
   | where TimeGenerated > ago(7d) and UserPrincipalName == targetUser
   | project TimeGenerated, Source = "SignIn",
             Detail = strcat(AppDisplayName, " from ", IPAddress, " result=", ResultType)),
  (AuditLogs
   | where TimeGenerated > ago(7d)
   | where tostring(InitiatedBy) has targetUser or tostring(TargetResources) has targetUser
   | project TimeGenerated, Source = "Audit", Detail = strcat(OperationName, " result=", Result))
| order by TimeGenerated asc

// 5. Signed in but no Office activity
let office = OfficeActivity
    | where TimeGenerated > ago(7d)
    | distinct UserId = tolower(UserId);
SigninLogs
| where TimeGenerated > ago(7d)
| distinct UserPrincipalName = tolower(UserPrincipalName)
| join kind=leftanti office on $left.UserPrincipalName == $right.UserId

// 6. Failed sign-ins per hour, gaps filled
SigninLogs
| where TimeGenerated > ago(7d) and ResultType != "0"
| make-series Failures = count() default=0 on TimeGenerated from ago(7d) to now() step 1h
| render timechart
```

**Gotchas:**
- Always filter by time first. `take` does not sort. Project to matching columns before `union` or `join`.
- `ResultType` in `SigninLogs` is a string, so compare to `"0"`.
- Defender tables use `Timestamp`; Sentinel workspace tables use `TimeGenerated`.
- `leftanti` answers "in A but not in B". With little history it may return nothing, which is expected.

**Evidence checklist:**
- [ ] Each query with results (blur identities)
- [ ] The completed table cheat sheet (see [Reference sheets](#reference-sheets))

**Reflection:** pick one of your original answers that was wrong and explain what it actually did versus what you intended.

#### Lab 6: Detections

**Goal:** build, tune, and test detections on both platforms.

**Built:** a custom detection in Defender XDR, a scheduled analytics rule, an NRT rule, a threat-intelligence matching rule, anomaly review, and a MITRE coverage review.

**Key steps:**
1. Convert the encoded-PowerShell hunt into a **custom detection**. It must return individual events with `Timestamp`, `ReportId`, and an identifier such as `DeviceId` (no `summarize`).

```kusto
DeviceProcessEvents
| where Timestamp > ago(1h)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine matches regex @"(?i)\s-(e|ec|enc|encodedcommand)\s"
| project Timestamp, ReportId, DeviceId, DeviceName, AccountName, AccountSid, ProcessCommandLine, InitiatingProcessFileName
```

2. Create a **scheduled rule** for repeated failed sign-ins, with entity mapping (Account, IP), custom details, alert naming, and incident grouping.

```kusto
SigninLogs
| where ResultType !in ("0", "50125", "50140")
| summarize Failures = count(), IPs = make_set(IPAddress, 5), Apps = make_set(AppDisplayName, 5)
    by UserPrincipalName, bin(TimeGenerated, 1h)
| where Failures >= 5
```

3. Create an **NRT rule** on role-assignment audit events and compare its latency to the scheduled rule.
4. Enable the TI-matching template against a manually added indicator, review anomaly rules, and review the MITRE ATT&CK coverage page.

**Gotchas:**
- Scheduled rules: frequency, lookback, and ingestion delay interact. A lookback equal to the frequency can miss late-arriving events.
- NRT rules have query limitations and a per-workspace rule limit. Check the current documentation for the numbers.
- Tuning edits logic; suppression hides future alerts. Know which the scenario wants.
- Anomaly rules write to an `Anomalies` table and do not create incidents by themselves.

**Evidence checklist:**
- [ ] Each rule's settings page
- [ ] A fired alert or incident per rule
- [ ] MITRE coverage page with a gap noted

**Reflection:** give three distinct reasons a scheduled rule might not fire.

#### Lab 7: Automation

**Goal:** automate triage and response with minimum permissions.

**Built:** Defender XDR incident email notifications, a playbook using a managed identity, automation rules (assign, tag, run playbook, close-as-benign) with ordering and expiry.

**Permissions used:**

| Identity | Role | Scope |
|---|---|---|
| `soc-eng` | Logic App Contributor, Sentinel Contributor | `rg-soc-lab` |
| `soc-t2` | Microsoft Sentinel Playbook Operator | `rg-soc-lab` |
| Sentinel service | Microsoft Sentinel Automation Contributor | `rg-soc-lab` |
| Playbook managed identity | Sentinel Responder (lowest role that worked) | `rg-soc-lab` |

**Key steps:**
1. Configure incident email notifications (Settings > Microsoft Defender XDR).
2. Build `pb-incident-triage` on a Consumption Logic App with the incident trigger, enable the system-assigned identity, grant the role, and switch the Sentinel connection to managed identity.
3. Create automation rules on incident creation: assign owner, add tag, run the playbook. Grant Sentinel permission on the playbook's resource group when prompted.
4. Create a second rule that closes known-benign incidents, set an expiration, and test its order relative to the first.

**Gotchas:**
- Trigger types: incident, alert, entity. Automation rules run only incident and alert playbooks. Entity playbooks are manual.
- Rules run in order and can stop processing.
- A personal connection breaks when that user changes or leaves; managed identity does not.
- Automation rules cannot run a playbook until Sentinel has permission on its resource group.

**Evidence checklist:**
- [ ] Notification email received
- [ ] Playbook run history
- [ ] Incident auto-tagged, assigned, and commented

**Reflection:** design an automation that isolates a device only for high-severity incidents on servers, and list every permission it needs.

### Phase 3: Incident response

#### Lab 8: Multi-workload incident triage and response

**Goal:** generate incidents from several workloads and handle them as T1 then T2.

**Built:** safe simulations (Attack simulation training, the endpoint detection test, EICAR, Entra risk simulation where achievable, a Cloud Apps activity policy), a triage pass, and remediation per workload.

**Key steps:**
1. Generate activity per workload, keeping each source small.
2. As `soc-t1`, filter and sort the queue, assign owners, set classification, comment, and confirm response actions are denied.
3. As `soc-t2`, read the attack story, evidence and automated investigation, then remediate with the narrowest fitting action (email soft delete, device isolation, revoke sessions or confirm compromised, suspend or revoke consent).
4. Close each incident with a classification and an evidence-based comment.

**Gotchas:**
- Defender for Identity needs a sensor on a domain controller, so it was study-only.
- Alert, incident, and automated investigation are three different objects.
- A risk **detection**, a risky **sign-in**, and a risky **user** each have their own remediation.
- Email remediation and identity actions often need rights separate from endpoint response.

**Evidence checklist:**
- [ ] Triage queue with filters
- [ ] An attack story page
- [ ] Remediation actions and closed incidents with classification
- [ ] `soc-t1` denied a response action

**Reflection:** list, in order, your five steps for a user-reported phish and the portal page for each.

#### Lab 9: Endpoint investigation and response

**Goal:** investigate a device deeply and act on it safely.

**Built:** timeline analysis, live response sessions, an investigation package, isolation (selective and full) and release, a quarantined and restored test file, entity page review, and an indicator set to alert.

**Key steps:**
1. Add live response rights to the T2 role (basic versus advanced), confirm Live Response is on in Advanced features.
2. Run `processes`, `connections`, `dir`, `persistence`, `scheduledtasks`, `services`, `registry`, and `getfile` against a benign test file.
3. Collect an investigation package, isolate and release, restrict and unrestrict app execution, quarantine and restore a file.
4. Add a file hash indicator with the action set to **Alert**.

**Gotchas:**
- "Can start a session" and "can run scripts and retrieve files" are separate permissions.
- Leave unsigned-script execution off unless needed. It is a risk toggle.
- The investigation package is a snapshot; live response is interactive.
- Every action appears in the Action center under the acting identity.

**Evidence checklist:**
- [ ] Device timeline with the process tree
- [ ] Live response session (redacted)
- [ ] Action center history

**Reflection:** how would you recover a suspicious file from a device without using the portal search bar?

#### Lab 10: Microsoft 365 investigation

**Goal:** investigate user and data activity outside the endpoint.

**Built:** Purview Audit searches, an eDiscovery content search with scoped permissions, Microsoft Graph activity logs sent to the workspace, and a multi-source timeline.

**Key steps:**
1. Generate mailbox and OneDrive activity as `victim-user` (including an inbox rule).
2. As `compliance-investigator`, search Audit by user, activity, and record type, open the raw JSON, and export.
3. Create a scoped eDiscovery search and review statistics and preview.
4. Send `MicrosoftGraphActivityLogs` to the workspace (cost: high volume, so disable afterwards) and join to sign-ins:

```kusto
MicrosoftGraphActivityLogs
| where TimeGenerated > ago(1h)
| join kind=inner (
    SigninLogs
    | where TimeGenerated > ago(1d)
    | project UniqueTokenIdentifier, UserPrincipalName, AppDisplayName, SignInIP = IPAddress
  ) on $left.SignInActivityId == $right.UniqueTokenIdentifier
| project TimeGenerated, UserPrincipalName, AppDisplayName, RequestMethod, RequestUri, ResponseStatusCode
```

Verify column names with `| getschema`.

**Gotchas:**
- Audit is not real time (allow minutes to hours). Audit and eDiscovery use different permissions.
- Standard and Premium audit differ in retention and events; check current values.
- Graph activity logs show what a token or app did, not who signed in, and are not on by default.

**Evidence checklist:**
- [ ] Audit result and detail pane (redacted)
- [ ] eDiscovery search statistics
- [ ] Graph activity query result
- [ ] Timeline paragraph

**Reflection:** which source answers each of four questions: who deleted a file, which emails mention a project, what an app did with a stolen token, from which country a user signed in?

#### Lab 11: Sentinel incident handling and enrichment

**Goal:** investigate an incident that originated in Sentinel and use its supporting tools.

**Built:** investigation graph and timeline work, bookmarks, a watchlist used by a rule, an entity playbook, a SOC metrics workbook.

**Key steps:**
1. Open a Sentinel-origin incident, use the graph, timeline, entity page, and tasks.
2. Create a bookmark with entity mappings and attach it to the incident.
3. Create a watchlist (`known-service-accounts`) and exclude it in the rule without editing the logic:

```kusto
let known = _GetWatchlist('known-service-accounts') | project UserPrincipalName;
SigninLogs
| where ResultType != "0"
| where UserPrincipalName !in (known)
| summarize Failures = count() by UserPrincipalName, bin(TimeGenerated, 1h)
| where Failures >= 5
```

4. Build an entity-trigger playbook and run it manually as `soc-t2`.
5. Clone a workbook and compute time-to-close. `SecurityIncident` writes a new row on every update, so take the latest per incident:

```kusto
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| extend TimeToClose = ClosedTime - CreatedTime
| summarize Incidents = count(), AvgTimeToClose = avg(TimeToClose) by Severity
```

**Gotchas:**

| Mechanism | Purpose | Lifetime |
|---|---|---|
| Watchlist | Reference data you maintain | Persistent |
| Bookmark | Investigation evidence | Tied to a hunt or incident |
| Threat indicator | Known-bad IOC for matching | Expires |

Check current documentation for any Azure-versus-Defender portal gaps affecting these features.

**Evidence checklist:**
- [ ] Incident with bookmark, tasks, and classification
- [ ] Watchlist and the rule using it
- [ ] Entity playbook run history

**Reflection:** how do you add a new set of known service accounts without editing the analytics rule?

### Phase 4: Threat hunting

#### Lab 12: Hunting in Defender XDR

**Goal:** hunt proactively and promote findings into detections.

**Built:** a Threat analytics review, three hypothesis-driven hunts, saved queries and a function, pivots from an incident, graph-view exploration, and a custom detection created from a hunt.

```kusto
// H1: Run-key persistence
DeviceRegistryEvents
| where Timestamp > ago(1d)
| where RegistryKey has @"\CurrentVersion\Run"
| where ActionType in ("RegistryValueSet", "RegistryKeyCreated")
| project Timestamp, DeviceName, InitiatingProcessAccountName, RegistryKey, RegistryValueName, RegistryValueData, InitiatingProcessFileName

// H2: built-in tools used to download files
DeviceProcessEvents
| where Timestamp > ago(1d)
| where FileName in~ ("certutil.exe", "bitsadmin.exe", "mshta.exe")
| where ProcessCommandLine has_any ("http://", "https://", "-urlcache")
| project Timestamp, DeviceName, AccountName, FileName, ProcessCommandLine, InitiatingProcessFileName

// H3: rare processes (needs a population to mean anything)
DeviceProcessEvents
| where Timestamp > ago(7d)
| summarize Devices = dcount(DeviceId), Runs = count() by FileName
| where Devices == 1
| order by Runs asc
```

**Gotchas:**
- A hunt is a hypothesis, a query, findings, and an outcome, not just a query.
- Threat analytics separates **exposure** (are you vulnerable), **impact** (were you hit), and **mitigation** (are controls in place).
- Advanced hunting has resource limits and limited default retention; check current figures.
- Empty tables often mean a missing data source (for example, no Defender for Identity), not an absence of activity.

**Evidence checklist:**
- [ ] Threat analytics report review notes
- [ ] Each hunt: hypothesis, query, result, verdict
- [ ] The custom detection created from a hunt, and its alert

**Reflection:** where did you lose time taking a threat report to a deployed detection, and how would you speed it up?

#### Lab 13: Hunting on the Sentinel platform

**Goal:** use hunting queries, summary rules, the data lake, notebooks, and MCP.

**Built:** a named hunt, a summary rule, optional data lake KQL jobs and notebook work, and an MCP server connection (where available). Parts of this lab are billable and were optional.

```kusto
// Summary rule source: hourly aggregation per user
SigninLogs
| summarize Attempts = count(), Failures = countif(ResultType != "0"), DistinctIPs = dcount(IPAddress)
    by UserPrincipalName, bin(TimeGenerated, 1h)
```

**Choosing the right tool:**

| Need | Tool | Why |
|---|---|---|
| Fast, repeatable detection on high-volume data | Summary rule + analytics rule | Pre-aggregated, cheap to query |
| Specific records from low-cost storage | Search job | Targeted retrieval |
| Heavy or long-range analysis over lake data | KQL job | Runs at scale, writes results |
| Statistics, ML, custom logic | Notebook | Python or Spark beyond KQL |
| Drop noisy fields before storage | DCR transformation | Reduces ingestion cost |

**Gotchas:**
- A transformation filters on the way in; a summary rule aggregates data already ingested.
- Lake data cannot drive analytics rules directly unless results are promoted to the Analytics tier.
- MCP access runs with the authenticating identity. If you cannot read a table, neither can the agent, and an agent's output must still be verified against the data.
- Livestream availability differs between portals, so verify it in your own.

**Evidence checklist:**
- [ ] Named hunt with hypothesis, bookmark, conclusion
- [ ] Summary rule and its destination table
- [ ] (If done) KQL job, notebook output, MCP query, and the permission denial test

**Reflection:** a table ingests about 2 TB per day and the bill is too high. What design would you propose, and what does each option cost you?

### Phase 5: Integration

#### Lab 14: Capstone scenario

**Goal:** run one scripted multi-stage scenario end to end, with each persona doing only its own job.

**Scenario stages:** phish simulation click, repeated failed sign-ins then success from a different network, endpoint foothold (encoded PowerShell, Run-key, `certutil`), mailbox inbox rule, rapid OneDrive downloads. All activity is harmless and stays inside the tenant and VMs.

**Flow:**
1. **Attacker log:** record UTC time, action, and expected detection for every stage.
2. **`soc-t1`:** time-boxed triage. Owner, classification, comment, escalate.
3. **`soc-t2`:** read the attack story, contain in order of impact (sessions and password first, then isolate the device), use tasks to record each step, undo lab-only measures.
4. **`soc-hunter`:** scope the incident across sources starting from the attacker IP. Check column names with `| getschema` first.
5. **`soc-eng`:** close at least two gaps, for example an analytics rule for inbox rule creation (which produced no alert) and an automation or tuning change.

**Templates to fill in (replace with real data):**

*Elevation log*

| Time (UTC) | Task | Role needed | Persona I wanted to use | Decision |
|---|---|---|---|---|
| | | | | |

*Detection coverage*

| Stage | ATT&CK technique | Expected | What fired | Gap / action |
|---|---|---|---|---|
| | | | | |

*After-action summary:* timeline with delays between attack, detection, triage and containment; what worked; what failed; what surprised me; improvements made; next three improvements.

**Evidence checklist:**
- [ ] Attacker log (UTC)
- [ ] Triage, containment, and scoping screenshots (redacted)
- [ ] New detection firing after the improvement
- [ ] Completed elevation log and coverage table

**Reflection:** which elevation was most avoidable, and did it point to a role design change or a process change?

#### Lab 15: Gap audit and readiness

**Goal:** audit the lab against the official outline and close the gaps.

**Steps:**
1. Copy the current official SC-200 skills outline into a sheet with columns: skill, lab, status (**Done**, **Read only**, **Not done**), evidence.
2. Close gaps in order of exam value (finish Lab 4 first), write summaries for read-only topics, and redo the two weakest labs from memory.
3. Build the portal parity table: feature, Azure portal, Defender portal, notes.
4. Take the free Microsoft practice assessment, map every miss to a lab and portal page, retake a few days later.
5. Write ten 30-second scenarios: which portal, which role, which table, which first action.
6. Confirm exam mechanics (format, time, scoring, delivery rules, sandbox) on the official exam page.

**Evidence checklist:**
- [ ] Completed audit sheet
- [ ] Parity table
- [ ] Practice assessment result and miss-to-lab mapping

**Reflection:** which bullets stayed "Read only," and what is the plan for them?

---

## Troubleshooting log

Real problems hit during the lab, with root cause and fix. Add your own entries.

| # | Symptom | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | Windows 11 VM would not install | TPM and Secure Boot requirements in VMware | Add a virtual TPM (needs VM encryption) or use Windows 10 | Check TPM and firmware type first |
| 2 | Defender Settings and Endpoints menu missing, even for admins | License was **Office 365 E5**, not Microsoft 365 E5 | Moved to a Microsoft 365 E5 tenant | Check `SkuPartNumber` before debugging permissions |
| 3 | Could not enable or assign roles on the legacy page | Unified RBAC was already active, so the legacy roles page is not used | Manage roles under Permissions > Microsoft Defender XDR > Roles | Know which RBAC model is active |
| 4 | Arc onboarding failed with Entra error 530035 after browser device-code login | Sign-in blocked at Entra (cause confirmed from sign-in logs); the "Windows 10 / Unregistered" lines described the host browser, not the VM | Use a scoped service principal (`Azure Connected Machine Onboarding` on `rg-soc-lab`) | Read Entra sign-in logs by correlation ID; prefer scoped credentials for onboarding |
| 5 | AMA cannot be installed on a plain VMware VM | AMA needs an Azure VM or an Arc-enabled server | Arc-enable the VM first | Know the agent's prerequisites |

## Reference sheets

### Table cheat sheet

| Table | Holds | Fed by | Query surface |
|---|---|---|---|
| `DeviceProcessEvents` | Process creation | Defender for Endpoint | Advanced hunting |
| `DeviceNetworkEvents` | Network connections | Defender for Endpoint | Advanced hunting |
| `DeviceLogonEvents` | Device sign-ins | Defender for Endpoint | Advanced hunting |
| `DeviceRegistryEvents` | Registry changes | Defender for Endpoint | Advanced hunting |
| `EmailEvents` | Email delivery and verdicts | Defender for Office 365 | Advanced hunting |
| `IdentityLogonEvents` | AD and Entra sign-ins | Defender for Identity / Cloud Apps | Advanced hunting |
| `CloudAppEvents` | SaaS activity | Defender for Cloud Apps | Advanced hunting |
| `AlertEvidence` | Entities tied to alerts | Defender XDR | Advanced hunting |
| `SigninLogs` | Interactive Entra sign-ins | Entra ID | Sentinel Logs |
| `AuditLogs` | Entra directory changes | Entra ID | Sentinel Logs |
| `OfficeActivity` | Exchange, SharePoint, Teams activity | Office 365 connector | Sentinel Logs |
| `AzureActivity` | Azure control plane | Azure Activity connector | Sentinel Logs |
| `SecurityEvent` | Windows security events | AMA + DCR | Sentinel Logs |
| `Syslog` | Linux syslog | AMA + DCR | Sentinel Logs |
| `CommonSecurityLog` | CEF events | CEF via AMA | Sentinel Logs |
| `SecurityIncident` / `SecurityAlert` | Sentinel incidents and alerts | Sentinel | Sentinel Logs |
| `MicrosoftGraphActivityLogs` | Graph API calls | Entra diagnostic setting | Sentinel Logs |

Defender tables use `Timestamp`; workspace tables use `TimeGenerated`.

### Cross-cutting gotchas

- Know which product owns which table, and which portal queries it.
- Know which role plane controls each task.
- DCR, DCR association, and agent are three different things.
- Scheduled rules: frequency, lookback, and ingestion delay interact.
- Automation rules run incident or alert playbooks only, and need permission on the playbook's resource group.
- Tier choice determines which features you can use, not only cost.
- Anything AI-assisted inherits your permissions and still needs human verification.

## Exam alignment

The lab follows the SC-200 outline effective **October 21, 2026**: *Manage a security operations environment* (40-45%), *Respond to security incidents* (35-40%), *Perform threat hunting* (20-25%). Microsoft revises the outline several times a year, so check the [official study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-200) before relying on this mapping.

| Outline area | Labs |
|---|---|
| Manage a security operations environment | 1, 2, 3, 4, 6, 7 |
| Respond to security incidents | 8, 9, 10, 11, 14 |
| Perform threat hunting | 5, 12, 13 |
| Cross-domain readiness | 15 |

## Known gaps and limitations

This section is the honest part. Update it as gaps close.

- **Lab 4 is partial.** AMA, DCRs, Syslog/CEF, Windows Security Events, and custom tables with transformations are not yet evidenced.
- **No domain controller**, so Defender for Identity was study-only.
- **Defender for Cloud** workload plans were not enabled (billing).
- **Entra risk detections** are slow and unreliable to trigger on demand.
- **Billable features** (data lake, KQL jobs, notebooks, Security Copilot) were optional and may be read-only.
- **Portal drift:** menu names and locations change often. Paths in this document may differ from the current portal, and the parity table is the more reliable record.
- **Unverified figures** (NRT limits, retention periods, trial terms, E5 ingestion benefit) are deliberately not stated here. Verify them in Microsoft's current documentation.

## Cleanup

Do the first group now and the second after the exam.

**Now:** disable the Graph activity log diagnostic setting, data lake and notebook sessions, any Defender for Cloud plans, unused Logic Apps, Azure VMs, the Cloud Apps activity policy; delete the `sp-arc-onboard` app registration. Note the trial end dates in a calendar.

**After the exam:** delete `rg-soc-lab`, cancel trials, remove test users, and confirm in Cost Management that nothing billable remains.

---

*Educational lab for personal certification study. All simulations are harmless and run only against resources I own. Microsoft, Entra, Defender, Sentinel, Purview, and Azure are trademarks of Microsoft. This repository is not affiliated with or endorsed by Microsoft.*
