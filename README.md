# Cyber Journey

## Goal

Learn cyber security and get a job in the field within six months.

- **Date started:** December 12, 2026
- **Target date:** June 12, 2027

# Week 1, Day 2: How Computers Work

**Date:** 13 December 2026

## Hardware, software and firmware
- **Hardware:** the physical parts of a computer, such as the keyboard, hard drive and CPU.
- **Software:** programs and instructions that run on the hardware, such as apps and the operating system.
- **Firmware:** software stored permanently on a hardware chip. An example is the BIOS/UEFI, which starts the computer before Windows loads.

## The core components

| Part | What it does | Keeps data when power is off? |
|---|---|---|
| **CPU** | Executes instructions and does calculations | No |
| **RAM** | Holds the programs and data that are running right now. It is fast. | **No** |
| **Storage (HDD/SSD)** | Holds files and programs for the long term | **Yes** |
| **Motherboard** | Connects all the parts together | n/a |

**Security link:** RAM loses everything when power is cut. If someone pulls the plug on an infected machine, any malware and evidence that existed only in RAM is lost. This is why investigators capture RAM first. Storage keeps its data, which means it keeps evidence, but it also keeps malware that can survive a restart.

## What an operating system does
The OS manages the computer. Its jobs include:
- running **processes**
- managing **memory**
- storing and finding **files**
- controlling **users and permissions**

## What happens when I double-click an app
1. The OS loads the app from **storage** into **RAM**.
2. The **CPU** reads the instructions from RAM and executes them.
3. The running program becomes a **process**.

## Process vs service
- **Process:** a program that is running.
- **Service:** a program that runs in the background without the user having to open it.

## Binary to decimal

Computers use only 0 and 1 (binary, or base 2). Each position is worth double the one on its right. For one byte (8 bits), the place values are:

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|

**Method:** write the place values above the bits, find the bits that are 1, and add their place values. Always read straight down the column.

**Example:** 00001011 has 1s under 8, 2 and 1. So 8 + 2 + 1 = **11**.

Other examples I solved:
- 00000110 = 6
- 00010001 = 17
- 01100100 = 100
- 11111111 = 255 (the biggest value one byte can hold)

## Decimal to binary

**Method:** go from 128 down to 1. At each place value, ask: does it fit into what I still owe? If yes, write **1** and subtract it. If no, write **0**. Stop subtracting when I owe 0. All the remaining places get 0.

| Number | Binary | Check |
|---|---|---|
| 9 | 00001001 | 8 + 1 |
| 20 | 00010100 | 16 + 4 |
| 25 | 00011001 | 16 + 8 + 1 |
| 40 | 00101000 | 32 + 8 |
| 150 | 10010110 | 128 + 16 + 4 + 2 |
| 200 | 11001000 | 128 + 64 + 8 |

**Mistakes I made and fixed:**
- I wrote the digits in reverse order. The first digit on the left must be the 128 place.
- I misread which column a 1 sat under. The fix is to put the place values directly above the bits.
- I stopped too early on 25 and forgot the last 1. I must keep going until I owe 0.

**Why this matters:** an IPv4 address like `192.168.1.10` is four bytes, each from 0 to 255. In binary, 192 is 11000000. I will use this for IP addressing and subnetting.

## The `salary.pdf.exe` trick
- Windows reads only the **last** extension to decide the file type. Here that is `.exe`, so it is a **program**, not a PDF.
- The `.pdf` part is fake. It is there to fool the person reading the name.
- Windows hides known file extensions by default, so the user only sees `salary.pdf`.

**How to avoid being fooled:**
1. Turn on **File name extensions** in File Explorer.
2. Check the sender and the email header before opening a file.
3. Be suspicious of any file with two extensions.
# Week 1, Day 4: Common Threats and Attacks

**Date:** 15 December 2026

## Revision: Days 1 to 3
- **CIA triad:**
  - **C = Confidentiality:** only authorized people can see the data. Example: a hacker gets into my email.
  - **I = Integrity:** data stays accurate and unaltered. Example: a hacker changes my account details.
  - **A = Availability:** systems and data are usable by all authorized users when needed. Example: a hacker locks me out of my social media account.
- **Threat:** something that can cause harm. **Vulnerability:** a weakness.
- **True positive:** a real attack, and an alert fired.
- **False positive:** no attack, but an alert fired.
- **False negative:** a real attack, but no alert fired. It is the most dangerous because nobody investigates.
- **Switch:** connects devices inside one LAN and sends data only to the device that needs it. **Router:** connects different networks.
- **DNS:** computers use IP addresses to find each other, but humans remember names, so DNS turns names into IP addresses.
- **Binary:** put the place values (128 64 32 16 8 4 2 1) above the bits and read straight down. Examples: 00010100 = 20, and 45 = 00101101.

## Malware (malicious software)

