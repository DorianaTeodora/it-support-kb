# PC in the Wrong VLAN

## Problem
A PC in the Administration department (PC2) receives an address from the wrong network. Instead of `192.168.20.100`, it gets an address in the range `192.168.30.102` (the IT network) and has other network access than expected.

![ipconfig in the normal state](../images/vlan-ipconfig-ok.png)

*Figure 1: Normal state. PC2 has an address in the range 192.168.20.100 and the gateway 192.168.20.1.*

![ipconfig with an address from the wrong VLAN](../images/vlan-wrong-ipconfig-error.png)

*Figure 2: With the wrong VLAN on the switch port, PC2 gets an address in the range 192.168.30.102.*

## Possible Causes
- The switch port of the PC is assigned to the wrong VLAN.
- The cable was plugged into a port of another VLAN.

## Background
The VLAN of a switch port decides which network a device belongs to. The DHCP server hands out an address that matches the network of the VLAN. If the port is in VLAN 30, the PC receives an address for VLAN 30, even though the PC itself was not changed.

## Solution Step by Step
1. On the PC, run `ipconfig /all` and compare the address and gateway with the VLAN plan.
2. On the switch, run `show vlan brief` and find the port of the PC (here `Fa0/2`).
3. If the port is in the wrong VLAN, correct it:

   ```
   enable
   configure terminal
   interface FastEthernet0/2
   switchport access vlan 20
   end
   ```

4. On the PC, switch the IP configuration to Static and back to DHCP to request a new address.
5. Check with `ipconfig /all` that the address is in the range `192.168.20.100`, with the gateway `192.168.20.1`.

![ipconfig with the correct address](../images/vlan-fixed-ipconfig-ok.png)

*Figure 3: After the fix, PC2 is back in VLAN 20.*

## When to Escalate
If the port is in the correct VLAN but the PC still receives an address from another network, check the DHCP pools on the server and the relay settings on the router, and hand the ticket over to the administrator.
