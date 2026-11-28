# Nexus ACS — Docker Install (Ubuntu 18–24)

> **For** Ubuntu **18.04 through 24.04** with **Docker** & **Docker Compose**.

---

## Notes
This guide installs **GenieACS** using Docker/Compose and the included virtual parameters.

---

## Prerequisites
- **Root** access to the VPS
- If a firewall is enabled, allow the required ports only from authorized networks : **7547/TCP, 7557/TCP, 3000/TCP**

---

## Installation GenieACS Docker + Zerotier ( VPS )
```bash
# 1) Switch to root
sudo su
```
```bash
# 2) Update packages
apt update -y && apt upgrade -y && apt autoremove -y
```
```bash
# 3) Install Docker and Compose (automated script)
bash <(curl -s https://raw.githubusercontent.com/safrinnetwork/Auto-Install-Docker/main/install.sh)
```
```bash
# 4) Clone the repository
git clone https://github.com/umarfarooqasif/Nexus-ACS-LeanLabs.git
```
```bash
# 5) Enter the repository directory
cd Nexus-ACS-LeanLabs
```
```bash
# 6) Run the Docker installer
chmod +x install-genieacs-docker.sh
./install-genieacs-docker.sh
```

---

## Installation GenieACS Docker ( Mini PC )
```bash
# 1) Switch to root
sudo su
```
```bash
# 2) Update packages
apt update -y && apt upgrade -y && apt autoremove -y
```
```bash
# 3) Install Docker and Compose (automated script)
bash <(curl -s https://raw.githubusercontent.com/safrinnetwork/Auto-Install-Docker/main/install.sh)
```
```bash
# 4) Clone the repository
git clone https://github.com/umarfarooqasif/Nexus-ACS-LeanLabs.git
```
```bash
# 5) Enter the repository directory
cd Nexus-ACS-LeanLabs
```
```bash
# 6) Run the Docker installer
chmod +x docker-non-zerotier.sh
./docker-non-zerotier.sh
```

---

## Install Virtual Parameter (Docker)
To import `config`, `virtualParameters`, `presets`, and `provisions`:

```bash
# 1) Copy the parameter directory into the container
#   (from the repository directory)
docker cp ./parameter/ genieacs-server:/tmp/
```
```bash
# 2) Restore parameters to the database 'genieacs'
docker exec genieacs-server mongorestore --db genieacs --collection config              --drop /tmp/parameter/config.bson
docker exec genieacs-server mongorestore --db genieacs --collection virtualParameters   --drop /tmp/parameter/virtualParameters.bson
docker exec genieacs-server mongorestore --db genieacs --collection presets             --drop /tmp/parameter/presets.bson
docker exec genieacs-server mongorestore --db genieacs --collection provisions          --drop /tmp/parameter/provisions.bson
```
```bash
# 3) Restart services (Compose)
cd /opt/genieacs-docker && docker-compose restart && sleep 15
```

## Important (Provisions → Inform)
After **adding login parameters**, open **GenieACS UI → Provisions → Show (Inform)** and update:
- `const url`
- `const AcsUser`
- `const AcsPass`
- `let ConnReqUser`
- `const ConnReqPass`

---

## MikroTik configuration (TR‑069 via ZeroTier)
1. **Install & join** ZeroTier on MikroTik.
2. Ensure a **VLAN** connects to the **ONU**.
3. Example firewall rules (adjust `IP_ZEROTIER_VPS`, interface names, and ONU connection request port — example **58000**):

```bash
/ip firewall filter add chain=forward connection-state=established,related action=accept
/ip firewall filter add chain=forward action=accept protocol=tcp src-address=[IP_ZEROTIER_VPS] \
  in-interface=[INTERFACE_NAME_ZEROTIER] out-interface=[INTERFACE_NAME_VLAN] dst-port=58000,7547 comment="ACS -> ONU"
/ip firewall filter add chain=forward action=accept protocol=tcp dst-address=[IP_ZEROTIER_VPS] \
  in-interface=[INTERFACE_NAME_VLAN] out-interface=[INTERFACE_NAME_VLAN] src-port=58000,7547 comment="ONU -> ACS replies"
/ip firewall filter add chain=forward action=accept protocol=tcp dst-address=[IP_ZEROTIER_VPS] \
  in-interface=[INTERFACE_NAME_VLAN] out-interface=[INTERFACE_NAME_ZEROTIER] dst-port=7547 comment="ONU -> ACS CWMP"
/ip firewall filter add chain=forward in-interface=[INTERFACE_NAME_ZEROTIER] out-interface=[INTERFACE_NAME_VLAN] action=accept
```
> **Note:** Port **58000** is an example ONU connection request port; adjust it for your device.

---

## Automation templates
- ZeroTier Firewall Helper https://nangili.id/tools/zt_firewall.html
- ZeroTier Config Helper https://nangili.id/tools/zt_config.html

---

## Video guide
- **Docker** https://youtu.be/Jt0bW3Yq2d8?feature=shared


## Companion dashboard

For better network visualization, use [Nexus Dashboard](https://github.com/umarfarooqasif/Nexus-Dashboard-LeanLabs).

Original installation guide and scripts: [safrinnetwork/GACS-Ubuntu-22.04](https://github.com/safrinnetwork/GACS-Ubuntu-22.04). Review scripts before execution, restrict management interfaces, and back up the database before any restore using `--drop`.
