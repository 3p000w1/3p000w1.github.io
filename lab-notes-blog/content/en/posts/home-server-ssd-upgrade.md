---
title: "Home Server SSD Upgrade (500GB → 1TB)"
date: 2026-12-13
draft: true
description: ""
tags: ["home lab", "debian", "hardware", "clonezilla"]
toc: true
---

## Overview
<!-- 2–3 sentences: what you did, on what machine, result. -->

## Why
<!-- Notes: 148G used of 441G (36%) on / ; spare 1TB SSD already on hand;
     planned upgrade for headroom, not an emergency. -->

## Environment
| Item | Details |
|---|---|
| Machine | Dell Latitude E6230 |
| OS | Debian 13 |
| Services | Immich, Nextcloud, mail archive, Matrix, AdGuard Home, Tailscale |
| Access | SSH from Windows 11 Pro |
| Old drive | Crucial MX500 500GB (CT500MX500SSD1) |
| New drive | TEAMGROUP AX2 1TB, 2.5" SATA |
| Tools | Clonezilla, USB-to-SATA adapter |

## Before
<!-- Paste lsblk and df -h output (before). Notes: sda1 EFI 976M, sda2 / 448.9G, sda3 swap 15.9G. -->

```text
(paste lsblk here)
```

## Procedure
<!-- Numbered steps, in your words. -->
1.

## After
<!-- Paste lsblk and df -h output (after). Note: Clonezilla -k1 scales every partition, so EFI and swap grew too. -->

```text
(paste lsblk here)
```

## Verification
<!-- Each service tested, from which device, result. -->

## Problems and Fixes
<!-- Anything that went wrong; exact error messages. If nothing, say so. -->

## Lessons Learned / Next Steps
<!-- e.g., old MX500 kept as a fallback; anything you'd do differently. -->
