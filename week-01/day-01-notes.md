# Week 1, Day 1: What Cybersecurity Is

**Date:** [write today's date]

## What is cybersecurity?
Cybersecurity is protecting systems, networks and data from theft, damage and unauthorized access.

## The CIA Triad

### Confidentiality
Information that is supposed to be secret must stay secret. Only authorized people should be able to see it. When an attacker gets access to data they should not see, confidentiality is broken.

**Nigerian example:** A hacker breaks into a company database and steals customers' names, phone numbers and BVNs.

### Integrity
Data must stay accurate and must not be changed or tampered with by anyone who is not authorized. When data is altered, it can no longer be trusted, and integrity is broken.

**Nigerian example:** Someone gets into a secondary school's system and changes students' records or grades.

### Availability
Systems and data must be usable by authorized users whenever they are needed. When an attacker blocks access, availability is broken.

**Nigerian example:** A DDoS attack takes a bank's mobile app offline so customers cannot make transfers, or a hacker locks users out of their accounts.

## Key vocabulary
- **Asset:** anything valuable that needs protection (data, servers, laptops, reputation).
- **Threat:** anything that could cause harm (a hacker, malware).
- **Vulnerability:** a weakness that can be abused (a weak password, unpatched software).
- **Exploit:** the method or code used to take advantage of a vulnerability.
- **Risk:** the chance that a threat uses a vulnerability, combined with how much damage it would cause.
- **Control:** something that reduces risk (firewall, MFA, backups, training).
- **Incident:** a confirmed or suspected security event that harms, or could harm, confidentiality, integrity or availability.

**Example:** A hacker (threat) guesses a weak password (vulnerability) and takes over an account. The risk was money or data loss.

## Types of controls
- **Preventive:** stops an attack before it happens (firewall).
- **Detective:** spots an attack or problem (SIEM).
- **Corrective:** fixes things after an incident (restoring from backup).

## What is a false positive?
A false positive is an alert that fires but turns out to be harmless.

**Example:** The SIEM alerts on 50 failed logins, but the user simply forgot their password.

**Why it is a problem:** it wastes analyst time and causes alert fatigue, so real attacks can be missed.

Related terms:
- **True positive:** a real attack correctly detected.
- **False negative:** a real attack that triggered no alert (the most dangerous).

## What a Tier 1 SOC analyst does
Watches alerts, triages them, closes false positives and escalates real incidents.

## Phishing and social engineering
**Phishing** tricks people into acting by using fear, urgency or trust. When it arrives by SMS it is called **smishing**.

**Example:** An SMS says "Your GTBank account is blocked, click here to verify." It exploits human psychology and emotion rather than a technical bug.

## Ethics rule
I only test systems that I own, that are in a lab environment such as TryHackMe, or where I have written permission. Scanning or testing anything else without permission is illegal and unethical, no matter the reason.
