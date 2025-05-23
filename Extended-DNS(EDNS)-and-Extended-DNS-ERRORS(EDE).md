Présentation : Extended DNS (EDNS) et Extended DNS Errors (EDE)
Introduction
Le DNS (Domain Name System) est un service fondamental d’Internet. Il agit comme un annuaire téléphonique : il permet de traduire des noms de domaine (comme www.example.com) en adresses IP (comme 93.184.216.34) que les ordinateurs utilisent pour communiquer.
Mais le protocole DNS, dans sa version originale (définie dans les années 1980), a plusieurs limitations qui posent problème aujourd’hui, surtout avec l’évolution des besoins en sécurité, en performance et en gestion des erreurs.
Pour répondre à ces défis, des extensions ont été créées, dont deux très importantes : EDNS (Extended DNS) et EDE (Extended DNS Errors).

1. Rappels sur le DNS classique
Avant de parler des extensions, il est utile de rappeler comment fonctionne le DNS de base :

Protocole basé sur UDP (User Datagram Protocol) : rapide, mais limité en taille de message (512 octets).

Fonctionnement client-serveur : le client (ex : navigateur) fait une requête DNS à un serveur DNS, qui répond avec l’adresse IP correspondante.

Codes d’erreurs limités : en cas de problème, le serveur retourne des codes d’erreur très génériques (ex : SERVFAIL, NXDOMAIN).

Ces limitations sont devenues gênantes avec l’arrivée de fonctionnalités avancées comme DNSSEC (sécurisation des réponses DNS), la gestion de gros volumes de données, ou le besoin d’informations d’erreur plus précises pour le diagnostic.

2. EDNS (Extension Mechanisms for DNS)
Pourquoi EDNS ?
EDNS, ou « Extension Mechanisms for DNS », a été introduit pour dépasser les limites du DNS classique sans casser la compatibilité avec les serveurs existants.

Les problèmes résolus par EDNS :
Taille des messages : DNS classique limité à 512 octets en UDP, ce qui ne suffit plus avec DNSSEC ou d’autres extensions.

Ajout de nouvelles fonctionnalités : impossible sans casser le protocole d’origine.

Transport d’options supplémentaires : pour la sécurité, la performance, etc.

Comment fonctionne EDNS ?
EDNS ajoute un pseudo-enregistrement appelé OPT dans les messages DNS. Cet enregistrement permet :

D’indiquer la taille maximale de message que le client/serveur peut gérer (souvent 4096 octets ou plus).

D’ajouter des options supplémentaires (ex : informations sur la sécurité, sur la confidentialité, etc.).

D’assurer la rétrocompatibilité : si un serveur ne comprend pas EDNS, il ignore l’enregistrement OPT et répond comme avant.

Exemples d’utilisations d’EDNS
DNSSEC : les signatures cryptographiques augmentent la taille des réponses DNS, EDNS permet de les transporter.

Client Subnet (EDNS0-Client-Subnet) : permet d’optimiser la localisation des réponses DNS (ex : pour le CDN).

Transport d’erreurs détaillées (EDE) : voir ci-dessous.

Liens avec l’administration réseau
Pour un administrateur réseau, EDNS est crucial :

Il permet d’activer des fonctionnalités avancées (sécurité, performance).

Il facilite le dépannage (diagnostic plus précis).

Il est nécessaire pour la compatibilité avec les services modernes (DNSSEC, DoH, DoT).

3. EDE (Extended DNS Errors)
Pourquoi EDE ?
Dans le DNS classique, quand une requête échoue, le serveur retourne des codes très génériques :

SERVFAIL : échec du serveur, sans explication.

REFUSED : requête refusée, sans raison détaillée.

NXDOMAIN : nom de domaine inexistant.

Pour un administrateur ou un outil de diagnostic, ces codes sont souvent insuffisants pour comprendre l’origine du problème (ex : est-ce un problème de configuration, de sécurité, de censure, etc. ?).

Qu’est-ce que EDE ?
EDE (RFC 8914) est une extension basée sur EDNS qui permet aux serveurs DNS de fournir des codes d’erreur beaucoup plus précis et détaillés.
Concrètement, quand une erreur survient, le serveur ajoute une option EDE dans l’enregistrement OPT de la réponse DNS, avec :

Un code d’erreur spécifique (ex : « Blocked », « Censored », « DNSSEC Bogus », etc.)

Un message optionnel (en anglais, pour donner plus de détails).

Exemples de codes EDE
Voici quelques codes EDE courants (il y en a plus de 20) :

1 : Other – Erreur non spécifiée.

3 : Stale Answer – Réponse périmée, donnée faute de mieux.

6 : DNSSEC Bogus – Echec de validation DNSSEC (problème de sécurité).

15 : Blocked – Domaine bloqué par une politique locale (ex : filtrage parental).

16 : Censored – Domaine bloqué par une autorité externe (ex : censure d’Etat).

23 : Network Error – Problème de réseau empêchant la résolution.

Avantages pour l’administration réseau
Diagnostic facilité : permet de savoir rapidement si un problème est lié à la sécurité, à la censure, à un blocage local, ou à une panne réseau.

Automatisation : les outils de monitoring peuvent réagir différemment selon le type d’erreur.

Transparence pour l’utilisateur : possibilité d’afficher des messages plus explicites (ex : « Ce site est bloqué par votre organisation »).

4. Cas d’usage concrets
Exemple 1 : DNSSEC
Sans EDNS, impossible de transporter les signatures DNSSEC (trop volumineuses).
Avec EDNS, la validation DNSSEC devient possible.
Si la validation échoue, EDE peut préciser la cause (ex : « DNSSEC Bogus »).

Exemple 2 : Filtrage de contenu
Un serveur DNS d’entreprise bloque certains sites.
Avec EDE, il peut renvoyer un code « Blocked » ou « Censored », permettant à l’utilisateur ou à l’administrateur de comprendre la raison du blocage.

Exemple 3 : Problème réseau
Si le serveur DNS ne peut pas joindre un serveur autoritaire à cause d’un problème réseau, il peut renvoyer l’erreur « Network Error » via EDE, plutôt qu’un simple SERVFAIL.

5. Limites et adoption
Compatibilité : tous les serveurs et clients DNS ne supportent pas encore EDNS et EDE, mais l’adoption progresse.

Sécurité : EDE peut révéler des informations sensibles sur la politique de filtrage ou la configuration du réseau.

Interopérabilité : certains équipements intermédiaires (firewalls, proxies) peuvent mal gérer les extensions EDNS.

6. Conclusion
EDNS et EDE sont des évolutions majeures du DNS, indispensables pour répondre aux besoins actuels en sécurité, performance, et gestion des erreurs.
Pour un futur administrateur réseau ou ingénieur système, comprendre ces extensions est essentiel pour :

Déployer des services DNS modernes (DNSSEC, DoH, DoT…)

Diagnostiquer efficacement les problèmes de résolution de noms

Mettre en place des politiques de sécurité et de filtrage transparentes