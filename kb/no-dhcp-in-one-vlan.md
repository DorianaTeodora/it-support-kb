# No DHCP in One VLAN

## Problem
A PC in one VLAN (PC2 in the Administration VLAN) receives no IP address and shows `0.0.0.0`, while PCs in other VLANs still receive addresses.

![ipconfig in the normal state](../images/dhcp-relay-before-ok.png)

*Figure 1: Normal state. PC2 has an address in the range 192.168.20.x.*

![ipconfig shows 0.0.0.0](../images/dhcp-relay-ipconfig-error.png)

*Figure 2: Without the DHCP relay, PC2 has no address.*

![relay is not set on the router](../images/dhcp-relay-show-error.png)

*Figure 3: `show ip interface GigabitEthernet0/0.20` shows that the helper address is not set.*

## Possible Causes
- The DHCP relay (`ip helper-address`) is missing on the router interface of that VLAN.
- The DHCP server has no address pool for that VLAN.
- The DHCP service on the server is switched off.

## Background
A DHCP request is a broadcast. A router does not forward broadcasts between networks. The DHCP server is in another VLAN (`192.168.1.10`), so the router must forward the request with a relay (`ip helper-address`).

## Solution Step by Step
1. Check the DHCP service and the pool for the VLAN on the server (`Services > DHCP`).
2. On the router, check the subinterface of the VLAN:

   ```
   show ip interface GigabitEthernet0/0.20
   ```

   Look for `Helper address is 192.168.1.10`. If it says `not set`, the relay is missing.
3. Add the relay:

   ```
   enable
   configure terminal
   interface GigabitEthernet0/0.20
   ip helper-address 192.168.1.10
   end
   ```

4. On the PC, switch the IP configuration to Static and back to DHCP.
5. Check with `ipconfig /all` that the PC has an address in the range `192.168.20.x`.

![ipconfig after the fix](../images/dhcp-relay-ipconfig-ok.png)

*Figure 4: After the fix, PC2 receives an address again.*

## When to Escalate
If the relay is configured and the pool exists but the PC still receives no address, check the trunk between the switch and the router and hand the ticket over to the network administrator.
