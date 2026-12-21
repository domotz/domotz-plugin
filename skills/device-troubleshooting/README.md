# Device troubleshooting

Domotz know-how for your AI assistant, loaded on its own when a question needs it.

**What it covers:** How to find out what is wrong with one device: a slow or unresponsive server, a service that is down, unexpected restarts and crashes, disk or hardware errors, or a check of its health or security. Your assistant starts from what Domotz already knows (status history, alerts, metrics, interfaces). When that does not explain the problem, it can propose a Domotz AI analyst: a read-only diagnosis that runs inside the device and writes a report with its evidence.

**Changes it can make:** None on the device. With your approval of each one, it starts an analyst run. A run reads the device through its collector with the credentials stored in Domotz, takes up to about three minutes, and counts against your account's monthly allowance; the assistant tells you how many are left before you decide. Fixes it recommends, such as a reboot, are left to you. Missing logins go through the Domotz forms or a one-time Domotz link, never the chat.

**Limits:** Analysts read Windows, Linux and macOS hosts and devices with working SNMP. They need a login or SNMP access that works in Domotz. They do not read switch ports or firewall VPNs: for those, the assistant answers from the Domotz data. Where analysts are not available, it does that for every device.

It follows the same steps as the AI assistant inside the Domotz app. When something here disagrees
with [help.domotz.com](https://help.domotz.com), the Help Center wins: tell us at
support@domotz.com.

**Ask, for example:**
- The file server at Acme has been slow since this morning: what is wrong with it?
- Why does SRV01 keep rebooting?
- Is the backup NAS about to lose a disk?
