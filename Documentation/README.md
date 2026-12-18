# NOVATECH — Conception d'une infrastructure réseau multisite

## Présentation du projet

NOVATECH est un projet personnel de conception et d'administration d'une infrastructure réseau multisite réalisé avec Cisco Packet Tracer.

L'idée était de construire un environnement d'entreprise composé de plusieurs sites, avec des réseaux séparés selon les services, des communications entre les agences et des règles permettant de limiter certains accès.

Le projet m'a permis de travailler sur des problématiques concrètes d'administration réseau, de routage et de sécurité.

## Architecture

L'infrastructure comprend trois sites :

- Paris : site principal avec plusieurs VLAN.
- Lyon : agence distante.
- Bordeaux : agence distante.

L'ensemble est relié par une infrastructure de routage comprenant quatre routeurs Cisco 2911.

L'architecture intègre également :
- Des switches Cisco 2960.
- Un serveur DHCP/DNS.
- Un serveur générique représentant un serveur Active Directory.
- Un serveur Web placé dans une DMZ.
- Un réseau externe simulé.

## Technologies utilisées

- Cisco Packet Tracer
- Cisco IOS
- VLAN et 802.1Q
- Router-on-a-Stick
- OSPF
- DHCP et DNS
- ACL
- SSH version 2

## Travail réalisé

### Segmentation
Création de VLAN pour les différents services du site de Paris : administration, informatique, comptabilité, ressources humaines, invités, serveurs et management.

### Routage
Mise en place du routage inter-VLAN et du protocole OSPF pour permettre la communication entre les différents sites.

### Services
Configuration d'un serveur DHCP centralisé, du relais DHCP, de la résolution DNS et de services HTTP.

### Sécurité
Mise en place de restrictions pour le réseau Guest, de règles de protection pour la DMZ, de l'administration SSH et de la désactivation des ports inutilisés.

## Difficultés rencontrées

La configuration n'a pas été immédiate.

Plusieurs problèmes ont nécessité des vérifications et des corrections, notamment sur les connexions physiques, les trunks, le relais DHCP et l'ordre des règles ACL.

Ces difficultés ont fait partie intégrante du travail : il a fallu comprendre les comportements observés, identifier leur origine et vérifier les corrections avec des commandes Cisco IOS.

## Organisation du dépôt

```text
NOVATECH-PROJECT/
├── 01-Architecture/
├── 02-Configurations/
├── 03-Screenshots/
├── 04-Tests/
└── 05-Documentation/
```

## Limites

Le projet est une simulation réalisée dans Cisco Packet Tracer.

Le réseau externe ne constitue pas un véritable accès Internet. Le serveur nommé SRV-AD est un serveur générique Packet Tracer et ne fournit pas les fonctionnalités complètes d'Active Directory.

## Ce que j'en retiens

Ce projet m'a permis de mieux comprendre comment les différents éléments d'une infrastructure réseau fonctionnent ensemble.

Au-delà de la configuration des équipements, j'ai surtout travaillé sur le diagnostic, la vérification des communications et la correction des erreurs.