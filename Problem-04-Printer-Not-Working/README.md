# Problem 04: Printer Not Printing

**Status:** Investigated on virtual printers. I found one printer in a **Paused** state and resumed it. I did not reproduce a visible stuck print job.
**Root cause:** Not determined (I do not know how the printer became paused)
**Date of investigation:** 6 December 2026
**Type of exercise:** Self-initiated lab on my own laptop (not a real user ticket)

---

## 1. Summary

I have no physical printer, so I practiced on the virtual printers that Windows includes. The Print Spooler service was running and the print queue was empty. A later status check showed that **Microsoft Print to PDF was Paused**, which is a classic cause of "nothing prints." I resumed it with a command and confirmed that all printers returned to Normal. I tried to create a stuck job on purpose but did not see one appear in the queue.

## 2. Problem description

The user clicks Print, but nothing comes out. The document may sit in the queue, the printer may show Offline or Paused, or an error may appear.

## 3. Example scenarios (hypothetical)

- "I sent my report to the printer 20 minutes ago and nothing came out. Now I can't print anything." This usually means a stuck job or a paused printer.
- "The printer shows Offline on my laptop, but it looks fine and my colleague can print." This points to the connection between this laptop and the printer.

## 4. How printing works

1. The app sends the document to Windows.
2. The **Print Spooler** service holds it in a queue.
3. Windows uses the **printer driver** to turn it into something the printer understands.
4. The job travels to the printer by USB cable, Wi-Fi or network.
5. The printer prints.

## 5. Common causes

- A stuck job blocking the queue
- The printer is **paused**
- The Print Spooler service stopped
- The printer is offline, switched off, or disconnected
- Wrong default printer
- Missing or corrupt driver
- Out of paper or ink, or a paper jam
- Network or Wi-Fi problem between laptop and printer

## 6. Symptoms and what they suggest

| What the user sees | What it suggests |
|---|---|
| Job stays in the queue ("Printing" or "Error") | Stuck job or spooler problem |
| Nothing happens and the queue looks empty | A paused printer is possible |
| Printer shows "Offline" | Connection, power, or the offline setting |
| Printer isn't listed | Driver or connection problem |
| Prints to the wrong printer | Default printer setting |
| Garbled output | Driver problem |

## 7. Questions I would ask the user

1. Did it ever print from this laptop? What changed?
2. Can other people or devices print to it?
3. Is the printer on, with paper and ink? Any error light?
4. Is there a message, or a job stuck in the queue?

## 8. Tools used

| Tool | Purpose |
|---|---|
| PowerShell | Check printers, the spooler service, the queue and the printer state |
| Settings > Bluetooth & devices > Printers & scanners | See installed printers and the Windows 11 print queue |
| Classic print queue window (`printui.exe`) | Older queue window with a Printer menu |

## 9. Commands used

| Command | What it does | Risk |
|---|---|---|
| `Get-Printer \| Select-Object Name, DriverName, PortName` | Lists printers with their driver and port | None (read-only) |
| `Get-Printer \| Select-Object Name, PrinterStatus` | Shows each printer's status, including **Paused** | None (read-only) |
| `Get-Service Spooler` | Shows whether the Print Spooler service is running | None (read-only) |
| `Get-CimInstance Win32_Printer \| Select-Object Name, Default, PrinterStatus, WorkOffline` | Shows the default printer and whether it is offline | None (read-only) |
| `Get-PrintJob -PrinterName "Microsoft Print to PDF"` | Lists jobs waiting in that printer's queue | None (read-only) |
| `printui.exe /o /n "Microsoft Print to PDF"` | Opens the classic print queue window | None (only opens a window) |
| `Get-CimInstance Win32_Printer -Filter "Name='Microsoft Print to PDF'" \| Invoke-CimMethod -MethodName Resume` | Resumes a paused printer | Low (any waiting job would start processing) |

## 10. Troubleshooting procedure (least disruptive first)

1. Check the physical basics: power, paper, ink, cables, error lights.
2. Check whether other devices can print.
3. Check whether the printer is **paused** (`Get-Printer | Select-Object Name, PrinterStatus`).
4. Open the print queue and look for a stuck job.
5. Check the default printer and the "offline" setting.
6. Check the Print Spooler service.
7. Run the Printer troubleshooter.
8. Only then try a fix from section 14.

## 11. Findings

### Baseline

