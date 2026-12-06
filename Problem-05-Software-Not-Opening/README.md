# Problem 05: Software Not Opening

**Status:** Baseline and real crash/hang records documented. Not a user-reported "won't open" ticket, so no fix was applied.

## 1. Problem description
The user opens a program and nothing happens, it closes at once, shows an error, or freezes ("Not Responding"). The program is installed but does not run properly.

## 2. Real-world scenarios
- "I click the Excel icon and nothing happens. It worked yesterday." (possibly a hidden, hung copy is already running)
- "Chrome opens a white window and then freezes." (possibly a memory or compatibility problem)

## 3. What happens when a program opens
1. Windows finds the program file.
2. It loads the program and its libraries into memory.
3. The program starts and draws its window.

A failure at each step looks different: missing file, not enough memory, damaged file, or a crash right after start.

## 4. Common causes
- A hidden or frozen copy is already running
- Not enough free memory (my Problem 01 results showed memory use of 90% or more)
- A recent update broke something
- Damaged or missing program files
- The program needs administrator rights
- Security software blocking it
- Corrupted user settings

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Nothing happens when clicking | Hung copy running, or program file missing |
| Opens, then "Not Responding" | Memory shortage, or program stuck |
| Opens and closes instantly | Damaged files, bad settings, update problem |
| Error message | The text is the best clue; always ask for it |
| Only one program fails | That program's problem |
| Many programs fail | System-wide problem (memory, Windows) |

## 6. Questions to ask the user
- Which program, and what exactly happens?
- Is there an error message?
- When did it last work? What changed?
- Do other programs open normally?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Task Manager (Ctrl + Shift + Esc) | Find hung or hidden copies, memory use, End task |
| Event Viewer | Crash and hang records |
| Reliability Monitor | Timeline of application failures |
| Settings > Apps > Installed apps | Repair, reset or uninstall an app |

## 8. Commands used (all read-only except End task)
```powershell
Get-Process | Where-Object { $_.Responding -eq $false } | Select-Object Name, Id
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000,1002} -MaxEvents 5 | Select-Object TimeCreated, Id, @{n='Summary';e={($_.Message -split '\r?\n')[0]}}
Start-Process notarealprogram.exe
Test-Path "C:\Program Files\Acer\User Experience Improvement Program Service"
```

## 9. Troubleshooting procedure (least disruptive first)
1. Get the exact error message and when it started.
2. Check Task Manager for a hidden or frozen copy. End task if frozen.
3. Check free memory.
4. Restart the PC.
5. Check Event Viewer or Reliability Monitor for crash records.
6. Check for updates.
7. Try Run as administrator.
8. Only then apply a fix from section 10.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Hung copy | End task, reopen | Unsaved work is lost |
| Low memory | Close other programs, restart | None |
| Pending update | Install and restart | Low |
| Needs admin rights | Run as administrator | Low |
| Damaged app | Settings > Apps > Repair | Low |
| Still failing | Reset | Medium: erases app data and settings |
| Damaged files | Reinstall | Medium: back up settings first |

I practiced diagnosis only. I did not run any repair, reset, reinstall or `sfc` command.

## 11. How to verify a fix
- The program opens, stays open and responds.
- No new crash appears in Event Viewer or Reliability Monitor.
- The user confirms.

## 12. My lab results

### Baseline (6 December 2026)
| Check | Result |
|---|---|
| Not Responding programs | `SystemSettings` (the Windows Settings app) was listed, and appeared again in a repeat check several minutes later with the same process ID |
| Application crashes (event 1000) | `NetworkconnectionV2.exe` twice on 06/12 at 12:57 (6 seconds apart); `InstalledPackagesAgent.exe` on 06/12 at 11:44 |
| Application hangs (event 1002) | `perfmon.exe` twice on 05/12 at 20:15 and 20:20 (probably the Resource Monitor freeze seen in Problem 01; not confirmed) |

### Reliability Monitor
- Red X markers appeared on every day from about 20/11 to 06/12.
- I could read details only for the days I opened. On 29/11, `InstalledPackagesAgent` showed "Stopped working". On 06/12, `NetworkconnectionV2.exe` did.
- So the Acer background programs failed on at least three separate days. I cannot say which programs failed on the other days.

### Simulation: program not found
`Start-Process notarealprogram.exe` returned: *"The system cannot find the file specified."* This is what a deleted or moved program looks like. Windows cannot even find the file to start it, which is different from a crash.

### Real case: Settings app Not Responding
`SystemSettings` was reported Not Responding in two checks. I ended it with End task in Task Manager. After that it no longer appeared in the check (as I observed it). I did not establish why it froze. My memory use was very high during this lab, which may have contributed, but I have not proven that.

## 13. Additional investigation: NetworkconnectionV2.exe
**Observation:** an application crash was recorded.

| Item | Value |
|---|---|
| Faulting application | NetworkconnectionV2.exe, version 5.0.3018.0 |
| Location | `C:\Program Files\Acer\User Experience Improvement Program Service\Framework\` |
| Faulting module | KERNELBASE.dll |
| Exception code | 0xe0434352 |

**Analysis**
- The folder exists on my laptop, so this is Acer software installed with the laptop.
- Exception code 0xe0434352 is commonly associated with an unhandled .NET exception. This comes from forum posts about other machines, not from Acer, so I treat it as a lead.
- KERNELBASE.dll is where the error was reported. That does not show the Windows file is defective.
- The crashes repeat across several days (see Reliability Monitor above).
- Network check: my Problem 03 ping tests on 5 December passed. That does not prove the connection was fine at 12:57 on 6 December.
- I have not seen a symptom caused by these crashes. A crash in a background program may be harmless, so I do not call it a fault.

**Conclusion:** the evidence points to an application-level failure in Acer software. The root cause is not established. No Windows files were modified, and I did not disable, uninstall or delete anything.

**Possible next steps:** check for Acer software updates, look for related `.NET Runtime` events in Event Viewer, and see whether the crashes continue.

## 14. Limitations
- No user reported a program that would not open, so I diagnosed records and one hung app rather than a real ticket.
- I did not find the root cause of any crash or hang.
- The "End task on an empty Notepad" exercise was not done (the Settings case replaced it).
- No screenshots are linked in this README yet.
- Information about the Acer programs comes from forum posts and my own folder and event checks, not from Acer.

## 15. Screenshots
![Reliability Monitor](../screenshots/05-reliability-monitor.png)
![Network Connection](../screenshots/05-networkconnectionv2-crash.png%20in%20screenshots.png)

## 16. Interview questions (draft answers: rewrite in your own words)
1. **A program won't open. What do you check first?** The exact error and when it started, then Task Manager for a hidden or frozen copy, then memory.
2. **Why might clicking an icon do nothing even though the program is installed?** A hung copy may already be running, or the file may be missing or moved.
3. **What is the difference between Repair and Reset for an app?** Repair tries to fix files and keeps data. Reset erases the app's data and settings.
4. **Where do you find out why a program crashed?** Event Viewer (Application log, events 1000 and 1002) and Reliability Monitor.
5. **How could low memory stop a program opening?** The program cannot load its files into RAM, so it may freeze or fail. My own laptop showed very high memory use.