| Type | What it does |
|---|---|
| **Virus** | Attaches to a file and spreads when the file is opened or shared. It needs a human action. |
| **Worm** | Spreads by itself across a network. It needs no human action. |
| **Trojan** | Looks useful but is actually harmful. It carries the malware inside, like `salary.pdf.exe`. |
| **Ransomware** | Locks (encrypts) files and demands payment to release them. It hits **availability**. Modern ransomware often steals data first, so confidentiality is hit too. |
| **Spyware / keylogger** | Secretly records activity or keystrokes. |
| **Botnet** | Many infected devices controlled remotely by an attacker. |

## Social engineering
Social engineering is when attackers manipulate **people**, not computers, to get what they want. They use fear, urgency, trust and greed.

- **Phishing:** fake emails. Example: "your account is blocked, click this link".
- **Smishing:** fake SMS. Example: the fake GTBank "account blocked" message.
- **Vishing:** fake voice calls. Example: a fake bank agent asking for my OTP.
- **Spear phishing:** phishing aimed at one specific person.
- **Pretexting:** inventing a believable story, like "I'm from IT, give me your password".
- **Business email compromise (BEC):** pretending to be a boss or supplier to get money sent to the wrong account.

**Example:** an email that looks like it comes from the boss says "send ₦2 million to this new account". This is **BEC**, and it threatens **integrity**, because the payment instruction is false and can't be trusted.

**Defence:** verify the request through a separate channel, such as calling the boss on a known number. Never use the contact details inside the suspicious message.

## Password attacks
- **Brute force:** trying every possible password.
- **Dictionary attack:** trying common passwords like `123456` and `password`.
- **Credential stuffing:** an attacker takes username and password pairs leaked from one breached site and tries them on many other sites.
- **Password spraying:** trying one common password against many accounts.

**Why reusing passwords is dangerous:** one breach opens many accounts, because the same password already works everywhere I used it. My **email** is the most important account, since password resets for my other accounts go to it.

## Network and web attacks (preview)
- **DoS / DDoS:** flooding a service so real users can't reach it (availability).
- **Man-in-the-middle:** sitting between two parties to read or change their traffic, common on public Wi-Fi.
- **Spoofing:** faking an identity (an email sender, an IP address or a MAC address).
- **SQL injection** and **XSS:** web attacks I will practise safely on legal labs in Month 3.

## Multi-factor authentication (MFA)
MFA asks for two or more **different kinds** of proof when I log in:
- something I **know** (password)
- something I **have** (an app code on my phone)
- something I **am** (fingerprint or face)

If a hacker steals my password, they still can't log in, because they don't have my phone. App-based codes are safer than SMS codes, because SMS can be intercepted or SIM-swapped.

## How to stay safer
1. Turn on **MFA** on important accounts.
2. **Never reuse passwords.** Use a different one for every account.
3. Use **long passwords or passphrases**. Length matters more than complexity. For example, four or five random words, at least 14 characters.
4. Don't click links in unexpected messages. Verify through another channel.
5. Keep my phone and computer updated.
6. Back up important files (a corrective control against ransomware).
7. Use a password manager.

## Attacks and the CIA triad

| Attack | Mainly hits |
|---|---|
| Phishing that steals a password, spyware | Confidentiality |
| Tampering with records, BEC | Integrity |
| Ransomware, DDoS | Availability |

## Hands-on tasks (my results)
- **haveibeenpwned result for my email:** 0 breaches found (not found in known breaches). This does not guarantee safety, so I still use unique passwords.
- **Password plan:** done. Each important account gets a different, long password.
- **Bitwarden (password manager):** installed.
- **VirusTotal scan of https://www.wikipedia.org:** 0 out of 93 security vendors flagged it as malicious, so it is clean. Status 200 (page loaded normally), content type text/html, IP 208.80.153.224. Some vendors showed "Unrated", meaning they had no data on it, not that it was bad. VirusTotal is one piece of evidence and not a guarantee.

## What I learned from the VirusTotal report
- Read the **summary score** first (0 / 93).
- A **status code 200** means the server answered normally.
- "Unrated" means no opinion from that vendor, not "bad".
- Check the **IP**, the **final URL** and the **community comments** for extra context.

## Mistakes I fixed today
- A = **Availability**, not "accessibility".
- A **worm** spreads by itself. A **virus** needs a human action.
- **Credential stuffing** uses leaked username and password pairs, not just personal details.
- Write "business email compromise", not "bca".
- A **false negative** is a real attack with **no** alert, not an alert.

## Hands-on tasks completed
- Checked my system information with `msinfo32`.
- Looked at running processes and performance in Task Manager.
- Turned on file name extensions in File Explorer.
- Practised binary conversion by hand.
# Week 1, Day 5: Terminal, SSH and My First Linux Lab

**Date:** 16 December 2026

