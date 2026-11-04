# Proxmox VE bootc

`proxmox-ve-bootc` builds **vanilla Proxmox VE** as a transactional bootc/OSTree operating-system image on top of [debian-bootc](https://github.com/DaemonCores/debian-bootc): the standard PVE packaging, the Proxmox kernel and the fixes any standard Proxmox installation needs on an immutable root. The fork layer lives in [DaemonCores-VE](https://github.com/DaemonCores/DaemonCores-VE) (its wiki: https://github.com/DaemonCores/DaemonCores-VE/wiki)) — no fork content is copied here, only cross-linked.

## Architecture and decisions
* [Handoff-Architecture](Handoff-Architecture)
* [Handoff-Decisions](Handoff-Decisions)

## Plans
* [Kernel nvidia PVE host plan](kernel-nvidia-pve-host-plan)

## Fork layer (cross-links, no copies)
* [DaemonCores-VE wiki](https://github.com/DaemonCores/DaemonCores-VE/wiki/Home)
