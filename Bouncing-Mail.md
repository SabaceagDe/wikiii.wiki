# Le "Bouncing Mail" : Pourquoi certains emails ne passent pas

## Introduction

Aujourd’hui, l’email est un outil incontournable, qu’on soit en train d’échanger avec des collègues, de s’inscrire à un service en ligne ou d’envoyer un CV. Pourtant, il arrive que certains messages n’arrivent jamais à destination. Ils "rebondissent". C’est ce qu’on appelle un bouncing mail. Mais qu’est-ce que ça veut dire exactement ? Pourquoi ça arrive ? Et est-ce qu’on peut y faire quelque chose ? C’est ce qu’on va essayer de comprendre ici.

## C’est quoi un "bouncing mail" ?

Un email rebondi, c’est un message que vous avez envoyé, mais qui n’a pas pu être remis au destinataire. Résultat : il vous revient avec un message d’erreur généré automatiquement. C’est un peu comme si La Poste vous renvoyait une lettre parce que l’adresse était mauvaise ou la boîte aux lettres était pleine.

Ce message de retour contient souvent un code d’erreur (en anglais la plupart du temps) et explique pourquoi l’email n’a pas pu être livré.

## Deux types de bounces

### Soft bounce :
C’est un problème temporaire. Par exemple :

La boîte de réception du destinataire est pleine,
Le serveur est momentanément indisponible,
Le message est trop gros.
Le serveur peut retenter l’envoi plus tard.

### Hard bounce :
Là, c’est définitif :

L’adresse email n’existe pas,
Le domaine est faux ou mal configuré,
Le serveur refuse carrément le message.
Dans ce cas, le message ne sera pas réessayé.

## Comment ça marche techniquement ?

Quand vous envoyez un mail, il passe par plusieurs serveurs (comme des relais) pour arriver au bon endroit. Si l’un d’eux détecte un souci (adresse inconnue, boîte pleine, etc.), il envoie un message de retour à l’expéditeur. Ce message d’erreur est souvent très technique, du genre :
550 5.1.1 User unknown.

C’est ce qu’on appelle un "bounce message".

## Pourquoi les mails rebondissent ?

Les raisons sont nombreuses, mais voici les plus fréquentes :

* Une faute de frappe dans l’adresse email
* Le serveur du destinataire est en panne ou surchargé
* L’adresse n’existe plus ou n’a jamais existé
* Le message est bloqué par un filtre anti-spam
* Le domaine a expiré ou n’est pas correctement configuré

## Quelles sont les conséquences ?

### Pour l’expéditeur :
* Réputation endommagée: 
Trop de bounces peuvent vous faire passer pour un spammeur, surtout dans les envois en masse (ex : newsletters).
* Perte d’infos importantes : 
Si c’était un message urgent, vous risquez de passer à côté.
* Ressources gaspillées : 
Chaque message rebondi utilise du temps de traitement et de la bande passante.

### Pour le destinataire :
Même sans rien faire, il peut être touché. S’il est victime d’une usurpation d’adresse (spoofing), il peut recevoir plein de messages d’erreur pour des mails qu’il n’a jamais envoyés (c’est ce qu’on appelle le backscatter).

### Pour l’ensemble du réseau :
Les bounces créent du trafic inutile, ce qui peut ralentir les serveurs et surcharger l’infrastructure.

## Est-ce qu’on peut "utiliser" le bounce ?

Pas vraiment. Le bounce est une réaction du système, pas une fonction que l’utilisateur contrôle. Il sert surtout à diagnostiquer des problèmes. Par contre, les professionnels du marketing ou les administrateurs doivent surveiller ces retours pour nettoyer leurs listes d’envoi et éviter les erreurs.

## Un lien avec le cours

Le bounce, c’est un bon exemple du fonctionnement du protocole SMTP (celui qui gère l’envoi des emails). Ça montre que même si un message ne passe pas, le système fait en sorte que l’expéditeur soit informé. C’est aussi un exemple concret de feedback dans les systèmes informatiques : on envoie une commande, et on a un retour sur le résultat.

Les messages de bounce suivent des codes standardisés, ce qui permet aux logiciels (et aux admins) de les analyser et d’agir en conséquence.

## Quelques conseils 

* Relisez les adresses avant d’envoyer. Une faute peut suffire à faire échouer la livraison.
* Surveillez les messages d’erreur. Ne les supprimez pas sans les lire !
* Évitez d’envoyer à des listes non vérifiées.
* Protégez votre domaine avec des outils comme SPF, DKIM et DMARC. Ça limite les risques que votre adresse soit utilisée pour du spam.

## Conclusion

Les emails rebondis font partie intégrante du fonctionnement des systèmes de messagerie. Même si ce n’est pas toujours évident à comprendre, c’est important de savoir les reconnaître et les interpréter. Que vous soyez simple utilisateur ou administrateur, comprendre le bounce, c’est éviter les mauvaises surprises et garder des échanges par mail plus fiables.

Sources

Mailpro – Les Bounces Email : Tout ce que Vous devez Savoir
Mo-jo – Bounce Email : causes, impacts et solutions
Net-Helium – Soft bounce et hard bounce : qu’est-ce que c’est ?
Altospam – Éviter l’envoi de bounces depuis votre serveur
IETF – RFC 5321 : Simple Mail Transfer Protocol
