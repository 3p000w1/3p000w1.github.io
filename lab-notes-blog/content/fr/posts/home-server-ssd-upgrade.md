---
title: "Mise à niveau du SSD du serveur maison (500 Go → 1 To)"
date: 2026-12-13
draft: true
description: ""
tags: ["labo maison", "debian", "matériel", "clonezilla"]
toc: true
---

## Aperçu
<!-- 2 ou 3 phrases : ce que vous avez fait, sur quelle machine, le résultat. -->

## Pourquoi
<!-- Notes : 148G utilisés sur 441G (36 %) sur / ; SSD de 1 To déjà en main;
     mise à niveau planifiée pour avoir de la marge, pas une urgence. -->

## Environnement
| Élément | Détails |
|---|---|
| Machine | Dell Latitude E6230 |
| Système d'exploitation | Debian 13 |
| Services | Immich, Nextcloud, archive de courriels, Matrix, AdGuard Home, Tailscale |
| Accès | SSH depuis Windows 11 Pro |
| Ancien disque | Crucial MX500 500 Go (CT500MX500SSD1) |
| Nouveau disque | TEAMGROUP AX2 1 To, SATA 2,5 po |
| Outils | Clonezilla, adaptateur USB-SATA |

## Avant
<!-- Collez la sortie de lsblk et df -h (avant). Notes : sda1 EFI 976M, sda2 / 448,9G, sda3 swap 15,9G. -->

```text
(collez lsblk ici)
```

## Procédure
<!-- Étapes numérotées, dans vos mots. -->
1.

## Après
<!-- Collez la sortie de lsblk et df -h (après). Note : l'option -k1 de Clonezilla agrandit toutes les partitions, donc EFI et swap aussi. -->

```text
(collez lsblk ici)
```

## Vérification
<!-- Chaque service testé, depuis quel appareil, le résultat. -->

## Problèmes et solutions
<!-- Ce qui a mal tourné; messages d'erreur exacts. S'il n'y a rien eu, dites-le. -->

## Leçons apprises / Prochaines étapes
<!-- p. ex. ancien MX500 gardé en réserve; ce que vous feriez autrement. -->
