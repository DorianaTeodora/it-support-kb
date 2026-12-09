# Trunk Port Misconfigured

## Problem
Nothing reaches the router any more. PCs can no longer reach their gateway, the server or other VLANs. A `ping` from PC0 to its gateway `192.168.30.1` fails.

![ping to the gateway works](../images/trunk-ping-ok.png)

*Figure 1: Normal state. `ping 192.168.30.1` works.*

![trunk port is listed](../images/trunk-show-before.png)

*Figure 2: Normal state. `show interfaces trunk` lists `Fa0/3` as a trunk with the VLANs 1, 10, 20, 30 and 40.*

![no trunk port](../images/trunk-show-error.png)

*Figure 3: With the fault, `show interfaces trunk` shows no trunk port.*

![ping to the gateway fails](../images/trunk-ping-error.png)

*Figure 4: With the fault, `ping 192.168.30.1` fails (100% packet loss).*

## Possible Causes
- The port between the switch and the router (`Fa0/3`) was changed from trunk to access.
- The allowed VLANs on the trunk were limited.

## Background
A trunk port carries traffic of several VLANs, each marked with a VLAN tag (802.1Q). An access port carries only one VLAN. If the port to the router is an access port, the router cannot receive the traffic of the other VLANs, so no device can reach its gateway.

## Solution Step by Step
1. On the switch, run `show interfaces trunk`. If `Fa0/3` is not listed, it is not a trunk.
2. Check the port with `show running-config interface FastEthernet0/3`.
3. Set the port back to trunk:

   ```
   enable
   configure terminal
   interface FastEthernet0/3
   switchport mode trunk
   end
   ```

4. Wait a short time until the port starts forwarding. Run `show interfaces trunk` again: `Fa0/3` must be listed and the last section must show the VLANs 1, 10, 20, 30 and 40.
5. Test with `ping 192.168.30.1` from PC0.

![trunk port is active again](../images/trunk-show-ok.png)

*Figure 5: After the fix, `Fa0/3` is a trunk again and forwards all VLANs.*

![ping works after the fix](../images/trunk-ping-fixed-ok.png)

*Figure 6: After the fix, `ping 192.168.30.1` works again.*

Note: Right after the change, the last section of `show interfaces trunk` can show `none` for a short time, because the port first goes through the Spanning Tree states. Wait and run the command again.

## When to Escalate
If the trunk is configured correctly and still nothing works, check the router subinterfaces and the cable between the switch and the router. Hand the ticket over to the network administrator.
