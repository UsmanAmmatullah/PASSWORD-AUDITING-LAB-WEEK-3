# PASSWORD-AUDITING-LAB-WEEK-3
Hands-on password auditing lab:extracting PDF hashes and cracking them with John the Ripper(Johnny GUI) and dictionary attacks- Week 3,NetworkWalks Cybersecurity training.


# Password Cracking Lab Report: W3-PM1 & W3-PM2

**Cybersecurity & Ethical Hacking Training | Networkwalks | Week 03**

| | |
|---|---|
| **Pentester Name** | Usman Hammatullahi Kehinde |
| **Program / Batch** | B084 - Networkwalks |
| **Modules completed** | W3-PM1 (Password Cracking with JTR), W3-PM2 (Password Cracking with Networkwalks Tools) |
| **Target file** | `My Locked PDF1.pdf` — a password-protected practice file supplied by Networkwalks as part of the official lab task |
| **Permission secured?** | Yes. This was an authorized training exercise, done entirely on a practice file provided by the course for this purpose, on my own personal/training environment. No third-party, employer, or public system was accessed or targeted. |

---

## 1. Liability Disclaimer

I performed these activities only on a file provided by Networkwalks specifically for this lab exercise, with the explicit purpose of learning how password cracking works. All materials are for education and research purposes only. This was not performed against any real, third-party, or production system. Do not use anything from here to break the law. The instructor, the authors, and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse — including cracking passwords on files or systems you do not own and do not have explicit written permission to test — can lead to criminal charges, heavy fines, and a permanent record.

## 2. Introduction

This report covers Week 3 of my cybersecurity training, which focused on password cracking — specifically, recovering the password of a password-protected PDF file supplied by the course (`My Locked PDF1.pdf`). The goal was to understand how password hashes are extracted from locked files, and how cracking tools attempt to recover the plaintext password from that hash.

Two modules were completed, using two different approaches to reach the same objective:

- **W3-PM1** — using John the Ripper (JTR) and its GUI, Johnny, installed locally on Windows.
- **W3-PM2** — using Networkwalks' own browser-based Hash Calculator and Password Cracker tools, with no local installation required.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| John the Ripper (JTR) | Industry-standard password cracking tool; recovers passwords from hashes |
| Johnny | GUI front-end for John the Ripper |
| onlinehashcrack.com PDF Hash Extractor | Extracts a crackable hash (`$pdf$...`) from a password-protected PDF |
| Networkwalks Hash Calculator | Browser-based tool to extract the hash from a locked PDF |
| Networkwalks Password Cracker | Browser-based dictionary-attack tool to recover the password from the extracted hash |
| Notepad | Used to store the extracted hash in the correct format for Johnny |

## 4. Activities Performed

### 4.1 W3-PM1: Password Cracking with John the Ripper (JTR)

1. Downloaded and installed John the Ripper and the Johnny GUI on my Windows PC from the official Openwall sources.
2. Downloaded the practice file, `My Locked PDF1.pdf`, provided for the lab.
3. Uploaded the PDF to an online PDF hash extractor to generate a crackable hash in the `$pdf$...` format.
4. Copied the hash into Notepad and saved it as `hash1.txt`, making sure the format matched what Johnny expects.
5. Opened Johnny, loaded `hash1.txt` via **Open password file**, and selected **Start new attack**.
6. Johnny ran a dictionary attack against the hash and recovered the password.
7. Opened the PDF with the recovered password to confirm it was correct.

### 4.2 W3-PM2: Password Cracking with Networkwalks Tools

1. Downloaded the same practice PDF from the Networkwalks lab page.
2. Opened the **Networkwalks Hash Calculator** in the browser and uploaded the PDF. It returned the hash value (`$pdf$...`) directly — no installation needed.
3. Copied the full hash value.
4. Opened the **Networkwalks Password Cracker**, pasted the hash, and started the attack.
5. The tool ran through its wordlist and displayed the cracked password once a match was found.
6. Opened the locked PDF using the cracked password to confirm success.

## 5. Risk Analysis / Impact

| # | Observation | Why it matters | Risk Level |
|---|---|---|---|
| 1 | The password was recovered using a standard dictionary/wordlist attack | Weak or common passwords can be cracked quickly once a file's hash is obtained | 🟠 Medium |
| 2 | The hash could be extracted from the PDF without needing the password first | Password-protected documents are only as strong as the password chosen — the protection mechanism itself is well understood and tools to attack it are freely available | 🟠 Medium |
| 3 | Two independent tools (JTR/Johnny and Networkwalks' web tools) both recovered the same password | Demonstrates that cracking a weak password does not require specialized skill or expensive tooling — free, accessible tools are enough | 🟠 Medium |

These findings are from a controlled lab exercise on a file created for this purpose, not a live security assessment.

## 6. Recommendations

1. **Use long, random passwords.** Short, common, or dictionary-based passwords can be cracked in minutes to hours, as this lab demonstrates.
2. **Avoid reusing passwords** across documents, accounts, and services.
3. **Use a password manager** to generate and store strong, unique passwords rather than relying on memorable (and therefore guessable) ones.
4. **Add multi-factor protection where possible**, since file-level password protection alone is not a strong security boundary against a determined attacker with access to the file.
5. **Only test password strength on files/systems you own or have explicit written permission to test.**

## 7. Conclusion

Week 3 of my cybersecurity training covered password cracking from two angles: a locally installed industry-standard tool (John the Ripper / Johnny) and browser-based tools built by Networkwalks for the same purpose. Both approaches reached the same result — recovering the password of a deliberately weak, course-provided practice file — which reinforced a simple but important lesson: password strength is the first and most basic line of defense, and weak passwords undermine it almost immediately once an attacker has access to the file or its hash.

This exercise was completed entirely within an authorized, educational lab environment using a file provided for that purpose by Networkwalks.

## 8. Evidence Collected

Screenshots of each step (tool installation, hash extraction, the attack running, and the successfully opened PDF) are in the [`evidence/`](evidence/) folder.

---

## Author

**Usman Hammatullahi Kehinde**
Cybersecurity Trainee, B084

📌 **Program:** Cybersecurity program at Networkwalks | **Week:** 03 | **Repository:** GitHub
