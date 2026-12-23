---
layout: page
title: "Threat Hunter Interview Questions"
description: "Places to look on Windows, hunting concepts, and open-ended questions for threat hunters."
permalink: /th-interview
---

**Jump to:** [Where malware hides](#where-does-malware-hide-on-disk) · [Registry persistence](#which-registry-keys-are-used-for-persistence) · [Concepts](#hunting-concepts) · [Hunt ideas](#how-would-you-hunt-for) · [Open-ended](#open-ended-questions)

## Where does malware hide on disk?

Folders that a normal user can write to are the best places to start.

| Location | Path |
| :--- | :--- |
| Startup, one user | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` |
| Startup, all users | `%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup` |
| Temp | `%LOCALAPPDATA%\Temp`, `C:\Windows\Temp` |
| AppData | `%APPDATA%`, `%LOCALAPPDATA%` |
| Shared folders | `C:\Users\Public`, `C:\ProgramData` |
| Downloads | `%USERPROFILE%\Downloads` |
| Browser profiles | `%LOCALAPPDATA%\Google\Chrome\User Data`, `%LOCALAPPDATA%\Microsoft\Edge\User Data`, `%APPDATA%\Mozilla\Firefox\Profiles` |
| PowerShell modules | `%USERPROFILE%\Documents\WindowsPowerShell\Modules` |
| System folders | `C:\Windows\System32`. Look for near-matches to real filenames |

## Which registry keys are used for persistence?

`HKLM` applies to the whole machine and `HKCU` to one user. Many of these exist in both.

| What | Key |
| :--- | :--- |
| Run at logon | `Software\Microsoft\Windows\CurrentVersion\Run` and `RunOnce` |
| Run by policy | `Software\Microsoft\Windows\CurrentVersion\Policies\Explorer\Run` |
| Winlogon | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon`, values `Shell` and `Userinit` |
| Services | `HKLM\SYSTEM\CurrentControlSet\Services` |
| Scheduled tasks | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` |
| Startup folder path | `Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` |
| Debugger hijack | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options` |
| AppInit DLLs | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Windows`, value `AppInit_DLLs` |
| Security providers | `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders` |
| Known DLLs | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs` |
| File handlers | `HKCR\<type>\shell\open\command` |

[Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) checks most of these in one pass.

## Hunting concepts

**How is hunting different from triage and incident response?** Triage starts with an alert. Incident response starts with a confirmed problem. Hunting starts with a question, before there's an alert.

**How do you use MITRE ATT&CK?** To pick behaviors to look for, describe findings in shared terms, and see which techniques you can't detect yet.

**What can start a hunt?** A hypothesis, new intelligence, an odd pattern in your data, or a past incident.

**How do you measure hunting?** New detections written, visibility gaps found and fixed, techniques covered, and threats found. "Found nothing" can still be a good result if you can show what you checked.

**What is adversary emulation?** Safely repeating a real group's techniques to test whether you'd see them.

**Which data matters most?** Process execution, authentication, DNS, network, email, and cloud audit logs.

## How would you hunt for...

| Behavior | Look for |
| :--- | :--- |
| Living off the land | Built-in tools with rare parents, unusual arguments, or network connections |
| Lateral movement | New admin logons between workstations, remote services, admin share access, unusual Kerberos tickets |
| Credential dumping | Unexpected access to LSASS, saved SAM or SECURITY hives, copies of `NTDS.dit` |
| Exfiltration | Unusual upload volume, large archives, new cloud storage destinations, DNS tunneling |
| Cloud compromise | New access keys, privilege changes, logins from new places, disabled logging |

## Open-ended questions

1. How do hunting, incident response, and SOC triage work together?
2. Which indicators do you trust most, and which least?
3. Tell us about a time behavior, not an indicator, led you to a threat.
4. How do you turn threat intelligence into a hunt?
5. How would you look for an advanced persistent threat? What makes it hard?
6. Describe a script or automation that made your hunting better.
7. Tell us about a hunt that ended in a false positive. What did you do next?
8. How do you avoid repeating the SOC's work?
9. What are your favorite hunting tools, and why?
10. Pick a control that a threat got past. How would you find it, contain it, and stop it next time?

## Help improve this list

This is a work in progress, as I have never interviewed anyone for a threat hunting position on my own teams. I'd like to add true or false and multiple choice questions. Send me your ideas at [christiantaillon@pm.me](mailto:christiantaillon@pm.me).
