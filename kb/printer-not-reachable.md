# Printer Not Reachable

## Problem
Users cannot print. A `ping` from a PC to the printer (`192.168.1.50`) fails, although the printer is switched on and connected to the switch.

![ping to the printer works](../images/printer-ping-ok.png)

*Figure 1: Normal state. The printer replies to `ping 192.168.1.50`.*

![printer configuration with a wrong address](../images/printer-config-error.png)

*Figure 2: The printer has the wrong IP address 192.168.2.50.*

![ping to the printer fails](../images/printer-ping-error.png)

*Figure 3: `ping 192.168.1.50` fails.* [CONFIRM: the exact result in the lab, for example "Request timed out"]

## Possible Causes
- The printer has a wrong IP address (for example in another network).
- The network cable is not connected or the printer is switched off.
- The printer address configured on the PC does not match the real address.

## Background
The printer is connected to the same switch and is in VLAN 10, but its address `192.168.2.50` belongs to another network. A PC in the network `192.168.1.0/24` does not find it there, so the connection fails.

## Solution Step by Step
1. Check that the printer is switched on and the cable is connected.
2. Check the IP configuration of the printer (`Config > FastEthernet0`). It must be `192.168.1.50` with the mask `255.255.255.0`.
3. Correct the IP address and the subnet mask on the printer.
4. Test from a PC with `ping 192.168.1.50`.

![ping to the printer works after the fix](../images/printer-ping-fixed-ok.png)

*Figure 4: After the fix, the printer replies again.*

## When to Escalate
If the IP address is correct and the printer still does not reply, check the switch port and the VLAN of the printer (VLAN 10). If these are correct as well, hand the ticket over to the administrator.
