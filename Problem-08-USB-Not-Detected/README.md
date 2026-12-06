# Problem 08: USB Device Not Detected

**Status:** Healthy USB baseline documented. One Bluetooth HID entry with an error was found and investigated (peripheral works, cause not established). A "device not found" error was simulated. A real USB device was not plugged in during this lab.

## 1. Problem description
The user plugs in a USB device (flash drive, mouse, phone, printer cable) and nothing happens. There may be no drive letter, an "Unknown USB Device" message, or a "USB device not recognized" error.

## 2. Real-world scenarios
- "I plugged in my flash drive and nothing appears in File Explorer." (Windows may see the drive but not give it a drive letter)
- "My mouse worked yesterday, but now the laptop doesn't see it." (port, cable or driver)

## 3. What happens when you plug in a USB device
1. The port supplies power and the device announces itself.
2. Windows detects it and loads a driver.
3. For a storage drive, Windows reads it and assigns a drive letter.
4. The device appears in File Explorer or Settings.

## 4. Common causes
- Faulty cable, port or device
- Loose connection, or a hub with too little power
- Driver problem or a disabled device
- Power saving turned off the port
- A drive with no drive letter, or a damaged file system
- A drive that shows as "RAW" (Windows can't read its format)

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Nothing happens at all | Port, cable or device |
| "USB device not recognized" | Driver, power or faulty device |
| Warning icon in Device Manager | Driver problem |
| Drive in Disk Management with no letter | Needs a drive letter |
| "You need to format the disk" | File system damaged or unreadable |
| Works in one port but not another | The port |

## 6. Questions to ask the user
- What device is it, and did it ever work on this laptop?
- Does it work on another computer or port?
- Do any lights on the device turn on?
- Is it plugged into a hub?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Device Manager | Warning icons, USB controllers, disk drives |
| Disk Management | Drives with or without letters |
| Settings > Bluetooth & devices | Connected devices |
| Safely Remove Hardware | Eject drives safely |
| PowerShell | The commands below |

## 8. Commands used (all read-only)
```powershell
Get-PnpDevice -PresentOnly -Class USB | Select-Object FriendlyName, Status
Get-PnpDevice -PresentOnly | Where-Object { $_.Status -ne 'OK' } | Select-Object FriendlyName, Class, Status
Get-Disk | Select-Object Number, FriendlyName, BusType, Size, OperationalStatus
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, HealthStatus, SizeRemaining
Get-PnpDevice -FriendlyName "notarealdevice"
```

## 9. Troubleshooting procedure (least disruptive first)
1. Check the basics: plug in firmly, try another port or cable, remove any hub.
2. Try the device on another computer.
3. Check whether Windows sees it (Device Manager, Disk Management, the commands above).
4. Restart the PC and try again.
5. Look for a warning icon or a missing drive letter.
6. Only then try a fix from section 10.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Loose cable or bad port | Try another port or cable | None |
| Temporary glitch | Unplug, wait, plug in again | None |
| Hub with too little power | Plug straight into the laptop | None |
| Device not detected | Restart the PC | Low; save work first |
| Driver problem | Update the driver or scan for hardware changes | Low |
| Corrupt driver | Uninstall the device, then replug | Medium |
| Drive has no letter | Assign a letter in Disk Management | Medium: choose the right drive |
| "Need to format the disk" | Format the drive | **High: erases everything on it.** Never a first step. |

I practiced diagnosis only. I did not run any fix, change any driver or format anything.

## 11. How to verify a fix
- The device appears in Device Manager without a warning icon.
- A drive appears in File Explorer and opens.
- It still works after unplugging and replugging, and the user confirms.

## 12. My lab results

### Baseline
| Check | Result |
|---|---|
| USB controllers and hubs | Two USB root hubs and two AMD USB 3.10 host controllers, all OK |
| USB Composite Devices | Two, both OK. I did not identify what they are. |
| Present devices not OK | One: `Bluetooth HID Device` (class HIDClass), status Error |
| Disks | One: the internal Kingston NVMe drive (512,110,190,592 bytes), Online. No USB drive was connected. |
| Volumes | Recovery volume and C:, both Healthy |

### Bluetooth HID error
| Item | Result |
|---|---|
| Entry | Bluetooth HID Device |
| Problem | Code 10, `CM_PROB_FAILED_START`, status `0xC0000001` |
| Peripheral (Ultima Navigator) | Connected and working normally |
| Driver changes | None |

Windows reports that one Bluetooth HID entry failed to start, but the peripheral works. One possible explanation is that the error belongs to a secondary interface of the device. **This is not confirmed**: I did not identify which Device Manager entry the error belongs to. The status code `0xC0000001` is a general failure code and does not name a cause. I record this as "error reported, no user-visible effect, cause not established". It is a Bluetooth entry, so it is not a USB fault.

### Simulation: device not found
`Get-PnpDevice -FriendlyName "notarealdevice"` returned: *"No Win32_PnPEntity objects found with property 'Name' equal to 'notarealdevice'."* This is what "device not found" looks like. It is a simulation, because no real device was missing.

### Result
The USB hardware is detected and working. I did not reproduce a real "USB device not detected" problem.

## 13. Limitations
- No USB storage device was plugged in, so I did not test the before and after change in `Get-Disk` or a drive letter being assigned.
- I did not report checking Device Manager for warning icons.
- I did not identify the two USB Composite Devices.
- I did not identify which entry has the Bluetooth error, so the "secondary interface" idea is unconfirmed.
- No screenshots are linked in this README.

## 14. Screenshots
None linked. Check any screenshot for device names that include personal names before using it. Do not show Bluetooth device lists.

## 15. Interview questions (draft answers: rewrite in your own words)
1. **A user's flash drive doesn't show up. What do you check first?** Plug it into another port, then check whether Windows sees it in Device Manager or Disk Management.
2. **How do you tell a bad port from a bad device?** Try the device in another port and on another computer. If it fails everywhere, the device is likely at fault. If it works elsewhere, suspect the port or driver.
3. **What does a warning icon in Device Manager mean?** Windows found a problem with that device. The device status box shows an error code.
4. **A drive shows in Disk Management with no letter. What does that mean?** Windows detects the drive but has not assigned it a letter, so it does not appear in File Explorer.
5. **Why shouldn't you format a drive as the first fix?** Formatting erases the data, so it should come only after safer steps and only if the data is not needed.
