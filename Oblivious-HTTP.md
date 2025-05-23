Oblivious HTTP : Protéger la vie privée sur le web
Introduction
Avec l’évolution d’Internet, la question de la confidentialité des utilisateurs est devenue centrale. Les protocoles classiques comme HTTP ou même HTTPS protègent le contenu, mais laissent souvent apparaître des informations sur l’utilisateur, comme son adresse IP. Oblivious HTTP (OHTTP) est une nouvelle technologie qui vise à renforcer l’anonymat lors des échanges web. Voici comment elle fonctionne, ses avantages, ses limites et ses liens avec les notions de réseaux vues en cours.

Qu’est-ce que l’Oblivious HTTP ?
Oblivious HTTP (OHTTP) est un protocole standardisé par l’IETF (RFC 9458) qui permet d’envoyer des requêtes HTTP de façon anonyme, c’est-à-dire sans que le serveur cible puisse connaître l’adresse IP de l’utilisateur ou relier plusieurs requêtes entre elles. L’objectif est d’empêcher le pistage des utilisateurs et de limiter la collecte de données personnelles lors de la navigation.

Comment ça fonctionne ?
Le principe d’OHTTP repose sur l’utilisation de deux intermédiaires distincts :

Le relais (Relay) : Il reçoit la requête chiffrée de l’utilisateur. Il voit l’adresse IP du client, mais ne peut pas lire le contenu de la requête.

La passerelle (Gateway) : Elle reçoit la requête déchiffrée du relais, l’envoie au serveur cible, puis retourne la réponse. Elle connaît le contenu de la requête, mais ne voit jamais l’adresse IP de l’utilisateur.

Voici les étapes simplifiées d’un échange OHTTP :

Le client chiffre sa requête HTTP avec la clé publique de la passerelle.

Il envoie la requête chiffrée au relais via HTTPS.

Le relais transmet la requête à la passerelle.

La passerelle déchiffre la requête, la traite, chiffre la réponse et la renvoie au relais.

Le relais transmet la réponse chiffrée au client, qui la déchiffre.

Grâce à cette séparation, aucun des deux intermédiaires ne peut lier l’utilisateur à sa requête, sauf s’ils collaborent (ce qui est peu probable si les opérateurs sont indépendants).

Avantages et limites
Avantages
Anonymat renforcé : Le serveur ne connaît pas l’adresse IP du client.

Difficulté de pistage : Impossible de relier plusieurs requêtes d’un même utilisateur.

Utilisé par des grands acteurs : Google, Apple ou Cloudflare intègrent déjà OHTTP dans certains services pour protéger la vie privée.

Limites
Coût supplémentaire : Plus de latence et de ressources nécessaires, car il y a deux intermédiaires au lieu d’un contact direct.

Pas adapté à tous les usages : OHTTP ne gère pas bien les applications qui nécessitent de garder un état (cookies, sessions, authentification persistante).

Nécessite une infrastructure dédiée : Il faut que des relais et passerelles existent et soient fiables.

Liens avec les notions de réseaux et d’administration
OHTTP illustre plusieurs concepts vus en cours de réseaux/admin :

Proxies et anonymisation : Comme les proxys classiques, OHTTP sert d’intermédiaire, mais va plus loin en séparant le transport et le contenu pour garantir l’anonymat.

Chiffrement bout-en-bout : OHTTP utilise le chiffrement hybride (HPKE) pour garantir que seul le destinataire prévu peut lire le contenu.

Gestion de la confiance : La sécurité repose sur le fait que relais et passerelle ne collaborent pas, ce qui pose des questions d’architecture et de gouvernance réseau.

Performance réseau : L’ajout d’intermédiaires impacte la latence et la bande passante, des notions clés en administration réseau.

Conclusion
Oblivious HTTP est une réponse moderne aux enjeux de confidentialité sur Internet. Il permet de séparer identité et contenu, limitant ainsi la capacité des serveurs à tracer les utilisateurs. Son adoption croissante par les géants du web montre son potentiel, même si son usage reste limité à certains cas où la vie privée est prioritaire sur la performance ou la personnalisation.

Bibliographie
Fastly, "Enabling privacy on the Internet with Oblivious HTTP"

Wikipedia, "Oblivious HTTP"

Cloudflare, "Stronger than a promise: proving Oblivious HTTP privacy properties"

Steger, L., "Oblivious HTTP: Assessing the State of the Art", Technical University of Munich, [2](https://en.wikipedia.org/wiki/Oblivious_HTTP)024

RFC 9458, "Oblivious HTTP", IETF, 2024

IETF, "Oblivious HTTP - draft"

RFC 9540, "Discovery of Oblivious Services via Service Binding", IETF