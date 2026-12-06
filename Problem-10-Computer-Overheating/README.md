# Problem 10: Computer Overheating

**Status:** Baseline and observations documented. The laptop is warm after long use and OneDrive uses heavy CPU. No temperature was measured, and no real overheating fault was confirmed. Two past restarts were crashes with an unestablished cause. Nothing was changed.

## 1. Problem description
The laptop gets very hot, the fan runs loudly all the time, the PC slows down, or it shuts down or restarts suddenly. Heat can come from heavy work, blocked airflow, or a cooling fault.

## 2. Real-world scenarios
- "My laptop is burning hot and the fan never stops." (blocked vents, or a program using the CPU constantly)
- "It randomly shuts off while I work." (protective shutdown from heat, or a power fault or crash)

## 3. How cooling works
1. The CPU and graphics chip produce heat when they work.
2. A heat sink and heat pipes carry it away.
3. A fan pushes the hot air out through the vents.
4. If a chip gets too hot, it slows down (throttling), and the PC may shut down as a last resort.

## 4. Common causes
- Vents blocked (bed, sofa, lap)
- Dust in the fan and heat sink
- A program using the CPU constantly
- A high-performance power mode in a warm room
- A failing fan or dried thermal paste
- A faulty or swelling battery
- Long gaming or video editing sessions

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Hot and loud while the PC is busy | A program using the CPU |
| Hot and loud with nothing running | Blocked airflow, dust, or a background process |
| Slow when hot | Throttling |
| Sudden shutdown | Heat protection, power fault or crash |
| Swollen case or very hot battery area | **Battery problem: stop using it and get it checked** |
| Fan never spins | Fan or sensor fault |

## 6. Questions to ask the user
- Where is the laptop used? Are the vents clear?
- Is it hot only when working hard, or also at idle?
- Does it slow down or shut down when hot?
- Has the fan become noisier recently?
- Is the case or battery area swollen or very hot?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Task Manager | CPU use, speed, and which programs use it |
| Settings > System > Power & battery | Power mode |
| Event Viewer | Throttling and unexpected-restart records |
| Manufacturer's app | Fan and cooling mode, if available |
| PowerShell | The commands below |

## 8. Commands used (all read-only)
```powershell
Get-CimInstance Win32_Processor | Select-Object Name, LoadPercentage, CurrentClockSpeed, MaxClockSpeed
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU
powercfg /getactivescheme
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Processor-Power'; Id=37} -MaxEvents 5
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Power'; Id=41} -MaxEvents 5
Get-Process OneDrive, OneDrive.Sync.Service | Select-Object Name, StartTime, CPU
Get-CimInstance -Namespace root/wmi -ClassName NotARealThermalClass
```
A 10-second CPU measurement for OneDrive was also run (it reads process CPU time twice and prints the difference).

## 9. Troubleshooting procedure (least disruptive first)
1. Check the basics: hard flat surface, clear vents, listen to the fan.
2. Check CPU load and which programs use it.
3. Check the power mode.
4. Look for throttling and unexpected-restart records.
5. Check for updates, including BIOS and the manufacturer's app.
6. Only then think about a fix from section 10.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Blocked vents | Use a hard surface or a stand | None |
| A program using the CPU | Close it, or investigate why | Unsaved work is lost if ended |
| High-performance mode | Switch to Balanced | Low |
| Software or BIOS bugs | Install manufacturer updates | Low to medium |
| Dust in the fan | Clean the vents from outside with short bursts of compressed air | Low |
| Opening the case or repacking thermal paste | Technician job | **High: can damage parts and void the warranty** |
| Swollen or hot battery | Stop using it and take it to a repair shop | Safety risk: do not charge or puncture it |

I practiced diagnosis only. I did not clean, open, repair or stress test anything.

## 11. How to verify a fix
- The laptop stays comfortable during normal work.
- The fan settles when the load drops.
- No new throttling or unexpected-restart records appear.
- The user confirms.

## 12. My lab results

