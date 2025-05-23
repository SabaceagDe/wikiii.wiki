 Introduction
Le DNS, ou Domain Name System, est comme l’annuaire d’Internet : il traduit les noms de domaine (comme google.com) en adresses IP que les ordinateurs comprennent.
Mais le DNS a été inventé dans les années 80, et il a des limites : taille des messages, peu de sécurité, et erreurs pas très claires.

Pour résoudre ça, deux extensions ont été créées : EDNS et EDE.

🔹 1. Le DNS classique – ses limites
Utilise UDP, rapide mais limité à 512 octets.

Réponses simples : un nom → une IP.

En cas de problème, les erreurs sont très générales, comme SERVFAIL.

Ces limites deviennent gênantes avec des fonctionnalités comme DNSSEC ou le besoin de diagnostics plus précis.

🔹 2. EDNS – Extension du DNS
EDNS (Extended DNS) permet d’étendre les capacités du DNS sans casser l’existant.
Elle a été standardisée en 1999.

Grâce à EDNS :

On peut envoyer des messages plus gros (souvent jusqu’à 4096 octets).

On peut ajouter des options (ex : sécurité, localisation...).

C’est compatible avec les serveurs qui ne le supportent pas : ils ignorent juste l’option.

Exemples d’usage :

DNSSEC : pour envoyer des signatures de sécurité.

Client Subnet : pour donner des réponses DNS plus proches géographiquement.

EDE : pour gérer des erreurs plus précises (on y arrive).

🔹 3. EDE – Des erreurs DNS plus claires
Avec le DNS classique, les erreurs sont très vagues. Par exemple, SERVFAIL ne dit pas pourquoi ça échoue.

EDE (Extended DNS Errors), défini dans la RFC 8914, ajoute des codes d’erreurs détaillés dans les réponses DNS.

Ces codes sont inclus grâce à EDNS, dans un champ spécial (appelé OPT).

Exemples de codes EDE :

3 : Stale Answer – réponse périmée.

6 : DNSSEC Bogus – échec de vérification DNSSEC.

15 : Blocked – domaine bloqué localement.

16 : Censored – domaine bloqué par une autorité externe.

23 : Network Error – problème réseau.

Pourquoi c’est utile ?

Pour l’admin réseau, ça aide à comprendre rapidement la cause du problème.

Pour les outils automatiques, ça permet des réactions plus adaptées.

Pour l’utilisateur, on peut afficher un message clair : “Ce site est bloqué.”

🔹 4. Cas concrets
DNSSEC : sans EDNS, les signatures ne passent pas. EDNS les permet, EDE dit si la vérification a échoué.

Filtrage d’entreprise : un site est bloqué ? EDE dit clairement “Blocked” ou “Censored”.

Panne réseau : au lieu de SERVFAIL, EDE indique “Network Error”.

🔹 5. Limites
Tous les serveurs ne supportent pas encore EDNS et EDE.

Certains équipements réseau (firewalls, proxies) peuvent bloquer ou mal gérer ces extensions.

EDE peut révéler des infos sensibles (par exemple, sur le filtrage).

🔹 Conclusion
EDNS améliore la taille et les fonctionnalités du DNS.
EDE rend les erreurs DNS plus lisibles et utiles.

Ces extensions sont essentielles pour les réseaux modernes, surtout si on veut :

Sécuriser les échanges (DNSSEC, DoH…)

Diagnostiquer efficacement les problèmes

Et offrir une meilleure transparence aux utilisateurs.