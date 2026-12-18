# RAPPORT TECHNIQUE
## Conception et sécurisation d'une infrastructure réseau multisite

**Outil :** Cisco Packet Tracer  
**Projet :** NOVATECH  
**Type :** Projet personnel — Administration systèmes, réseaux et sécurité

---

# 1. Présentation du projet

Dans le cadre de mon apprentissage des réseaux et de la cybersécurité, j'ai réalisé une simulation d'infrastructure réseau pour une entreprise fictive appelée NOVATECH.

L'objectif était de construire un réseau composé de plusieurs sites, avec un site principal à Paris et deux agences distantes à Lyon et Bordeaux.

Je voulais aller au-delà d'une simple configuration de quelques équipements. L'idée était de mettre en place une architecture cohérente, dans laquelle les différents services communiquent entre eux tout en respectant certaines règles de segmentation et de sécurité.

Le projet a été réalisé progressivement avec Cisco Packet Tracer. Chaque partie a été configurée, testée puis corrigée lorsque les résultats n'étaient pas ceux attendus.

# 2. Architecture mise en place

L'infrastructure repose sur quatre routeurs Cisco 2911 et sept switches Cisco 2960.

Elle est organisée autour de trois sites :

- **Paris :** site principal, avec plusieurs services et VLAN.
- **Lyon :** agence distante disposant de son propre réseau local.
- **Bordeaux :** deuxième agence distante.

Le réseau comprend également une DMZ destinée à héberger un serveur Web, un réseau de management et un réseau externe simulé.

À Paris, j'ai séparé les différents services à l'aide de VLAN :

| VLAN | Service | Réseau |
|---|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | Informatique | 192.168.20.0/24 |
| 30 | Comptabilité | 192.168.30.0/24 |
| 40 | Ressources humaines | 192.168.40.0/24 |
| 50 | Invités | 192.168.50.0/24 |
| 60 | Serveurs | 192.168.60.0/24 |
| 70 | Management | 192.168.70.0/24 |

Les agences de Lyon et Bordeaux utilisent respectivement les réseaux 192.168.110.0/24 et 192.168.120.0/24.

La DMZ utilise le réseau 192.168.80.0/24.

# 3. Configuration et services réseau

## 3.1 VLAN et routage inter-VLAN

J'ai commencé par créer les VLAN sur les switches parisiens et affecter les ports aux services correspondants.

Les liaisons entre les switches et entre le switch principal et le routeur ont été configurées en trunk avec 802.1Q.

Pour permettre la communication entre les VLAN, j'ai utilisé une configuration Router-on-a-Stick sur R-PARIS.

Chaque sous-interface du routeur possède une adresse IP correspondant à la passerelle de son VLAN.

## 3.2 DHCP et DNS

J'ai choisi de centraliser le service DHCP sur SRV-DHCP-DNS.

Plusieurs pools ont été créés afin de distribuer automatiquement les paramètres réseau aux postes des différents sites.

Pour les réseaux distants du serveur DHCP, j'ai configuré le relais DHCP avec la commande `ip helper-address`.

J'ai également configuré un service DNS permettant notamment de résoudre le nom `www.novatech.com`.

## 3.3 Routage multisite avec OSPF

Pour assurer la communication entre les différents sites, j'ai mis en place OSPF dans l'area 0.

Les quatre routeurs participent au domaine de routage.

Après configuration, j'ai vérifié les voisinages avec `show ip ospf neighbor`, puis les routes apprises avec `show ip route ospf`.

Les routes vers les réseaux de Lyon et Bordeaux étaient bien présentes. J'ai également configuré la propagation d'une route par défaut depuis R-FAI.

# 4. Sécurité de l'infrastructure

## 4.1 Restriction du réseau Guest

Le réseau Guest ne doit pas pouvoir accéder aux ressources internes de l'entreprise.

J'ai donc créé une ACL étendue appelée `GUEST_RESTRICTIONS`.

Elle bloque les communications du réseau 192.168.50.0/24 vers les VLAN internes, le réseau de management, la DMZ et les réseaux des agences.

Une règle finale autorise les autres communications, notamment vers le réseau externe simulé.

Les tests ont confirmé que les invités ne pouvaient pas joindre les ressources internes, tout en conservant l'accès au réseau externe de test.

## 4.2 Protection de la DMZ

Le serveur Web est placé dans un réseau séparé des autres services.

J'ai mis en place deux ACL sur l'interface G0/1 de R-PARIS :

- `DMZ_PROTECTION` en sortie, pour contrôler les flux dirigés vers le serveur Web.
- `DMZ_INBOUND` en entrée, pour limiter les communications initiées par le serveur DMZ vers les réseaux internes.

Les connexions Web autorisées sont conservées, tandis que les autres communications du serveur vers les réseaux internes sont filtrées.

Cette protection repose sur des ACL statiques et ne remplace pas un pare-feu stateful.

## 4.3 Administration SSH