### Baseline (6 December 2026)
| Check | Result |
|---|---|
| CPU | AMD Ryzen 7 5700U. Load 70% at that moment. Current and maximum speed both 1801 MHz. Windows often reports the base speed here, so this does not show throttling. |
| Power plan | "Acer" (a plan from the laptop maker). I did not check how it limits the fan or CPU. |
| Throttling records (event 37) | None found. That does not prove the CPU never throttled. |
| Unexpected restarts (event 41) | Two: 25/10/2026 12:47:07 and 25/08/2026 19:38:29 |

### OneDrive CPU use
- The top processes by total CPU time were OneDrive and OneDrive.Sync.Service, ahead of explorer and Chrome. Total CPU time is not current use.
- Two readings, minutes apart, showed both still using CPU: OneDrive went from about 33,450 s to 33,653 s, and OneDrive.Sync.Service from about 22,058 s to 22,215 s.
- A 10-second measurement showed OneDrive at **104.2%** of one core and OneDrive.Sync.Service at **66.4%** of one core.
- In Task Manager, I noted OneDrive among the heaviest users, with overall CPU about 28 (I read this as percent). I did not record the exact names of other busy processes.
- I did not find out why OneDrive is so active (for example a large sync).

### Unexpected restarts
Both records say the system rebooted without shutting down cleanly, which can mean it stopped responding, crashed or lost power. The event data says more:

| Date | BugcheckCode | PowerButtonTimestamp |
|---|---|---|
| 25/10/2026 12:47:07 | 80 (0x50) | 0 |
| 25/08/2026 19:38:29 | 10 (0xA) | 0 |

A non-zero code means Windows recorded a crash (a blue screen) and not a plain power loss. A power-button timestamp of 0 means no forced power-off was recorded. By Microsoft's stop-code list, 0x50 is PAGE_FAULT_IN_NONPAGED_AREA and 0xA is IRQL_NOT_LESS_OR_EQUAL. Codes like these usually point to a driver or memory-access problem and not to heat, but I did not establish the cause. The 25/10 date is the same as the KB5121794 update in Problem 06. I did not check whether they are linked.

### My observations
- The laptop felt warm to hot after I had used it for a long time.
- I remember that the laptop once did not charge, and I fixed it by changing the adapter. I did not record when this happened or whether it relates to the restarts.
- I did not record which surface the laptop was on, how the fan sounded, or whether the case or battery looked swollen.

### Simulation: sensor not available
`Get-CimInstance -Namespace root/wmi -ClassName NotARealThermalClass` returned *"Invalid class"* (HRESULT 0x80041010). This is what a missing sensor class looks like. It is a simulation, because nothing was actually missing.

### Result
CPU use by OneDrive is a lead for the heat. A real overheating fault was not confirmed, because no temperature was measured.

## 13. Limitations
- No temperature reading was taken. A firmware temperature query was not reported.
- The idle versus video CPU comparison in Task Manager was not reported.
- I did not record fan noise, the surface, or battery condition.
- The restart cause is unknown. The stop-code meanings come from Microsoft's list, and I have not verified them on this laptop.
- I did not test the charger or battery.
- No screenshots are linked in this README.

## 14. Screenshots
None linked. A Task Manager CPU screenshot is safe if it does not show private app names. The restart event text contains no private details.

## 15. Interview questions (draft answers: rewrite in your own words)
1. **A user says the laptop gets very hot. What do you check first?** Airflow and the surface, then Task Manager for programs using the CPU, then the power mode.
2. **What is thermal throttling, and how does the user notice it?** The CPU slows itself to cool down, so the PC feels slow when hot.
3. **How would you tell whether a program or blocked airflow is the cause?** A program shows up as high CPU in Task Manager. Blocked airflow shows heat with low CPU use. On my laptop, OneDrive was using over 100% of a core.
4. **Why shouldn't you run a stress test on a laptop that already overheats?** It adds heat on purpose and could damage hardware.
5. **What would you do if the battery looks swollen?** Stop using it, unplug it, do not charge or puncture it, and take it to a repair shop.
