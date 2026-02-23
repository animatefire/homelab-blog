+++
date = '2026-02-22T15:17:52-05:00'
draft = false
title = "NAS Migration: When One PCIe Slot Isn't Enough"
tags = ['homelab', 'hardware', 'nas', 'zfs', 'networking']
summary = 'How a single LSI HBA card took down my onboard NIC and sent me down a rabbit hole of PCIe lanes, power delivery, and a new motherboard.'
+++

## The Incident

I plugged in an LSI 9300-8i HBA card into my Mini-ITX NAS and immediately lost network connectivity. Not because something was misconfigured — because the card pulled enough power that the onboard NIC simply stopped working. One PCIe slot, two things that needed it. Something had to give.

That was the moment I knew the Mini-ITX board had reached the end of its useful life in this role.

## What This Machine Actually Does

Before getting into the hardware decisions, it's worth explaining what this box is and isn't. This NAS has exactly one job: run ZFS and serve files over NFS to my Proxmox cluster. That's it. Plex runs on an LXC container in the cluster. Arr stack runs on the cluster. Everything compute-related lives in Proxmox. The NAS is purely storage — and it's intentionally kept outside the cluster for fault isolation. If the cluster has a bad day, storage stays up.

This separation matters because it shapes every hardware decision. I don't need a powerful CPU. I don't need lots of RAM. I need PCIe slots, power delivery, and a fat pipe to the cluster.

## The Problem With Mini-ITX

The old board had a single PCIe x16 slot. That's fine until you need two things:

1. An HBA card to connect SAS drives to the system
2. A 10Gb NIC to connect the NAS to the Mikrotik Switch

There's no way to have both on a single-slot board. I was running on the onboard NIC at 1Gb, which was fine for a while — until it wasn't. And the LSI incident made it clear I couldn't even run the HBA safely without starving the rest of the board.

## The Solution: Micro-ATX

The fix was straightforward once I accepted that the Mini-ITX form factor was the constraint. Moving to Micro-ATX opened up a second PCIe slot and gave me the power headroom I needed.

I landed on the **ASRock B660M Pro RS** paired with an **Intel i3-12100**. Here's the reasoning:

The i3-12100 is genuinely right-sized for this workload. Four cores, efficient power consumption, modern platform. ZFS and NFS are not CPU-intensive — they're I/O bound. There was no reason to put a powerful processor in a box that shuffles files for a living. The B660M Pro RS gave me the Micro-ATX form factor, two PCIe slots with proper power delivery, and a clean upgrade path if I ever need it.

## Before and After

| | Before | After |
|---|---|---|
| **Form Factor** | Mini-ITX | Micro-ATX |
| **PCIe Slots** | 1 | 2 |
| **HBA** | LSI 9300-8i (unstable) | LSI 9300-8i (stable) |
| **NIC** | Onboard 1Gb | 10Gb dedicated NIC |
| **Cluster Connectivity** | 1Gb | 10Gb via Mikrotik |

## Why 10Gb Matters Here

The Mikrotik switch has two 10Gb uplink ports and eight 1Gb ports. The NAS connects via one of the 10Gb uplinks, while the Proxmox nodes — running on Lenovo M720Qs — connect via the 1Gb ports. The bottleneck today is on the node side, not the storage side, which is exactly where it should be. When the time comes to upgrade the nodes to 10Gb, the NAS is already ready.

The 10Gb NIC isn't about making the NAS fast at running applications — it doesn't run any. It's about making sure the pipe between storage and compute isn't a bottleneck. When Plex is serving media, Sonarr is moving files, and other services are reading from the zpool simultaneously, 1Gb starts to look pretty thin. 10Gb over a direct connection to the Mikrotik switch that also connects the Proxmox nodes means storage I/O is never the limiting factor.

## What's Next

With the hardware sorted, the next steps are physically migrating the drives to the new build, verifying the ZFS pool imports cleanly, and confirming NFS mounts across the cluster. I'll document that process in the next post.

This migration also frees up the Dell R730XD that was previously serving some of these functions — which has its own story coming soon.