# 02 — Network Integration and DHCP Protocol Analysis

**Status:** Connectivity and packet capture verified in a specific test topology.

## Objective
Provide Internet connectivity to a physical Ubuntu Server via a Windows laptop's mobile broadband connection, then use packet-level evidence to explain dynamic addressing and troubleshoot failures.

## Test architecture
```text
4G cellular uplink
      |
Windows laptop — Internet Connection Sharing (NAT + DHCP)
      | Wi-Fi, 192.168.137.1/24
 ZTE LAN / access-point path
      | Ethernet
Ubuntu Server — DHCP client, observed 192.168.137.81
```

This topology documents the successful test; it does not imply the Internet-sharing arrangement is always active.

## Verified results
- Ubuntu obtained a DHCP lease from the ICS network.
- The server reached public IP addresses and resolved domain names.
- A Wireshark capture included DHCP **Discover → Offer → Request → Acknowledgment (DORA)**.
- The client/server address exchange and relevant UDP ports were inspected.
- A manually configured iPhone successfully used the shared connection during testing.

## Findings and limitations
- Initial ICS routing and Internet access failures were investigated before the successful test.
- The iPhone's automatic DHCP lease issue was not conclusively resolved; temporary static configuration worked.
- The original cause of intermittent ICS failures remains unconfirmed.
- The address 192.168.137.81 was a DHCP lease, not a promised permanent server address.

## Evidence
An original Wireshark DORA screenshot was retained in the user's private portfolio materials. It is **not uploaded here** until the image is reviewed and redacted.

## Skills demonstrated
DHCP message sequencing, IPv4 addressing, NAT, route and DNS verification, physical-network troubleshooting, and protocol capture interpretation.
