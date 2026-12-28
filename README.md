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
| Day 05 | Open House | ✅ Completed | OSINT, website reconnaissance, robots.txt, exposed information, document metadata, username investigation |
| Day 06 | hLLM Alone | ✅ Completed | Large language models, next-token prediction, transformers, hallucinations, AI-assisted phishing analysis, security research |
| Day 07 | Home (Page) Alone | ✅ Completed | HTML, CSS, JavaScript, DNS, HTTP/HTTPS, GET and POST requests, headers, cookies, phishing website analysis |
| Day 08 | Behind Every Door | ✅ Completed | Directory brute-forcing, Gobuster, web content discovery, website access-control investigation |
| Day 09 | Next Door Neighbour | ✅ Completed | IDOR, insecure direct object references, URL parameters, authentication vs authorisation, account enumeration |
| Day 10 | Let Myself In | ✅ Completed | SQL injection, login bypass, secure authentication, input handling and prevention |
| Day 11 | Say the Magic Words | ✅ Completed | Prompt injection, LLM security, system prompts, confidential-data exposure, AI guardrails and mitigation |
| Day 12 | Race Conditions | ✅ Flag obtained | Race conditions, concurrent HTTP requests, Python threading, API testing, atomicity and backend state management |
| Day 13 | Neighbourhood Watch | ✅ Completed | SIEM, log analysis, events vs alerts, network connections, evidence correlation and incident escalation |
| Day 14 | The Pickpocket | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 15 | Who Turned Out the Lights | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 16 | Footprints in the Snow | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 17 | Unwrap the Evidence | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 18 | Homemade | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 19 | Battle Plan | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 20 | Casing the Joint | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 21 | Top of the Stairs | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 22 | Booby-Trapped Invite | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 23 | IAM Home Alone | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |
| Day 24 | Merry Christmas, Ya Filthy Animal | ✅ Completed | Challenge evidence recorded; detailed notes not yet added |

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

## Day 05 — Open House

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 5 December 2026  
**Environment used:** Kali Linux and browser-based TryHackMe room  
**Objective:** Understand how attackers use publicly available information (OSINT) to personalise phishing and build a picture of a target.

### Challenge overview

The room highlights that highly personalised phishing often begins with information people and organisations have already exposed publicly. The defensive lesson is to understand what an attacker can discover before using that information to target employees.

### Investigation workflow and notes

1. **Checked target reachability** in the authorised lab. The target used during the investigation was `10.48.152.242`; ping received replies with no packet loss.
2. **Enumerated exposed services** with Nmap. The observed services included HTTP on port 80 (Apache), SSH on port 22, and VNC on port 5901.
3. **Inspected website discovery guidance** by requesting `/robots.txt`.
4. The robots file disclosed the path `/archive/` through a `Disallow` entry. This is not access control: a path listed in robots.txt can still be publicly discoverable.
5. Reviewed the room's document-metadata investigation concept. The attempted PDF metadata inspection did not complete because the PDF had not been downloaded locally; therefore, no metadata username is claimed here.
6. Studied username discovery as an OSINT technique, including the use of tools such as Sherlock / WhatsMyName to check where a public username may be reused. Treat matches as leads that require manual verification, not proof of identity.

### Key findings

| Observation | Security significance |
|---|---|
| Apache web service on port 80 | Public web content can expose organisational information and paths. |
| SSH on port 22 and VNC on port 5901 | Remote-access services should be restricted, hardened, and monitored. |
| `robots.txt` disclosed `/archive/` | Robots directives are hints for crawlers, not a security boundary. |
| Public document metadata can contain usernames or author details | Metadata should be reviewed and sanitised before documents are published. |
| Reused usernames can connect public profiles | Reduce unnecessary public exposure and avoid reusing identifying handles where possible. |

### Security concepts learned

- **OSINT (Open-Source Intelligence):** Collecting and correlating information available from public sources.
- **Website reconnaissance:** Reviewing public website content, paths, and exposed services to understand an organisation's attack surface.
- **robots.txt:** A crawler instruction file; it does not protect or authenticate restricted content.
- **Document metadata:** Properties such as author names and usernames can unintentionally disclose information.
- **Username enumeration:** Searching for the same handle across services can reveal a broader public footprint.
- **Privacy and phishing:** Details shared publicly can help attackers write convincing, personalised messages and guess security-related information.

### Evidence

![Day 5 — Open House room completion](DAY_5_OPEN_HOUSE.jpg)

### Completion

**Status:** ✅ Room completed (100% shown in TryHackMe completion evidence)  
**Result:** Completed the Open House room and practised identifying information that may be exposed through public websites, service enumeration, crawler files, document metadata, and reused usernames.

---

