# Problem 06: Windows Update Failure

**Status:** Healthy baseline documented. No update failure was found on this laptop, so no fix was needed. The "service not found" error was a simulation.

## 1. Problem description
An update fails to download or install. It may stall at a percentage, show an error code, roll back after a restart, or keep saying "Pending".

## 2. Real-world scenarios
- "Windows says updates failed with an error code, and it retries every day." (the error code can identify the cause)
- "The update sits at 0% for hours." (network, disk space, or a stuck update service)

## 3. How an update works
1. Windows contacts Microsoft's update servers (needs the internet, see Problem 03).
2. It downloads the update (needs free disk space, see Problem 09).
3. It installs the update, usually after a restart.
4. If the install fails, Windows undoes the change.

## 4. Common causes
- No internet, or a proxy or VPN in the way
- Not enough free disk space
- Update services stopped or stuck
- A damaged download cache
- Damaged Windows system files
- A pending restart that has not happened
- A conflict with security software or a driver

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Stuck at 0% downloading | Network, or a stuck service |
| Error code at install | Look up the code; it names the cause |
| Rolls back after restart | Driver or file conflict |
| "Pending restart" forever | A restart never completed |
| Error mentions disk space | Free space (Problem 09) |

## 6. Questions to ask the user
- What is the exact error code and update name?
- Is there enough free disk space?
- Does the internet work normally?
- Has the PC been restarted since the update first failed?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Settings > Windows Update > Update history | Shows which updates succeeded or failed |
| Windows Update troubleshooter | Guided checks |
| Event Viewer | Update client log |
| Services | Update-related services |
| PowerShell | The commands below |

## 8. Commands used (all read-only)
```powershell
Get-Service wuauserv, BITS, CryptSvc | Select-Object Name, Status, StartType
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5 HotFixID, Description, InstalledOn
Get-PSDrive C | Select-Object Used, Free
Get-WinEvent -LogName Microsoft-Windows-WindowsUpdateClient/Operational -MaxEvents 10 | Select-Object TimeCreated, Id, @{n='Summary';e={($_.Message -split '\r?\n')[0]}}
Get-Service notarealservice
```

## 9. Troubleshooting procedure (least disruptive first)
1. Get the exact error code and update name.
2. Check the internet (the Problem 03 ladder).
3. Check free disk space.
4. Restart the PC and check again.
5. Check update history and the event log.
6. Run the Windows Update troubleshooter.
7. Only then try a fix from section 10.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Pending restart | Restart | Low, but save work first |
| Low disk space | Free space | Low if only recognized files are removed |
| Stuck update | Run the troubleshooter | Low |
| Known error code | Look it up and follow Microsoft's steps | Depends on the steps |
| Damaged cache | Reset update components | Medium: needs administrator rights and changes system folders |
| Damaged system files | `DISM /Online /Cleanup-Image /RestoreHealth`, then `sfc /scannow` | Low, but slow |
| Everything fails | Repair install of Windows | High: last resort, back up first |

I practiced diagnosis only. I did not run any repair command, and I did not click "Check for updates".

## 11. How to verify a fix
- Update history shows "Successfully installed".
- No new failure records in the event log.
- The PC restarts normally and the user confirms.

## 12. My lab results

### Healthy baseline
| Check | Result |
|---|---|
| Windows Update service (`wuauserv`) | Running |
| Cryptographic Services (`CryptSvc`) | Running |
| BITS | Stopped, startup type Manual. This is not necessarily a problem, because Windows starts it on demand. |
| Free space on C: | 172,468,355,072 bytes free (about 160.6 GB as Windows shows it, which counts 1 GB as 1,073,741,824 bytes); 338,276,233,216 bytes used |
| Recently installed updates | Five most recent listed below |
| Update client event log | Successful update searches (event 26) and one download (event 41), all on 05/12/2026 |

**Most recent installed updates (`Get-HotFix`)**

| Update | Installed |
|---|---|
| KB5132057 | 21/11/2026 |
| KB5137006 | 21/11/2026 |
| KB5132056 | 20/11/2026 |
| KB5121794 | 25/10/2026 |
| KB5054156 | 07/06/2026 |

**Update client log (10 latest records, all on 05/12/2026 between 19:02 and 20:04)**
- Eight records said Windows Update successfully found 0 updates (event 26), and one at 20:04:37 found 1 update.
- At 20:04:38 the log recorded "An update was downloaded" (event 41).
- No failure records appeared in these 10 events.
- These records are from the evening before this check. I did not match the downloaded update to an install. Update history showed no failures.
| Update history (Settings) | Successful installations, no failed updates |

### Simulation: service not found
`Get-Service notarealservice` returned *"Cannot find any service with service name 'notarealservice'"* (`NoServiceFoundForGivenName`). This is what a missing service looks like. It is a simulation, because no real update component was missing.

### Result
No Windows Update failure was identified. No repair or system modification was necessary.

## 13. Limitations
- There was no real failure to diagnose, so I could not practice reading a real update error code.
- The checks are a snapshot of one day. They do not prove updates will never fail.
- Free space on C: was healthy here, but my Problem 01 results showed memory pressure, which is a separate issue.
- No screenshots are linked in this README.

## 14. Screenshots
![Update history](../screenshots/06-update-history.png)
![service hotfix](../screenshots/06-services-hotfix.png)

## 15. Interview questions (draft answers: rewrite in your own words)
1. **A Windows update keeps failing. What do you check first?** The exact error code and update name, then internet, free disk space, and whether a restart is pending.
2. **Why might an update fail on a laptop with little free disk space?** The update needs room to download and install, and it cannot finish without it.
3. **Why is a Stopped Windows Update service not necessarily a problem?** Windows starts some services only when needed. On my laptop BITS was Stopped with Manual startup while updates worked.
4. **What does the error code tell you?** It points to a specific cause, which you can look up before trying any fix.
5. **What is the risk of resetting update components?** It needs administrator rights and renames system folders, so it should come only after safer steps.
