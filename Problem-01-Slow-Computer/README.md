# Problem 01: Slow Computer

**Status:** Investigated, not fully resolved
**Root cause:** Not conclusively identified
**Date of initial investigation:** 5 December 2026
**Type of exercise:** Self-initiated lab on my own laptop (not a real user ticket)

---

## 1. Summary

My laptop felt slow, so I investigated it the way a help desk technician would: measure first, change one thing, measure again.

- **Memory** stayed above 90% in every measurement, so low RAM is the most likely long-term cause.
- **Disk activity** was very high (93% to 100%) in the first minutes after a restart.
- Disabling three startup apps did **not** produce a measurable improvement.
- A follow-up **pause-sync test** (Google Drive, then OneDrive) showed disk usage falling to about 7% to 11%. But disk usage was already falling on its own, and it stayed low after Google Drive was resumed. The test therefore **does not show that either sync app is a major cause**.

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
- Windows Update or other background tasks (including cloud sync apps)
- Malware or unwanted software
- Overheating (see Problem 10)
- Old hardware, such as a hard disk instead of an SSD

## 5. Symptoms observed

- Memory use at 90% or higher
- CPU between about 55% and 89%
- Disk active time at 93% to 100% shortly after a restart
- Windows Update showed "Checking for updates..." during one measurement

## 6. Tools used

| Tool | Purpose |
|---|---|
| Task Manager (Processes, Performance, Startup apps) | See CPU, memory and disk use per program |
| Resource Monitor (Disk tab) | See which programs cause disk activity |
| PowerShell | Collect numbers with read-only commands |
| Settings > Windows Update > Update history | Check for failed updates |
| Settings > Power & battery | Check the power mode |
| Google Drive and OneDrive pause-syncing controls | Test whether each sync app affects disk usage |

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

**Part A: Initial investigation**

1. Opened Task Manager and recorded CPU, memory and disk on the Performance tab.
2. Sorted the Processes tab by CPU, memory and disk to find heavy programs.
3. Ran the PowerShell commands above to check uptime, free disk space, RAM size and disk type.
4. Checked Windows Update history for failures.
5. Reviewed the Startup apps list and disabled three entries: Microsoft Teams, Steam and WSHelper.
6. Restarted the PC and measured again after about 3 and 12 minutes.
7. Opened Resource Monitor to see which programs were using the disk.
8. Checked the power mode.

**Part B: Pause-sync test** (see section 10)

9. Measured disk usage, paused Google Drive, resumed it, then paused OneDrive, taking readings at each stage.

## 9. Findings from the initial investigation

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

- The disk is an NVMe SSD with about 111 GB free, so low disk space and a slow hard drive are ruled out.
- Windows Update history shows only successful installs, so updates are not failing.
- Power mode is Balanced and the laptop was plugged in.
- Disk response time was 2 to 4 ms and transfer rates were only about 12 to 86 MB/s. "100% active" means the disk always had a request waiting, not that it was out of capacity.

## 10. Pause-sync test: do Google Drive or OneDrive cause the disk activity?

### Objective

Test whether Google Drive and OneDrive, tested one at a time, contribute to high disk usage, by comparing disk usage before and after pausing synchronization.

### Preparation

- Laptop charger connected.
- Unnecessary applications closed.
- Task Manager opened (`Ctrl + Shift + Esc`), Processes tab selected, Disk column sorted to show the highest disk activity.
- No applications were uninstalled or removed.

### Methodology

1. **Baseline:** three Disk readings from Task Manager.
2. **Google Drive paused:** paused syncing, waited 5 minutes, took three readings.
3. **Google Drive resumed:** resumed syncing, waited 3 minutes for activity to settle, took three readings.
4. **OneDrive paused:** paused syncing for 2 hours (Google Drive stayed active), waited 5 minutes, took three readings.
5. **Restoration:** resumed both sync apps.

### Results (Task Manager Disk %)

| Stage | Reading 1 | Reading 2 | Reading 3 | Average |
|---|---:|---:|---:|---:|
| Baseline | 34% | 29% | 20% | 27.7% |
| Google Drive paused | 9% | 12% | 1% | 7.3% |
| Google Drive resumed | 10% | 11% | 12% | 11% |
| OneDrive paused | 7% | 6% | 8% | 7% |

Process-level detail was recorded only for the initial baseline screenshot (that screenshot is not included in this repository):

- Google Drive: 460.0 MB/s
- ntoskrnl.exe: 4.4 MB/s
- Windows Search Indexer: 1.8 MB/s

During the baseline stage, disk usage fell from 34% to 20% on its own.

### Analysis

**Google Drive.** The average fell from 27.7% at baseline to 7.3% with Google Drive paused. However, this drop is hard to attribute to the pause, for two reasons:

