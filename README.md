# Windows Troubleshooting Lab

**10 common Windows problems, investigated step by step on a real Windows 11 laptop.**

This is a hands-on learning project for entry-level IT Support, Help Desk and Desktop Support roles. For each problem I document the symptoms, likely causes, the tools and commands I used, what I measured, and what I recommend. I only write down what I actually tested.

## Progress

| # | Problem | Status |
|---|---|---|
| 01 | [Slow computer](Problem-01-Slow-Computer/README.md) | Investigated, not fully resolved (RAM upgrade recommended, pending verification) |
| 02 | [Wi-Fi not connecting](Problem-02-WiFi-Not-Connecting/README.md) | Healthy baseline documented; failure simulation not performed |
| 03 | [No internet access](Problem-03-No-Internet/README.md) | Healthy baseline documented; DNS failure simulated safely |
| 04 | [Printer not printing](Problem-04-Printer-Not-Working/README.md) | Found a virtual printer Paused and resumed it; stuck job not reproduced |
| 05 | [Software not opening](Problem-05-Software-Not-Opening/README.md) | Crash and hang records investigated; Settings app hang cleared with End task; root cause not established |
| 06 | [Windows Update failure](Problem-06-Windows-Update/README.md) | Healthy baseline documented; no update failure found; missing-service error simulated |
| 07 | [No sound from speakers](Problem-07-No-Sound/README.md) | Healthy baseline documented; no sound fault found; mute symptom simulated and undone |
| 08 | [USB device not detected](Problem-08-USB-Not-Detected/README.md) | Healthy USB baseline documented; Bluetooth HID error investigated, cause not established; missing-device error simulated |
| 09 | [Low disk space](Problem-09-Low-Disk-Space/README.md) | Healthy baseline documented (35% free); low-space message and missing drive simulated; nothing deleted |
| 10 | [Computer overheating](Problem-10-Computer-Overheating/README.md) | Baseline and observations documented; OneDrive high CPU lead; two crash restarts found, cause not established; no temperature measured |

## How each problem is documented

1. Problem description and real-world scenario
2. Common causes and symptoms
3. Diagnostic steps and Windows tools used
4. Commands, each explained before use, with risks noted
5. Step-by-step troubleshooting procedure
6. Findings (real measurements) and solution
7. How the fix is verified
8. Screenshots
9. Interview questions

## Test environment

- Acer Aspire A315-44P, AMD Ryzen 7 5700U, 8 GB RAM, NVMe SSD
- Windows 11

## Skills practiced

- Diagnosing performance problems with Task Manager and Resource Monitor
- Working down a network "ladder" (router, internet by number, DNS, port 443) to find which link is broken
- Reading Event Viewer and Reliability Monitor records for crashes and hangs
- Checking services, devices, disks and volumes with read-only PowerShell commands
- Safely simulating failures (missing program, service, device, DNS server) and recording them as simulations
- Separating symptoms from causes and recording what I could not establish
- Reviewing screenshots and command output for private details before publishing
- Writing technical documentation in Markdown and managing it with Git and GitHub

## Repository structure

```
Windows-Troubleshooting-Lab/
├── README.md
├── Problem-01-Slow-Computer/
├── Problem-02-WiFi-Not-Connecting/
├── Problem-03-No-Internet/
├── Problem-04-Printer-Not-Working/
├── Problem-05-Software-Not-Opening/
├── Problem-06-Windows-Update/
├── Problem-07-No-Sound/
├── Problem-08-USB-Not-Detected/
├── Problem-09-Low-Disk-Space/
├── Problem-10-Computer-Overheating/
└── screenshots/
```