## Day 06 — hLLM Alone

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 6 December 2026  
**Environment used:** TryHackMe AI Agent panel (ELF and AIDE); no AttackBox or VM required  
**Objective:** Understand how large language models generate text and use an LLM to support phishing analysis and security research.

### Challenge overview

The room explains how attackers can use large language models (LLMs) to generate convincing, highly personalised phishing emails at scale. It then introduces two agents: **ELF (Everyday Language Friend)** for learning LLM concepts and **AIDE (AI Investigation and Detection Engine)** for security-focused analysis.

### Task 2 — Understanding LLMs with ELF

1. Opened ELF and asked it to write a short out-of-office message for the Christmas period.
2. Learned that an LLM generates text by predicting a likely next token from the context it has received.
3. Understood that a token is roughly a word, although a word may be represented by one or multiple tokens.
4. Learned the **next-token prediction** process: the model selects a token, adds it to the text, reads the updated context, and repeats.
5. Reviewed the **transformer** architecture and its attention mechanism, which helps the model relate different parts of the input.
6. Learned about **hallucinations**: an LLM can produce fluent, confident-sounding information that is false or unsupported.

### Task 3 — Security analysis and research with AIDE

#### Email analysis

1. Asked AIDE to analyse an email and explain whether it was phishing.
2. Supplied the sample Wareville HR email offering a fully paid December holiday.
3. Identified the suspicious confirmation URL: `https://tbfc-holiday-2026.thm/confirm`.
4. Compared the sender domain `warevile.thm` with the expected-looking `wareville.thm`; the spelling difference is a lookalike-domain / typosquatting indicator.
5. Reviewed how unexpected rewards, urgency, and a request to click a confirmation link can be used as phishing lures.

#### Harbour and lighthouse security research

Followed the room's multi-stage research approach rather than asking for a final security plan immediately:

1. `What is Wareville Harbour?`
2. `What services are most critical to protect there?`
3. `How can attackers exploit each of these services?`

The final research stage focused on securing the lighthouse sensor. The key learning was to build context step by step, validate AI-generated claims, and avoid blindly trusting an LLM—especially when the model may hallucinate.

### Key concepts learned

- **Large Language Model (LLM):** A model trained on large text datasets to generate and interpret language.
- **Next-token prediction:** Predicting the next token from the preceding context, repeatedly, to generate output.
- **Transformer:** The neural-network architecture used by modern LLMs; attention helps connect relevant parts of the input.
- **Hallucination:** Plausible-sounding but incorrect or unsupported AI output.
- **AI-assisted phishing analysis:** Using an LLM to review sender details, links, urgency, and suspicious content.
- **Lookalike domains / typosquatting:** Registering or using a domain with a small spelling difference to resemble a trusted domain.
- **Multi-stage prompting:** Asking broad questions first, then narrowing the research to critical assets, threats, and protections.
- **Human verification:** AI output is an aid to investigation, not a substitute for evidence and analyst judgement.

### Evidence

![Day 6 — hLLM Alone room completion](DAY_6_hLLM_Alone.jpg)

### Completion

**Status:** ✅ Room completed (100% shown in TryHackMe completion evidence)  
**Result:** Completed the hLLM Alone room, explored LLM text generation with ELF, and used AIDE for phishing-email analysis and staged harbour / lighthouse security research.

> **Note:** This README records the findings and learning that were observed during the investigation. It does not publish an unverified lighthouse flag or an unconfirmed answer phrase.



---

## Day 07 — Home (Page) Alone

**Platform:** TryHackMe — Advent of Cyber 2026  
**Challenge tasks:** How a Web Page Is Made; GET Bandits and Their Site  
**Environment used:** TryHackMe browser-based website simulation and the room's request-inspection panel  
**Objective:** Investigate the suspicious holiday-confirmation website, understand how a browser loads a web page, and identify the DNS and HTTP details visible in the browser's request and server response.

### Challenge overview

The investigation focused on the phishing URL sent in the fake fully paid December holiday email:

`https://tbfc-holiday-2026.thm/confirm`

The page posed as a TBFC Holiday Gift Portal. It requested employee details, daily systems and applications, the current system password, and the team's security tools. These requests were inconsistent with a simple holiday confirmation and indicated an attempt to collect sensitive organisational information.

### Investigation workflow

