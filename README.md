# Advent of Cyber 2026 — TryHackMe

My 24-day **TryHackMe Advent of Cyber 2026** learning journey. This repository documents my hands-on investigations, notes, tools, screenshots, and key cybersecurity concepts from each day.

> **Approach:** Solve each challenge independently, use Kali Linux wherever the task supports it, and document the actual environment and tools used. Some rooms may require a browser-based lab or another environment.

## Progress

---

| Day | Challenge | Status | Main topics |
|---|---|---|---|
| Day 01 | Elf Impersonator | ✅ Completed | Windows Event Logs, account investigation, logon types, phishing awareness |
| Day 02 | Building a Strong Password | ✅ Completed | Password guessing, credential stuffing, MFA, password managers |
| Day 03 | Gone Phishing | ✅ Completed | Phishing detection, email analysis, social engineering, sender and link verification |
| Day 04 | Home Alone — The Ghost of ECTO1 | ✅ Completed | SSH, Linux enumeration, system information, Apache service, Bash script analysis, regular expressions |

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

### Completion

**Status:** ✅ Completed  
**Flag:** `THM{MFA_St0ps_Br34ch3s}`

### Evidence

The Day 02 completion screenshot is available in the repository root as `DAY 2Key Under the Mat.png`.

---

## Day 03 — Gone Phishing

**Platform:** TryHackMe — Advent of Cyber 2026  
**Environment used:** Browser-based phishing awareness and email-analysis simulation  
**Objective:** Identify phishing emails by inspecting sender addresses, domains, links, greetings, urgency, and suspicious requests.

### Challenge overview

This challenge focused on recognising phishing as a form of **social engineering**. Instead of exploiting a computer directly, attackers manipulate people into clicking malicious links, revealing information, or taking unsafe actions.

The challenge introduced common persuasion techniques:

- **Authority:** Impersonating a trusted person or department.
- **Tempting offer:** Using attractive rewards or benefits to influence a decision.
- **Urgency:** Pressuring the recipient to act quickly before checking the request.

### Email investigation workflow

1. Reviewed the simulated inbox containing 11 emails.
2. Checked the actual sender email address instead of trusting the display name.
3. Compared sender domains with the organisation's expected domain and looked for lookalike spellings.
4. Inspected the destination of links and checked whether they matched the claimed organisation.
5. Looked for urgency, threats, generic greetings, suspicious offers, and requests for secrecy or payment.
6. Classified each email as **Phishing** or **Legitimate** based on the available evidence.
7. Completed the email-classification activity.

### Key findings

| Email / scenario | Classification | Important indicator |
|---|---|---|
| Unusual sign-in alert | Phishing | Unfamiliar sender and alert-link domains |
| Business development opportunity | Phishing | Personal-style sender address and unsolicited resume request |
| Google AI job opportunity | Phishing | Sender/link domain did not match Google |
| Benefits enrollment notice | Legitimate | Expected internal sender and matching organisation link |
| Suspended perks membership | Phishing | Lookalike service domain and payment lure |
| Blocked Cloud Drive account | Phishing | Lookalike sender domain, unrelated restore link, and deletion threat |
| Monthly company update | Legitimate | Matching internal sender and link domains |
| CFO gift-card request | Phishing | Executive impersonation, urgency, gift cards, and secrecy |
| Password expiry notice | Legitimate | Matching internal sender and password-update domain |
| Cloud storage upgrade offer | Phishing | Unrelated sender/link domain and discounted-upgrade lure |
| Fully paid December off offer | Phishing | Typosquatted sender domain, unrelated confirmation link, and unrealistic reward |

### Security concepts learned

- **Sender verification:** Display names can be misleading; inspect the full email address.
- **Lookalike domains and typosquatting:** Attackers use domains with small spelling differences to imitate trusted organisations.
- **Link inspection:** A link's visible text does not prove where it leads. Check its actual destination before opening it.
- **Urgency and fear:** Account suspension, deletion threats, and short deadlines can pressure people into acting without checking.
- **Generic greetings:** Phrases such as “Dear Customer” can be a warning sign, especially when combined with other suspicious indicators.
- **Business Email Compromise (BEC):** Attackers may impersonate executives and request gift cards, payments, or confidential actions.
- **Tempting offers:** Unexpected rewards and unrealistic benefits can be used as phishing lures.
- **Legitimate email verification:** A familiar display name alone is not enough; sender, domain, link, and context should agree.

### Important lesson

Not every phishing email contains a malicious link. The CFO gift-card request demonstrated that attackers can use impersonation, urgency, and secrecy to manipulate employees even when no link is present. Also, a legitimate-looking email should still be verified when the request is unusual.

### Evidence

![Day 3 — Gone Phishing challenge completion evidence](DAY%203%20GONE%20PHISHING.png)

### Completion

**Status:** ✅ Room completed  
**Result:** Completed the 11-email phishing classification activity and documented the phishing indicators identified during the investigation.

---

## Day 04 — Home Alone: The Ghost of ECTO1

**Platform:** TryHackMe — Advent of Cyber 2026  
**Environment used:** Kali Linux connected to the TryHackMe VPN, then SSH to the authorised target  
**Target machine:** ECTO1-WEB  
**Objective:** Explore an old Linux web server, inspect its system and Apache service, review the ECTO1 assistant script, and identify the secret revealed by the script.

### Connection and initial enumeration

