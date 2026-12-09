# Wrong Default Gateway

## Problem
A PC (PC0) can reach devices in its own network, such as the router `192.168.30.1`, but not the server `192.168.1.10` or devices in other VLANs. It has a valid IP address.

![ipconfig with a wrong gateway](../images/gateway-ipconfig-error.png)

*Figure 1: `ipconfig /all` shows the default gateway 192.168.30.99 instead of 192.168.30.1.*

![ping results](../images/gateway-ping-error.png)

*Figure 2: `ping 192.168.30.1` works, but `ping 192.168.1.10` fails (100% packet loss).*

## Possible Causes
- The default gateway was entered manually with a wrong address.
- The PC uses a static configuration instead of DHCP.

## Background
A PC only needs a gateway to reach devices in other networks. For devices in its own network, it does not use the gateway. That is why the router in the same network answers, while the server in another network does not.

## Solution Step by Step
1. Run `ipconfig /all` and check the default gateway. For VLAN 30 it must be `192.168.30.1`.
2. Test the gateway: `ping 192.168.30.1`.
3. Correct the gateway, or switch the PC to DHCP so that it receives the correct values.
4. Check again with `ipconfig /all`.
5. Test with `ping 192.168.1.10`.

![ipconfig after the fix](../images/gateway-fixed-ok.png)

*Figure 3: After the fix, the gateway is 192.168.30.1 and the server is reachable.*

## When to Escalate
If the gateway is correct but destinations in other networks are still not reachable, check the router and the trunk. Hand the ticket over to the network administrator.
