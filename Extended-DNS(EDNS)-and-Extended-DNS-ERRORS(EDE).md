Présentation : Extended DNS (EDNS) et Extended DNS Errors (EDE)
Introduction

Le DNS (Domain Name System) est un pilier fondamental des réseaux, permettant de traduire des noms de domaine en adresses IP. Cependant, les limitations historiques du protocole DNS ont nécessité des évolutions pour répondre aux besoins modernes du réseau et de l’administration système.

Extended DNS (EDNS)

EDNS, ou Extension Mechanisms for DNS, est une extension du protocole DNS standardisée pour la première fois en 1999 (RFC 2671, puis RFC 6891). Son but principal est de lever les limitations du DNS classique, notamment la taille maximale des paquets UDP, initialement limitée à 512 octets. Cette restriction empêchait l’ajout de nouvelles fonctionnalités comme DNSSEC ou le transport d’informations supplémentaires nécessaires à la sécurité et à la performance.

Grâce à EDNS, il est possible :

D’augmenter la taille des messages DNS transportés sur UDP.

D’ajouter de nouveaux champs d’options pour supporter des extensions sans casser la compatibilité avec les anciens serveurs.

D’introduire de nouvelles fonctionnalités comme la sécurité (DNSSEC), la confidentialité (DoH, DoT) et la gestion d’erreurs avancée.

Extended DNS Errors (EDE)

EDE est une extension basée sur EDNS(0), définie dans la RFC 8914. Elle permet aux serveurs DNS de fournir des codes d’erreur détaillés en cas d’échec de résolution, au lieu de simples codes génériques comme SERVFAIL. Ces erreurs étendues sont encapsulées dans l’enregistrement OPT d’EDNS sous le code d’option 15.

Exemples de codes EDE courants :

[3](https://en.wikipedia.org/wiki/Extension_Mechanisms_for_DNS) : Stale Answer (réponse périmée)

6 : DNSSEC Bogus (échec de validation DNSSEC)

15 : Blocked (domaine bloqué par politique interne)

16 : Censored (domaine bloqué par exigence externe)

23 : Network Error (erreur réseau)

Intérêt pour l’administration réseau :

Diagnostic plus précis des problèmes DNS (ex : différence entre un domaine bloqué, censuré ou une erreur de validation DNSSEC).

Amélioration du troubleshooting pour les administrateurs et les outils automatisés.

Possibilité de politiques de sécurité plus fines et de rapports d’erreur plus explicites pour les utilisateurs.

Conclusion

EDNS et EDE sont essentiels pour répondre aux besoins actuels des réseaux, en offrant extensibilité, sécurité et visibilité accrue sur les erreurs. Leur compréhension est cruciale pour tout futur administrateur réseau ou ingénieur système.

Bibliographie
RFC 89[1](https://www.myrasecurity.com/en/knowledge-hub/dns/)4 : Extended DNS Errors (IETF)

Extension Mechanisms for DNS (Wikipedia)

Myra Security – DNS: définition, fonction, risques

RIPE Labs – Extended DNS Errors: Unlocking the Full Potential of DNS Troubleshooting