J'ai activé SSH version 2 sur les routeurs et les switches afin de permettre une administration distante sécurisée par rapport à Telnet.

Des comptes locaux ont été configurés pour l'authentification.

J'ai également désactivé les ports des switches qui n'étaient pas utilisés dans la topologie.

# 5. Difficultés rencontrées et résolution des problèmes

Le projet ne s'est pas déroulé sans erreurs. Plusieurs problèmes m'ont obligé à revenir sur certaines configurations et à mieux comprendre le fonctionnement des équipements.

### 5.1 Problèmes de câblage et d'interfaces

Au début de la mise en place, certaines connexions entre les routeurs et les switches apparaissaient en rouge dans Packet Tracer.

J'ai dû reprendre les branchements, vérifier les interfaces utilisées et contrôler leur état avec `show ip interface brief`.

Cela m'a permis de mieux distinguer un problème de connexion physique d'une interface simplement désactivée.

### 5.2 Configuration des VLAN et des trunks

La segmentation du réseau parisien a demandé une attention particulière.

Il ne suffisait pas de créer les VLAN : il fallait aussi affecter correctement les ports et autoriser les VLAN nécessaires sur les liaisons trunk.

J'ai notamment vérifié les configurations avec `show vlan brief` et `show interfaces trunk`.

Cette étape m'a permis de mieux comprendre comment plusieurs réseaux logiques peuvent circuler sur une même liaison physique.

### 5.3 Relais DHCP

Lors des premiers tests, les postes des sites distants ne recevaient pas correctement leurs adresses IP depuis le serveur DHCP centralisé.

Le problème venait du fait que les requêtes DHCP sont initialement diffusées en broadcast et ne traversent pas directement les routeurs.

J'ai donc utilisé `ip helper-address` sur les interfaces concernées.

Après cette correction, les postes de Lyon et Bordeaux ont pu obtenir automatiquement leurs paramètres réseau.

### 5.4 Ordre des règles ACL

Un problème intéressant est apparu pendant la configuration des restrictions du réseau Guest.

Certaines règles de refus ne produisaient pas le résultat attendu, car une règle d'autorisation était placée avant elles.

J'ai dû examiner l'ordre des entrées avec `show access-lists`, corriger leur position et relancer les tests.

Cette situation m'a permis de mieux comprendre que les ACL sont parcourues dans l'ordre et que la première règle correspondante est appliquée.

### 5.5 Routage OSPF

Après la configuration du routage dynamique, j'ai vérifié que les réseaux distants étaient bien annoncés.

J'ai utilisé les commandes `show ip ospf neighbor` et `show ip route ospf` pour identifier les voisins et contrôler les routes apprises.

Cette vérification m'a permis de confirmer que les trois sites échangeaient correctement leurs informations de routage.

### 5.6 Protection de la DMZ

La protection de la DMZ m'a demandé de distinguer les flux entrants et sortants sur l'interface du routeur.

J'ai configuré deux ACL dans des directions différentes afin de contrôler les accès au serveur Web et les communications qu'il pouvait initier vers les réseaux internes.

J'ai ensuite vérifié les ACL et leurs compteurs pour confirmer que les règles étaient bien appliquées.

# 6. Vérifications et résultats

Plusieurs tests ont été réalisés pour vérifier le fonctionnement de l'infrastructure :

- Attribution automatique des adresses IP sur les différents sites.
- Communication entre les postes de Paris, Lyon et Bordeaux.
- Accès aux serveurs internes.
- Résolution DNS du nom `www.novatech.com`.
- Accès HTTP au serveur Web de la DMZ.
- Vérification des voisins et des routes OSPF.
- Blocage des accès internes depuis le réseau Guest.
- Vérification des restrictions appliquées au serveur DMZ.
- Connexion administrative SSH aux équipements.

Les résultats obtenus ont confirmé le fonctionnement des principales fonctionnalités configurées dans la simulation.

# 7. Bilan personnel

Ce projet m'a permis de travailler sur une infrastructure réseau dans son ensemble, plutôt que de me limiter à des exercices indépendants.

J'ai notamment progressé dans la configuration des équipements Cisco, la segmentation par VLAN, le routage dynamique, les services DHCP et DNS ainsi que le filtrage des communications avec les ACL.

Mais ce que je retiens surtout, c'est l'importance de la méthode de diagnostic.

Lorsqu'une connexion ne fonctionnait pas ou qu'une règle de sécurité ne produisait pas le résultat attendu, il fallait vérifier les interfaces, examiner les tables de routage, contrôler les configurations et tester à nouveau.

C'est cette démarche que j'ai particulièrement appréciée : comprendre ce qui ne fonctionne pas, identifier l'origine du problème, appliquer une correction et vérifier le résultat.

Le projet constitue une base pratique que je souhaite continuer à enrichir avec d'autres travaux en administration systèmes, réseaux et cybersécurité.

---

**Environnement de réalisation :** Cisco Packet Tracer  
**Nature du projet :** Simulation pédagogique d'une infrastructure réseau multisite.