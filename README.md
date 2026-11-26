# Password Strength Checker

A Python CLI that scores password strength using **entropy math, policy compliance, and leaked-password checks**, then gives actionable feedback. Zero third-party dependencies.

## Features
- **Policy engine**: configurable length, upper/lower, digits, special characters
- **Entropy**: raw `H = L x log2(N)`, Shannon entropy, and a *pattern-adjusted effective entropy* that penalises repeats, sequences, keyboard walks, dictionary words, leetspeak (`p@ssw0rd`) and year suffixes
- **Leak checks**: built-in common list, optional wordlist (`--wordlist rockyou.txt`), optional Have I Been Pwned lookup (`--hibp`) using the **k-anonymity** range API (only a 5-char SHA-1 prefix leaves the machine)
- **Classification**: Weak (<40 bits) / Moderate (40-60) / Strong (60-80) / Exceptional (80+); breached passwords are always Weak, and policy failures cap the rating at Moderate
- **Crack-time estimate** under an offline fast-hash attacker model (10^10 guesses/sec)
- `--json` output for integration with other tooling

## Usage
```bash
python password_checker.py                          # hidden prompt (recommended)
python password_checker.py --hibp --wordlist rockyou.txt
python password_checker.py --min-length 14 --json
python -m unittest -v                               # run tests
```

## Design decisions / threat model
- Passwords are read via `getpass`, never logged or written to disk.
- Entropy is an *estimate*. Real-world strength depends on how an attacker guesses (wordlists + rules), so the tool subtracts bits for predictable structure.
- Length beats complexity (aligned with NIST SP 800-63B): long passphrases are rewarded, and arbitrary composition rules are only one signal among several.
- SHA-1 is used **only** because the HIBP API requires it, not for storage.

## Known limitations
- The built-in dictionary is small. A passphrase of ordinary words is over-rated unless you supply a large wordlist (`--wordlist`); with 4 random common words the real entropy is about 4 x 13 = 52 bits.
- Doesn't detect personal info (names, birthdays) or reused passwords.

## Pictures -
<img width="1913" height="898" alt="p1" src="https://github.com/user-attachments/assets/d84772d7-a3ef-4718-9918-dafddb5ed33b" />
<img width="1916" height="1009" alt="p2" src="https://github.com/user-attachments/assets/3f1d5586-9d45-43ab-895d-c79407c0b965" />



## Author
K Bhavani 
Linkedin- www.linkedin.com/in/bhavani-k-692a463a0
