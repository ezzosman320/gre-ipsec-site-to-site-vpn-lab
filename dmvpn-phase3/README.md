# DMVPN Phase 3 over IPsec: A Hub-and-Spoke VPN That Builds Its Own Shortcuts

**In my [GRE over IPsec lab](../README.md), every new site meant a new tunnel and new configuration on both ends. Here I upgraded it to DMVPN Phase 3: one hub tunnel serves every spoke, and spokes build direct encrypted tunnels to each other on demand.**

Three Cisco 7200 routers (an HQ hub and two spokes, CE1 and CE2) are connected through an ISP network in EVE-NG. Traffic between the two spokes starts through the hub, then switches to a direct, encrypted spoke-to-spoke tunnel.

> A lab environment, built for learning. The pre-shared key is replaced with a placeholder wherever it appears in this repo.

![Topology](images/topology.png)

## Why upgrade from GRE over IPsec

| | GRE over IPsec (part 1) | DMVPN Phase 3 (this lab) |
|---|---|---|
| Tunnels | One static tunnel per pair of sites | One multipoint GRE tunnel on the hub for all spokes |
| Adding a site | Configure both ends | Configure only the new spoke |
| Spoke-to-spoke traffic | Always through the hub | Through the hub first, then a direct tunnel built on demand |
| Encryption | Static crypto map and ACL | IPsec profile applied to the tunnel interface |

## At a glance

| | |
|---|---|
| **Routers** | 3 x Cisco 7200: HQ (hub), CE1 and CE2 (spokes), plus an ISP router in the middle |
| **Underlay** | Public (NBMA) addressing and routing through the ISP |
| **Tunnels** | Multipoint GRE (mGRE) |
| **Registration** | NHRP, with authentication, dynamic spoke registration and the hub as next-hop server |
| **Phase 3** | `ip nhrp redirect` on the hub and `ip nhrp shortcut` on the spokes |
| **Routing** | OSPF over the tunnel interfaces |
| **Encryption** | IPsec profile: IKEv1 pre-shared key, AES, SHA-HMAC, transport mode |

## Addressing

| Network | Addresses |
|---|---|
| Tunnel network | 192.168.1.0/24, hub on 192.168.1.1 |
| Hub public (NBMA) address | 1.1.1.1 |
| Spoke public (NBMA) addresses | 1.1.1.6 and 1.1.1.10 |

## How it works

1. **Underlay:** every router can reach the others' public addresses through the ISP. The ISP knows nothing about the tunnel network.
2. **Registration:** each spoke registers its public address with the hub using NHRP. The hub keeps a map of tunnel addresses to public addresses, so it does not need to be configured for each spoke.
3. **Routing:** OSPF runs over the tunnel, so the hub and the spokes exchange routes, including the loopbacks.
4. **Phase 3 shortcut:** the first packet from CE1 to CE2 goes through the hub. The hub notices that both ends are spokes and sends an **NHRP redirect**. The spokes ask each other for their public addresses with NHRP, then build a **direct tunnel** (the shortcut). From then on, traffic skips the hub.
5. **Encryption:** the IPsec profile is attached to the tunnel interface, so every tunnel, including the dynamic spoke-to-spoke ones, is encrypted automatically.

### Key commands

Phase 3 is switched on with two lines:

```
! Hub, on Tunnel0
ip nhrp redirect

! Spokes, on Tunnel0
ip nhrp shortcut
```

OSPF network type on every tunnel interface (see the troubleshooting section):

```
ip ospf network broadcast
```

IPsec is applied as a profile, in transport mode, instead of a crypto map with an ACL:

```
crypto ipsec transform-set <NAME> esp-aes esp-sha-hmac
 mode transport
!
crypto ipsec profile <NAME>
 set transform-set <NAME>
!
interface Tunnel0
 tunnel protection ipsec profile <NAME>
```

## Troubleshooting: OSPF stuck in EXSTART

While configuring OSPF, the neighbor adjacencies kept getting stuck in **EXSTART**. The fix was to set the same OSPF network type on every tunnel interface:

```
ip ospf network broadcast
```

DMVPN uses multipoint GRE, and the default OSPF network-type behavior on the tunnel can cause adjacency problems, depending on how the tunnel is configured. Setting `broadcast` explicitly on the hub and on both spokes made the behavior consistent, and the adjacencies came up to FULL.

![OSPF network type](images/ospf-network-broadcast.png)

## Verification

### The DMVPN is up

The hub sees both spokes registered:

![show dmvpn on the hub](images/show-dmvpn-hub.png)

The NHRP mappings on the hub, learned dynamically as the spokes registered:

![show ip nhrp on the hub](images/show-nhrp-hub.png)

### OSPF over the tunnel

![OSPF neighbors on the hub](images/ospf-neighbors-hub.png)

### IPsec

The IKE and IPsec security associations:

![ISAKMP and IPsec SAs](images/isakmp-ipsec-sa.png)

### Spoke-to-spoke: the Phase 3 proof

A traceroute from CE1 to the CE2 loopback goes **directly to CE2**, without passing through the hub:

![Traceroute after the shortcut](images/traceroute-after.png)

On CE1, `show dmvpn` now lists a **dynamic** entry for CE2, the shortcut tunnel:

![show dmvpn on CE1](images/show-dmvpn-spoke.png)

The routing table on CE1 has an NHRP (`H`) route toward the CE2 network:

![NHRP route on CE1](images/route-nhrp-shortcut.png)

A capture shows ESP packets going **directly between the two spokes**, with no hub involved, and the content is unreadable:

![ESP between the spokes](images/wireshark-esp-spoke-to-spoke.png)

## Key concepts I learned

- **mGRE vs GRE:** one multipoint tunnel interface on the hub replaces one tunnel per site.
- **NHRP:** it is like ARP for tunnels. It maps a tunnel address to a public address, so spokes can register with the hub and find each other.
- **Phase 3:** the hub redirects, and the spokes install a shortcut, so the hub does not have to carry spoke-to-spoke traffic.
- **IPsec profile vs crypto map:** the profile attaches to the tunnel, so new dynamic tunnels are protected without any extra ACL.
- **OSPF network type matters:** it must be consistent across every tunnel interface in the DMVPN.

## Ideas to improve it

- Set `ip ospf priority 0` on the spokes, so the hub is always the DR.
- Tune the tunnel MTU and TCP MSS to avoid fragmentation.
- Use certificates, or IKEv2, instead of an IKEv1 pre-shared key.
- Add a second hub for redundancy.

## Author

Ezzaldien Osman, Junior Network Engineer
LinkedIn: [linkedin.com/in/ezzaldeen-osman-mohamed-3b3a2a259](https://linkedin.com/in/ezzaldeen-osman-mohamed-3b3a2a259)
