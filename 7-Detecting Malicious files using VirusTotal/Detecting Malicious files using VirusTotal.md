# Detecting Malicious Files Using VirusTotal — Wazuh-Suricata-SIEM-Lab

**Purpose.** Integrate VirusTotal API with Wazuh to automatically analyze and detect malicious files when changes occur in critical directories such as `/root`. This adds automated malware detection capabilities to your SIEM pipeline.

---

## Short summary

This section explains how to configure Wazuh to trigger alerts when files are created or modified in `/root`, and then forward those events to VirusTotal for threat intelligence analysis.

---

## Prereqs

* Wazuh Manager up and running.
* Access to Wazuh Dashboard.
* VirusTotal account with API key.

---

## Configuring Local Rules

Go to **Server Management → Manage rules file**, then open and edit `local_rules.xml`.

![alt text](image-1.png)

Add the following rules:

```xml
<rule id="100200" level="7">
    <if_sid>550</if_sid>
    <field name="file">/root</field>
    <description>File modified in /root directory</description>
</rule>
<rule id="100201" level="7">
    <if_sid>554</if_sid>
    <field name="file">/root</field>
    <description>File added to /root directory</description>
</rule>
```

Save the file and restart the Wazuh manager.

---

## Adding VirusTotal Integration

1. Go to [VirusTotal Join Page](https://www.virustotal.com/gui/join-us) and register for a free account to get your API key.
2. Edit the integration section in your `ossec.conf` (on the Wazuh manager):

```xml
<integration>
    <name>virustotal</name>
    <api_key>[your api key]</api_key>
    <rule_id>100200,100201</rule_id>
    <alert_format>json</alert_format>
</integration>
```

Restart the Wazuh manager after applying the changes.

---

## Testing the Integration

Go to the `/root` directory on your monitored system and create or modify a test file:

```bash
cd /root
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.com
```

You should receive two alerts:

* One for the file addition in `/root`.
* One from VirusTotal indicating analysis results.

![alt text](image.png)

---

## Quick Notes

* Ensure the integration rule IDs match your local rules.
* VirusTotal's free API has request limits; avoid excessive file modifications.

