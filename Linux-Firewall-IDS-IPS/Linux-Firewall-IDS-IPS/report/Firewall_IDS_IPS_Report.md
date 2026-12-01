# Linux Enterprise Firewall & Network IDS/IPS — Technical Report

**Author:** Lakshay Kumar
**Role focus:** Blue Team / Network Security
**Environment:** Isolated VirtualBox lab (all machines self-owned)

---

## 1. Objective

Build a Linux **gateway firewall** from scratch with **nftables** (default-deny,
NAT, zone segmentation) and layer **Suricata** on top as a **network IDS**, then
an inline **IPS**. Route a real attacker and a vulnerable victim through the
firewall, detect real attacks, write a custom detection rule, and block an attack
inline.

## 2. Lab environment

| Host | Role | OS | Zone / IP |
|------|------|----|-----------|
| `fw-gateway` | Firewall + IDS/IPS | Ubuntu Server 26.04 | gateway (enp0s8 `10.10.10.1`, enp0s9 `10.20.20.1`, enp0s3 NAT) |
| `KALI` | Attacker | Kali Linux | red zone `10.10.10.100` |
| `Metasploitable 2` | Protected victim | Ubuntu 8.04 (vulnerable) | green zone `10.20.20.50` |

**Zones** = two VirtualBox Internal Networks (`red zone`, `green zone`). The
firewall has three NICs: NAT (uplink), red, and green.

---

## 3. Build walkthrough (with commands)

### 3.1 Firewall VM networking
Three adapters in VirtualBox — Adapter 1 = NAT, Adapter 2 = Internal Network
`red zone`, Adapter 3 = Internal Network `green zone`.

Static zone IPs via netplan (`/etc/netplan/99-firewall.yaml`, see `config/`):
```bash
sudo netplan apply
ip a                       # enp0s8 -> 10.10.10.1, enp0s9 -> 10.20.20.1
```

Turn the box into a router:
```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl -w net.ipv4.ip_forward=1
```

### 3.2 The nftables firewall (default-deny + NAT)
Policy written to `/etc/nftables.conf` (see `config/nftables.conf`) and loaded:
```bash
sudo nft -f /etc/nftables.conf
sudo systemctl enable --now nftables
sudo nft list ruleset
```
Key design: `input` and `forward` default to **DROP**; only loopback,
established/related, ICMP, SSH (management), internal-outbound, and the
attacker→victim demo path are allowed; everything else is **logged and dropped**;
NAT masquerades internal traffic out `enp0s3`.

### 3.3 Attacker & victim onto the zones
**Metasploitable (victim)** on the green zone:
```bash
sudo ifconfig eth0 10.20.20.50 netmask 255.255.255.0 up
sudo route add default gw 10.20.20.1
ping -c 3 10.20.20.1                 # reaches the firewall
```
**Kali (attacker)** on the red zone + a route to the victim via the firewall:
```bash
sudo ip addr add 10.10.10.100/24 dev eth1
sudo ip link set eth1 up
sudo ip route add 10.20.20.0/24 via 10.10.10.1
ping -c 3 10.20.20.50                # ttl=63 -> went THROUGH the firewall
```

### 3.4 Suricata IDS
```bash
sudo apt update && sudo apt install -y suricata
# HOME_NET = protected net; monitor the attacker-facing interface
sudo sed -i 's#HOME_NET: "\[.*\]"#HOME_NET: "[10.20.20.0/24]"#' /etc/suricata/suricata.yaml
sudo sed -i 's/eth0/enp0s8/g' /etc/suricata/suricata.yaml
sudo suricata-update                 # 53,598 ET Open rules enabled
sudo systemctl restart suricata
```

---

## 4. Attacks, detections & prevention

### 4.1 Nmap recon → IDS detection (MITRE T1046)
Attacker:
```bash
sudo nmap -A 10.20.20.50             # traceroute shows 2 hops via the firewall
```
Watched live on the firewall:
```bash
sudo tail -f /var/log/suricata/fast.log
```
Result — a flood of signatures, e.g.:
- `ET SCAN Suspicious inbound to Oracle SQL / mySQL / MSSQL / PostgreSQL`
- `ET SCAN Nmap Scripting Engine User-Agent Detected` (Priority 1)
- `ET SCAN Potential VNC Scan / SSH Scan`, `GPL RPC portmap`, protocol anomalies

See `evidence/05-ids-detect-nmap-etscan.png`. **The IDS caught the recon
comprehensively.**

