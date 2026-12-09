# No Internet: Names Are Not Resolved (DNS)

## Problem
The user enters `www.firma.local` in the browser, but the page does not load. The browser shows the error "Host Name Unresolved". The page works when the IP address `192.168.1.10` is used instead.

![Browser error "Host Name Unresolved"](../images/browser-dns-error.png)

*Figure 1: The browser cannot resolve the name.*

## Possible Causes
- The DNS server on the PC was set manually to 8.8.8.8.
- The DNS service is down.

## Solution Step by Step
1. Open the command prompt and enter `ipconfig /all`.
2. Check the "DNS Servers" entry. The correct value is 192.168.1.10.
3. Switch the network settings to DHCP (or enter the correct DNS server manually).
4. Test with `nslookup www.firma.local` and open the page in the browser.

![nslookup with error](../images/nslookup-error.png)

*Figure 2: Before the fix, `nslookup` fails.*

![nslookup successful](../images/nslookup-ok.png)

*Figure 3: After the fix, the name is resolved to 192.168.1.10.*

## When to Escalate
If the DNS server is set correctly on the PC but `nslookup` still fails, the problem is not the PC. Check whether the server `192.168.1.10` is reachable with `ping`, and pass the ticket on to the administrator.
