# Problem 01: Slow Computer

**Status:** Investigated, not fully resolved. A RAM upgrade is recommended, pending verification.
**Date tested:** 5 December 2026
**Type of exercise:** Self-initiated lab on my own laptop (not a real user ticket)

---

## 1. Summary

My laptop felt slow, so I investigated it the way a help desk technician would: measure first, change one thing, measure again. Memory stayed above 90% in every measurement, and the disk showed very high activity in the first minutes after a restart. Disabling a few startup apps did **not** produce a measurable improvement. The most likely cause is **not enough RAM for my workload**, with extra pressure from background tasks right after boot.

## 2. Test environment

| Item | Value |
|---|---|
| Laptop | Acer Aspire A315-44P |
| CPU | AMD Ryzen 7 5700U (8 cores, 16 logical processors) |
| RAM | 8 GB DDR4-3200, one stick (7.3 GB usable) |
| Storage | Kingston NVMe SSD, 477 GB (about 111 GB free when measured) |
| OS | Windows 11 |
| Power | Plugged in, battery 100%, power mode Balanced |
| Uptime before restart | 9 days, 20 hours |

## 3. Problem description

A computer is "slow" when programs open late, the mouse lags, or windows freeze. Slowness is a symptom. The job is to find which resource is the bottleneck: **CPU, memory (RAM), disk, or startup load.**

## 4. Common causes

- Too many programs starting with Windows
- Not enough RAM for what the user runs
- Disk almost full or very busy
- A program using a lot of CPU
- Windows Update or other background tasks
- Malware or unwanted software
- Overheating (see Problem 10)
- Old hardware, such as a hard disk instead of an SSD

## 5. Symptoms observed

- Memory use at 90% or higher
- CPU between about 55% and 89%
- Disk active time at 93% to 100%
- Windows Update showed "Checking for updates..." during one measurement

## 6. Tools used

| Tool | Purpose |
|---|---|
| Task Manager (Processes, Performance, Startup apps) | See CPU, memory and disk use per program |
| Resource Monitor (Disk tab) | See which programs cause disk activity |
| PowerShell | Collect numbers with read-only commands |
| Settings > Windows Update > Update history | Check for failed updates |
| Settings > Power & battery | Check the power mode |

## 7. Commands used (all read-only)

| Command | What it does |
|---|---|
| `Get-Process \| Sort-Object WorkingSet -Descending \| Select-Object -First 10 Name, @{n="MemoryMB";e={[math]::Round($_.WorkingSet/1MB)}}` | Lists the 10 programs using the most memory |
| `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` | Shows how long the PC has been running |
| `Get-PSDrive C` | Shows used and free space on drive C |
| `[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB)` | Shows installed RAM in GB |
| `Get-PhysicalDisk \| Select-Object FriendlyName, MediaType` | Shows the drive model and whether it is an SSD or HDD |
| `Get-CimInstance Win32_PhysicalMemory \| Select-Object Manufacturer, Capacity, Speed, ConfiguredClockSpeed` | Shows each installed RAM stick |
| `Get-Counter '\Memory\Available MBytes'` | Shows how much RAM is currently free |

## 8. Troubleshooting procedure I followed

1. Opened Task Manager and recorded CPU, memory and disk on the Performance tab.
2. Sorted the Processes tab by CPU, memory and disk to find heavy programs.
3. Ran the PowerShell commands above to check uptime, free disk space, RAM size and disk type.
4. Checked Windows Update history for failures.
5. Reviewed the Startup apps list and disabled three entries: Microsoft Teams, Steam and WSHelper.
6. Restarted the PC and measured again after about 3 and 12 minutes.
7. Opened Resource Monitor to see which programs were using the disk.
8. Checked the power mode.

## 9. Findings

### Measurements

