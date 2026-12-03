# Day 02 — Building a Strong Password

**Platform:** TryHackMe — Advent of Cyber 2026  
**Challenge activity:** Password Security / The Spare Key  
**Status:** 🟡 In progress  
**Environment used:** Browser-based interactive challenge

## Challenge overview

This challenge demonstrates how weak and reused passwords can expose multiple accounts, how multi-factor authentication adds another layer of protection, and how a password manager can help create and store unique passwords.

## What I learned

### 1. Common password-guessing techniques

- Attackers may try common passwords and dictionary words first.
- They may combine names, pets, teams, places, or other public information with dates and numbers.
- Predictable character substitutions (for example, replacing letters with similar-looking symbols) do not make a weak password reliably strong.
- Long, unpredictable passwords made from unrelated words are harder to guess.

### 2. Targeted password guessing and public information

The challenge showed how details shared in public posts—such as a pet's name, age, interests, or location—can become clues for targeted password guesses.

**Lesson:** Avoid using personal details that other people can discover when creating passwords.

### 3. Password reuse and credential stuffing

The simulated breach exposed one email/password pair. The same leaked credentials were then tried on other services. This is called **credential stuffing**.

- Reusing a password can let one website breach affect other accounts.
- A different password may stop the same leaked credential from working, but relying on accidental differences is not a complete security strategy.
- Email accounts are especially important because access to an inbox may help an attacker use password-reset links for other services.

### 4. Multi-Factor Authentication (MFA)

CloudDrive accepted the correct password but required a second verification code sent to the account owner's phone.

**Lesson:** MFA adds another verification step, so a stolen password alone may not be enough to access an account.

### 5. Password managers

I created the simulated vault for Elf Sam and used its password generator to replace the reused passwords for MailBox, Snapgram, and PizzaGo. NorthBank and ShopMart were already using different passwords.

- A password manager can generate and store a different strong password for every service.
- A master password unlocks the vault.
- The generated password must be set as the account's actual password, not merely generated and left unused.

## Hands-on workflow

1. Reviewed how common, predictable, and personally targeted password guesses work.
2. Observed a credential-stuffing simulation using a password exposed in a mock breach.
3. Saw how MFA blocked access when the second factor was unavailable to the attacker.
4. Created a password-manager vault in the simulation.
5. Generated unique replacement passwords for the accounts marked as reusing the same password.
6. Started the follow-up login test. The final post-change result has not yet been confirmed, so this write-up remains **in progress**.

## Key takeaways

- Use a unique password for every account.
- Prefer long, random passwords or unrelated-word passphrases.
- Do not base passwords on personal information shared publicly.
- Enable MFA wherever it is available.
- Use a password manager to generate and store unique credentials.
- Protect the password manager's master password.

## Evidence

Screenshots from the challenge will be added here as image files in this folder.

## Completion

**Status:** 🟡 In progress  
**Flag:** Not recorded — the challenge completion flag has not yet been shown/verified.

---

[Back to the main Advent of Cyber 2026 README](../README.md)
