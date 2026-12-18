# **NOVATECH — Résultats des tests**



#### 1\. Objectif



Cette partie regroupe les principaux tests effectués pendant la mise en place de l'infrastructure.



Le but était de vérifier que les équipements communiquent correctement, que les services réseau fonctionnent et que les règles de sécurité produisent bien les effets attendus.



#### 2\. Tests de connectivité



| Test | Résultat |

| ---  |---|

| PC-ADMIN vers PC-LYON | Réussi |

| PC-ADMIN vers PC-BORDEAUX | Réussi |

| PC-LYON vers les serveurs internes | Réussi |

| PC-BORDEAUX vers les serveurs internes | Réussi |

| Communication intersites | Réussie |



#### 3\. Services réseau



| Test | Résultat |

|---|---|

| Attribution DHCP à Paris | Réussie |

| Attribution DHCP à Lyon | Réussie |

| Attribution DHCP à Bordeaux | Réussie |

| Résolution DNS de www.novatech.com | Réussie |

| Accès HTTP au serveur externe simulé | Réussi |

| Accès HTTP au serveur Web de la DMZ | Réussi |



#### 4\. Routage



Les vérifications OSPF ont confirmé la présence des voisins attendus entre les routeurs.



Les routes vers les réseaux de Lyon et Bordeaux sont apprises dynamiquement. La route par défaut est également propagée depuis R-FAI.



Résultat : tests réussis.



#### 5\. Sécurité



| Test | Résultat |

|---|---|

| Accès Guest aux réseaux internes | Bloqué |

| Accès Guest à la DMZ | Bloqué |

| Accès Guest au réseau externe simulé | Autorisé |

| Connexion administrative SSH | Réussie |

| Communications non autorisées du serveur DMZ vers les réseaux internes | Bloquées par ACL |



#### 6\. Conclusion



Les tests réalisés montrent que les principales fonctions de l'infrastructure sont opérationnelles dans l'environnement Packet Tracer.



Les règles de segmentation et de filtrage ont également été vérifiées à travers des tests de connectivité et l'observation des compteurs des ACL.

