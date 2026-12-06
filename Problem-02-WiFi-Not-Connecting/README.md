# Problem 02: Wi-Fi Not Connecting

**Status:** Healthy baseline documented. No Wi-Fi fault was present, and a failure simulation was **not performed**.
**Root cause:** Not applicable (the connection was working)
**Date of investigation:** 5 December 2026
**Type of exercise:** Self-initiated lab on my own laptop (not a real user ticket)

---

## 1. Summary

I documented what a **working** Wi-Fi connection looks like on my Windows 11 laptop, using the same checks I would use to diagnose a "Wi-Fi not connecting" ticket. The adapter was enabled and healthy, the signal was strong, the router gave the laptop a normal IP address, and the router replied to ping with no packet loss. I did not simulate a failure, so this document shows the diagnostic method and a known-good baseline to compare against.

## 2. Problem description

The laptop can't join a Wi-Fi network, or it joins and then drops. This is different from "No internet access" (Problem 03), where the laptop is connected to Wi-Fi but websites don't load. Here the problem is the connection between the laptop and the router.

## 3. Example scenarios (hypothetical)

- A user says "Can't connect to this network," but their phone connects to the same Wi-Fi. This points toward the laptop (settings, driver, saved password).
- A user has no Wi-Fi icon at all. This points toward Airplane mode, a disabled adapter, or a driver problem.

## 4. How a Wi-Fi connection happens

1. **Radio on:** the adapter is enabled and Airplane mode is off.
2. **Find the network:** the laptop sees the network name (SSID).
3. **Authenticate:** the laptop sends the password and the router accepts it.
4. **Get an address:** the router gives the laptop an IP address (DHCP).
5. **Reach the internet:** covered in Problem 03.

Finding which step fails is the whole job.

## 5. Common causes

- Airplane mode on, or the Wi-Fi switch off
- Wi-Fi adapter disabled, or a broken or outdated driver
- Wrong or changed Wi-Fi password
- Router problem (needs a restart, or limits connected devices)
- Weak signal
- The laptop never received an IP address from the router
- A VPN or security software interfering

## 6. Symptoms and what they suggest

| What the user sees | What it suggests |
|---|---|
| No Wi-Fi icon, or no networks listed | Adapter off or driver problem |
| Network listed, but "Can't connect" | Password, router, or settings |
| Connected but "No internet" | See Problem 03 |
| Connects, then drops every few minutes | Weak signal, driver, or power settings |

## 7. Questions I would ask the user

1. Did it ever work on this network? What changed?
2. Do other devices connect to the same Wi-Fi?
3. Is it one network, or every network?
4. Is there an exact error message? (Ask for a screenshot.)

## 8. Tools used

| Tool | Purpose |
|---|---|
| PowerShell (`netsh`, `Get-NetAdapter`, `ipconfig`, `ping`) | Read connection, adapter, address and reachability details |
| Device Manager | Check the adapter and driver status |

## 9. Commands used (all read-only)

| Command | What it does |
|---|---|
| `netsh wlan show interfaces` | Shows the current Wi-Fi connection: state, band, signal and speed |
| `Get-NetAdapter` | Lists network adapters and whether each is Up or Disconnected |
| `ipconfig` | Shows the IP address the laptop received |
| `netsh wlan show drivers` | Shows the Wi-Fi driver name, version and supported standards |
| `ping <router address>` | Sends four test messages to the router and shows reply times |

## 10. Troubleshooting procedure (least disruptive first)

1. Check Airplane mode and the Wi-Fi tile in Quick Settings.
2. Check whether other devices connect (tells you whether the router is the problem).
3. Run `netsh wlan show interfaces` and read the State and Signal.
4. Run `Get-NetAdapter` and check the Wi-Fi adapter is Up.
5. Run `ipconfig` and check the address. An address starting with 169.254 means the router did not give the laptop an address.
6. Check Device Manager for a warning icon on the Wi-Fi adapter.
7. Run the Windows Network troubleshooter.
8. Only then apply a fix from section 12.

## 11. Findings: healthy baseline

