# Nexus ACS

GenieACS deployment tools for ISP infrastructure,by Lean Labs.

The repository provides Docker-based and native Ubuntu installation scripts, along with GenieACS provisioning templates and virtual parameters.

## Installation

| Method | Guide |
| --- | --- |
| Docker (Ubuntu 18.04–24.04, as documented upstream) | [Docker installation](./README-Docker.md) |
| Native Ubuntu 22.04 | [Native installation](./README-NonDocker.md) |

Review the installer and its dependencies before running it on a fresh test server. Back up existing databases before importing provisioning templates. Keep management interfaces restricted to authorized networks.

## Network visualization

For better network visualization, use [**Nexus Dashboard**](https://github.com/umarfarooqasif/Nexus-Dashboard-LeanLabs), a companion web interface for device monitoring, network topology and MikroTik integration.

Nexus Dashboard connects to an existing GenieACS deployment; it does not replace GenieACS.

## Credits and license
By Farooq Industries
Based on the GenieACS
Distributed under the [GPL-3.0 license](./LICENSE). This distribution has not been independently deployment-tested or security-audited.