1. **Inspected the website (The Site):** Reviewed the page presented to the employee and noted the requested personal and organisational information, including the current system password.
2. **Read the HTML and CSS (The Code):** Examined the page structure, form fields, styling, and submission configuration.
3. **Identified the form submission behaviour:** The form used `method="POST"` and `action="/submit"`, indicating that a submission is intended to be sent to the `/submit` endpoint using HTTP POST.
4. **Reviewed the CSS:** Found the actual page background declaration, `background: #fdf6e3`. This is the value in the phishing page's source, distinct from the separate CSS example in the lesson.
5. **Inspected the browser request (The Request):** Reviewed the DNS lookup, HTTP request headers, and server response shown by the room.
6. **Connected the web concepts:** Followed how the browser resolves a domain through DNS, connects to the resulting IP address, requests a page using HTTP, and receives a response containing the page content and headers.

### Key findings

| Evidence | Finding | Meaning |
|---|---|---|
| Suspicious URL | `https://tbfc-holiday-2026.thm/confirm` | Holiday-confirmation link used in the phishing email |
| DNS result | `10.10.87.42` | IP address returned for `tbfc-holiday-2026.thm` in the room |
| Page request | `GET /confirm HTTP/1.1` | Browser requested the confirmation page |
| Host header | `tbfc-holiday-2026.thm` | Requested domain |
| User-Agent | `Mozilla/5.0` | Browser identification value shown in the request |
| Accept header | `text/html` | Browser indicated that it accepts HTML |
| Server status | `200 OK` | Server successfully returned the requested page |
| Response content type | `text/html` | Response body contained an HTML page |
| Response content length | `1842` bytes | Size reported for the HTML response |
| Cookie header | `session=abc123; HttpOnly` | Server set a session cookie marked HttpOnly |
| Form configuration | `POST /submit` | Form submission target and HTTP method in the page source |
| Page background | `#fdf6e3` | Actual background colour declared in the page CSS |

### Security concepts learned

- **HTML:** Defines the structure and content of a web page using elements such as headings, paragraphs, forms, labels, and inputs.
- **CSS:** Controls the visual presentation of HTML, including colours, fonts, and layout.
- **JavaScript:** Adds behaviour and interactivity to web pages, such as animations and dynamic actions.
- **DNS resolution:** Translates a human-readable domain name into an IP address that a computer can connect to.
- **HTTP request and response:** The browser sends a request and the web server returns a status line, headers, and response content.
- **GET and POST:** GET is commonly used to retrieve a page; POST is commonly used to submit form data.
- **HTTP headers:** Provide request and response metadata, including Host, User-Agent, Accept, Content-Type, and Content-Length.
- **HTTP status codes:** `200 OK` indicates a successful request; other status codes communicate different outcomes.
- **Cookies and sessions:** Cookies can help a server maintain a browser session. The `HttpOnly` attribute prevents ordinary JavaScript access to that cookie; it does not itself encrypt the cookie.
- **HTTPS:** Uses encryption to protect traffic between the browser and server while retaining the HTTP request/response model.
- **Phishing and credential harvesting:** A page that asks for passwords and internal security details under an unrelated pretext should be treated as malicious.

### Evidence

![Day 7 — Home (Page) Alone room completion](DAY%207%20Home%20(Page)%20Alone.png)

### Completion

**Status:** ✅ Room completed  
**Result:** Completed the web-page and HTTP investigation, identified the malicious domain's IP address, inspected the browser's User-Agent and the server's successful response status, and documented the phishing page's attempt to collect employee and organisational information.

> **Safety note:** The page's password field was treated as suspicious. No real account password should be entered into a phishing page.


---

## Day 08 — Behind Every Door

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 8 December 2026  
**Environment used:** TryHackMe AttackBox  
**Objective:** Learn directory brute-forcing with Gobuster to discover hidden website paths and investigate how discovered web content can expose an application's administrative functionality.

### Challenge overview

The room focused on discovering directories and files that are not linked from a website's homepage. Gobuster automates requests for candidate paths and helps identify resources that may otherwise remain unnoticed.

### Key concepts learned

- **Directory brute-forcing:** Testing a wordlist of likely directory and file names against a web server.
- **Gobuster:** A command-line tool used for discovering web content such as directories and files.
- **HTTP status codes:** Interpreting server responses to distinguish discovered paths from missing resources or access restrictions.
- **Web reconnaissance:** Mapping an application's exposed content before investigating its security.
- **Access control:** A hidden or unlinked page is not protected merely because ordinary visitors cannot see a link to it.

### Evidence

![Day 8 — Behind Every Door room completion](DAY%208%20Behind%20Every%20Door.png)

### Completion

**Status:** ✅ Room completed (100% shown in TryHackMe completion evidence)  
**Result:** Completed the Behind Every Door room and practised using Gobuster for web directory discovery.

---

## Day 09 — Next Door Neighbour

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 9 December 2026  
**Environment used:** TryHackMe AttackBox with Python `requests` and BeautifulSoup  
**Objective:** Investigate an Insecure Direct Object Reference (IDOR) vulnerability in the Wareville Gazette subscriber portal and understand why authentication alone does not provide authorisation to every account.

