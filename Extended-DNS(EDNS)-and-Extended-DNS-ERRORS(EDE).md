# Extended DNS (EDNS) et Extended DNS Errors (EDE)

## Introduction

Le Domain Name System (DNS) est un composant fondamental d’Internet. Il permet de traduire des noms de domaine (ex : [www.example.com](http://www.example.com/)) en adresses IP compréhensibles par les machines.
Cependant, la version originale du DNS (années 1980) présente plusieurs limites : faible taille des messages, peu d’options, et erreurs très génériques.
Pour résoudre ces problèmes, deux extensions majeures ont été introduites : EDNS et EDE.

## Limites du DNS classique

* Protocole basé sur UDP, limité à 512 octets.

* Fonctionnement simple (requête/réponse).

* Codes d’erreurs très limités : SERVFAIL, NXDOMAIN, REFUSED, etc.

* Inadapté aux nouveaux besoins comme DNSSEC, diagnostics détaillés, etc.

## EDNS (Extension Mechanisms for DNS)

### Objectif : 
étendre les capacités du DNS sans casser la compatibilité avec les serveurs existants.
Défini dans la RFC 6891.

### Fonctionnement :

1. Ajout d’un pseudo-enregistrement OPT dans les messages DNS.

2. Permet d’indiquer la taille maximale des messages (ex : 4096 octets).

3. Peut transporter des options supplémentaires (ex : sécurité, géolocalisation).

4. Compatible avec les serveurs ne supportant pas EDNS (ils ignorent OPT).

### Exemples d’usage :

* DNSSEC : 
transport des signatures.

* Client Subnet (EDNS0-Client-Subnet) : 
géolocalisation des réponses.

* EDE (voir section suivante).

### Intérêt pour l’administration :

* Activation de DNSSEC, DoH, DoT.

* Diagnostic plus facile.

* Support des services DNS modernes.

### EDE (Extended DNS Errors)

Objectif : fournir des erreurs DNS plus précises que les classiques SERVFAIL ou REFUSED.
Défini dans la RFC 8914, basé sur EDNS.

### Fonctionnement :

L’erreur détaillée est ajoutée dans une option EDE de l’enregistrement OPT.

Contient un code numérique + un message explicatif facultatif.

## Exemples de codes EDE :

1 : Other – Erreur non précisée.

3 : Stale Answer – Réponse expirée.

6 : DNSSEC Bogus – Erreur de validation DNSSEC.

15 : Blocked – Domaine bloqué par une politique locale.

16 : Censored – Domaine bloqué par une autorité.

23 : Network Error – Erreur réseau empêchant la résolution.

### Avantages :

Meilleure compréhension des erreurs côté admin.

Automatisation des réponses aux incidents.

Message plus clair pour les utilisateurs.

## Cas d’usage concrets

DNSSEC : EDNS rend possible la validation, EDE permet d’indiquer si elle échoue.

Filtrage : un DNS peut retourner “Blocked” ou “Censored” pour expliquer un refus d’accès.

Incident réseau : au lieu d’un SERVFAIL, l’erreur “Network Error” indique plus précisément le problème.

## Limites et adoption

Tous les clients/serveurs ne supportent pas EDNS ou EDE.

EDE peut révéler des informations sensibles (filtrage, politique).

Certains équipements réseau peuvent mal gérer EDNS.

## Conclusion

EDNS et EDE sont essentiels pour faire évoluer le DNS en fonction des besoins actuels : sécurité, performance, dépannage.
Ils sont indispensables pour tout administrateur réseau souhaitant déployer DNSSEC, DoH, DoT…, diagnostiquer précisément les problèmes de résolution, ou encore appliquer des politiques réseau transparentes.

---
Reformulés et restructuré à l'aide de Chatgpt

Sources

* Damas, J., Graff, M., & Vixie, P. (2013). Extension Mechanisms for DNS (EDNS(0)). https://doi.org/10.17487/rfc6891 
* Extended DNS Errors : Unlocking the Full Potential of DNS Troubleshooting. (2023, 28 septembre). RIPE Labs. https://labs.ripe.net/author/yevheniya-nosyk/extended-dns-errors-unlocking-the-full-potential-of-dns-troubleshooting/ 
* Kumari, W., Hunt, E., Arends, R., Hardaker, W., & Lawrence, D. C. (2020, 1 octobre). RFC 8914 : Extended DNS errors. https://www.rfc-editor.org/rfc/rfc8914.html 
* Wikipedia contributors. (2024, 29 novembre). Extension Mechanisms for DNS. Wikipedia. https://en.wikipedia.org/wiki/Extension_Mechanisms_for_DNS

* Myra Security – DNS: définition, fonction, risques
