# Suricata configuration changes

Suricata 8.0.3 was installed from the Ubuntu repo (`sudo apt install -y suricata`)
and the Emerging Threats Open ruleset pulled with `sudo suricata-update`
(**53,598 rules enabled**). Two edits were made to `/etc/suricata/suricata.yaml`:

## 1. HOME_NET = the protected network
So that inbound attacks from the untrusted zone are treated as EXTERNAL -> HOME:
```bash
sudo sed -i 's#HOME_NET: "\[.*\]"#HOME_NET: "[10.20.20.0/24]"#' /etc/suricata/suricata.yaml
```
Result:
```yaml
vars:
  address-groups:
    HOME_NET: "[10.20.20.0/24]"
    EXTERNAL_NET: "!$HOME_NET"
```

## 2. Monitoring interface = enp0s8 (attacker-facing)
All attack traffic enters the firewall on `enp0s8`, so Suricata sniffs there in
IDS mode:
```bash
sudo sed -i 's/eth0/enp0s8/g' /etc/suricata/suricata.yaml
sudo sed -i 's/eth0/enp0s8/g' /etc/default/suricata
```

## 3. Register the custom rule file
```bash
sudo sed -i 's|  - suricata.rules|  - suricata.rules\n  - local.rules|' /etc/suricata/suricata.yaml
```

## Start / reload
```bash
sudo systemctl restart suricata      # IDS mode (AF_PACKET on enp0s8)
# rule reload without full restart:
sudo kill -USR2 $(pidof suricata)     # or: sudo suricatasc -c reload-rules
```

> Note: with 53k+ rules, a restart/reload takes 1-3 minutes on a small VM - the
> new ruleset is not live until loading **completes** (watch for "Engine started"
> in `/var/log/suricata/suricata.log`).
