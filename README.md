<div align="center">

# IPsec VPN Design Across an ISP Router

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-IPSEC-2ea44f)

</div>

---

## Overview

A VPN design where the two branches are not directly connected: an ISP router sits between them, and a web server hangs off that router.

| Item | Detail |
|---|---|
| **Lab date** | 1 March 2026 |
| **WAN** | 1.1.1.0/24 and 2.1.1.0/24 through the ISP router |
| **IKE phase 1** | AES, SHA, pre-shared key, DH group 2, lifetime 86400 |
| **IPsec phase 2** | esp-aes with esp-sha-hmac |
| **VLANs** | 10, 20, 30 and 40 |
| **Web server** | 200.100.100.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.4.0 0.0.0.255
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.4.0 0.0.0.255
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.3.0 0.0.0.255
!
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
!
crypto ipsec transform-set MYSET esp-aes esp-sha-hmac
!
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 1.1.1.2
 set transform-set MYSET
 match address 110
!
interface Serial0/2/1
 crypto map VPN-MAP
```

> 📝 **Note:** This repository holds the design and the Packet Tracer file. No verification output was captured. On the diagram the peer is 1.1.1.2, which is the ISP router. For a branch-to-branch tunnel the peer must be the address of the other branch router.

## Key Takeaways

- The ISP router needs no crypto configuration. It only forwards encrypted packets.
- Each branch must be able to reach the public address of the other branch before the tunnel can form.
- Four ACL lines cover every pair of VLANs, and the remote router needs the mirror image.

## Files

| File | Description |
|---|---|
| `IPsec-VPN-Across-an-ISP-Router-Crypto-Map-Design.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |

*Lab completed on 1 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