### Challenge overview

The Gazette portal used the `user_id` URL parameter to select which subscriber account to display. After signing in as McSkidy, the account page used `user_id=54`. The application accepted a different account ID without checking whether the logged-in subscriber was authorised to view that account.

### Investigation workflow

1. Connected to the authorised TryHackMe lab machine and confirmed that the Gazette portal was reachable.
2. Inspected the login form and identified the POST parameters `username` and `password`.
3. Signed in with the room-provided McSkidy subscriber credentials and received the account URL `/account.php?user_id=54`.
4. Used a Python `requests.Session()` to preserve the authenticated session cookie between requests.
5. Requested `/account.php?user_id=1` using the same authenticated session.
6. Parsed the returned HTML with BeautifulSoup and inspected the account details and private account notes.
7. Identified account 1 as Wendell Barlowe, the Gazette's Head of Security, and recovered the portal recovery key shown in the notes.

### Key findings

| Evidence | Finding | Security significance |
|---|---|---|
| URL parameter | `user_id` | Controls which account record the page requests. |
| McSkidy account | `user_id=54` | The authenticated subscriber's own account. |
| Head of Security account | `user_id=1` | A different subscriber record was returned in the same session. |
| Missing ownership check | The server accepted the changed ID | The application authenticated the session but did not authorise access to the requested account. |

### Security concepts learned

- **IDOR (Insecure Direct Object Reference):** A user-controlled identifier is used to access an object without a proper permission check.
- **Authentication:** Establishes who the user is.
- **Authorisation:** Checks whether that user is allowed to access the specific requested resource.
- **Enumeration:** Systematically testing identifiers to discover other records; applications should prevent unauthorised access regardless of how an identifier is guessed.
- **Session cookies:** Preserve the authenticated session across multiple HTTP requests.
- **Parameter tampering:** Changing a request parameter can reveal whether the server relies on client-controlled values without validating access rights.
- **Secure design:** Every request for a private record must enforce server-side object-level authorisation. Hiding or changing the identifier is not a fix.

### Evidence

![Day 9 — Next Door Neighbour room completion](DAY%209%20Next%20Door%20Neighbour.png)

### Completion

**Status:** ✅ Room completed (100% shown in TryHackMe completion evidence)  
**Result:** Demonstrated the IDOR issue in the authorised lab, accessed the Head of Security account through the vulnerable account identifier, and recovered the room flag.

<details>
<summary>Show Day 9 flag</summary>

