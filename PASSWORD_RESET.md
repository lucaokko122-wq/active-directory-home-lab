[Home lab](README.md) / Password reset

# Which account reset the password?

I wanted to verify two things after a delegated password reset. Which account performed it, and could the affected user sign in again?

## 1. Find the reset on DC01

In **Event Viewer → Windows Logs → Security**, I filtered the log for event ID `4724`. This event records a password reset attempt, so I checked the audit outcome before drawing a conclusion.

I recorded the following fields from the event in my lab notes.

| Field | Observed value | Interpretation |
| --- | --- | --- |
| Date and time shown in Event Viewer | 20 December 2026, 21:43:17 | Time of the reset event |
| Audit outcome | Audit Success | Windows recorded a successful reset |
| Subject | `CORP\helpdesk1` | Account that performed the reset |
| Target Account | `CORP\labuser` | Account whose password was reset |

The two account fields answer different questions. Looking only at the target would have left me unable to say which account performed the reset. Identifying the person behind that account would require additional evidence.

## 2. Verify access on CLIENT01

I signed in with the new password and opened Command Prompt.

```cmd
whoami
```

The command returned `corp\labuser`. The successful sign-in confirmed access with the new password. The command confirmed which account owned the session.

[Microsoft Learn — Event 4724](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4724) · [Next case — Screen lock](SCREEN_LOCK.md)
