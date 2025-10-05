# Detecting Vulnerabilities — Wazuh-Suricata-SIEM-Lab

**Purpose.** Enable and verify Vulnerability Detection in Wazuh to identify known CVEs and weak points on connected agents. This ensures the SIEM continuously scans agents for outdated packages or software vulnerabilities.

---

## Short summary

In this step, we ensure Vulnerability Detection is active on the Wazuh manager and correctly reflected on the agent. You can enable it manually in the Wazuh manager config (`ossec.conf`) or through the Wazuh dashboard, then restart the manager to apply the changes.

---

## Prereqs

* Wazuh manager (Docker) up and running.
* Ubuntu agent connected and reporting to Wazuh.
* Access to Wazuh dashboard and/or container shell.

---

## Enabling Vulnerability Detection

In most setups, it's already enabled by default. If not, there are two options to activate it:

### Option 1: Enable via Docker container shell

```bash
docker exec -it single-node-wazuh.manager-1 bash

nano /var/ossec/etc/ossec.conf
```

Find and edit the following section:

```xml
<vulnerability-detection>
  <enabled>yes</enabled>
</vulnerability-detection>
```

After saving the file, restart the manager:

---

### Option 2: Enable from Dashboard

If you don't change the file permission first, you won’t be able to save changes in the Wazuh dashboard and will get an API error (same as before — check earlier section if you’re lost).

```bash
chmod 777 /var/ossec/etc/ossec.conf
```

1. Go to **Settings → Edit configuration**.
2. Scroll down to **Vulnerability Detection**.
3. Toggle **Enabled = Yes** 

```xml
<vulnerability-detection>
  <enabled>yes</enabled>
</vulnerability-detection>
```

4. Save and restart the Wazuh manager.

Then when you finish, change the permission back:

```bash
chmod 644 /var/ossec/etc/ossec.conf
/var/ossec/bin/wazuh-control restart
```

---

## Validating in Dashboard

Once restarted, go to your agent in the Wazuh dashboard:

![alt text](image.png)

Click **Vulnerability Detection** on the top menu — you should see a similar screen:

![alt text](image-1.png)

You can also review the **Benchmark** tab for compliance and security baseline checks:

![alt text](image-2.png)

---

## Quick Notes

* Always reset permissions on `ossec.conf` back to 644 to avoid security issues.
* If Vulnerability Detection doesn’t appear on the agent, restart both the agent and manager containers.