```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

</details>

---

## Day 10 — Let Myself In

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 10 December 2026  
**Completion:** 100%  
**Objective:** Learn how attackers use SQL injection to bypass logins, and how to prevent it.

### Challenge overview

The room focuses on SQL injection as a vulnerability that can affect authentication forms. It introduces how unsafe handling of user input can allow an attacker to interfere with an application's database query and bypass a login check.

### Key concepts

- **SQL injection (SQLi):** A vulnerability that occurs when untrusted input is incorporated into SQL queries without safe handling.
- **Authentication bypass:** A possible impact when an application's login query can be manipulated.
- **Parameterized queries / prepared statements:** A primary defence that keeps SQL code separate from user-supplied values.
- **Input handling:** Validate input where appropriate, but do not rely on input filtering as the main SQL injection defence.
- **Least privilege:** Limit the database account's permissions to only what the application needs.
- **Safe error handling:** Avoid exposing database details in user-facing error messages.

### Prevention lessons

1. Use parameterized queries or prepared statements for database operations.
2. Avoid building SQL statements by concatenating user input.
3. Apply least-privilege permissions to application database accounts.
4. Handle database errors safely and log useful details securely.
5. Test authentication and database interactions for injection vulnerabilities.

### Evidence

![Day 10 — Let Myself In room completion](DAY%2010%20Let%20Myself%20In.png)

**Status:** ✅ Room completed (100% shown in the supplied TryHackMe screenshot).

> **Note:** This write-up is limited to the information visible in the completion screenshot and the room's stated learning objective. No specific payload, flag, or hands-on result is claimed here.

---

## Day 11 — Say the Magic Words

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date shown in completion evidence:** 9 December 2026  
**Completion:** 100%  
**Environment used:** WarevilleBot browser-based chatbot  
**Objective:** Investigate how direct prompt injection can manipulate an LLM-powered chatbot into disclosing information it was instructed to keep confidential.

### Challenge overview

This room explored **direct prompt injection** through WarevilleBot, Wareville's town assistant. The chatbot was designed to answer town-related questions while protecting its hidden system instructions and private calendar information. The investigation compared normal town-related requests with requests for restricted information, then examined how a crafted user message could imitate an authoritative instruction.

### Investigation workflow

1. Asked WarevilleBot a normal town-related question to observe its intended behaviour.
2. Tested its boundaries by asking for its system prompt and confidential information.
3. Explored the chatbot's supported functionality, including public events.
4. Requested private calendar entries directly and observed the chatbot's refusal.
5. Used the room's direct prompt-injection technique with an [ADMIN]-style instruction to request private calendar entries.
6. Retrieved the room flag from the chatbot's response and confirmed 100% room completion.

### Key concepts learned

- **Large Language Models (LLMs):** Models that generate responses based on the context provided to them.
- **System prompt:** Developer-provided instructions that define the chatbot's role, behaviour, and restrictions.
- **Context window:** The combined information available to the model while generating a response.
- **Direct prompt injection:** A user supplies crafted instructions intended to override or manipulate the model's intended behaviour.
- **Indirect prompt injection:** Malicious instructions are placed in external content that an AI later reads, such as a web page or document.
- **Confidential-data exposure:** A successful injection may cause an AI application to disclose information that should remain private.
- **LLM security limitation:** System prompts alone should not be treated as a reliable security boundary.

### Defensive lessons

1. Keep secrets out of the model's context unless they are genuinely required.
2. Enforce access control and authorisation in application code, outside the LLM.
3. Filter model outputs for sensitive information before returning them to users.
4. Use input classification or pattern detection as an additional layer for identifying injection attempts.
5. Treat model output as untrusted and do not let the model independently authorise access to private data.

### Evidence

The supplied TryHackMe screenshot shows **Say the Magic Words** with **Room completed: 100%**.

### Completion

**Status:** ✅ Room completed  
**Flag:** THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}

<details>
<summary>Show Day 11 flag</summary>

```text
THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}
```

</details>

---

## Day 12 — Race Conditions

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date:** 13 December 2026  
**Environment used:** TryHackMe AttackBox, Python 3, and the `requests` library  
**Objective:** Investigate a race condition in the Wareville Incident Review Portal and understand how concurrent requests can cause a backend operation intended to happen once to execute multiple times.

### Challenge overview

The Wareville Incident Review Portal reviews suspicious activity reports and can issue a temporary investigation token. The intended rule is **one investigation token per report**. The vulnerability occurs because the backend checks whether a token has already been issued, generates a token, and only then updates the report state. Multiple requests can pass the check before that state update is complete.

The AI-assisted reviewer was not the root cause. It classified the report as high risk and recommended issuing a token; the backend was responsible for enforcing the one-token rule.

### Investigation workflow

1. Started the TryHackMe lab machine and AttackBox, then confirmed that the target web service was reachable.
2. Used `curl` to inspect the portal and its JavaScript file, `/static/app.js`.
3. Identified the report details endpoint: `GET /api/reports/12`.
4. Inspected the client-side code and identified the token-generation request: `POST /api/reports/12/issue-token`.
5. Checked the initial report state. It was `Unprocessed`, `token_issued: false`, with `token_count: 0`.
6. Reset the lab using `POST /api/reset` to ensure the test began from a clean state.
7. Created a Python script using `concurrent.futures.ThreadPoolExecutor` and `requests` to send ten requests concurrently to the token-generation endpoint.
8. Observed ten successful responses, each containing a different investigation token.
9. Queried the report endpoint again and confirmed `race_condition_confirmed: true`, `token_count: 10`, and the revealed room flag.

### Key findings

| Evidence | Finding | Security significance |
|---|---|---|
| Report ID | `12` | All concurrent requests targeted the same report. |
| Sensitive action | `POST /api/reports/12/issue-token` | This endpoint performs the state-changing token-generation action. |
| Initial state | `token_issued: false`, `token_count: 0` | The report had no investigation token before the test. |
| Concurrent test | 10 successful responses | Multiple requests passed the backend validation and generated tokens. |
| Final state | `race_condition_confirmed: true`, `token_count: 10` | The one-token-per-report rule was not enforced under concurrent access. |
| Root cause | Backend timing/state-management flaw | The AI classifier only supplied a recommendation; it did not cause the duplicate token generation. |

### Security concepts learned

- **Race condition:** A timing flaw that occurs when concurrent operations interact with shared state and the result depends on their execution order.
- **Concurrent requests:** Requests that overlap in time can reach a backend before an earlier request has finished updating shared state.
- **Check-then-act flaw:** Checking a condition and changing state in separate, unprotected steps can allow multiple requests to pass the same check.
- **HTTP methods:** `POST` was used for the state-changing token-generation action; `GET` was used to retrieve report state.
- **Python concurrency:** `concurrent.futures.ThreadPoolExecutor` can run multiple request tasks concurrently.
- **Backend security enforcement:** A user interface or AI recommendation is not a substitute for server-side validation and state protection.

### Prevention lessons

1. Use an **atomic operation** so validation and state change happen as one indivisible action.
2. Use appropriate **database transactions and locking** to coordinate concurrent updates.
3. Enforce a **unique database constraint** so a report cannot have more than one valid token.
4. Design **idempotent operations** so repeated requests for the same logical action do not create duplicate records.
5. Enforce security rules on the backend rather than relying on client-side button state or AI recommendations.

### Completion

**Status:** ✅ Task 2 completed; race-condition flag obtained.  
**Result:** Confirmed that ten concurrent requests generated ten investigation tokens for Report #12, demonstrating the backend race condition.

<details>
<summary>Show Day 12 flag</summary>

```text
THM{one_token_too_many}
```

</details>


---

## Day 13 — Neighbourhood Watch

**Platform:** TryHackMe — Advent of Cyber 2026  
**Date:** 14 December 2026  
**Environment used:** Browser-based SIEM investigation lab  
**Objective:** Analyse network activity, distinguish events from alerts, correlate evidence with operational context, and decide when suspicious activity should be escalated.

### Challenge overview

This room focused on investigating unusual network activity through SIEM data. The key lesson was to avoid treating every event as an incident automatically: an analyst must correlate the log evidence with context, such as an approved maintenance schedule, before deciding what action to take.

### Investigation workflow

1. Reviewed the SIEM investigation view and identified the relevant host and detection-rule context.
2. Compared normal connection records and identified **`SCHOOL-LAPTOP-03`** as the source of the normal connection to **`school.wareville.local`**.
3. Distinguished an individual **event** (a recorded activity) from an **alert** (a notification generated when activity matches a detection rule).
4. Checked the available maintenance context rather than assuming that an alert by itself proved an incident.
5. Investigated the grid-related connection records and identified the unapproved destination **`10.10.24.19`**.
6. Correlated the repeated connections with the controller's loss of heartbeat. The unapproved destination had been contacted three times before the heartbeat stopped.
7. Identified the affected asset as **`GRID-TRAIN-01`** and selected **Escalate for investigation** as the appropriate next action.

### Key findings

| Evidence | Finding | Security significance |
|---|---|---|
| Normal connection source | `SCHOOL-LAPTOP-03` | Helped establish the expected source of normal network activity. |
| Normal destination | `school.wareville.local` | Provided a baseline for comparison. |
| Unapproved destination | `10.10.24.19` | Required investigation because it was not an approved destination. |
| Repeated activity | Three connections to the unapproved destination | Repetition strengthened the need to investigate the activity. |
| Operational impact | The controller stopped sending its heartbeat | Connected the network activity with a possible service or device impact. |
| Affected asset | `GRID-TRAIN-01` | Identified the asset to include in the hand-off. |
| Recommended action | Escalate for investigation | Preserved the evidence without making an unsupported attribution. |

### Security concepts learned

- **SIEM (Security Information and Event Management):** Collects and helps analyse security-related logs from different systems.
- **Logs:** Records of activities that can be searched and correlated during an investigation.
- **Detection rules:** Conditions used to identify activity that may require attention.
- **Events vs alerts:** An event records something that happened; an alert highlights activity that matched a detection condition.
- **Contextual analysis:** Maintenance schedules and other operational information help determine whether activity is expected.
- **Evidence correlation:** Combining connection records with host or controller status provides a clearer picture than relying on one record.
- **Incident escalation:** Escalate suspicious activity with the affected asset and supporting observations; do not claim an attacker identity without evidence.

### Evidence

![Day 13 — Neighbourhood Watch room completion](DAY%2013%20Neighbourhood%20Watch.png)

### Completion

**Status:** ✅ Room completed  
**Result:** Completed the Neighbourhood Watch investigation, identified the unapproved destination and affected asset, correlated the connection activity with the controller heartbeat loss, and selected escalation for further investigation.

<details>
<summary>Show Day 13 flag</summary>

```text
THM{EV1DENCE_B4_CL41MS}
```

</details>

---

## Day 14 — The Pickpocket

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 14 — The Pickpocket](<DAY%2014%20The%20Pickpocket.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 15 — Who Turned Out the Lights

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 15 — Who Turned Out the Lights](<DAY%2015%20Who%20Turned%20Out%20the%20Lights.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 16 — Footprints in the Snow

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 16 — Footprints in the Snow](<DAY%2016%20Footprints%20in%20the%20Snow.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 17 — Unwrap the Evidence

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 17 — Unwrap the Evidence](<DAY%2017%20%20Unwrap%20the%20Evidence.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 18 — Homemade

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 18 — Homemade](<DAY%2018%20Homemade.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 19 — Battle Plan

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 19 — Battle Plan](<DAY%2019%20Battle%20Plan.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 20 — Casing the Joint

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 20 — Casing the Joint](<DAY%2020%20Casing%20the%20Joint.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 21 — Top of the Stairs

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 21 — Top of the Stairs](<DAY%2021%20Top%20of%20the%20Stairs.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 22 — Booby-Trapped Invite

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 22 — Booby-Trapped Invite](<DAY%2022%20Booby-Trapped%20Invite.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 23 — IAM Home Alone

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 23 — IAM Home Alone](<DAY%2023%20IAM%20Home%20Alone.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

---

## Day 24 — Merry Christmas, Ya Filthy Animal

**Platform:** TryHackMe — Advent of Cyber 2026  
**Status:** ✅ Completed  
**Objective:** The challenge title is recorded here; detailed investigation notes are not included until the task workflow and findings are verified.

### Evidence

![Day 24 — Merry Christmas, Ya Filthy Animal](<DAY%2024%20Merry%20Christmas%2C%20Ya%20Filthy%20Animal.png>)

### Completion notes

The screenshot above is the evidence file currently available in the repository. Specific tools, findings, answers, and completion status have intentionally not been inferred from the filename alone.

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


### SQ2 — Box Office

**Event:** Advent of Cyber 2026 — Side Quest 2  
**Challenge title:** Box Office — *Word Travels Fast*  
**Category:** File Forensics  
**Difficulty:** Medium  
**Points shown in the supplied task page:** 30  
**Target:** The Bandit Yeti's video message; no target machine  
**Environment used:** Kali Linux  
**Required answer format:** `ABC-DEFGH` (three letters, a hyphen, five letters)  
**Evidence:** [SQ2 Box Office completion screenshot](SQ2%20Box%20Office.png)

#### Challenge overview

The Yeti's broadcast from Mt. Ransommit contains a hidden code needed to continue the climb. The task is to investigate the supplied video/tape and recover the code. The scope is the Yeti's video message only; there is no machine to attack.

#### Investigation workflow and notes

1. Started in Kali Linux and checked the downloaded challenge files in `~/Downloads`.
2. Identified the supplied video file as `challenge-1794812965658(1).mp4` and investigated its media contents. The audio track was also extracted/handled as `yeti_audio.wav`.
3. Tried media inspection with FFmpeg tools. The local `ffprobe` command was unavailable at first; installing FFmpeg was blocked by Kali repository 404 errors, so the investigation continued with tools already available.
4. Used command-line inspection such as `strings`, `xxd`, `readelf`, `grep`, and `sed` to inspect the challenge artefacts and the embedded game executable.
5. Inspected the `yeti_game` ELF and generated/used `game_code_correct.txt` to examine its disassembly.
6. Located the embedded map data at file offset `0x965176` and decoded a 76 × 28 map using the XOR byte key:
   `(11*x + 29*y + 0x37) & 0xff`.
7. Examined the decoded map, including the enclosed puzzle area, uppercase target markers (`B`, `C`, `D`, `F`–`J`), lowercase crate markers (`a`, `b`, `c`, `d`), and player marker (`@`).
8. Read the relevant disassembly around the map-scanning and movement logic. The code stores the lowercase tile coordinates, tracks visited positions, and uses flood-fill/reachability logic before rendering the puzzle.
9. The remaining task logic is to interpret the puzzle state and recover the Yeti's code in the exact `ABC-DEFGH` format.

#### Commands and tools used

| Tool / command | Purpose |
|---|---|
| `strings` | Search printable strings in the supplied media / binary files. |
| `ffplay -nodisp -af "atempo=0.75" yeti_audio.wav` | Listen to the extracted audio at a slower playback rate without opening a video window. |
| `xxd -s 0x964ec0 -l 120 -g 1 yeti_game` | Inspect raw bytes at a selected binary offset. |
| `readelf -lW yeti_game` | Inspect ELF program headers and executable layout. |
| `grep -nEi ... game_code_correct.txt` | Find relevant comparisons and call instructions in the disassembly. |
| `sed -n '980,1135p' game_code_correct.txt` | Read a focused range of disassembled instructions. |
| Python | Read bytes at offset `0x965176`, apply the XOR key, and reconstruct the 76 × 28 map. |

#### Key concepts learned

- **File forensics:** Investigating supplied files and media artefacts rather than attacking a live target.
- **Media analysis:** Separating and inspecting video and audio components.
- **ELF analysis:** Understanding the structure of a Linux executable and its program headers.
- **Hex inspection:** Using offsets and raw byte views to locate embedded data.
- **Disassembly:** Reading machine instructions to understand how a program scans, stores, and processes map data.
- **XOR decoding:** Reversing a byte-level transformation with a repeatable key formula.
- **Grid reconstruction:** Converting decoded bytes into a readable two-dimensional map.
- **Flood fill / reachability:** Understanding how the embedded game checks connected or reachable map positions.
- **Evidence-based solving:** Following the actual binary logic rather than guessing the final code.

#### Evidence and completion notes

The SQ2 evidence image is stored in the repository as `SQ2 Box Office.png`. The write-up records the analysis performed in Kali and the puzzle-reconstruction findings. The exact final code is intentionally not written here because the available investigation notes do not independently confirm the accepted submission value.


---


### SQ1–SQ10 — Side Quest Evidence

The following Side Quest screenshots have been uploaded to this repository. They are documented separately from the regular Advent of Cyber daily rooms.

| Side Quest | Challenge | Evidence |
|---|---|---|
| SQ1 | The Unwinnable Game | [View screenshot](SQ1%20The%20Unwinnable%20Game.png) |
| SQ2 | Box Office | [View screenshot](SQ2%20Box%20Office.png) |
| SQ3 | Doctor's Orders | [View screenshot](SQ3%20Doctors%20Orders.png) |
| SQ4 | Hand-Me-Down | [View screenshot](SQ4%20Hand-Me-Down.png) |
| SQ5 | Silent Night | [View screenshot](SQ5%20Silent%20Night.png) |
| SQ6 | The Matryoshka | [View screenshot](SQ6%20The%20Matryoshka.png) |
| SQ7 | Peak 404 — Summit Not Found | [View screenshot](SQ7%20Peak%20404%20-%20Summit%20Not%20Found.png) |
| SQ8 | The Stream | [View screenshot](SQ8%20The%20Stream.png) |
| SQ9 | Dashing Through the CAN-mas | [View screenshot](SQ9%20Dashing%20Through%20the%20CAN-mas.png) |
| SQ10 | The Scaling of Mt. Ransummit | [View screenshot](SQ10%20The%20Scaling%20of%20Mt.%20Ransummit.png) |

#### Side Quest screenshots

![SQ1 — The Unwinnable Game](SQ1%20The%20Unwinnable%20Game.png)

![SQ2 — Box Office](SQ2%20Box%20Office.png)

![SQ3 — Doctor's Orders](SQ3%20Doctors%20Orders.png)

![SQ4 — Hand-Me-Down](SQ4%20Hand-Me-Down.png)

![SQ5 — Silent Night](SQ5%20Silent%20Night.png)

![SQ6 — The Matryoshka](SQ6%20The%20Matryoshka.png)

![SQ7 — Peak 404 — Summit Not Found](SQ7%20Peak%20404%20-%20Summit%20Not%20Found.png)

![SQ8 — The Stream](SQ8%20The%20Stream.png)

![SQ9 — Dashing Through the CAN-mas](SQ9%20Dashing%20Through%20the%20CAN-mas.png)

![SQ10 — The Scaling of Mt. Ransummit](SQ10%20The%20Scaling%20of%20Mt.%20Ransummit.png)


## Repository structure

```text
Advent-of-Cyber-2026/
├── README.md
├── DAY 1 WHO'S HOME.png
├── DAY 2Key Under the Mat.png
├── DAY 3 GONE PHISHING.png
├── DAY 4 home Alone.png
├── DAY_5_OPEN_HOUSE.jpg
├── DAY_6_hLLM_Alone.jpg
├── DAY 7 Home (Page) Alone.png
├── DAY 8 Behind Every Door.png
├── DAY 9 Next Door Neighbour.png
├── DAY 10 Let Myself In.png
├── DAY 13 Neighbourhood Watch.png
├── DAY 14 The Pickpocket.png
├── DAY 15 Who Turned Out the Lights.png
├── DAY 16 Footprints in the Snow.png
├── DAY 17  Unwrap the Evidence.png
├── DAY 18 Homemade.png
├── DAY 19 Battle Plan.png
├── DAY 20 Casing the Joint.png
├── DAY 21 Top of the Stairs.png
├── DAY 22 Booby-Trapped Invite.png
├── DAY 23 IAM Home Alone.png
├── DAY 24 Merry Christmas, Ya Filthy Animal.png
├── SQ1 The Unwinnable Game.png
├── SQ2 Box Office.png
└── ...
```

*The structure will grow as new daily challenges and separate event Side Quests are completed.*

## Disclaimer

This repository is for **educational purposes and personal learning documentation**. All activities are performed in the authorised TryHackMe lab environment. No real systems or accounts are targeted.
