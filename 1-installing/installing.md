# Wazuh–Suricata–SIEM Lab — Installing (Kali host, Docker, Ubuntu victim)

**Purpose.** This folder documents how I installed Docker on the Kali host, ran the Wazuh stack in Docker, and created an Ubuntu container as the victim with the Wazuh agent installed. Goal: see Wazuh in action with a lightweight victim.

---

## Quick architecture (what you have)
- **Kali** — attacker + host running Docker (Wazuh manager/container)
- **Docker** — Wazuh (manager/API) running in containers
- **Ubuntu container** — victim + wazuh-agent (lightweight because of resource limits)


---

## Prereqs (on Kali)
- sudo privileges
- internet access
- reasonable RAM (Docker + manager + agent) (mine was 16GB and was sufficiant)
- If you use Docker group, log out/in after `usermod -aG docker $USER`.

---

## Host (Kali) — Docker & compose setup (commands)

Run these on Kali. Execute line-by-line; fix any errors as they appear.

```bash
# tune for Elasticsearch / containers (if required by your compose)
sudo sysctl -w vm.max_map_count=262144

# update & install docker
sudo apt update
sudo apt install -y docker.io

# enable and start docker
sudo systemctl enable --now docker
sudo systemctl start docker
sudo systemctl status docker    # verify

# add your user to docker group (logout/login required)
sudo usermod -aG docker $USER
docker --version

# generate certs if your compose requires a generator container
docker compose -f generate-indexer-certs.yml run --rm generator

# start the full stack
docker compose up -d

```

---

## Install Wazuh agent on the Ubuntu container (commands used)

```bash
# inside container or run via docker exec
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.13.1-1_amd64.deb

# set manager IP and agent name, then install
sudo WAZUH_MANAGER='172.17.0.1' WAZUH_AGENT_NAME='ubuntu-vic' dpkg -i ./wazuh-agent_4.13.1-1_amd64.deb

# enable and start agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# verify agent
sudo systemctl status wazuh-agent
/var/ossec/bin/agent_control -s   # if available inside container

```

---

## Verify in Wazuh dashboard

Open the Wazuh web UI: https://<MANAGER_IP>.

* username: `wazuh` 
* password: `SecretPassword`

you can find the ip here when doing ifconfig:
![alt text](image.png)


You should see the new agent register as ubuntu-vic (or the name you set). Example dashboard screenshot placeholder: ![alt text](image-3.png) . 