1. Connected Kali Linux to the TryHackMe network using the provided OpenVPN configuration.
2. Checked target reachability with `ping -c 4 <target-ip>`.
3. Connected to the machine over SSH using `ssh mcskidy@<target-ip>`.
4. Used `pwd`, `ls`, `whoami`, and `hostname` to understand the current directory, available files, logged-in user, and machine name.
5. Read `notes.txt` to understand the history of the ECTO1 project.

### System information and service investigation

| Command | Purpose |
|---|---|
| `uname -a` | Displays kernel and system architecture information. |
| `lsb_release -a` | Displays Linux distribution and release details. |
| `free -h` | Shows memory and swap usage in human-readable units. |
| `df -h` | Shows filesystem disk usage. |
| `systemctl status` | Checks the overall system service state. |
| `systemctl status apache2` | Checks the Apache web server service. |

The target was an Ubuntu 24.04 system running the Apache HTTP Server. The Apache service was active and running.

### Web directory and script investigation

1. Navigated to `/var/www/ecto1`.
2. Listed the web application files: `call-ecto1.sh`, `index.html`, and `quotes.txt`.
3. Inspected file permissions with `ls -l`.
4. Reviewed `call-ecto1.sh` and followed the `reply()` function to understand how ECTO1 processes user input.
5. Identified the first-priority regular-expression condition. It checks whether the lowercased input contains any of these keywords: `secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, or `winter`.
6. When a matching keyword is found, the script prints the secret flag and returns before checking the other response conditions.

### Key concepts learned

- **SSH:** Secure remote access to a Linux machine.
- **Linux enumeration:** Collecting information about users, directories, operating system, kernel, memory, and disk usage.
- **systemd / systemctl:** Inspecting the state of Linux services.
- **Apache:** A web server service that serves website content.
- **Bash scripting:** Reading shell functions, variables, conditionals, and control flow.
- **Regular expressions:** Matching input against a pattern of alternative keywords.
- **Condition priority:** The script checks the flag-trigger condition before its other response rules, so the first matching condition determines the reply.

### Evidence

![Day 4 — Home Alone](DAY%204%20home%20Alone.png)

### Completion

**Status:** ✅ Room completed  
**Result:** Inspected the ECTO1-WEB Linux host, confirmed the Apache service, analysed the Bash script, and recovered the secret flag.

<details>
<summary>Show Day 4 flag</summary>

```text
THM{m3rry_chr1stm4s_mcsk1dy}
```

</details>

---

## 🎯 Advent of Cyber 2026 — Side Quests

This section tracks the **Advent of Cyber 2026 event Side Quests separately** from the regular daily Advent of Cyber rooms above. Side Quests are not counted as regular AOC days.

### SQ1 — The Unwinnable Game

**Event:** Advent of Cyber 2026 — Side Quest 1  
**Location in the event:** Cypher Creek — Open All Night  
**Target:** Authorised TryHackMe lab machine  
**Environment used:** Kali Linux  
**Status:** ✅ Completed  
**Progress:** **5 / 5 flags obtained**

#### Challenge overview

Investigated and exploited weaknesses in a simulated web application and its Linux host. The work covered client-side trust, request integrity, exposed files, command injection, local privilege escalation, and a root-level maintenance task.

#### High-level workflow

1. Examined the client-side game logic and identified why a client-controlled scoreboard could not be trusted.
2. Investigated exposed application files and recovered information useful to the challenge.
3. Inspected source comments and application behaviour to discover hidden challenge clues.
4. Tested the recovery endpoint and identified an unsafe command-handling issue in the authorised lab.
5. Enumerated the local environment, used the challenge-provided clues to access the operator account, and investigated its maintenance workflow.
6. Completed the maintenance-task path and obtained the final root-level flag.

#### Flags obtained

| # | Milestone | Flag |
|---|---|---|
| 1 | Client-side scoreboard trust issue | `THM{never_trust_a_client_side_scoreboard}` |
| 2 | Exposed stream files | `THM{the_stream_gives_up_its_files}` |
| 3 | Hidden source-code comment clue | `THM{the_key_was_hiding_in_the_comments}` |
| 4 | Reused recipe / key-generation clue | `THM{same_recipe_every_time}` |
| 5 | Final Yeti / root-level objective | `THM{the_yeti_trusted_too_soon}` |

#### Concepts practised

- Client-side validation and why server-side validation matters
- Inspecting JavaScript and application source files
- HTTP requests, cookies, and API endpoints using `curl`
- Command injection and unsafe input handling
- Linux enumeration and account context
- Understanding privileged maintenance scripts and privilege boundaries
- Capturing and recording flags from an authorised CTF environment

#### Evidence

Completion screenshot: **SQ1 — The Unwinnable Game**. The screenshot is intended as proof of completion for this separate Side Quest.

---

## Repository structure

```text
Advent-of-Cyber-2026/
├── README.md
├── DAY 1 WHO'S HOME.png
├── DAY 2Key Under the Mat.png
├── DAY 3 GONE PHISHING.png
├── DAY 4 home Alone.png
├── SQ1 - The Unwinnable Game (Side Quest proof image)
└── ...
```

*The structure will grow as new daily challenges and separate event Side Quests are completed.*

## Disclaimer

This repository is for **educational purposes and personal learning documentation**. All activities are performed in the authorised TryHackMe lab environment. No real systems or accounts are targeted.
