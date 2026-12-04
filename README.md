# Lab de segmentation réseau avec FortiGate — VLANs · Politiques · NAT

Déploiement d'un pare-feu FortiGate virtuel : segmentation en VLANs 802.1Q, politiques de filtrage stateful, NAT source et publication d'un serveur web, chaque décision étant vérifiée sur le pare-feu.

## Objectif

Isoler deux VLANs derrière un FortiGate, n'autoriser que les flux définis par des politiques ordonnées (tout le reste tombe dans le deny implicite) et prouver chaque décision avec les outils de diagnostic FortiOS.

## Architecture

| Étape | Plateforme | Réseau | Rôle |
|-------|------------|--------|------|
| 1 | VMware | port1 WAN (NAT VMware, DHCP) · port2 LAN 172.16.0.1/24 · client Linux Mint 172.16.0.50 | Passerelle de base avec NAT sortant |
| 2 | GNS3 | port1 : WAN non tagué (192.168.42.108) + sous-interfaces VLAN 10 et VLAN 20 | Segmentation et filtrage |

> Les adresses WAN diffèrent entre les deux étapes (192.168.232.130 puis 192.168.42.108) car chaque étape utilise un réseau NAT différent (VMware, puis GNS3).

| VLAN | Sous-réseau | Passerelle | Hôtes |
|------|-------------|------------|-------|
| 10 | 10.10.10.0/24 | 10.10.10.1 (DHCP .100–.199) | Client 10.10.10.100 |
| 20 | 10.10.20.0/24 | Interface VLAN 20 du FortiGate (DHCP) | Hôte 10.10.20.100 · serveur web 10.10.20.10 |

- **Routage inter-VLAN** assuré par le FortiGate : tout flux entre VLANs doit passer par une politique.
- **Publication** : `192.168.42.108:8080` → `10.10.20.10:80` via le VIP `WEB-VIP`.

![Topologie GNS3](topologie-gns3.png)

*Topologie GNS3 de l'étape 2 : FortiGate, switch 802.1Q, postes clients et accès Internet via NAT*

![Interfaces étape 1](interfaces-etape1.png)

*Étape 1 (VMware) : port1 en DHCP (WAN via NAT VMware), port2 en statique 172.16.0.1/24 (LAN)*

## Ce que j'ai fait

- **Déployé** un FortiGate VM comme passerelle d'un réseau isolé, avec accès Internet par NAT (VMware).
- **Segmenté** le LAN en deux VLANs 802.1Q sur port1 et **configuré** un serveur DHCP par VLAN (passerelle + DNS).
- **Défini** des politiques stateful ordonnées : sortie Internet de VLAN 10 limitée à DNS, HTTP, HTTPS et PING avec SNAT et journalisation ; aucun flux VLAN 20 → VLAN 10 autorisé.
- **Publié** un serveur web interne par DNAT (VIP + politique de forward sur le service traduit HTTP).
- **Vérifié** chaque décision avec la table de routage, la table de sessions, les logs, le sniffer et le debug flow, puis **sauvegardé** la configuration (révision FortiGate + snapshot GNS3).

## Validation

| Test | Résultat |
|------|----------|
| Interfaces de l'étape 1 | ✅ port1 en DHCP (192.168.232.130), port2 à 172.16.0.1/24 |
| DHCP et DNS sur les VLANs | ✅ Adresse, passerelle et DNS reçus ; google.com résolu |
| Sortie Internet de VLAN 10 | ✅ Log : policy 2, accept, SNAT vers 192.168.42.108 |
| Isolation VLAN 20 → VLAN 10 | ✅ Debug flow : route trouvée, puis refus par la politique 0 (deny implicite) |
| Publication du serveur web | ✅ 192.168.42.108:8080 → 10.10.20.10:80, politique correspondant au service HTTP traduit |
| Sauvegarde de la configuration | ✅ Révision « project1-working » enregistrée |

## Technologies

FortiGate VM · FortiOS · VLAN 802.1Q · NAT (SNAT, VIP/DNAT) · DHCP · VMware · GNS3 · Linux Mint

## Rapport complet

📄 [Rapport technique (PDF, 12 pages, en anglais)](rapport-fortigate-segmentation.pdf) — architecture, configuration, politiques, NAT, tests et méthode de dépannage.
