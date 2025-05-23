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


##  Comment ça marche techniquement
1. Envoi de l’e-mail
L’expéditeur (ou son logiciel de messagerie) envoie un e-mail via un serveur SMTP (Simple Mail Transfer Protocol).

Le serveur SMTP tente ensuite de transmettre le message au serveur de messagerie du destinataire.

2. Tentative de livraison
Le serveur du destinataire analyse :

Si l’adresse existe

Si la boîte mail est pleine

Si le domaine est valide

Si le message est considéré comme spam, etc.

3. En cas d’échec → Bounce
Si la livraison échoue définitivement ou temporairement, le serveur du destinataire (ou un autre serveur en chemin) génère un rapport d’échec appelé bounce message.

Ce message est envoyé en retour à l’expéditeur via SMTP, avec un code d’état et un message explicatif.
## Structure d’un message de bounce
Un bounce mail contient généralement :

Un code SMTP (ex. 550, 421, etc.)

Un message humain explicatif

L’en-tête de l’e-mail original (From, To, Subject…)

Parfois le corps du message original

Exemple de bounce :
Subject: Mail Delivery Failed
Your message to john@exemple.org could not be delivered:
550 5.1.1 <john@exemple.org>: Recipient address rejected: User unknown
## Quelques conseils 

* Relisez les adresses avant d’envoyer. Une faute peut suffire à faire échouer la livraison.
* Surveillez les messages d’erreur. Ne les supprimez pas sans les lire !
* Évitez d’envoyer à des listes non vérifiées.
* Protégez votre domaine avec des outils comme SPF, DKIM et DMARC. Ça limite les risques que votre adresse soit utilisée pour du spam.

## Conclusion

Les emails rebondis font partie intégrante du fonctionnement des systèmes de messagerie. Même si ce n’est pas toujours évident à comprendre, c’est important de savoir les reconnaître et les interpréter. Que vous soyez simple utilisateur ou administrateur, comprendre le bounce, c’est éviter les mauvaises surprises et garder des échanges par mail plus fiables.

---
Sources

* Klensin, J. (2008). Simple mail transfer protocol. https://doi.org/10.17487/rfc5321 
* Lorraine. (2025, 14 mai). Soft Bounce : Comprendre, éviter et réduire ces rebonds en emailing. Mo&Jo. https://www.mo-jo.fr/blog/soft-bounce-comprendre-eviter-et-reduire-emailing#:~:text=Les%20soft%20bounces%20impactent%20directement,l'efficacit%C3%A9%20de%20vos%20envois. 
* RFC 5321 : Simple Mail Transfer Protocol. (s. d.). IETF Datatracker. https://datatracker.ietf.org/doc/html/rfc5321 
* Soft bounce et hard bounce : qu’est-ce que c’est ? comment les réduire ?  (s. d.). https://net-helium.fr/blog/soft-bounce-et-hard-bounce-qu-est-ce-que-c-est-comment-les-reduire/90#:~:text=%E2%9C%93%20Je%20connais%20maintenant%20la,n'est%20pas%20valide). 
* Stephane. (2008, 18 septembre). Configuration des serveurs de messagerie et filtrage des destinataires. Altospam. https://www.altospam.com/actualites/configuration-des-serveurs-de-messagerie-et-filtrage-des-destinataires/

