# WLAN Does Not Connect

## Problem
The laptop cannot connect to the WLAN `Firma-WLAN`. It receives no valid IP address and shows `0.0.0.0`. Before the problem, the laptop had the address `192.168.40.100`.

![ipconfig in the normal state](../images/wlan-ipconfig-ok.png)

*Figure 1: Normal state. The laptop has an address in the range 192.168.40.x and the gateway 192.168.40.1.*

![ipconfig shows 0.0.0.0](../images/wlan-ipconfig-error.png)

*Figure 2: With the wrong WLAN password, `ipconfig /all` shows 0.0.0.0 for the address, mask, gateway and DNS server.*

## Possible Causes
- The WLAN password on the laptop is wrong.
- The WLAN name (SSID) is wrong.
- The laptop is too far away from the access point.
- The access point is switched off or its cable to the switch is unplugged.

## Solution Step by Step
1. Open the WLAN settings of the laptop and check the network name `Firma-WLAN`.
2. Enter the correct WLAN password again.
3. Wait a few seconds. Check that the connection to the access point is back.
4. Switch the IP configuration to Static and back to DHCP to request a new address.
5. Run `ipconfig /all` and check that the laptop has an address in the range `192.168.40.x` and the gateway `192.168.40.1`.

![ipconfig after the fix](../images/wlan-fixed-ipconfig-ok.png)

*Figure 3: After the fix, the laptop has an address in the WLAN network again.*

Note: After the password is changed, the laptop may still show its old address for a while. Request a new address (Static, then DHCP) and check again, otherwise the output can be misleading.

## When to Escalate
If the name and password are correct but the laptop still does not connect, check whether other devices can connect to the access point. If none can, hand the ticket over to the administrator.
