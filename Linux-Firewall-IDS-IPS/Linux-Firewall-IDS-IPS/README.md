# 🧱🛡️ Linux Enterprise Firewall & Network IDS/IPS

A hands-on **blue-team / network-security** project: a Linux box built from
scratch into an **enterprise gateway firewall** (nftables, default-deny, NAT,
zone segmentation) with **Suricata** running as a **network IDS** and then an
inline **IPS** that actively *blocks* attacks crossing it.

I routed a real attacker (Kali) and a vulnerable victim (Metasploitable 2)
through the firewall, launched real attacks, **detected** them, **engineered a
custom detection rule**, and finally **blocked** the attack inline.

> Everything here is real and reproducible — the screenshots are from my own lab,
> the configs are the ones I deployed, and the detections/blocks fired on live traffic.

![Firewall](https://img.shields.io/badge/Firewall-nftables-blue)
![IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-Suricata%208.0-00799c)
![Focus](https://img.shields.io/badge/Focus-Network%20Security-success)
![Rules](https://img.shields.io/badge/ET%20Open-53%2C598%20rules-red)

🎬 **Demo video:** [`demo/Firewall_IDS_IPS_Demo.mp4`](demo/) — a 3.5-minute walkthrough of the build, the attack, detection, custom rule, and the inline block.

---

## 🎯 What this project demonstrates

- Building a **Linux gateway firewall** by hand with **nftables** — default-deny input/forward, stateful rules, NAT masquerade, zone segmentation, logging.
- **Network segmentation & routing** — an untrusted zone and a protected zone bridged by the firewall.
- Deploying **Suricata** as a **network IDS** with the full Emerging Threats Open ruleset.
- **Detecting a live attack** — an Nmap scan surfaced as dozens of ET SCAN signatures.
- **Detection engineering** — writing a **custom Suricata rule** and validating it.
- **IPS (prevention)** — flipping Suricata inline via **NFQUEUE** to *drop* the attack while legitimate traffic keeps flowing.
- Mapping activity to **MITRE ATT&CK**.

---

## 🧱 Architecture

A Linux firewall bridges an **untrusted red zone** and a **protected green zone**
(full diagram: [`architecture/architecture.md`](architecture/architecture.md)):

| Host | Role | Zone / IP |
|------|------|-----------|
| `fw-gateway` | **Firewall + IDS/IPS** (Ubuntu + nftables + Suricata) | gateway — `10.10.10.1` / `10.20.20.1` |
| `KALI` | Attacker | red zone — `10.10.10.100` |
| `Metasploitable 2` | Protected victim | green zone — `10.20.20.50` |

![Traffic routed through the firewall](evidence/01-topology-ping-through-firewall.png)
*The attacker reaches the victim only **through** the firewall — `ttl=63` confirms the one-hop traversal.*

---

## 🔑 The build, end to end

### 1 — The firewall (nftables, default-deny + NAT)
Hand-written policy: drop by default, allow only stateful/approved flows, NAT
internal traffic out. Full config: [`config/nftables.conf`](config/nftables.conf).

![nftables ruleset](evidence/02-firewall-nftables-ruleset.png)

### 2 — Suricata IDS watching the wire
Suricata 8.0.3 with **53,598 ET Open rules**, sniffing the attacker-facing
interface (`enp0s8`).

![Suricata running](evidence/03-suricata-ids-running.png)

### 3 — Attack → detection (Nmap recon, MITRE T1046)
An aggressive Nmap scan from Kali against the victim lights Suricata up:

![Nmap scan from Kali](evidence/04-attack-nmap-scan-kali.png)

![IDS detects the scan](evidence/05-ids-detect-nmap-etscan.png)
*ET SCAN signatures for Oracle/MySQL/MSSQL/PostgreSQL/VNC, Nmap Scripting Engine, protocol anomalies — comprehensive recon detection.*

### 4 — Detection engineering (custom rule, sid:1000001)
A custom rule flags unauthorized **Telnet** (cleartext) from the untrusted zone
to the internal server. Rule: [`rules/local.rules`](rules/local.rules).

![Custom rule firing](evidence/06-custom-rule-telnet-alert.png)

### 5 — IPS: block the attack inline 🛡️
Suricata is moved **inline** via NFQUEUE and the rule set to `drop`
([`config/ips-nfqueue-rules.md`](config/ips-nfqueue-rules.md)). The Telnet attack
is now **dropped**:

![IPS dropping the attack](evidence/07-ips-block-drop-firewall.png)
*`fast.log` now shows **`[Drop]`** on the Telnet — Suricata is removing the packets inline.*

![Attacker blocked, ping still works](evidence/08-ips-block-kali-view.png)
*The attacker's `telnet` hangs and never connects (SYN dropped), while `ping` still replies — **targeted** prevention, not a dead link.*

---

## 🔎 Detections at a glance

| Attack | MITRE | Layer that caught/stopped it | Evidence |
|--------|-------|------------------------------|----------|
| Nmap port/service scan | T1046 Network Service Discovery | Suricata IDS (ET SCAN sigs) | fast.log flood |
| Unauthorized Telnet (cleartext) | T1021 Remote Services / policy violation | **Custom rule `sid:1000001`** | CUSTOM alert |
| Telnet (prevention) | — | **Suricata IPS — `[Drop]`** | inline block |
| Any unapproved cross-zone flow | — | **nftables default-deny** | FW-DROP log |

---

## 🛠️ Skills demonstrated

**Firewalling:** nftables rule design, default-deny, stateful filtering, NAT/masquerade, logging, zone segmentation
**Networking:** Linux routing & IP forwarding, netplan, VirtualBox internal networks, multi-NIC gateway
**IDS/IPS:** Suricata deploy, ET Open ruleset, HOME_NET/EXTERNAL_NET tuning, AF_PACKET IDS, **NFQUEUE inline IPS**
**Detection engineering:** Suricata rule syntax (`drop`/`alert`, `flow`, `classtype`, `sid`), rule reload, validation
**Offensive (for testing):** Nmap recon, Telnet probing to validate detection & prevention
**Frameworks:** MITRE ATT&CK, severity/priority triage

---

## 📂 Repository layout

```
Linux-Firewall-IDS-IPS/
├── README.md
├── architecture/architecture.md        ← topology + traffic flow
├── config/
│   ├── netplan-99-firewall.yaml         ← zone IPs
│   ├── sysctl-ip-forward.conf           ← routing
│   ├── nftables.conf                    ← the firewall policy
│   ├── suricata-config-changes.md       ← HOME_NET / interface / rule-file
│   └── ips-nfqueue-rules.md             ← how IPS inline mode is wired
├── rules/local.rules                    ← custom detection/prevention rule
├── report/Firewall_IDS_IPS_Report.md    ← full report: every command + problems solved
├── evidence/                            ← screenshots from the live lab
└── demo/                                ← 3.5-min demo video
```

---

## 👤 Author

**Lakshay Kumar** — Cybersecurity student focused on blue-team / network security.
🔗 GitHub: [github.com/lakshaygit603](https://github.com/lakshaygit603) · TryHackMe: [lakshaykumar3989](https://tryhackme.com/p/lakshaykumar3989)

> ⚠️ Built entirely in an isolated personal VirtualBox lab, on machines I own, for
> defensive learning only.
