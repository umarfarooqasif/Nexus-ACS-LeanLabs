# Nexus ACS — Non‑Docker Install (Ubuntu 22.04 Jammy)

> **Only for** a **fresh VPS** running **Ubuntu 22.04 (Jammy)**.

---

## Notes
This guide installs **GenieACS** directly on the host with the included virtual parameters.

---

## Prerequisites
- **Root** access to the VPS
- If a firewall is enabled, allow the required ports only from authorized networks : **7547/TCP (CWMP), 7557/TCP (NBI), 3000/TCP (UI)**

---

## Installation
```bash
# 1) Switch to root
sudo su
```
```bash
# 2) Clone the repository
git clone https://github.com/umarfarooqasif/Nexus-ACS-LeanLabs.git
```
```bash
# 3) Enter the repository directory
cd Nexus-ACS-LeanLabs
```
```bash
# 4) Install dos2unix
apt-get update -y && apt-get install -y dos2unix
```
```bash
# 5) Normalize script line endings
dos2unix GACS-Jammy.sh
```
```bash
# 6) Make the installer executable
chmod +x GACS-Jammy.sh
```
```bash
# 7) Run the installer
./GACS-Jammy.sh
```

---

## Install Parameter
```bash
# 1) Enter the repository parameter directory
cd parameter
```
```
# 2) Import parameters
mongorestore --db genieacs --drop .
```
```
# 3) Restart service GenieACS
systemctl restart genieacs-{cwmp,ui,nbi}
```
> If your dump is stored elsewhere, adjust the path in step 2.

---

## Important (Provisions → Inform)
After **adding login parameters**, open **GenieACS UI → Provisions → Show (Inform)** and update:
- `const url`
- `const AcsUser`
- `const AcsPass`
- `let ConnReqUser`
- `const ConnReqPass`

Save changes so Inform and Connection Request use your ACS address and credentials.

---
## ZeroTier configuration VPS
```bash
# Install Zerotier
curl -s https://install.zerotier.com | sudo bash
```
```bash
# Join Network
zerotier-cli join [Network id]
```
> **Example:** Replace [Network id] with the network ID from your ZeroTier account.
> ```bash
> zerotier-cli join abcd1234
> ```

---
## ZeroTier configuration MikroTik (TR‑069 via ZeroTier)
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
- **Non‑Docker** https://youtu.be/p_UNuq0rfg0


## Companion dashboard

For better network visualization, use [Nexus Dashboard](https://github.com/umarfarooqasif/Nexus-Dashboard-LeanLabs).

Original installation guide and scripts: [safrinnetwork/GACS-Ubuntu-22.04](https://github.com/safrinnetwork/GACS-Ubuntu-22.04). Review scripts before execution, restrict management interfaces, and back up the database before any restore using `--drop`.