| Check | Result | Meaning |
|---|---|---|
| Installed printers | OneNote (Desktop), Microsoft Print to PDF, Export to WPS PDF | All three are **virtual printers**. No physical printer is installed. |
| Ports | `nul:`, `PORTPROMPT:`, and a Kingsoft virtual port | None is a USB or network port. `PORTPROMPT:` means Microsoft Print to PDF asks where to save the file. |
| Print Spooler service | Running | Jobs can be queued |
| Default printer | Microsoft Print to PDF | Windows chose it, and "Let Windows manage my default printer" was On |
| Offline setting | `WorkOffline` was False for all three | None was set offline |
| Print queue (`Get-PrintJob`) | Empty every time I checked | No jobs were waiting |
| Windows 11 print queue window | "No print jobs" | Matches the command result |

### The paused printer

| Check | Result |
|---|---|
| `Get-Printer` status check (first time) | Microsoft Print to PDF: **Paused**. The other two: Normal. |
| `Get-Printer` status check (second time) | Microsoft Print to PDF: still **Paused** |
| Resume command | Returned `ReturnValue 0` |
| `Get-Printer` status check (after resuming) | All three printers: **Normal** |

### An important lesson about the commands

The `Win32_Printer` command showed a `PrinterStatus` of 3 (idle) at the start. That value does **not** show whether a printer is paused. `Get-Printer` did show **Paused**. I do not know whether the printer was already paused at the time of the first check. The lesson is that an empty queue does not prove a printer is working, and different commands report different things, so I should check the printer's status directly.

## 12. Attempt to create a stuck job

**Goal:** pause the virtual printer, send a test page, and watch the job wait in the queue.

**What I observed:**

- `Get-PrintJob` returned nothing every time I ran it.
- The new Windows 11 print queue window has no menu bar, and I could not find a pause option in it. I opened the classic queue window with `printui.exe`, which has a Printer menu.
- At one point a **Save Print Output As** dialog appeared during testing.
- I did not establish whether the printer was paused at the moment that dialog appeared.

**What I did not determine:** how the printer became paused, and why no job was visible in the queue. I did not reproduce a stuck job.

## 13. Fix performed

| Problem | Fix | Result |
|---|---|---|
| Microsoft Print to PDF was Paused | Resumed it with the CIM `Resume` method | `ReturnValue 0`, and `Get-Printer` then showed Normal for all printers |

## 14. Solutions reference

| Cause | Fix | Risk |
|---|---|---|
| Printer off, no paper, loose cable | Fix the physical problem | None |
| Printer paused | Uncheck Pause Printing in the classic queue window, or use the Resume command | Low: waiting jobs start printing |
| Wrong default printer | Set the right printer as default | None |
| Stuck job | In the print queue, cancel all documents | The cancelled documents won't print and must be sent again |
| Spooler stopped or stuck | Restart the Print Spooler service | Low, but a job being printed may be interrupted |
| Queue still stuck | Stop the spooler, delete the leftover files in the spool folder, restart the spooler | **Medium:** this deletes files from a Windows system folder. Only do it with a clear reason, and never delete anything else there. |
| Driver problem | Remove and re-add the printer, or update the driver | Low |

I performed only the "printer paused" fix. The others are a reference and were not tested.

## 15. How to verify the problem is fixed

- `Get-Printer` shows Normal (not Paused or Offline).
- The print queue is empty or moving.
- A test page prints.
- The user confirms.

**Result in this lab:** `Get-Printer` showed Normal for all three printers after the fix. I did not print a final test page.

## 16. Limitations

- I have **no physical printer**, so I could not test real printer problems such as cables, paper, ink or Wi-Fi connection.
- All three printers are virtual.
- I could not create a visible stuck job, so I have not practiced clearing one.
- I do not know how the printer became paused.
- Each result is from a single run.
- Screenshots are not included.

## 17. Privacy note

I limited the command output to leave out my computer name. I did not include screenshots, because they show folder names and account details.

## 18. Interview questions (my answers)

**A user says the printer isn't printing. What do you check first?**
The physical basics (power, paper, ink, cables), then whether other devices can print, then whether the printer is paused or offline, and then the queue for a stuck job.

**What does the Print Spooler do?**
It is the Windows service that holds documents in a queue and sends them to the printer. If it stops, nothing prints.

**The queue is empty but nothing prints. What could be wrong?**
The printer may be paused or offline, so I would check the printer's status directly. In my lab, the queue looked empty while the printer showed Paused.

**A document is stuck in the queue. How do you clear it, and what is the risk?**
Cancel the document in the print queue. If that fails, restart the Print Spooler service. The risk is that cancelled documents won't print and must be sent again.

**What does "Printer offline" mean?**
Windows can't communicate with the printer, because it is off, disconnected, or the "work offline" setting is on.
