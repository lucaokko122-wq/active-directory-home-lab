# Active Directory & Windows Security Home Lab

I built a two-machine Windows domain in VirtualBox to practice help desk and system administration tasks. I investigated a password reset and tested whether a domain workstation locked after two minutes of inactivity.

**[One-page project overview (PDF)](Active_Directory_Lab_EN.pdf)** · Lab notes from 23 December 2026

## What I verified

| Question | Finding | Walkthrough |
| --- | --- | --- |
| Which account reset the user's password? | Security event `4724` recorded `CORP\helpdesk1` as the subject and `CORP\labuser` as the target. I signed in with the new password on the client. | [Read the event fields](PASSWORD_RESET.md) |
| Did the workstation lock after two minutes? | The registry held `0x78` (120 seconds). After a restart and two minutes of inactivity, Windows asked for the password again. | [Check the timer and test the lock](SCREEN_LOCK.md) |

## Lab setup

| Virtual machine | Operating system | Role |
| --- | --- | --- |
| `DC01` | Windows Server 2025 | Domain controller for `corp.example.test`, Active Directory Domain Services and DNS |
| `CLIENT01` | Windows 11 | Domain member in the `Lab-Workstation` organizational unit |

## What I would check next

The computer policy refresh succeeded, but `gpresult` returned `Access Denied` in my standard user session. Reading the registry and testing the screen lock let me verify the timeout on the client. I still need a computer policy report to identify which Group Policy Object supplied the value.

These notes use test accounts. I kept the original screenshots, Windows event logs and VM files out of the public repository.