| Check | Result | Meaning |
|---|---|---|
| Wi-Fi state | Connected, 5 GHz band, channel 40 | The radio is on and joined to the router |
| Signal | 89% (RSSI -53 dBm) | Strong signal |
| Link speed | 866.7 Mbps both ways | Speed between laptop and router, not internet speed |
| Standard | 802.11ac | The laptop supports Wi-Fi 6 (802.11ax), but this connection used the older standard. Not a fault. |
| Security | WPA2-Personal, CCMP | Standard secure setup |
| Adapter status | Wi-Fi adapter is Up | Adapter working |
| Other adapters | Ethernet, Bluetooth network and a TAP-Windows adapter showed Disconnected | Expected: no cable, no Bluetooth network, no VPN active |
| IP address | In the private 192.168.1.x range (not 169.254) | The router gave the laptop a normal address |
| Wi-Fi driver | MediaTek Wi-Fi 6 MT7921, version 3.5.0.1349, dated 22/09/2025 | Installed, supports 802.11ax and WPA3 |
| Ping to router | 4 sent, 4 received, 0% loss, 3 ms each | Stable, fast link to the router |
| Device Manager | Adapter Properties > Device status: "This device is working properly." | No driver or hardware problem reported |

Note: the ping only tested the path from the laptop to the router. It does not prove the internet is reachable.

## 12. Solutions reference (not performed in this lab)

| Cause | Fix | Risk |
|---|---|---|
| Airplane mode or adapter off | Turn it off, or enable the adapter | None |
| Router glitch | Restart the router (unplug for 30 seconds) | Everyone on that network briefly loses internet |
| Wrong password | Reconnect with the correct password | None |
| No IP address | Disconnect and reconnect to the network | None |
| Driver problem | Update or reinstall the driver in Device Manager | Low |
| Corrupt network settings | Network reset (Settings > Network & internet > Advanced network settings) | **High:** removes all saved Wi-Fi networks and passwords and VPN settings, and needs a restart. Last resort only. |

## 13. How to verify the problem is fixed

- Quick Settings shows the network as Connected.
- `netsh wlan show interfaces` shows State "connected" with a reasonable signal.
- `ipconfig` shows a normal address (not 169.254).
- A website loads and stays connected for several minutes.
- The user confirms.

**Result in this lab:** no fault was present, so no fix was applied.

## 14. Mistakes I made and what I learned

- I typed `Get-NetAdpater` instead of `Get-NetAdapter`. PowerShell named the exact word it could not find, which pointed straight to the typo.
- I typed `netsh wlan drivers` instead of `netsh wlan show drivers`. The error said the command was not found, meaning it was incomplete.

Reading the error text carefully solved both quickly.

## 15. Limitations

- This is a **healthy baseline**. No failure was simulated, so I have not practiced diagnosing an actual Wi-Fi fault.
- Each measurement is a single reading.
- The ping test checked the router only, not the internet.
- Screenshots are not included yet. They need cropping first, because they show the network name and hardware addresses.

## 16. Privacy note

Wi-Fi command output contains the network name, the router's hardware address, the laptop's hardware addresses and IP addresses. I left these out of this document.
![Device Manager: Wi-Fi adapter working properly](../screenshots/02-device-manager-wifi-adapter.png)

## 17. Interview questions (my answers)

**A user can't connect to Wi-Fi. What do you check first?**
Airplane mode and the Wi-Fi switch, then whether other devices connect to the same network, to tell whether the problem is the laptop or the router.

**What is the difference between "can't connect to Wi-Fi" and "connected, no internet"?**
In the first, the laptop can't reach the router. In the second, it reaches the router but not the internet.

**What does an IP address starting with 169.254 mean?**
The laptop did not get an address from the router, so Windows gave itself a temporary one. The router link or DHCP is failing.

**Why check whether other devices connect?**
If they also fail, the router or internet service is the likely cause. If only this laptop fails, the cause is on the laptop.

**When would you use Network reset, and what is the risk?**
As a last resort. It removes all saved Wi-Fi networks and passwords and VPN settings, and needs a restart.