| Metric | Before restart (uptime 9d 20h) | About 3 min after restart | About 12 min after restart (VS Code open) |
|---|---|---|---|
| CPU | 80% | 55% to 83% | 75% to 89% |
| Memory used | 90% to 92% | 92% to 93% | 93% to 97% |
| Disk active time | 93% to 94% | 100% | 99% to 100% |
| Running processes | 413 | 293 | 354 |
| Available RAM | Not recorded | 633 MB | 428 MB |

Extra readings: the PowerShell command showed 558 MB and 535 MB of available RAM at two later times (uptime not recorded).

### What was using the disk (Resource Monitor snapshot, about 12 minutes after restart)

| Program | Approximate disk activity | What it is |
|---|---|---|
| CompatTelRunner.exe | 51 MB/s | Windows compatibility scan (scheduled task) |
| GoogleDriveFS.exe | 29 MB/s, mostly writes | Google Drive syncing or caching |
| System | 8.5 MB/s | Windows kernel work, includes paging |
| MsMpEng.exe | 3.3 MB/s | Microsoft Defender scanning |
| Memory Compression | 2.8 MB/s | Windows compressing RAM |
| SearchIndexer.exe, OneDrive sync | 1 to 2 MB/s each | File indexing and sync |

This is a single snapshot. The numbers change every few seconds.

### Other observations

- Disk is an NVMe SSD with about 111 GB free, so low disk space and a slow hard drive are ruled out.
- Windows Update history shows only successful installs, so updates are not failing.
- Power mode is Balanced and the laptop was plugged in.
- Disk response time was 2 to 4 ms and transfer rates were only about 12 to 86 MB/s. "100% active" means the disk always had a request waiting, not that it was out of capacity.

## 10. Analysis

- **Memory is the persistent bottleneck.** It stayed above 90% in every measurement, and available RAM was often below 650 MB.
- **There is a burst of background disk work after boot** (compatibility scan, cloud sync, Defender, indexing).
- **Disabling Teams, Steam and WSHelper at startup did not make a measurable difference.**

This is the most likely explanation, not a proven one. I did not isolate each background program.

## 11. Solution and recommendations

| Recommendation | Status |
|---|---|
| Let post-boot tasks finish before judging performance | Advice only |
| Keep fewer programs and browser tabs open at the same time | Advice only |
| Restart regularly (the PC had run almost 10 days) | Advice only |
| Add RAM (the laptop runs a single 8 GB stick) | **Pending verification** of the exact model variant, free slot and warranty |

## 12. How to verify the problem is fixed

Repeat the same measurements under the same conditions (restart, wait 15 minutes, nothing else open) and compare them with the "before" column. A fix is confirmed if idle memory use and disk activity drop measurably and the user reports the PC feels faster.

**Result: not verified.** I have not yet confirmed a fix.

## 13. Limitations and tests not performed

- The pause-sync test (pausing Google Drive and OneDrive and watching the disk) was **not performed**.
- The "after" measurements were not taken under identical conditions. VS Code was open and the PC had been running only a few minutes.
- Each value is a single reading, not an average.
- Available RAM before the restart was not recorded.

## 14. Screenshots

![Startup apps before](../screenshots/01-startup-apps-before.png)
![Task Manager performance before](../screenshots/01-task-manager-performance-before.png)
![Task Manager processes before](../screenshots/01-task-manager-processes-before.png)

## 15. Interview questions (my answers)

**A user says their computer is slow. What are your first steps?**
Ask when it started and whether anything changed. Then open Task Manager and check CPU, memory and disk to find the bottleneck before changing anything.

**How do you tell whether the problem is CPU, RAM or disk?**
Look at the Performance tab. The resource constantly near 90 to 100% is the bottleneck. In my test, memory stayed above 90%.

**What is the difference between "End task" and disabling a startup app?**
End task stops a running program now. Disabling a startup app only stops it from launching at the next sign-in, and it can be turned back on.

**What would you do if the disk shows 100% but the files are not big?**
Open Resource Monitor's Disk tab to see which programs are using it. In my test it was a mix of a Windows compatibility scan, cloud sync and Defender.
