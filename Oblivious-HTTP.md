# Oblivious HTTP : Une solution pour mieux protéger la vie privée en ligne

## Introduction

Internet fait aujourd’hui partie intégrante de nos vies, mais notre activité en ligne reste souvent visible, même quand on utilise des protocoles sécurisés comme HTTPS. Ces derniers protègent le contenu échangé, mais pas forcément des informations comme l’adresse IP de l’utilisateur. C’est là qu’intervient Oblivious HTTP (OHTTP), un nouveau protocole pensé pour renforcer l’anonymat sur le web. Dans ce texte, on va voir en quoi il consiste, comment il fonctionne, ce qu’il permet, ses limites, et les liens qu’on peut faire avec les notions vues en cours de réseau.

## OHTTP, c’est quoi ?

Oblivious HTTP est un protocole proposé par l’IETF (documenté dans la RFC 9458) dont le but est d’envoyer des requêtes HTTP sans que le serveur puisse savoir qui les envoie. Concrètement, cela veut dire qu’il ne voit pas l’adresse IP de l’utilisateur et qu’il ne peut pas relier plusieurs requêtes entre elles. L’objectif est de limiter le suivi des internautes et la collecte de données personnelles.

## Comment ça marche ?

Le fonctionnement d’OHTTP repose sur deux entités distinctes : un relais et une passerelle.

Le relais reçoit la requête chiffrée. Il connaît l’adresse IP du client, mais il ne peut pas voir ce que contient la requête.
La passerelle, elle, peut lire la requête, mais ne sait pas de qui elle vient.
Les grandes étapes d’une requête OHTTP sont les suivantes :

Le client chiffre sa requête avec la clé publique de la passerelle.
Il envoie cette requête chiffrée au relais (via HTTPS).
Le relais transmet la requête à la passerelle.
La passerelle déchiffre la requête, la traite, chiffre la réponse.
Le relais renvoie la réponse chiffrée au client, qui peut alors la déchiffrer.
Comme les rôles sont séparés, personne ne peut associer l’identité de l’utilisateur au contenu de sa requête (sauf si relais et passerelle collaborent, ce qui est peu probable si ce sont des entités indépendantes).

## Avantages et limites

### Les points positifs
* Confidentialité renforcée : 
l’adresse IP reste invisible pour le serveur final.
* Anti-pistage : 
impossible de relier plusieurs requêtes à un même utilisateur.
* Déjà utilisé dans la vraie vie : 
Google, Apple ou Cloudflare ont commencé à l’intégrer dans certains services.

### Les inconvénients
* Performances : 
avoir deux intermédiaires augmente un peu la latence et la charge du réseau.
* Pas idéal pour tout : 
OHTTP ne gère pas bien les services qui nécessitent de rester connecté (sessions, cookies).
* Infrastructure nécessaire : 
il faut que relais et passerelles existent et soient fiables.
 

## Ce protocole touche à plusieurs concepts abordés au cours de réseau et administration :

Proxy et anonymat : comme un proxy, OHTTP est un intermédiaire, mais il pousse l’anonymisation beaucoup plus loin.
Chiffrement : OHTTP repose sur un chiffrement hybride (HPKE), pour que seul le bon destinataire puisse lire les messages.
Confiance et architecture : la sécurité dépend du fait que relais et passerelle ne trichent pas ensemble, ce qui pose des questions d’architecture réseau.
Impact réseau : les échanges étant plus complexes, cela influe sur la latence et la gestion des ressources, des sujets importants en administration système.

## Conclusion

Oblivious HTTP est une réponse moderne à un vrai problème : comment rester anonyme sur Internet tout en continuant à utiliser les services habituels. Même si ce n’est pas une solution universelle (notamment à cause des performances et des cas d’usage particuliers), son adoption croissante montre qu’il répond à une demande réelle. Il permet de séparer l’identité de l’utilisateur et le contenu de ses requêtes, ce qui est essentiel pour limiter le pistage aujourd’hui.

---
Reformulés et restructuré à l'aide de Chatgpt

Sources

* Fastly. (2023, 15 mars). Enabling privacy on the Internet with Oblivious HTTP | Fastly. https://www.fastly.com/blog/enabling-privacy-on-the-internet-with-oblivious-http consulté le 25/05/2025
* Stronger than a promise : proving Oblivious HTTP privacy properties. (2024, 9 octobre). The Cloudflare Blog. https://blog.cloudflare.com/stronger-than-a-promise-proving-oblivious-http-privacy-properties/ consulté le 25/05/2025
* Thomson, M., & Wood, C. A. (2024, 1 janvier).RFC 9458 : Oblivious HTTP. https://www.ietf.org/rfc/rfc9458.html Wikipedia contributors. (2025, 17 mai). Oblivious HTTP. Wikipedia. https://en.wikipedia.org/wiki/Oblivious_HTTP consulté le 25/05/2025
* Steger, L.(2024)  – Oblivious HTTP: Assessing the State of the Art, Technical University of Munich https://net.cit.tum.de/publications/theses/steger2024_ohttp.pdf consulté le 25/05/2025
