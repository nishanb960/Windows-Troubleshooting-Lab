# Problem 03: No Internet Access

**Status:** Healthy baseline documented. A DNS failure and an unreachable host were **simulated safely** (no real outage occurred).
**Root cause:** Not applicable (the internet was working)
**Date of investigation:** 5 December 2026
**Type of exercise:** Self-initiated lab on my own laptop (not a real user ticket)

---

## 1. Summary

I documented what a **working** internet connection looks like on my Windows 11 laptop and practiced a "ladder" of tests that separates the Wi-Fi link, the internet, and DNS. All tests passed. I then used a reserved test address to simulate a DNS failure and an unreachable host, without changing any setting on my laptop, to learn what those failures look like.

## 2. Problem description

The laptop is connected to Wi-Fi, but websites and apps won't load. The link to the router works, but something beyond it is broken.

## 3. Example scenarios (hypothetical)

- "The Wi-Fi shows connected, but my browser says 'This site can't be reached,' and everyone in the house has the same problem." This points to the router or the internet provider.
- "WhatsApp works on my phone with mobile data, but my laptop can't open any website." This may point to the laptop's DNS or proxy settings.

## 4. The path data takes

1. **Laptop to router** (tested in Problem 02).
2. **Router to the internet provider (ISP).** If this fails, nobody on the network has internet.
3. **DNS,** which turns a name like `google.com` into an IP address. If DNS fails, names don't work but raw numbers still do.
4. **The browser or app,** which a proxy, VPN or firewall can block.

## 5. Common causes

- The internet provider is down, or the router lost its connection
- The router needs a restart
- DNS problems
- Stale network settings on the laptop
- A VPN or proxy setting blocking traffic
- A firewall or security program blocking the browser
- A browser-only problem

## 6. Symptoms and what they suggest

| What the user sees | What it suggests |
|---|---|
| All devices have no internet | Router or ISP |
| Only this laptop has no internet | Laptop settings, DNS, proxy, VPN |
| Some sites work, others don't | DNS, or one site is down |
| Apps work but the browser doesn't (or the reverse) | Browser or proxy issue |

## 7. Questions I would ask the user

1. Do other devices on the same Wi-Fi have internet?
2. Is it every website, or only some?
3. Is a VPN running? Did anything change recently?
4. Are the router's lights normal?

## 8. Tools used

| Tool | Purpose |
|---|---|
| Command Prompt and PowerShell | Run the tests below |

## 9. Commands used (all read-only)

| Command | What it does |
|---|---|
| `ping <router address>` | Tests the link to the router |
| `ping 8.8.8.8` | Tests the internet by number, without DNS |
| `ping google.com` | Tests the internet by name, which needs DNS |
| `nslookup google.com` | Asks DNS for google.com's address and shows which server answered |
| `Get-DnsClientServerAddress` | Lists the DNS servers the laptop uses |
| `Test-NetConnection google.com -Port 443` | Checks the laptop can open a secure web connection |
| `netsh winhttp show proxy` | Shows whether a system-wide proxy is set |

Note: `ping` and `nslookup` work in both Command Prompt and PowerShell. `Get-DnsClientServerAddress` and `Test-NetConnection` are PowerShell commands.

## 10. Troubleshooting procedure (the ladder)

| Step | Test | If it fails, suspect |
|---|---|---|
| 1 | Ping the router | Wi-Fi link (Problem 02) |
| 2 | Ping 8.8.8.8 | Router or ISP |
| 3 | Ping google.com | DNS |
| 4 | `Test-NetConnection ... -Port 443` | Firewall, proxy, or a blocked port |
| 5 | Check proxy and VPN settings | Proxy or VPN |
| 6 | Try another browser | Browser problem |

Ping can be blocked on some networks, so a failed ping alone is not proof. The port 443 test is a useful cross-check.

## 11. Findings: healthy baseline

| Test | Result | Meaning |
|---|---|---|
| Ping the router | 4 sent, 4 received, 0% loss, about 3 ms | The Wi-Fi link is healthy |
| Ping 8.8.8.8 | 0% loss, average 22 to 23 ms | The internet works by number |
| Ping google.com | 0% loss, average 23 to 24 ms | DNS and the internet work by name |
| `nslookup google.com` | Returned both IPv6 and IPv4 addresses | DNS answered correctly |
| `Test-NetConnection google.com -Port 443` | `TcpTestSucceeded : True` | The laptop can open a secure web connection |
| `netsh winhttp show proxy` | "Direct access (no proxy server)" | No proxy in the way |

