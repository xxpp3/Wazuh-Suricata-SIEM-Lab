# Detecting Execution of Malicious Commands — Wazuh-Suricata-SIEM-Lab

**Purpose.** Detect and alert when high-privilege users (like root) execute potentially malicious or suspicious commands on monitored systems. This is critical for identifying privilege abuse, lateral movement, or post-exploitation behavior.

--- 

## Short Summary

In this step, we configure auditd to monitor all command executions made by the root user and forward the logs to Wazuh for correlation. Once active, Wazuh detects and alerts on command executions such as uname, netstat, or suspicious binaries — allowing real-time visibility into system activity.

---

## Prereqs

* Wazuh agent installed and communicating with the Wazuh manager

* Root or sudo privileges on the agent

* auditd package available

---

## Detecting Execution of Malicious Commands

### Step 1: Install and Configure `auditd`

Install the auditing daemon:

```bash
apt install -y auditd
```

After installation, logs should be generated in:

```
/var/log/audit/audit.log
```

---

### Step 2: Integrate `auditd` with Wazuh

To enable Wazuh to monitor audit events, edit the configuration file:

```
nano /var/ossec/etc/ossec.conf
```

Add the following snippet inside the appropriate section:

```xml
<localfile>
  <log_format>audit</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```

Restart the Wazuh agent to apply changes:

```bash
systemctl restart wazuh-agent
```

![alt text](image.png)

---

### Step 3: Define Audit Rules

Edit the audit rules configuration:

```
nano /etc/audit/audit.rules
```

Add the following lines to monitor command execution by privileged users:

```bash
-a exit,always -F euid=0 -F arch=b64 -S execve -K audit-wazuh-c
-a exit,always -F euid=0 -F arch=b32 -S execve -K audit-wazuh-c
```

If no audit events are triggered, check the active rules:

```bash
sudo auditctl -l
```

If you see `No rules`, restart the service:

```bash
systemctl restart auditd
```

If that doesn’t work, manually add the rules:

```bash
sudo auditctl -a exit,always -F euid=0 -F arch=b64 -S execve -K audit-wazuh-c
sudo auditctl -a exit,always -F euid=0 -F arch=b32 -S execve -K audit-wazuh-c
```

---

### Step 4: Test Detection

Try executing common system commands:

```bash
uname -a
netstat
```

You should see audit events logged in `/var/log/audit/audit.log` and alerts appearing in the Wazuh dashboard.

![alt text](image-1.png)

---

### Step 5: Example Logged Command

Example: running a SUID check command was successfully logged.

![alt text](image-2.png)

The system logs include command parameters, helping determine whether executed commands are legitimate or potentially malicious.

![alt text](image-3.png)
