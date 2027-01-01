[Home lab](README.md) / Screen lock

# Did the workstation lock after two minutes?

I wanted a short test cycle, so I set a 120-second inactivity limit on a Windows 11 lab workstation. The main challenge was verifying the result from a standard user session.

## 1. Configure the computer policy

On `DC01`, I opened Group Policy Management (`gpmc.msc`) and linked a new Group Policy Object named `Lab-AutoLock` to `Lab-Workstation`. That organizational unit contained the `CLIENT01` computer account.

In the policy editor, I opened **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. I set **Interactive logon: Machine inactivity limit** to **120 seconds**.

## 2. Investigate the access error

On `CLIENT01`, I ran these commands in Command Prompt.

```cmd
gpupdate /target:computer /force
gpresult /r /scope computer
```

The first command reported a successful refresh. The second returned `Access Denied` when I requested the computer policy summary as `labuser`. The error concerned the report. It left the value of the timer open to verification.

## 3. Read the value on the client

I queried the registry from the same standard user session.

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs
```

The value was `0x78`. In hexadecimal, this means `7 × 16 + 8 = 120` seconds.

## 4. Test the behavior

I restarted `CLIENT01`, signed in as `CORP\labuser` and left the VM idle for two minutes. When I returned, Windows displayed the sign-in screen and required a password to resume the session.

**Confirmed.** The stored value matched the intended timeout, and the session was locked when I checked after two minutes.

**Open question.** Other settings can also trigger a lock. To establish which GPO supplied the inactivity limit, I would review a computer-scope Group Policy Results report with an authorized administrator and check the winning GPO for that setting.

## References

- [Microsoft Learn — Interactive logon: Machine inactivity limit](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit)
- [Microsoft Learn — gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)
