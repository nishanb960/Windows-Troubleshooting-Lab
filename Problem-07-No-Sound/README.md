# Problem 07: No Sound from Speakers

**Status:** Healthy baseline documented. Sound worked on this laptop. A "no sound" symptom was created safely by muting, then undone. No repair was needed.

## 1. Problem description
The user plays a video or music and hears nothing. The volume icon may show a cross, the wrong device may be selected, or sound may work in one app only.

## 2. Real-world scenarios
- "My laptop was fine yesterday. Today there's no sound, and the speaker icon has a red cross." (muted volume, stopped audio service, or driver problem)
- "I'm on a call and can't hear anyone." (often the wrong output device is selected)

## 3. How sound reaches your ears
1. An app sends audio to Windows.
2. The Windows Audio service mixes it and picks an output device (speakers, headphones, Bluetooth).
3. The sound driver talks to the sound hardware.
4. The hardware plays it.

## 4. Common causes
- Volume muted or turned down (system, app or device)
- Wrong output device selected
- Headphones or Bluetooth connected, so sound goes there
- Windows Audio service stopped
- Missing, disabled or faulty driver
- An update changed the driver
- Hardware fault or loose cable

## 5. Symptoms and what they suggest
| What the user sees | What it suggests |
|---|---|
| Cross on the volume icon | Muted, or no output device |
| Sound works in one app only | That app's volume or settings |
| Sound plays through the wrong device | Wrong default output |
| No output devices listed | Driver or hardware problem |
| Crackling or distorted sound | Driver, enhancements or hardware |

## 6. Questions to ask the user
- Is the volume muted or very low? Is any headphone or Bluetooth device connected?
- Does it fail in every app or only one?
- Did it ever work? What changed?
- Does sound work through headphones?

## 7. Windows tools
| Tool | Purpose |
|---|---|
| Volume icon | Mute state and quick output choice |
| Settings > System > Sound | Output devices, volume, test sound |
| Volume mixer | Per-app volume |
| Audio troubleshooter | Guided checks |
| Device Manager | Sound devices and warning icons |
| Services | Windows Audio service |

## 8. Commands used (all read-only)
```powershell
Get-Service Audiosrv, AudioEndpointBuilder | Select-Object Name, Status, StartType
Get-PnpDevice -Class MEDIA | Select-Object FriendlyName, Status
Get-PnpDevice -Class AudioEndpoint | Select-Object FriendlyName, Status
```

## 9. Troubleshooting procedure (least disruptive first)
1. Check the basics: volume, mute, cables, headphones.
2. Check the volume icon and the selected output device.
3. Check per-app volume in the Volume mixer.
4. Play the test sound in Sound settings.
5. Check the audio services and devices.
6. Run the Audio troubleshooter.
7. Check Device Manager for a warning icon.
8. Only then try a fix from section 10.

## 10. Solutions (safest to riskiest)
| Cause | Fix | Risk |
|---|---|---|
| Muted or low volume | Unmute, raise volume | None |
| Wrong output device | Pick the right one in Sound settings | None |
| Stuck audio service | Restart Windows Audio | Low; sound stops briefly |
| Driver glitch | Update or roll back the driver | Low to medium |
| Driver corrupt | Uninstall the device and restart so Windows reinstalls it | Medium |
| Hardware fault | Repair or replace | Depends |

I practiced diagnosis only. I did not run any fix or change any driver.

## 11. How to verify a fix
- The test sound plays in Sound settings.
- A video or song plays with sound in a real app.
- It keeps working after a restart, and the user confirms.

## 12. My lab results

### Baseline
| Check | Result |
|---|---|
| Windows Audio (`Audiosrv`) | Running, startup Automatic |
| `AudioEndpointBuilder` | Running, startup Automatic |
| Sound hardware list (`-Class MEDIA`) | 18 entries, all with status OK. Four are built-in or Windows audio components (Realtek, two AMD audio entries and a Microsoft streaming proxy). Most of the rest appear to be paired Bluetooth devices. I did not list their names, because they can include personal names. |
| Playback and recording devices | `Microphone Array (AMD Audio Device)` OK; `Speakers (Realtek(R) Audio)` OK; `Headphones (Realtek(R) Audio)` Unknown |

"OK" for a Bluetooth entry only means Windows knows the device. It does not mean the device is connected now.

### Sound settings test
| Check | Result |
|---|---|
| Selected output device | "Windows Speaker 2", as shown in Sound settings |
| Test sound | Heard, from the laptop speaker |
| Bluetooth or headphones connected | No |

Note: the name "Windows Speaker 2" does not match any name in the PowerShell list above, and I did not establish how the two relate.

### Simulation: muted volume
| Step | Result |
|---|---|
| Muted using the taskbar speaker icon | The icon showed a mute symbol |
| Sound while muted | Silent |
| Unmuted | Sound returned |

This created a real "no sound" symptom caused by one setting, then undid it. It shows how a simple mute can look like a hardware or driver fault. It is a simulation, because nothing was actually broken.

### Result
No audio fault was found. No repair or driver change was needed.

## 13. Limitations
- There was no real fault, so I could not practice diagnosing a driver or hardware failure.
- The headphone entry showed status Unknown. I did not test the headphone jack, so I cannot say why.
- I tested the Sound settings test sound. I did not describe testing sound in another app.
- Bluetooth entries in the device list may not be connected. Their status OK says nothing about whether they work.
- No screenshots are linked in this README.

## 14. Screenshots
None linked. Safe candidates after checking: the audio services output and the playback device list. Do not show the sound hardware list (it can contain personal names) or the Settings window top-left (it shows an account name).

## 15. Interview questions (draft answers: rewrite in your own words)
1. **A user has no sound. What do you check first?** Volume and mute, then the selected output device, then headphones or Bluetooth that might be taking the sound.
2. **What does the Windows Audio service do?** It mixes audio from apps and sends it to the output device. If it stops, there is no sound.
3. **Sound works in headphones but not in the speakers. What does that suggest?** The audio chain works. The problem is likely the speaker output selection, the speaker device, or the speakers themselves.
4. **How would you tell a driver problem from a muted volume?** Check the mute state and the test sound first. Then check whether Device Manager and the device list show the sound device as working. In my lab, a mute made everything silent while every device still showed OK.
5. **What is the risk of uninstalling an audio driver?** Sound may stop until Windows reinstalls it. It could install a different driver, so I would only do it after safer steps.
