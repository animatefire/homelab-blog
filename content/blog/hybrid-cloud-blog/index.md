+++
date = '2026-02-22T15:41:33-05:00'
draft = false
title = 'The Mission: Building a Hybrid Cloud Blog From the Ground Up'
tags = ['homelab', 'hugo', 'aws', 'terraform', 'ci-cd', 'proxmox']
summary = 'This blog is not just a blog. It is the project.'
+++

## Why This Exists

I have been in IT for three years. I run a four-node Proxmox cluster, a dedicated 
backup server, a homebrewed NAS on ZFS, and a 10Gb network. I have stood up 
services, migrated hardware, and learned how infrastructure actually behaves when 
something goes wrong at 11pm.

What I have not done is made any of that visible to a hiring manager.

This blog fixes that. But more importantly, the *infrastructure behind this blog* 
fixes that. Anyone can spin up a WordPress site. What I am building is a documented, 
version-controlled, CI/CD-deployed, hybrid cloud platform — that happens to serve 
blog posts.

## The Stack

Here is the target architecture:

- **Hugo** — static site generator. No database, no runtime, just files.
- **GitHub** — source of truth for content and infrastructure code.
- **GitHub Actions** — CI/CD pipeline. Push to main, site deploys automatically.
- **Proxmox** — the blog runs on my homelab cluster, served by Nginx in an LXC.
- **Caddy** — reverse proxy, automatic HTTPS.
- **Terraform** — all AWS infrastructure defined as code.
- **AWS Route 53** — DNS.
- **AWS CloudFront** — CDN layer in front of the Proxmox origin.

The result is a genuinely hybrid architecture: origin infrastructure on-premises, 
edge and DNS in the cloud, everything provisioned and deployed through code.

## The Phases

This does not get built in a day, and that is the point. Each phase is a post.

**Phase 1 — Local development.** Hugo running locally, content structure established, 
site looking reasonable. You are reading the output of this phase right now.

**Phase 2 — Proxmox deployment.** Spin up an LXC, install Nginx, serve the Hugo 
output. Manual deploy first, prove the concept.

**Phase 3 — CI/CD pipeline.** GitHub Actions builds the site on every push and 
deploys it to the Proxmox LXC automatically. No more manual steps.

**Phase 4 — Hybrid cloud layer.** Route 53 for DNS, CloudFront as a CDN in front 
of the on-prem origin. Terraform manages all of it.

**Phase 5 — Observability.** Logging, metrics, maybe traces. A production system 
you cannot see is not a production system.

## Why On-Premises Origin?

Because I already have the infrastructure, and because hybrid cloud means making 
deliberate decisions about what runs where and why — not just lifting everything 
into AWS because it is easy.

The NAS migration post explains this thinking in more detail. The short version: 
I understand what is underneath the cloud because I have built the on-premises 
version of it. This blog is where those two worlds meet.

## Follow Along

Every architectural decision, every thing that breaks, every tradeoff — documented 
here. If you are a hiring manager, this is my working portfolio. If you are a 
fellow homelabber, hopefully something here saves you a headache.

Let's build it.