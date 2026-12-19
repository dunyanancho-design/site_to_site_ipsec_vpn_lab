# Site-to-Site IPsec VPN with DHCP & NAT Exemption (Cisco Packet Tracer)

A Cisco Packet Tracer lab implementing a **Site-to-Site IPsec VPN** between **R-HQ** and **R-Branch** across **R-ISP**, paired with local **DHCP pools** for `PC0` and `PC1` and **NAT exemption ACLs** so VPN traffic is not overloaded by NAT.

## Topology

- **HQ LAN:** `192.168.10.0/24` (`R-HQ` `Gi0/1` = `192.168.10.1`, `Switch0`, `PC0` via DHCP)
- **WAN HQ ↔ ISP:** `203.0.113.0/30` (`R-HQ` `Gi0/0` = `203.0.113.2`, `R-ISP` = `203.0.113.1`)
- **WAN ISP ↔ Branch:** `198.51.100.0/30` (`R-ISP` = `198.51.100.1`, `R-Branch` `Gi0/0` = `198.51.100.2`)
- **Branch LAN:** `192.168.20.0/24` (`R-Branch` `Gi0/1` = `192.168.20.1`, `Switch1`, `PC1` via DHCP)

## Key VPN & DHCP Parameters

- **ISAKMP Policy 10:** AES encryption, Pre-Share authentication, DH Group 2
- **Pre-Shared Key:** `WmsVpnKey2026`
- **IPsec Transform Set:** `TS-AES` (`esp-aes esp-sha-hmac`)
- **Crypto Map:** `VPN-MAP` applied to `GigabitEthernet0/0` on `R-HQ` and `R-Branch`
- **DHCP Pools:** `LAN-HQ` and `LAN-BRANCH` (excluding `.1–.9`)
- **NAT Exemption:** Extended ACL `NAT-EXEMPT` (`deny` interesting VPN traffic before `permit` outbound LAN traffic)

## Repository Files

- `README.md` — Project overview and structure
- `lab_report.html` — Detailed lab guide and troubleshooting report (exportable to PDF)
- `configs/R-HQ.txt` — Configuration commands for `R-HQ`
- `configs/R-Branch.txt` — Configuration commands for `R-Branch`
- `configs/R-ISP.txt` — Configuration commands for `R-ISP`

## Verification Summary

- DHCP IP leasing verified on `PC0` and `PC1`.
- Default routes (`0.0.0.0/0`) verified toward `R-ISP`.
- Bidirectional `ping` verified between `PC0` (`192.168.10.10`) and `PC1` (`192.168.20.10`) with `0%` packet loss.