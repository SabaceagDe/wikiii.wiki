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

## Difference entre DNS et EDNS avec illustrations
* Capture DNS avec EDNS (EDNS0 et ECS)

-Un paquet DNS utilisant EDNS inclut des informations supplémentaires :

-Une section "Additional records" contenant un enregistrement de type OPT.

-Dans cet enregistrement OPT, on peut trouver des options EDNS spécifiques, comme :

  1. EDNS Client Subnet (ECS) : permet au serveur DNS de connaître une partie de l'adresse IP du client pour fournir des réponses géolocalisées.

  2. EDNS Cookie : utilisé pour améliorer la sécurité des transactions DNS

![image](https://github.com/user-attachments/assets/c4f737b7-e19c-43f8-a223-1f9e1c867b2d)

![image](https://github.com/user-attachments/assets/e81907d9-6535-43ca-a93a-fa205827b16f)

source https://packetpushers.net/blog/embedding-client-ip-in-dns-requests-edns-client-subnet-ecs/ query1

* Capture DNS classique (sans EDNS)
-Un paquet DNS standard comprend généralement :

-Un en-tête avec des champs tels que l'ID de transaction, les flags, le nombre de questions, de réponses, etc.

-Une section "Questions" contenant le nom de domaine demandé, le type de requête (par exemple, A pour IPv4) et la classe (IN pour Internet).
![image](https://github.com/user-attachments/assets/40d43003-a481-4474-8d3e-21a0dd74dd8a)

source https://packetpushers.net/blog/embedding-client-ip-in-dns-requests-edns-client-subnet-ecs/ query3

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

* Yevheniya Nosyk (2023, 28 septembre) Extended DNS Errors : Unlocking the Full Potential of DNS Troubleshooting. RIPE Labs. https://labs.ripe.net/author/yevheniya-nosyk/extended-dns-errors-unlocking-the-full-potential-of-dns-troubleshooting/ consulté 25/05/2025
* Kumari, W., Hunt, E., Arends, R., Hardaker, W., & Lawrence, D. C. (2020, 1 octobre). RFC 8914 : Extended DNS errors. https://www.rfc-editor.org/rfc/rfc8914.html consulté 25/05/2025
* Ethan Banks (10/12/2019) https://packetpushers.net/blog/embedding-client-ip-in-dns-requests-edns-client-subnet-ecs/ consulté 25/05/2025
* J.F.	Kurose	and K.W.(2005-2016) Ross Supplement to Computer Networking: A Top-Down	Approach https://computerscience.unicam.it/marcantoni/reti/laboratorio_wireshark/Wireshark_DNS_SOLUTION_V7.0.pdf? consulté 25/05/2025
* Geeksforgeeks (21/04/2025) https://www.geeksforgeeks.org/dns-in-wireshark/ consulté 25/05/2025
