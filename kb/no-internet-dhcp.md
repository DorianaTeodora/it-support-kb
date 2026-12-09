# No Internet: No IP Address from the DHCP Server

## Problem
The user has no internet access. The PC shows `0.0.0.0` as its IPv4 address. Neither the server `192.168.1.10` nor the gateway `192.168.1.1` can be reached with `ping`.

![ipconfig shows 0.0.0.0](../images/dhcp-ipconfig-error.png)

*Figure 1: `ipconfig /all` shows the IPv4 address 0.0.0.0.*

![ping fails](../images/dhcp-ping-error.png)

*Figure 2: Both `ping` commands fail (100% packet loss).*

## Possible Causes
- The DHCP service on the server is switched off.
- The network cable of the PC is not connected.
- The address pool of the DHCP server is exhausted.

## Solution Step by Step
1. Open the command prompt and enter `ipconfig /all`. Check whether the IPv4 address is `0.0.0.0`.
2. On the server, check whether the DHCP service is switched on.
3. Switch the DHCP service on if it is off.
4. Set the IP configuration on the PC to DHCP so that the PC requests a new address.
5. Check with `ipconfig /all` that the PC now has an address in the range `192.168.1.x`, and test with `ping 192.168.1.10`.

![ipconfig shows a valid address](../images/dhcp-ipconfig-ok.png)

*Figure 3: After the fix, the PC has an address in the range 192.168.1.x.*

![ping works](../images/dhcp-ping-ok.png)

*Figure 4: `ping 192.168.1.10` is successful.*

## When to Escalate
If the DHCP service is switched on but the PC still receives no address, the address pool is probably exhausted or another device has already taken the address. In this case, pass the ticket on to the administrator.
