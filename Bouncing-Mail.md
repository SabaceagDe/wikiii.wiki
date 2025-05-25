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

![image](https://github.com/user-attachments/assets/057cdc4a-8c05-4eb3-9478-927ad87edb13)
source https://help.zoho.com/portal/en/kb/campaigns/deliverability-guide/reputation-management/articles/what-are-bounces#How_are_bounces_generated 
##  Comment ça marche techniquement
1. Envoi de l’e-mail
L’expéditeur (ou son logiciel de messagerie) envoie un e-mail via un serveur SMTP (Simple Mail Transfer Protocol).

Le serveur SMTP tente ensuite de transmettre le message au serveur de messagerie du destinataire.
![image](https://github.com/user-attachments/assets/ff5632f1-d2e9-43a1-9f30-a2529fba85ba)
source https://mailtrap.io/blog/what-is-email-bounce/ par Sai PrashanthR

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

## Utilisation des bouncing mails pour des attaques DDoS

Les attaques DDoS par email exploitent le phénomène de "backscatter", où des serveurs de messagerie mal configurés renvoient des messages d'erreur à des adresses falsifiées. Les attaquants envoient massivement des emails avec des adresses d'expéditeur usurpées vers des destinataires inexistants. Les serveurs de messagerie, ne pouvant livrer ces messages, renvoient des notifications d'échec à l'adresse usurpée, inondant ainsi la boîte de réception de la victime et saturant ses ressources. Ce type d'attaque est documenté par Malwarebytes Labs, qui souligne que ces retours automatiques peuvent être perçus comme du spam non sollicité par les destinataires .

## Exploitation pour le scamming et le phishing

Les cybercriminels utilisent le "double-bounce" pour contourner les filtres anti-phishing. Ils envoient des emails avec des adresses d'expéditeur falsifiées vers des adresses invalides. Les serveurs de messagerie renvoient alors des notifications d'échec à l'adresse usurpée, qui peut appartenir à une victime ciblée. Ces messages de retour peuvent contenir des liens ou des pièces jointes malveillants, incitant la victime à interagir avec eux. CyberProof décrit cette technique comme une méthode pour contourner les défenses anti-phishing en exploitant le mécanisme de retour des emails .

##  Vol d'informations via les bouncing mails

Les attaques par "list bombing" consistent à inscrire l'adresse email d'une victime à de nombreux services en ligne, générant ainsi une avalanche d'emails de confirmation ou de bienvenue. Cela peut masquer des communications importantes, telles que des alertes de sécurité ou des tentatives de récupération de mot de passe, permettant aux attaquants de compromettre des comptes sans être détectés. Un exemple de cette technique est décrit sur Reddit, où un utilisateur rapporte que son serveur a été submergé d'emails pendant qu'un attaquant tentait de modifier des informations de paiement 

## Recommandations pour se protéger

-Configurer correctement les serveurs de messagerie : Assurez-vous que vos serveurs rejettent les emails non délivrables pendant la session SMTP, plutôt que de les accepter puis de générer des messages de retour.
-Mettre en place des protocoles d'authentification : Utilisez SPF, DKIM et DMARC pour vérifier l'authenticité des expéditeurs et réduire les risques de spoofing.
-Surveiller les activités suspectes : Soyez attentif aux volumes inhabituels de messages de retour ou de notifications d'échec, qui peuvent indiquer une attaque en cours.
-Éduquer les utilisateurs : Sensibilisez vos collaborateurs aux risques liés aux emails de retour inattendus et aux techniques de phishing.

## Conclusion

Les emails qui rebondissent ne sont pas qu’un simple désagrément technique : ils peuvent impacter la délivrabilité, nuire à la réputation d’un expéditeur et même être détournés à des fins malveillantes comme les attaques DDoS, le phishing ou le vol d’informations. Comprendre leur fonctionnement, identifier les causes des soft et hard bounces, et mettre en place des protections adaptées est essentiel, aussi bien pour les utilisateurs que pour les administrateurs système. En maîtrisant ces mécanismes, on renforce non seulement la fiabilité de ses communications, mais aussi la sécurité de l’ensemble de l’écosystème numérique.

---
Créé à l'aide de Chatgpt pour la reformulation et trouver des liens plus précis.

Sources

* Lorraine. (2025,4 fevrier). Soft Bounce : Comprendre, éviter et réduire ces rebonds en emailing. Mo&Jo. https://www.mo-jo.fr/blog/soft-bounce-comprendre-eviter-et-reduire-emailing#:~:text=Les%20soft%20bounces%20impactent%20directement,l'efficacit%C3%A9%20de%20vos%20envois. consulté 25/05/2025
* Net Helium (08/10/2020) Soft bounce et hard bounce : qu’est-ce que c’est ? comment les réduire ?  (s. d.). https://net-helium.fr/blog/soft-bounce-et-hard-bounce-qu-est-ce-que-c-est-comment-les-reduire/90#:~:text=%E2%9C%93%20Je%20connais%20maintenant%20la,n'est%20pas%20valide). 
* Stephane. (2008, 18 septembre). Configuration des serveurs de messagerie et filtrage des destinataires. Altospam. https://www.altospam.com/actualites/configuration-des-serveurs-de-messagerie-et-filtrage-des-destinataires/, consulté 25/05/2025
* Liora Itkin (01/09/2022) Double-bounced attacks with email spoofing – 2022 trends https://www.cyberproof.com/blog/double-bounced-attacks-with-email-spoofing-2022-trends/ consulté 25/05/2025
* Meddane (12/07/2021) Cisco ESA Bounce Verification to avoid the Denial of Service DOS of your email infrastructure. https://community.cisco.com/t5/security-blogs/cisco-esa-bounce-verification-to-avoid-the-denial-of-service-dos/ba-p/4431574 consulté 25/05/2025
* Denys Kontorskyy (05/01/2024) Email Bounce: Everything there’s to know about it https://mailtrap.io/blog/what-is-email-bounce/ consulté 25/05/2025
* Doug Barney (23/11/2022) 3 Big Problems with Email Attachments—File Interception, Data Leakage and Compliance https://www.progress.com/blogs/3-problems-email-attachments-file-interception-data-leakage-compliance
