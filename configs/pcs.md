# PC configuration

The four PCs are set with static addresses in the Windows network settings (Network and internet, Ethernet, IP assignment, Edit). There is no DHCP server in this lab, so DNS is left empty.

| PC | Switch port | VLAN | IP address | Subnet mask | Gateway |
|---|---|---|---|---|---|
| PC-A | Switch-A Fa0/10 | 10 | 10.10.10.11 | 255.255.255.0 | 10.10.10.1 |
| PC-B | Switch-A Fa0/11 | 10 | 10.10.10.12 | 255.255.255.0 | 10.10.10.1 |
| PC-C | Switch-C Fa0/10 | 20 | 10.20.20.11 | 255.255.255.0 | 10.20.20.1 |
| PC-D | Switch-C Fa0/11 | 20 | 10.20.20.12 | 255.255.255.0 | 10.20.20.1 |

The gateway addresses are the HSRP virtual IPs shared by Router-1 and Router-2, not the address of one interface.

## Verification (run in Command Prompt)

```
ipconfig
ping 10.10.10.1
ping -n 2 10.20.20.11 | find "Reply"
tracert -d 10.20.20.11
arp -a | find "00-00-0c"
```
