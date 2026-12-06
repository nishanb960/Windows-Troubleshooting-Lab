# Problem 09: Low Disk Space

**Status:** Healthy baseline documented (35% free). No real low-space problem was found, so nothing was deleted or changed. The "low space" and "missing drive" results were simulations.

## 1. Problem description
Windows warns that the drive is almost full, updates fail for lack of space, saving a file fails, or the PC slows down. The drive bar in File Explorer may turn red.

## 2. Real-world scenarios
- "Windows says I'm running low on storage and the update won't install." (see Problem 06)
- "My laptop got slow, and the C: drive bar is red." (a nearly full drive leaves little room for temporary files)

## 3. Where the space goes
1. Windows itself, plus apps and games.
2. Personal files: documents, photos, videos, the Downloads folder.
3. Temporary files, update downloads and caches.
4. The Recycle Bin.
5. System files such as the page file.

## 4. Common causes
- A Downloads folder full of old files
- Large videos, photos or game installs
- Temporary files and update leftovers
- A full Recycle Bin
- Many installed apps
- Cloud sync folders holding local copies
- A small drive that was nearly full from the start

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Red drive bar | Under about 10% free |
| Update fails with a space error | Not enough room to download or install |
| "Low disk space" notification | Drive nearly full |
| Slow PC with a nearly full drive | Little room for temporary files |
| Free space keeps dropping | Something is growing: cache, logs, sync folder |

## 6. Questions to ask the user
- Which drive is low, and how much is left?
- Did it fill up suddenly or slowly?
- What do they store (videos, games, large downloads)?
- Is there a second drive or cloud storage?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Settings > System > Storage | What uses space, and temporary files |
| Settings > Apps > Installed apps | App sizes |
| Storage Sense | Automatic cleanup of temporary files |
| Disk Cleanup | Removes temporary and system files |
| File Explorer | Drive bars and folder sizes |
| PowerShell | The commands below |

## 8. Commands used (all read-only)
```powershell
Get-Volume -DriveLetter C | Select-Object DriveLetter, Size, SizeRemaining, HealthStatus
$d = Get-Volume -DriveLetter C; [math]::Round($d.SizeRemaining / $d.Size * 100, 1)
[math]::Round((Get-ChildItem "$HOME\Downloads" -File -Recurse -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 2)
[math]::Round((Get-ChildItem $env:TEMP -File -Recurse -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 2)
```

## 9. Troubleshooting procedure (least disruptive first)
1. Check free space and the free percentage.
2. Find what uses the space (Storage settings).
3. Review the Recycle Bin before emptying it.
4. Review the Downloads folder.
5. Review temporary files and update leftovers.
6. Uninstall apps that are not needed.
7. Move large files to another drive or cloud storage.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Full Recycle Bin | Review, then empty | Permanent: emptied files cannot be restored |
| Old Downloads | Delete files you recognize and no longer need | Low if checked first |
| Temporary files | Storage settings > Temporary files | Low, but read each category first |
| Unused apps | Uninstall | Low to medium: you lose the app and maybe its data |
| Large personal files | Move to cloud or an external drive | Low: verify the copy first |
| Update cleanup | Disk Cleanup > Windows Update Cleanup | Medium: updates can no longer be uninstalled |
| Hibernation file | Turn off hibernation | Medium: removes Hibernate and Fast startup |

I practiced diagnosis only. I did not delete, uninstall or clean anything. I do not delete files from the Windows folder by hand or use "PC booster" tools.

## 11. How to verify a fix
- Free space is back to a safe level (roughly 15 to 20% or more).
- The update or save that failed now works.
- The PC runs normally, and the user confirms.

## 12. My lab results

### Baseline (C: drive)
| Check | Result |
|---|---|
| Size | 510,744,588,288 bytes (about 475.7 GB as Windows shows it) |
| Free | 178,960,056,320 bytes (about 166.7 GB) |
| Used | about 331.8 billion bytes (about 309 GB) |
| Free percentage | 35% |
| Health | Healthy |
| Downloads folder | 0 GB after rounding to two decimals (under about 5 MB or empty) |
| Temp folder | 0.41 GB. Files in use are skipped, so this is approximate. |

### Comparison with Problem 06
In Problem 06, C: had 172,468,355,072 bytes free (about 160.6 GB). Now it has 178,960,056,320. That is about 6.5 billion bytes (about 6 GB as Windows shows it) more free space. I did not establish why. Possible reasons include cleanup by Windows or files I removed, but I have not confirmed any of them.

### Largest installed apps (Settings > Apps > Installed apps)
The eight largest visible entries in the list, which appears sorted by size from largest down:

| App | Size |
|---|---|
| Docker Desktop | 3.45 GB |
| Copilot | 2.88 GB |
| Microsoft Edge | 2.88 GB |
| Power BI Desktop | 2.76 GB |
| Windows Software Development Kit (10.0.26100.3916) | 2.21 GB |
| Windows Software Development Kit (10.0.19041.5609) | 1.87 GB |
| Adobe InDesign 2021 | 1.66 GB |
| WPS Office | 1.56 GB |

Together these come to about 19.3 GB, which is about 6% of the used space. Copilot and Edge show the same size and version, so some of their space may be shared or counted twice. Most of the used space is therefore not in these apps. I did not identify where it is.

### Simulations
| Command | Result | Meaning |
|---|---|---|
| Free-space check with a deliberately high 90% threshold | `LOW: 35% free (simulated 90% threshold)` | Shows what a "low space" message looks like. The drive is **not** low, because I set the limit at 90% on purpose. |
| `Get-Volume -DriveLetter Z` | *"No MSFT_Volume objects found with property 'DriveLetter' equal to 'Z'."* | What a missing drive looks like |

### Result
No low-disk-space problem was found. I did not create one.

## 13. Limitations
- The drive has plenty of free space, so I could not practice a real cleanup.
- I did not record the Settings > System > Storage overview, so I do not know which categories use most of the space.
- The Downloads and Temp numbers are rounded and approximate.
- The apps list shows only the eight largest visible entries.
- I did not find out why free space rose by about 6 GB since Problem 06.
- No screenshots are linked in this README.

## 14. Screenshots
None linked. The installed apps list shows only app names and sizes, with no account details visible, and can be added after checking. The Settings window shows an account name at the top left, so crop it out.

## 15. Interview questions (draft answers: rewrite in your own words)
1. **A user's drive is almost full. What do you check first?** How much space is free and what percentage, then what uses it in Storage settings, starting with the Recycle Bin and Downloads.
2. **Why can a nearly full drive make a PC slow?** Windows needs free space for temporary files and updates, and it struggles when it has little. My own drive had 35% free, so this was not the cause of the slowness in Problem 01.
3. **What is the difference between deleting a file and emptying the Recycle Bin?** Deleting only moves the file to the Recycle Bin. Emptying it removes the files permanently.
4. **Why not delete files from the Windows folder by hand?** They are system files, and removing the wrong one can stop Windows working.
5. **A user wants more space but does not want to delete anything. What are the options?** Move files to an external drive or cloud storage, uninstall unused apps with the user's agreement, or add storage.
