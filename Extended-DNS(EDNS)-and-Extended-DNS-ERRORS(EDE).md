Extended DNS (EDNS) et Extended DNS Errors (EDE)

1. Introduction

Le Domain Name System (DNS) est un composant fondamental d’Internet. Il permet de traduire des noms de domaine (ex : [www.example.com](http://www.example.com/)) en adresses IP compréhensibles par les machines.
Cependant, la version originale du DNS (années 1980) présente plusieurs limites : faible taille des messages, peu d’options, et erreurs très génériques.
Pour résoudre ces problèmes, deux extensions majeures ont été introduites : EDNS et EDE.

2. Limites du DNS classique

Protocole basé sur UDP, limité à 512 octets.

Fonctionnement simple (requête/réponse).

Codes d’erreurs très limités : SERVFAIL, NXDOMAIN, REFUSED, etc.

Inadapté aux nouveaux besoins comme DNSSEC, diagnostics détaillés, etc.

3. EDNS (Extension Mechanisms for DNS)

Objectif : étendre les capacités du DNS sans casser la compatibilité avec les serveurs existants.
Défini dans la RFC 6891.

Fonctionnement :

Ajout d’un pseudo-enregistrement OPT dans les messages DNS.

Permet d’indiquer la taille maximale des messages (ex : 4096 octets).

Peut transporter des options supplémentaires (ex : sécurité, géolocalisation).

Compatible avec les serveurs ne supportant pas EDNS (ils ignorent OPT).

Exemples d’usage :

DNSSEC : transport des signatures.

Client Subnet (EDNS0-Client-Subnet) : géolocalisation des réponses.

EDE (voir section suivante).

Intérêt pour l’administration :

Activation de DNSSEC, DoH, DoT.

Diagnostic plus facile.

Support des services DNS modernes.

4. EDE (Extended DNS Errors)

Objectif : fournir des erreurs DNS plus précises que les classiques SERVFAIL ou REFUSED.
Défini dans la RFC 8914, basé sur EDNS.

Fonctionnement :

L’erreur détaillée est ajoutée dans une option EDE de l’enregistrement OPT.

Contient un code numérique + un message explicatif facultatif.

Exemples de codes EDE :

1 : Other – Erreur non précisée.

3 : Stale Answer – Réponse expirée.

6 : DNSSEC Bogus – Erreur de validation DNSSEC.

15 : Blocked – Domaine bloqué par une politique locale.

16 : Censored – Domaine bloqué par une autorité.

23 : Network Error – Erreur réseau empêchant la résolution.

Avantages :

Meilleure compréhension des erreurs côté admin.

Automatisation des réponses aux incidents.

Message plus clair pour les utilisateurs.

5. Cas d’usage concrets

DNSSEC : EDNS rend possible la validation, EDE permet d’indiquer si elle échoue.

Filtrage : un DNS peut retourner “Blocked” ou “Censored” pour expliquer un refus d’accès.

Incident réseau : au lieu d’un SERVFAIL, l’erreur “Network Error” indique plus précisément le problème.

6. Limites et adoption

Tous les clients/serveurs ne supportent pas EDNS ou EDE.

EDE peut révéler des informations sensibles (filtrage, politique).

Certains équipements réseau peuvent mal gérer EDNS.

7. Conclusion

EDNS et EDE sont essentiels pour faire évoluer le DNS en fonction des besoins actuels : sécurité, performance, dépannage.
Ils sont indispensables pour tout administrateur réseau souhaitant :

Déployer DNSSEC, DoH, DoT…

Diagnostiquer précisément les problèmes de résolution.

Appliquer des politiques réseau transparentes.

Références

RFC 6891 – Extension Mechanisms for DNS (EDNS)

RFC 8914 – Extended DNS Errors (EDE)

Wikipedia – Extension Mechanisms for DNS

Myra Security – DNS: définition, fonction, risques

RIPE Labs – Extended DNS Errors: Unlocking the Full Potential of DNS Troubleshooting