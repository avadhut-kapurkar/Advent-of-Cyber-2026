# Advent of Cyber 2026 — TryHackMe

My 24-day **TryHackMe Advent of Cyber 2026** learning journey. This repository documents my hands-on investigations, notes, tools, screenshots, and key cybersecurity concepts from each day.

> **Approach:** Solve each challenge independently, use Kali Linux wherever the task supports it, and document the actual environment and tools used. Some rooms may require a browser-based lab or another environment.

## Progress

## Flag tracker

The following flags have been confirmed during my hands-on Advent of Cyber 2026 progress. A flag is listed only when I have explicitly obtained it.

| Day / challenge | Flag | Progress |
|---|---|---|
| Day 01 — Elf Impersonator | `THM{b3tt1_d4ngs_l0ck3d_0ut}` | ✅ Completed |
| Day 02 — Building a Strong Password | `THM{MFA_St0ps_Br34ch3s}` | ✅ Completed |
| The Stalker's Notebook | `THM{Y0ur_P0st5_4r3_Clu35}` | 🟡 Flag obtained; challenge progress was 1/3 when reported |

---

| Day | Challenge | Status | Main topics |
|---|---|---|---|
| Day 01 | Elf Impersonator | ✅ Completed | Windows Event Logs, account investigation, logon types, phishing awareness |
| Day 02 | Building a Strong Password | ✅ Completed | Password guessing, credential stuffing, MFA, password managers |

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

## Day 02 — Building a Strong Password

**Status:** ✅ Completed  
**Challenge activity:** Password Security / The Spare Key

This day explored password-guessing techniques, targeted guesses based on public information, password reuse, credential stuffing, multi-factor authentication (MFA), and password managers.

### Key lessons

- Common passwords, dictionary words, predictable substitutions, and personal details can make passwords easier to guess.
- **Credential stuffing** means trying leaked username/password pairs on other services.
- Reusing passwords can let one breach expose multiple accounts.
- Email accounts are especially sensitive because inbox access can help attackers reset other passwords.
- **MFA** adds a second verification factor, such as a code sent to the account owner's phone.
- A **password manager** can generate and store a different strong password for every account, protected by one master password.

### Hands-on workflow

1. Explored common password attacks and targeted guessing using public profile clues.
2. Observed a simulated credential-stuffing attack using a leaked password.
3. Saw the MFA check prevent access when the attacker did not have the account owner's verification code.
4. Created the simulated password-manager vault.
5. Generated new unique passwords for the reused MailBox, Snapgram, and PizzaGo accounts. NorthBank and ShopMart were already using different passwords.
6. Completed the follow-up activity and obtained the room flag.

**Important:** No generated passwords or master password are published in this repository.

[Open the detailed Day 02 notes](Day-02/README.md)

### Completion

**Status:** ✅ Completed  
**Flag:** `THM{MFA_St0ps_Br34ch3s}`

### Evidence

Screenshots from the challenge are stored in the `Day-02/Screenshots/` folder.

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