- Disk usage was **already falling** during the baseline readings (34%, 29%, 20%).
- After Google Drive was **resumed**, disk usage stayed low (average 11%) instead of returning to the baseline level. This suggests much of the drop happened with the passage of time, not because of the pause.

Google Drive may still add a few percentage points of disk activity, but this test cannot confirm it.

**OneDrive.** The average went from 11% (Google Drive resumed) to 7% (OneDrive paused), a difference of 4 percentage points. Individual readings across the test varied from 1% to 12%, so a difference this small could be normal fluctuation. Time also kept passing between stages.

**Overall.** The test does **not** identify either sync app as a major cause. The best-supported explanation (not proven) is that a burst of background activity after boot, such as Windows tasks, Defender scanning, indexing and syncing, settled over time. The sync apps may contribute a small part. Other Windows background processes may also be involved.

### System restoration

- Google Drive synchronization resumed successfully.
- OneDrive synchronization resumed successfully.
- Both applications are syncing normally.
- No accounts were disconnected and no files were intentionally deleted.

## 11. Limitations

- The stages were tested one after another, so time since startup affects every comparison.
- Each stage used only three readings from a single run, and individual readings varied widely (1% to 34%).
- Process-level measurements (MB/s per program) were not recorded for every stage.
- Memory and CPU were not recorded during the pause-sync test.
- Windows background processes may have affected the results.
- Available RAM before the first restart was not recorded.
- The "after restart" measurements in section 9 were not taken under identical conditions (VS Code was open and the PC had been running only a few minutes).

## 12. Recommendations

**Practical advice**

| Recommendation | Status |
|---|---|
| Let post-boot tasks finish before judging performance | Advice only |
| Keep fewer programs and browser tabs open at the same time | Advice only |
| Restart regularly (the PC had run almost 10 days) | Advice only |
| Add RAM (the laptop runs a single 8 GB stick) | **Pending verification** of the exact model variant, free slot and warranty |

**Further investigation**

- Repeat the test in a different order, or on separate days, to separate the effect of time from the effect of each app.
- Record uptime at every stage.
- Record per-program disk activity (Resource Monitor, Disk tab) at every stage, not just the first.
- Record memory and CPU alongside disk usage.
- Compare against Defender scans and the Windows Search Indexer.

## 13. Conclusion

I investigated slow performance on a Windows 11 laptop with 8 GB of RAM. Memory pressure is the most consistent finding. High disk activity after boot was real but temporary, and pausing Google Drive or OneDrive did not show a clear, separate effect. I could not conclusively identify a single root cause. If this were a real ticket, I would explain to the user that the laptop is memory-limited, suggest keeping fewer programs open and restarting regularly, and recommend a RAM upgrade once the model's specifications are verified.

## 14. How to verify the problem is fixed

Repeat the same measurements under the same conditions (restart, wait 15 minutes, nothing else open) and compare them with the "before" column. A fix is confirmed if idle memory use and disk activity drop measurably and the user reports the PC feels faster.

**Result: not verified.** I have not yet confirmed a fix.

## 15. Screenshots

![Startup apps before](../screenshots/01-startup-apps-before.png)
![Task Manager performance before](../screenshots/01-task-manager-performance-before.png)
![Task Manager processes before](../screenshots/01-task-manager-processes-before.png)

## 16. Final project status

- [x] Baseline disk measurements completed
- [x] Google Drive pause test completed
- [x] Google Drive synchronization restored
- [x] Post-resume measurements completed
- [x] OneDrive pause test completed
- [x] OneDrive synchronization restored
- [x] Final disk usage comparison completed
- [ ] Detailed process-level comparison pending

**Investigation status:** Performed
**Results:** Documented
**System restoration:** Completed
**Root cause:** Not conclusively identified

## 17. Interview questions (my answers)

**A user says their computer is slow. What are your first steps?**
Ask when it started and whether anything changed. Then open Task Manager and check CPU, memory and disk to find the bottleneck before changing anything.

**How do you tell whether the problem is CPU, RAM or disk?**
Look at the Performance tab. The resource constantly near 90 to 100% is the bottleneck. In my test, memory stayed above 90%.

**What is the difference between "End task" and disabling a startup app?**
End task stops a running program now. Disabling a startup app only stops it from launching at the next sign-in, and it can be turned back on.

**What would you do if the disk shows 100% but the files are not big?**
Open Resource Monitor's Disk tab to see which programs are using it. In my test it was a mix of a Windows compatibility scan, cloud sync and Defender.

**How would you test whether one program is causing a problem?**
Change one thing at a time and measure before and after. In my sync test I learned that I also have to account for time passing, because disk usage was already falling on its own.
