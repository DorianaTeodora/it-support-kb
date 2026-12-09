# Port Shut Down: PC Has No Network Connection

## Problem
The user's PC (PC0) has no network connection. The PC shows `0.0.0.0` as its IPv4 address and cannot reach the gateway `192.168.30.1`. Before the problem, the PC had the address `192.168.30.100`.

![ipconfig in the normal state](../images/port-shutdown-ok.png)

*Figure 1: Normal state. PC0 has the address 192.168.30.100 and the gateway 192.168.30.1.*

![ipconfig shows 0.0.0.0](../images/port-shutdown-ipconfig-error.png)

*Figure 2: With the port shut down, `ipconfig /all` shows 0.0.0.0 for the address, mask, gateway and DNS server.*

![ping to the gateway fails](../images/port-shutdown-ping-error.png)

*Figure 3: `ping 192.168.30.1` fails.*

## Possible Causes
- The switch port of the PC was shut down by an administrator (`shutdown`).
- The network cable is unplugged or defective.
- The switch is switched off.

## Solution Step by Step
1. Check the cable and the link light on the PC and on the switch.
2. On the switch, open the CLI and run `show ip interface brief`. Look for the port of the PC (here `FastEthernet0/1`).
3. If the status is "administratively down", the port was shut down. Enable it:

   ```
   enable
   configure terminal
   interface FastEthernet0/1
   no shutdown
   end
   ```

4. On the PC, switch the IP configuration to Static and back to DHCP to request a new address.
5. Check with `ipconfig /all` that the PC has an address in the range `192.168.30.x`, and test with `ping 192.168.30.1`.

![ipconfig after the fix](../images/port-shutdown-fixed-ok.png)

*Figure 4: After `no shutdown`, the PC has an address again.*

Note: Right after the port is shut down, the PC may still show its old address. Request a new address (Static, then DHCP) and test with `ping` to see the real state.

## When to Escalate
If the port is up but the PC still has no link, the cable or the network card is probably defective. Hand the ticket over to the person responsible for the hardware.