## Revision: Days 1 to 4
- **CIA triad:** Confidentiality (only authorized people can see the data), Integrity (data stays accurate and unaltered), Availability (usable by all authorized users when needed).
- **Virus vs worm:** a virus attaches to a file and needs a human action to spread. A worm spreads by itself.
- **Binary:** put the place values (128 64 32 16 8 4 2 1) above the bits and read straight down.
  - `00011010` = 16 + 8 + 2 = **26**
  - 70 = 64 + 4 + 2 = `01000110`
- **DNS (Domain Name System):** humans use names, but computers use IP addresses, so DNS turns names into IP addresses.

## The terminal
A terminal is where I type commands to the computer. Security people use it because it is fast, it can be scripted, and on many servers it is the only option.

## SSH
- **SSH** means **Secure Shell**. It lets me log in to another computer over the network and type commands there.
- It is **encrypted**, so the data cannot be read while it travels. Older tools like Telnet sent everything, even passwords, as plain text.
- SSH normally uses **port 22**. The Bandit practice server uses **port 2220**.
- Command I used:

```
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- When I typed a password, nothing appeared on screen. That is normal.
- The first time I connected, my computer asked if I trusted the server. It remembers the server after that.

## Prompt breakdown
`bandit0@bandit:~$`
- `bandit0`: the user I am logged in as
- `bandit`: the machine's name
- `~`: my home folder
- `$`: a normal user (a `#` would mean the root user)

## DNS in action
I ran `nslookup bandit.labs.overthewire.org`. DNS turned the name into the IP address `13.63.111.222`. My DNS server was `192.168.43.1`, which is different from the one on Day 3 (`192.168.18.1`), because I was on a different network. My IP changes between networks, but my MAC address stays the same.

## Commands I used

| Command | What it does |
|---|---|
| `pwd` | Shows where I am (my current folder) |
| `ls` | Lists files in the current folder (hides names that start with a dot) |
| `ls -la` | Lists **all** files, including hidden ones, with details |
| `cd foldername` | Moves into a folder |
| `cat filename` | Prints what is inside a file |
| `clear` | Clears the screen |
| `exit` | Logs out of the server |
| Ctrl + C | Stops a running command |

**What `-a` and `-l` mean:**
- `-a` = **all**: shows hidden files too
- `-l` = **long**: shows details about each item (owner, size, permissions, date)

## Bandit levels I solved (no passwords here)

**Level 0:** I used `cat readme` to read a file that held the next password.

**Level 1: the file called `-`**
- `cat -` seemed to freeze. It was not broken. To Linux, a lone `-` is a special symbol meaning "read from the keyboard", so `cat` was waiting for me to type something.
- I stopped it with **Ctrl + C**.
- The fix was `cat ./-`. The `./` means "in this folder", so the dash is read as a file name.

**Level 2: spaces in the file name**
- The file was `--spaces in this filename--`.
- `cat spaces in this filename` failed with four errors, because the shell treats a space as a **separator**, so it looked for four separate files.
- The fix was `cat "./--spaces in this filename--"`. The quotes group the words into one name, and the `./` stops the leading dashes being read as an option.

**Level 3: the hidden file**
- Plain `ls` showed an empty folder (`inhere`), because it hides names that start with a dot.
- `ls -la` revealed a hidden file called `...Hiding-From-You`.
- I read it with `cat ./...Hiding-From-You`.

I stopped at Level 4 because I lost a password. I can rebuild the chain at any time, because Level 0's password is public.

## Security links
- Attackers abuse the same shell behaviour that confused me. **Command injection** attacks sneak spaces, quotes and dashes into places a program did not expect.
- **Hidden files** (names that start with a dot) are a common place for settings, secrets and sometimes malware. Analysts look for them on purpose.
- The commands I typed would appear in the server's **logs**, which a SOC analyst reads to see who did what and when.
- Wireless connections can drop. My SSH login failed once with "connection closed", and I fixed it by trying again.

## Password and screenshot habits
- Passwords must **not** go on GitHub or in chat.
- A public GitHub repo can be read by anyone, and attackers run **automated tools** that scan GitHub for leaked passwords and keys, often within minutes.
- Deleting the file later does not fully fix it, because GitHub keeps the history. A leaked real password must be **changed immediately**.
- Before sending a screenshot, check that no passwords are visible. Use `clear` first.
- Write each password in a safe place the moment I find it. Real passwords belong in **Bitwarden**.

## Ethics
I only run commands against systems I own, labs built for practice (like Bandit), or systems where I have written permission. Running them on a server I do not own is illegal and unethical, even if I mean no harm.

## Mistakes I fixed today
- Bandit uses port **2220**, not 22.
- `l` shows details, and `a` shows hidden files. They do not show a file's content. Only `cat` does that.
- I should copy passwords carefully and save them straight away.
- Write sentences in my own words, not copied.