**Observations**

- The ping and port tests to google.com used **IPv6**, while the ping to 8.8.8.8 used **IPv4**. Windows prefers IPv6 when it is available.
- `google.com` resolved to a **different IPv6 address** on different runs. This is normal, because Google runs many servers.
- The Wi-Fi adapter's DNS servers are not Google's. They appear to belong to my internet provider.
- Several adapters list placeholder IPv6 DNS entries. Windows adds these to adapters with no real IPv6 DNS, so they can be ignored.

## 12. Failure simulation

I used `192.0.2.1`, an address reserved for documentation that never answers. These commands only ask questions, so no setting on my laptop was changed.

| Test | Result | Meaning |
|---|---|---|
| `nslookup google.com 192.0.2.1` | The request timed out repeatedly and ended with "Request to UnKnown timed-out" | The DNS server never answered, so the name could not be resolved. This is what a **DNS failure** looks like. |
| `ping -n 2 192.0.2.1` | 2 sent, 0 received, 100% loss | This is what an **unreachable host** looks like. |
| `ping 8.8.8.8` (afterwards) | 4 sent, 4 received, 0% loss, average 23 ms | The real internet still worked |

**Key lesson:** a DNS failure does not mean the internet is down. In a real DNS failure, `ping 8.8.8.8` works but `ping google.com` fails, which points to DNS.

**Caution:** this was a simulation. It asked a single unreachable server. It was not a real outage, and my laptop's DNS settings were never changed.

## 13. Solutions reference (not performed in this lab)

| Cause | Fix | Risk |
|---|---|---|
| Router or ISP glitch | Restart the router (unplug for 30 seconds); contact the ISP | Everyone on the network briefly loses internet |
| Stale DNS cache | `ipconfig /flushdns` | Very low: first lookups are briefly slower |
| Stale address | `ipconfig /release` then `ipconfig /renew` | Low: disconnects from the network for a few seconds |
| Bad DNS server | Change the DNS server in adapter settings | Low, but note the old value so it can be undone |
| Proxy or VPN | Turn it off in Settings > Network & internet > Proxy | Low |
| Corrupt network stack | Network reset | **High:** removes saved Wi-Fi networks, passwords and VPN settings, and needs a restart. Last resort only. |

## 14. How to verify the problem is fixed

- The ping ladder passes at every step.
- A website loads in the browser and keeps loading for several minutes.
- The user confirms.

**Result in this lab:** no fault was present, so no fix was applied.

## 15. Screenshots

![DNS failure simulation (1 of 2)](../screenshots/03-dns-failure-simulation-1.png)

![DNS failure simulation (2 of 2)](../screenshots/03-dns-failure-simulation-2.png)
![DNS Ping ladder](../screenshots/03-ping-ladder-healthy.png)
![Ping ladder (part 2)](../screenshots/03-ping-ladder-healthy-part2.png)


## 16. Limitations

- This is a **healthy baseline plus a simulation**. I have not diagnosed a real internet outage.
- Each result is from a single run.
- I did not test from a second device or a browser.
- I did not determine whether my DNS servers are assigned by the router or set elsewhere.
- Ping can be blocked on some networks, so it is not proof on its own.

## 17. Privacy note

Some of the output contains my internet provider's DNS server name and addresses, and my IPv6 addresses. I left these out of this document and did not screenshot them.

## 18. Interview questions (my answers)

**A user is connected to Wi-Fi but has no internet. What do you do?**
I ping the router, then 8.8.8.8, then a website name. Where the ladder stops working tells me whether the problem is the Wi-Fi link, the router or ISP, or DNS.

**What does ping 8.8.8.8 test that ping google.com doesn't?**
It tests the internet without using DNS. If it works but the name ping fails, the problem is DNS.

**What is DNS, and how can you tell when it's the problem?**
DNS turns names into IP addresses. When it's the problem, pinging a number works but pinging a name fails.

**All devices lose internet. Where is the likely problem?**
The router or the internet provider, because the problem isn't specific to one laptop.

**When would you restart the router, and what is the risk?**
When the ladder shows the router or ISP side is failing. The risk is that everyone on the network briefly loses internet.
