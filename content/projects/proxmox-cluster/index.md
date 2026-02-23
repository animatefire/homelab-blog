+++
date = '2026-02-22T15:43:44-05:00'
draft = false
title = 'Proxmox Cluster'
tags = ['homelab', 'proxmox', 'virtualization', 'infrastructure']
summary = 'A four-node Proxmox VE cluster running on Lenovo M720Q Tiny nodes, with a dedicated Proxmox Backup Server and a 10Gb core switch.'
+++

## Overview

The core of my homelab is a four-node Proxmox VE cluster running on Lenovo 
M720Q Tiny nodes. Small footprint, low power draw, capable enough for a 
homelab workload that includes VMs, LXC containers, and a growing list of 
self-hosted services.

## Infrastructure

| Component | Details |
|---|---|
| **Nodes** | 4x Lenovo M720Q Tiny |
| **Hypervisor** | Proxmox VE |
| **Backup** | Dedicated Proxmox Backup Server |
| **Networking** | Mikrotik switch, 1Gb node uplinks, 10Gb uplinks to NAS |
| **Storage** | NFS from dedicated ZFS NAS |

## Services Running

- Plex Media Server (LXC)
- Arr stack — Sonarr, Radarr, etc. (LXC)
- Home Assistant OS (VM)
- Download clients (VM)
- Terraform (LXC)
- Nextcloud (VM, currently on Dell R730XD — migration pending)

## Design Philosophy

Compute and storage are deliberately separated. The Proxmox cluster handles 
all workloads; a dedicated NAS handles all storage over NFS. This means 
storage remains available even if the cluster has issues, and the cluster 
can be rebuilt without touching the data layer.

## Blog Posts

- Coming soon