# Advent of Cyber 2026 — TryHackMe

My 24-day **TryHackMe Advent of Cyber 2026** learning journey. This repository documents my hands-on investigations, notes, tools, screenshots, and key cybersecurity concepts from each day.

> **Approach:** Solve each challenge independently, use Kali Linux wherever the task supports it, and document the actual environment and tools used. Some rooms may require a browser-based lab or another environment.

## Progress

| Day | Challenge | Status | Main topics |
|---|---|---|---|
| Day 01 | Elf Impersonator | ✅ Completed | Windows Event Logs, account investigation, logon types, phishing awareness |

More days will be added as I complete them.

---

## Day 01 — Elf Impersonator

**Platform:** TryHackMe — Advent of Cyber 2026  
**Environment used:** Browser-based ElfOS workstation (Windows-like environment)  
**Objective:** Investigate account activity, identify the unauthorised account, and disable it.

### Investigation workflow

1. **Reviewed local user accounts** using Local Users and Groups.
2. **Checked the Administrators group** to understand which accounts had administrative privileges.
3. **Reviewed Event ID 4720** in Windows Event Viewer to identify newly created accounts.
4. **Reviewed Event ID 4624** to investigate successful logons and their timestamps.
5. **Correlated the logs with the workstation notices and email evidence** instead of treating every unusual login as malicious.
6. **Disabled the identified unauthorised account** in Local Users and Groups and confirmed completion in the room.

### Key findings

| Evidence | What it means |
|---|---|
| Event ID **4720** | A user account was created. |
| Event ID **4624** | An account successfully logged on. |
| Logon Type **2** | Interactive/local logon. |
| Logon Type **5** | Service logon, commonly used by Windows services. |
| Logon Type **10** | Remote Interactive logon, commonly associated with Remote Desktop. |

The investigation identified **`betti_user` (Betti Dangs)** as the unauthorised account. The account creation record, its membership in the Administrators group, and a remote logon at **01/12/2026 03:12:47** were important indicators. Other activity, such as the nightly `svc_backup` Type 5 logon, was consistent with the backup-service notice and was not treated as malicious by itself.

### Security concepts learned

- Windows Security Event Logs and event IDs
- User account creation and successful logon auditing
- Local, service, and remote interactive logon types
- Reviewing local users and privileged group membership
- Correlating multiple sources of evidence during an investigation
- Recognising phishing indicators, including urgency, credential requests, and suspicious sender/link domains
- Disabling an unauthorised user account

### Evidence

![Day 1 — Elf Impersonator investigation evidence](DAY%201%20WHO'S%20HOME.png)

### Completion

**Status:** ✅ Room completed  
**Result:** The unauthorised account was disabled and the room completion flag was obtained.

<details>
<summary>Show Day 1 flag</summary>

```text
THM{b3tt1_d4ngs_l0ck3d_0ut}
```

</details>

---

## Repository structure

```text
Advent-of-Cyber-2026/
├── README.md
├── DAY 1 WHO'S HOME.png
├── Day-02/
│   ├── README.md
│   ├── Notes.md
│   └── Screenshots/
└── ...
```

*The structure will grow as new daily challenges are completed.*

## Disclaimer

This repository is for **educational purposes and personal learning documentation**. All activities are performed in the authorised TryHackMe lab environment. No real systems or accounts are targeted.
