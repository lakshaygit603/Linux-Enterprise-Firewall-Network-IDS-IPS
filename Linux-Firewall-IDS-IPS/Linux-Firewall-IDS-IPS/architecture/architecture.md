# Lab Architecture

A Linux box acts as the **gateway firewall** between an untrusted zone (attacker)
and a protected internal zone (victim). All traffic between zones is forced
through the firewall, where **nftables** enforces policy and **Suricata**
inspects — and, in IPS mode, drops — malicious packets.

```
        RED ZONE (untrusted)                        GREEN ZONE (protected)
        10.10.10.0/24                               10.20.20.0/24
     ┌────────────────────┐                      ┌────────────────────────┐
     │   KALI (attacker)  │                      │ METASPLOITABLE (victim)│
     │   10.10.10.100     │                      │   10.20.20.50          │
     └─────────┬──────────┘                      └───────────┬────────────┘
               │ eth1                                         │ eth0
               │                                              │
        enp0s8 │ 10.10.10.1          ┌──────────┐   enp0s9    │ 10.20.20.1
               └────────────────────►│ FIREWALL │◄────────────┘
                                     │ fw-gateway│
                                     │  nftables │  default-deny + NAT
                                     │  Suricata │  IDS (sniff) / IPS (NFQUEUE)
                                     └─────┬─────┘
                                    enp0s3 │ NAT  (uplink / internet)
                                           ▼
                                      [ Internet ]
```

## Hosts

| Host | Role | OS | Zone / IP |
|------|------|----|-----------|
| `fw-gateway` | **Firewall + IDS/IPS** | Ubuntu Server 26.04 | gateway — enp0s8 `10.10.10.1`, enp0s9 `10.20.20.1`, enp0s3 NAT |
| `KALI` | Attacker | Kali Linux | red zone — `10.10.10.100` |
| `Metasploitable 2` | Protected victim | Ubuntu 8.04 (vulnerable) | green zone — `10.20.20.50` |

VirtualBox **Internal Networks** named `red zone` and `green zone` act as the two
isolated switches; the firewall bridges them with IP forwarding + NAT.

## Traffic & inspection flow
1. Kali routes to the victim's network via the firewall (`10.10.10.1`).
2. Packets enter on **enp0s8**, are checked by the **nftables forward policy**,
   and (in IPS mode) diverted into **NFQUEUE 0**.
3. **Suricata** matches them against 53k ET Open rules + the custom rule and
   returns an accept/drop verdict.
4. Allowed traffic is routed out **enp0s9** to the victim; malicious traffic is
   **dropped** and logged.
5. `ttl=63` on packets reaching the victim confirms the one-hop traversal of the
   firewall.
