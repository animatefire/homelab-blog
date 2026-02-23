+++
date = '2026-02-22T15:43:44-05:00'
draft = false
title = 'Homelab NAS Migration'
tags = ['homelab', 'hardware', 'zfs', 'nas', 'networking']
summary = 'Migrating a single-purpose NAS from a power-starved Mini-ITX build to a proper Micro-ATX platform capable of running an LSI HBA and a 10Gb NIC simultaneously.'
+++

## Overview

This NAS has one job: run ZFS and serve files over NFS to my Proxmox cluster. 
No applications, no services — just storage. It is intentionally kept outside 
the Proxmox cluster for fault isolation. If the cluster has a bad day, storage 
stays up.

## The Problem

The original Mini-ITX board had a single PCIe slot. That forced a choice between 
the LSI 9300-8i HBA needed to drive the SAS drives, and the 10Gb NIC needed for 
proper throughput to the cluster. The decision was made for me when plugging in 
the LSI card killed power to the onboard NIC entirely.

## The Hardware

| Component | Choice | Reasoning |
|---|---|---|
| **Motherboard** | ASRock B660M Pro RS | Micro-ATX, two PCIe slots, proper power delivery |
| **CPU** | Intel i3-12100 | Right-sized for ZFS/NFS — I/O bound, not CPU bound |
| **HBA** | LSI 9300-8i | Direct SAS connectivity for enterprise drives |
| **NIC** | 10Gb dedicated | Connected to Mikrotik 10Gb uplink |

## The Network

The NAS connects to a Mikrotik switch via one of its two 10Gb uplink ports. 
The Proxmox nodes connect to the same switch via 1Gb ports. The bottleneck 
is on the node side — where it belongs — and the NAS is already ready for 
when the nodes get upgraded.

## Blog Posts

- [NAS Migration: When One PCIe Slot Isn't Enough](/blog/nas-migration)