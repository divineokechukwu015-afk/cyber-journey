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

## Hands-on tasks completed
- Checked my system information with `msinfo32`.
- Looked at running processes and performance in Task Manager.
- Turned on file name extensions in File Explorer.
- Practised binary conversion by hand.