### 4.2 Custom rule (detection engineering, sid:1000001)
Rule file `/var/lib/suricata/rules/local.rules` (registered in `suricata.yaml`):
```
alert tcp $EXTERNAL_NET any -> $HOME_NET 23 (msg:"CUSTOM Unauthorized Telnet to internal server - cleartext protocol"; flow:to_server; classtype:policy-violation; priority:1; sid:1000001; rev:1;)
```
Triggered from Kali with `telnet 10.20.20.50`, the rule fires repeatedly
(`evidence/06-custom-rule-telnet-alert.png`).

### 4.3 IPS — block it inline (prevention) 🛡️
Divert cross-zone traffic into NFQUEUE and run Suricata inline; set the rule to
`drop` (see `config/ips-nfqueue-rules.md`):
```bash
sudo sed -i 's/^alert /drop /' /var/lib/suricata/rules/local.rules
sudo nft insert rule inet filter forward iifname "enp0s8" oifname "enp0s9" queue num 0 bypass
sudo nft insert rule inet filter forward iifname "enp0s9" oifname "enp0s8" queue num 0 bypass
sudo systemctl stop suricata
sudo suricata -D -q 0 -c /etc/suricata/suricata.yaml
```
Result:
- `fast.log` now shows **`[Drop]`** on the Telnet (`evidence/07`).
- From Kali, `telnet 10.20.20.50` **hangs and never connects** (SYN dropped),
  while `ping 10.20.20.50` **still replies** — targeted prevention (`evidence/08`).

---

## 5. Detection & prevention summary

| Attack / event | MITRE | Caught/stopped by | Action |
|----------------|-------|-------------------|--------|
| Nmap scan | T1046 | Suricata IDS (ET SCAN) | alert |
| Unauthorized Telnet | T1021 / policy | Custom rule `sid:1000001` | alert → **drop** |
| Telnet (inline) | — | Suricata IPS (NFQUEUE) | **blocked** |
| Unapproved cross-zone flow | — | nftables default-deny | **dropped + logged** |

---

## 6. Problems solved (real troubleshooting)

A network-security build is mostly troubleshooting — highlights:

1. **Ubuntu Server "Login incorrect"** → reset the account password via GRUB
   **recovery mode** (`mount -o remount,rw /` → `passwd <user>`).
2. **netplan YAML typos** (`version:2`, `enp03`, `dhcp:`) broke the config →
   fixed in place with targeted `sed` and re-applied.
3. **SSH copy-paste setup** — "connection refused" because `ssh` was run from
   inside a *guest* VM, not the real host; and OpenSSH wasn't installed →
   installed `openssh-server`, added a VirtualBox NAT **port-forward 2222→22**,
   and connected from the real host for paste support.
4. **nftables heredoc left a stray `EOF`** (Windows CRLF on paste) → the file
   wouldn't load → removed the last line with `sudo sed -i '$ d'`.
5. **Suricata systemd start timeout** — loading 53k rules exceeds the default
   limit → systemd override `TimeoutStartSec=600`.
6. **`Ctrl+Z` suspended commands** mid-run → learned to use `Ctrl+C` to cancel
   and `q` to exit pagers.
7. **Metasploitable kernel panic** (`IO-APIC + timer doesn't work`) → disabled
   **I/O APIC** and set **1 CPU** in VirtualBox.
8. **Kali couldn't reach the firewall (100% loss)** → the VirtualBox Internal
   Network names didn't match (`rede zone` vs `red zone`); fixing the name to be
   identical put both NICs on the same virtual switch.
9. **Custom rule didn't fire** → a rule reload was *"already in progress"*
   (53k rules take 1-3 min); the rule only goes live once loading **completes**.
10. **IPS didn't block at first** → Suricata was still loading rules when tested,
    and `queue ... bypass` is fail-open, so traffic passed until **"Engine
    started"** appeared; after it finished loading, the Telnet was dropped.

---

## 7. Key takeaways

- **Defense in depth:** the firewall (nftables) and the IDS/IPS (Suricata) are
  two independent layers — the firewall controls *who can talk to whom*, the
  IPS controls *what crosses even on allowed paths*.
- **Default-deny** is the foundation of a real firewall; every allow is explicit.
- **IDS → IPS** is a config shift (AF_PACKET sniff → NFQUEUE inline) plus
  changing rule actions from `alert` to `drop`.
- Large rulesets have a **load latency** — detections/blocks are only live once
  the engine has finished loading; verify before testing.

## 8. Next steps
- Make the Suricata IPS a persistent systemd service (NFQUEUE mode on boot).
- Forward Suricata `eve.json` into a SIEM (Wazuh) to correlate network + host
  alerts (ties this project to my SOC Home Lab project).
- Add rate-limiting / connection-tracking rules and Active Response.
