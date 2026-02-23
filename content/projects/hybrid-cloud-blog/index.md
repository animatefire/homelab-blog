+++
date = '2026-02-22T15:43:45-05:00'
draft = false
title = 'Hybrid Cloud Blog'
tags = ['hugo', 'aws', 'terraform', 'proxmox', 'ci-cd', 'cloudfront', 'github-actions']
summary = 'This blog is the project. A Hugo static site deployed to a Proxmox-hosted LXC, with CloudFront and Route 53 on the AWS side — all provisioned with Terraform and deployed via GitHub Actions.'
+++

## Overview

This blog is not just a blog. It is a working demonstration of hybrid cloud 
architecture — on-premises origin infrastructure combined with cloud-native 
edge and DNS services, all managed as code and deployed through an automated 
pipeline.

## Architecture

| Layer | Technology | Where |
|---|---|---|
| **Site Generator** | Hugo | Local / GitHub Actions |
| **Hosting** | Nginx in LXC | Proxmox (on-premises) |
| **Reverse Proxy** | Caddy | On-premises |
| **CDN** | AWS CloudFront | Cloud |
| **DNS** | AWS Route 53 | Cloud |
| **IaC** | Terraform | Local / GitHub Actions |
| **CI/CD** | GitHub Actions | Cloud |

## Why On-Premises Origin?

Because hybrid cloud means making deliberate decisions about what runs where 
and why. The origin lives on-premises because the infrastructure already 
exists and because it makes the architecture genuinely hybrid — not just 
another cloud-only deploy.

## Build Status

🚧 In progress — follow along in the blog.

## Blog Posts

- [The Mission: Building a Hybrid Cloud Blog From the Ground Up](/posts/mission)