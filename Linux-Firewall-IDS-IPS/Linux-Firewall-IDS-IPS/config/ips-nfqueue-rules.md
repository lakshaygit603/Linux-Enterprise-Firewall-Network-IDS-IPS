# Enabling IPS (inline blocking) mode

By default Suricata runs as a passive **IDS** (sniffing `enp0s8` via AF_PACKET).
To make it an **IPS** that can *drop* malicious traffic, packets crossing the
firewall are diverted into an **NFQUEUE**, and Suricata is run in inline (`-q`)
mode so its verdict (accept/drop) decides each packet's fate.

## 1. Divert attacker <-> victim traffic into NFQUEUE 0
Added to the nftables `forward` chain (inserted at the top so it runs first):

```bash
sudo nft insert rule inet filter forward iifname "enp0s9" oifname "enp0s8" queue num 0 bypass
sudo nft insert rule inet filter forward iifname "enp0s8" oifname "enp0s9" queue num 0 bypass
```

`bypass` = fail-open: if Suricata is not reading the queue, traffic still flows
(so the lab never fully locks up). SSH management is on the `input` chain, so it
is never affected by these `forward`-chain rules.

## 2. Run Suricata inline on the queue
```bash
sudo systemctl stop suricata           # stop passive IDS mode
sudo suricata -D -q 0 -c /etc/suricata/suricata.yaml
```

## 3. Make the rule block (not just alert)
Change the custom rule's action from `alert` to `drop` (see `rules/local.rules`):
```bash
sudo sed -i 's/^alert /drop /' /var/lib/suricata/rules/local.rules
```

## Result
A `drop` rule now removes matching packets inline. In `fast.log` the action
changes from the default to **`[Drop]`**, and the attacker's connection never
completes — while unrelated traffic (e.g. ICMP) still passes.
