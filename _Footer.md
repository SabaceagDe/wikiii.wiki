# Le "Bouncing Mail" : Comprendre les Emails Rebondis
## Introduction
Dans le monde numérique d’aujourd’hui, l’email est devenu un outil essentiel de la communication, il s'agit d'une communication personnelle autant que professionnelle. Pourtant, parfois nos messages n'arrivent jamais à leur destination. C’est là qu’intervient le phénomène du "bouncing mail", ou email rebondi. Mais qu’est-ce que cela signifie concrètement ? Pourquoi cela arrive-t-il ? Et surtout, en quoi cela nous concerne-t-il, que l’on soit utilisateur lambda ou administrateur réseau ? C’est ce que je vais vous expliquer dans ce dossier.

## Qu’est-ce qu’un "Bouncing Mail" ?
Un "bouncing mail", c’est tout simplement un email qui n’a pas pu atteindre son destinataire et qui revient à l’expéditeur, accompagné d’un message d’erreur. Ce message est généré automatiquement par les serveurs de messagerie et il explique pourquoi le courriel n’a pas pu être délivré. On parle aussi de "rapport de non-remise" ou de "notification d’échec de livraison".

Pour illlustrer, c’est un peu comme si vous envoyiez une lettre par la poste, mais que le facteur ne pouvait pas la remettre (parce que l’adresse n’existe pas par exemple), et qu’il vous la renvoyait avec un mot expliquant la raison.

## Les Différents Types de Bounce
On distingue principalement deux catégories de bounces :

### Le soft bounce : 
Il s’agit d’un problème temporaire. Par exemple, la boîte de réception du destinataire est pleine, le serveur est momentanément indisponible, ou le message est trop volumineux. Dans ce cas, le serveur peut réessayer d’envoyer le message pendant un certain temps.

### Le hard bounce : 
Là, c’est un problème définitif. L’adresse email n’existe pas, le domaine est incorrect, ou le serveur refuse totalement le message. Dans ce cas, il n’y a pas de nouvel essai, l’email est perdu de manière définitive.

## Comment ça fonctionne techniquement ?
Quand vous envoyez un email, il passe par plusieurs serveurs avant d’arriver chez le destinataire. Si, à un moment du trajet, un serveur rencontre un problème qui l’empêche de remettre le message, il génère un "bounce". Ce bounce est renvoyé à l’expéditeur avec des informations précises dont le motif de l’échec, un code d’erreur et parfois une copie du message original.

Par exemple, si vous écrivez à "[toto@exemple.com](mailto:toto@exemple.com)" mais que cette adresse n’existe pas, le serveur du domaine "exemple.com" va renvoyer un message d’erreur à votre propre serveur, qui vous le transmet à son tour. Vous recevez alors un email automatique, souvent en anglais, indiquant quelque chose comme "550 5.1.1 User unknown".

## Causes fréquentes des bounces
Il existe de nombreuses raisons pour lesquelles un email peut rebondir. Voici les plus courantes :

Erreur de saisie dans l’adresse email (ex : une faute de frappe)

Boîte de réception du destinataire pleine

Serveur du destinataire en panne ou saturé

Filtrage anti-spam trop strict

Adresse email supprimée ou jamais créée

Domaine expiré ou mal configuré

## Conséquences et Impacts
### Pour l’expéditeur
Recevoir un bounce peut être frustrant, surtout si l’on ne comprend pas la raison. Mais en plus, il y a des conséquences concrètes :

* Réputation de l’expéditeur : Si vous envoyez beaucoup d’emails qui rebondissent (par exemple, lors d’une campagne marketing), les fournisseurs de messagerie peuvent considérer que vous êtes un spammeur. Votre adresse ou votre domaine risque alors d’être blacklisté, ce qui réduira fortement la délivrabilité de vos futurs messages.

* Perte d’informations : Un message important qui rebondit peut entraîner des malentendus ou des retards.

* Gaspillage de ressources : Chaque bounce consomme de la bande passante et du temps de traitement pour les serveurs.

### Pour le destinataire
Même si le destinataire n’a rien demandé, il peut être impacté lui aussi. Par exemple, si son adresse est volée par un spammeur, il risque de recevoir des tonnes de bounces pour des emails qu’il n’a jamais envoyés (ce qu’on appelle le "backscatter").

### Pour le système global de messagerie
À l’échelle mondiale, les bounces représentent un trafic important, qui surcharge inutilement les serveurs et les réseaux.

## Un Utilisateur Normal Peut-il "Utiliser" le Bouncing Mail ?
En réalité, le bounce est un mécanisme automatique du système de messagerie. L’utilisateur ne peut pas vraiment "utiliser" le bounce comme il le voudrait. Il le subit plutôt, et doit savoir l’interpréter.

Par exemple, si vous envoyez un email à une mauvaise adresse, vous recevrez un bounce. Mais vous ne pouvez pas décider d’en générer un volontairement (sauf à envoyer exprès un email à une adresse inexistante). Par contre, les administrateurs et les professionnels du marketing doivent surveiller attentivement les bounces pour maintenir la qualité de leurs listes de diffusion.

## Liens Théoriques avec le Service Mail
Le bouncing mail est un parfait exemple de la fiabilité du protocole email (SMTP). Il montre que le système est conçu pour informer l’expéditeur en cas de problème, plutôt que de laisser les messages disparaître dans la nature.

Les bounces utilisent des codes d’erreur standardisés (par exemple, 550 pour une adresse inexistante, 552 pour une boîte pleine, etc.), ce qui permet aux logiciels et aux administrateurs de les interpréter automatiquement et de prendre les mesures adéquates (nettoyage de listes, alertes, etc.).

D’un point de vue théorique, le bounce est aussi une illustration du principe de "feedback" dans les systèmes informatiques : il s’agit d’un retour d’information qui permet à l’expéditeur de savoir si son action a abouti ou non.

## Conseils pour gérer les bounces
* Vérifier les adresses avant d’envoyer : 
Un simple contrôle orthographique peut éviter bien des problèmes.

* Surveiller les retours de bounces : 
Si vous envoyez des newsletters, analysez les bounces pour nettoyer vos listes.

* Ne pas ignorer les messages d’erreur : 
Ils contiennent souvent des informations précieuses sur la cause du problème.

* Protéger son adresse contre l’usurpation : 
Utiliser des protocoles comme SPF, DKIM et DMARC pour éviter que votre adresse ne soit utilisée à votre insu.

## Conclusion
Le bouncing mail est un phénomène aussi vieux que l’email lui-même, mais il reste d’actualité parce qu'il a un impact réel sur la qualité de nos communications numériques. Il faut savoir l’identifier, le comprendre et le gérer pour éviter les mauvaises surprises, que l’on soit simple utilisateur ou responsable d’un service de messagerie. En comprenant mieux le fonctionnement des bounces, on participe à rendre l’écosystème du mail plus fiable et plus efficace.

Mailpro, "Les Bounces Email : Tout ce que Vous devez Savoir", https://www.mailpro.fr/blog/post/les-bounces-email-tout-ce-que-vous-devez-savoir

Mo-jo, "Bounce Email : causes, impacts et solutions pour une adresse", https://www.mo-jo.fr/bounce-email/

Net-Helium, "Soft bounce et hard bounce : qu'est-ce que c'est ? comment les réduire", https://www.net-helium.com/soft-bounce-et-hard-bounce/

Altospam, "Éviter l'envoi de bounces de votre serveur", https://www.altospam.com/faq/faq-eviter-envoi-bounces-serveur.php

RFC 5321, "Simple Mail Transfer Protocol", https://datatracker.ietf.org/doc/html/rfc5321