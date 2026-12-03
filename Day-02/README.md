# Day 02 — Building a Strong Password

**Platform:** TryHackMe — Advent of Cyber 2026  
**Environment used:** Browser-based interactive challenge  
**Objective:** Understand common and targeted password attacks, observe credential stuffing, see how MFA protects accounts, and use a password manager to replace reused passwords.

## Investigation workflow

1. **Explored common password guessing** to understand how attackers use common passwords, dictionary words, names, teams, pets, years, and predictable substitutions.
2. **Tried targeted password guessing** using clues from Elf Maya's public posts, such as personal interests and other profile details.
3. **Observed a simulated credential-stuffing attack** using credentials exposed in a mock breach.
4. **Tested the same leaked credentials across multiple services** and observed that password reuse allowed access to some accounts.
5. **Checked the CloudDrive account** and saw that MFA required a second verification code sent to the account owner's phone.
6. **Created the simulated password-manager vault** and generated unique replacement passwords for the accounts that reused credentials.
7. **Completed the challenge** after applying the password-security lessons.

## Key findings

| Technique / control | What it means |
|---|---|
| Common password guessing | Attackers try widely used passwords and dictionary words. |
| Targeted password guessing | Public information can provide clues for guesses based on a specific person. |
| Credential stuffing | Attackers try username/password pairs exposed in one breach on other services. |
| Password reuse | Reusing one password can allow a breach on one service to affect other accounts. |
| Multi-Factor Authentication (MFA) | A second verification factor can stop access even when the password is known. |
| Password manager | Helps generate and store a unique password for each account. |

The simulated breach credentials worked on some services where the password had been reused. Other services already had different passwords. CloudDrive also required a second verification code, demonstrating how MFA can prevent access with only a stolen password.

## Security concepts learned

- Common, dictionary-based, and targeted password guessing
- Why personal information shared publicly should not be used in passwords
- Credential stuffing and the risks of password reuse
- Why email accounts are high-value targets for attackers
- Multi-Factor Authentication (MFA) as an additional account-protection layer
- Generating and storing unique passwords with a password manager
- Protecting the password manager's master password

## Evidence

![Day 2 — Building a Strong Password challenge evidence](../DAY%202Key%20Under%20the%20Mat.png)

## Completion

**Status:** ✅ Room completed  
**Result:** Completed the password-security challenge and its final activity.

---

[Back to the main Advent of Cyber 2026 README](../README.md)
