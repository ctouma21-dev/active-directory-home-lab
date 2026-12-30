# Active Directory Home Lab: Users, Access, and Group Policy

**Created by:** Charbel Touma

A hands-on home lab that sets up and manages a Windows domain for a simulated small business. The business is made up. However, I configured servers, accounts, policies, and ran into real problems that I got to fix. Below is more info on my project! Thank you for reading.

## Problem Statement
A small business has IT, HR, and Sales staff but no central way to manage them. Every PC has its own local accounts, so there is no single place to add a new hire, reset a password, or shut off access when someone leaves. Password rules can't be enforced across the company, and there is no consistent way to give each department the files it needs.

## Solution Overview
I built an Active Directory domain, `corp.lab`, with a Windows Server 2025 domain controller and a Windows 11 PC joined to it. I organized the accounts by department and used a security group to give IT staff write access to a shared folder. Group Policy enforces the password rules, account lockout, and logon banner, and connects the shared drive for IT staff at sign-in. I then wrote PowerShell scripts for the everyday account work: adding users, resetting passwords, offboarding, and reporting.

**The result:** when Jane from IT signs in, the shared `S:` drive is already there. Nobody has to set it up on her PC.

![Jane's file explorer showing the IT Share S: drive](screenshots/Stage9/09-13-mapped-drive-client-crop.png)

## Video Walkthrough
Coming soon.

## Tools Used
- Windows Server 2025 (Active Directory, DNS, DHCP)
- Windows 11 Pro
- Group Policy
- PowerShell
- VirtualBox
- GitHub

## Lab Setup

| Machine | Role | IP address |
|---|---|---|
| DC01 | Domain controller, DNS, and DHCP server | `10.10.10.10` (static) |
| CLIENT01 | Employee PC joined to `corp.lab` | `10.10.10.100` (from DHCP) |

Both machines run on a private VirtualBox network, `10.10.10.0/24`.

## Project Timeline
June 2026. Each stage links to its write-up where there is one.

- **Stages 1–3 (by June 2):** VirtualBox, lab network, and Windows Server install
- **Stages 4–5 (June 6):** Domain creation, DNS, and DHCP
- **[Stage 6](docs/Stage6.md) (June 7):** Windows 11 PC built and joined to the domain
- **[Stage 7](docs/Stage7.md) (June 9):** Organizational units (OUs)
- **[Stage 8](docs/Stage8.md) (June 10):** Users and security groups
- **[Stage 9](docs/Stage9.md) (June 11–14):** Group Policy and the IT file share
- **[Stage 10](docs/Stage10.md) (June 15):** PowerShell scripts

## Key Accomplishments
- Built the `corp.lab` domain from scratch and joined a Windows 11 PC to it
- Designed an OU structure with departments for IT, HR, and Sales
- Created one user by hand and three more from a CSV file with PowerShell
- Set a 14-character password minimum and a 15-minute lockout after 5 failed attempts
- Gave the IT group write access to a shared folder and mapped it as their `S:` drive with Group Policy
- Offboarded a user by disabling the account and moving it to a separate OU, instead of deleting it
- Tested the policies by signing in on the client PC, not just checking settings on the server

## Challenges and Fixes

**Windows 11 VM stuck on a black screen**
- **Problem:** The new VM froze on a black screen at first boot. After I got past that, the screen went black again during Windows setup.
- **What I found:** The installer file and VM settings were fine. A Windows feature on my own PC, Virtual Machine Platform, was making VirtualBox run on top of Hyper-V.
- **Fix:** Going from 2 to 4 virtual CPUs fixed the first freeze. Turning off the Windows feature fixed the second. That also turned off a security feature on my PC (Memory Integrity), so I wrote down the steps to turn it back on.
- **Full write-up:** [Stage 6](docs/Stage6.md)

**Password script said it worked when it didn't**
- **Problem:** My reset script showed a red error, then a green "Reset complete" message. The password had not changed.
- **What I found:** The new password was too short for the 14-character policy, so the domain rejected it. PowerShell then kept running the rest of the script, including the success message.
- **Fix:** I added error handling (`-ErrorAction Stop` with `try/catch`) so a failed reset stops and shows only the failure. I tested it with a weak password and a strong one.
- **Full write-up:** [Stage 10](docs/Stage10.md)

![The fixed script failing on a weak password, then succeeding on a strong one](screenshots/Stage10/10-01-reset-password-script-crop.png)

## Key Concepts
- **OUs and security groups do different jobs.** An OU is where an account sits, which decides the policies it gets. A group decides what the account can open.
- **Access goes to groups, not people.** A new IT hire gets the shared drive by being added to one group.
- **Active Directory depends on DNS.** The PC has to look up `corp.lab` and find the domain controller before it can join.
- **Disable accounts before deleting them.** The user is locked out, but the account's history and group memberships are kept.

## Repository Structure
- **[docs](docs):** stage write-ups, full build guide, and tips sheet
- **[scripts](scripts):** PowerShell scripts and the sample user list
- **[screenshots](screenshots):** proof of work for each stage
- **[hardening-checklist.md](hardening-checklist.md):** security settings in place, and what I would add in a real business
