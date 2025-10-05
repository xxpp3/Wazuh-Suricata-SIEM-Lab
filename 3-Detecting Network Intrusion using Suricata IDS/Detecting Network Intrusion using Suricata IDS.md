# Detecting Network Intrusion using Suricata IDS — Wazuh-Suricata-SIEM-Lab

**Purpose.** Install and run Suricata IDS on the Ubuntu victim, load Emerging Threats community rules, forward Suricata logs (`eve.json`) to Wazuh via the agent, and validate that intrusion alerts are visible in the Wazuh dashboard.

---

## Short summary

Set up Suricata, import rules, link its JSON logs to Wazuh agent config, restart the agent, and generate traffic through NAT to trigger alerts.
You’ll confirm it’s running by checking `fast.log` and verifying detection events in Wazuh **Threat Hunting** and **Discover** dashboards.

---

## Prereqs

* Ubuntu victim with Wazuh agent installed and active.
* Wazuh manager (Docker).
* Internet access to pull Suricata rules.
* Root or sudo privileges.

---

You can either follow me or this link (mine includes fixes for common issues):
🔗 [https://github.com/0xrajneesh/Suricata-IDS-Home-Lab/blob/main/installing-suricata.md](https://github.com/0xrajneesh/Suricata-IDS-Home-Lab/blob/main/installing-suricata.md)

---

## Installing Suricata

If you hit command issues, run this exact sequence:

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt update
sudo apt install -y suricata
```

When prompted for geo location — select any.
(It's used for GeoIP enrichment only.)

---

## Loading Emerging Threats Rules

```bash
sudo mkdir -p /etc/suricata/rules
cd /tmp/ && curl -LO https://rules.emergingthreats.net/open/suricata-6.0.8/emerging.rules.tar.gz
tar -xvzf emerging.rules.tar.gz && sudo mv rules/*.rules /etc/suricata/rules/
sudo chmod 640 /etc/suricata/rules/*.rules
```

---

## Linking Suricata Logs to Wazuh

To forward logs, add this snippet to the Wazuh agent config file `/var/ossec/etc/ossec.conf`:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Then restart the agent:

```bash
/var/ossec/bin/wazuh-control restart
# or
sudo systemctl restart wazuh-agent
```

---

## Running Suricata

Start Suricata in daemon mode:

```bash
sudo systemctl start suricata
```

Check logs to confirm it’s running:

```bash
sudo tail -f /var/log/suricata/suricata.log
```

![alt text](/mnt/data/a5f6881b-6fda-4802-bff4-57c18cd4918e.png)

---

## Networking setup

In my case, I used **two adapters**:

* NAT: for Wazuh connection
* Bridged: for Suricata monitoring (HIDS)

I couldn’t reach the attacker → victim with one adapter even after port forwarding.
This setup fixed it.

![alt text](image1.png)
![alt text](image4.png)

When editing `/etc/suricata/suricata.yaml`, make sure to set the correct IP and interface:

```yaml
HOME_NET: "<UBUNTU_2ndadapter_IP>"
EXTERNAL_NET: "any"

default-rule-path: /etc/suricata/rules
rule-files:
  - "*.rules"

stats:
  enabled: yes

af-packet:
  - interface: <your_2nd_adapter_interface>  # e.g. enp0s8
```

Make sure the **2nd adapter** has the same IP range as your host:
If host = `192.168.1.4/24`, adapter = `192.168.1.x/24`.

---

## Common problems and fixes

to know which error you have run
```bash
tail -f /var/log/suricata/suricata.log
```
if you see any warning look for the name and here's some probleme i got

**1. Permission denied for unix socket `/var/run/suricata`:**

```bash
sudo mkdir -p /var/run/suricata
sudo chown suricata:suricata /var/run/suricata
```

**2. Rule file permission errors (`tail -f /var/log/suricata/suricata.log` fails):**

```bash
sudo chown -R root:suricata /etc/suricata/rules
sudo chmod 640 /etc/suricata/rules/*.rules
```

After fixing, Suricata logs should appear correctly in:

```bash
/var/log/suricata/fast.log
```

To check in real time:

```bash
sudo tail -f /var/log/suricata/fast.log
```

---

## Validation in Wazuh

Once logs flow correctly, Wazuh will parse and tag them under **IDS / Suricata**.

From your attacker (Kali) host, test it with:

```bash
nmap -sS -O -sV 192.168.1.6
```

In **Wazuh Dashboard → Threat Hunting**, you should see an alert like this:

![alt text](image-2.png)

Or in **Discover**, filter events with:

```
rule.groups:ids AND rule.groups:suricata
```

![alt text](image-3.png)

---

## Quick troubleshooting

* **Suricata running but no logs:** Wrong interface or no traffic. Confirm traffic hits the NIC in `/etc/suricata/suricata.yaml`.
* **No alerts in Wazuh:** Check if agent `ossec.conf` has `eve.json` section and agent is connected.
* **Permission errors:** Fix socket and rule directory ownerships.
