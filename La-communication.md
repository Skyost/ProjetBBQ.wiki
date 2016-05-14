# La communication

## Communication entre les parties professeur et élève de ProjetBBQ
Le logiciel prof envoie une requête aux différents posts élèves indexés dans le fichier XML (voir article sur le fichier XML). Cette requête est alors traitée et une réponse est renvoyée.

![Communication réseau dans ProjetBBQ](https://drive.google.com/uc?export=view&id=0B1tKTRt_lZ9GU3Rma2hjWXluek0)

## Plus en détail
La requête envoyée est une chaîne de caractères de syntaxe suivante "(index de la demande) (UUID du client) (paramètres optionnels)". L'index de la demande peut être soit 0 (une miniature est demandée), soit 1 (une capture d'écran taille réelle est demandée), soit 2 (envoi d'un message). L'UUID du client est l'identifiant unique du client généré ou défini dans le fichier de configuration XML (voir article sur le fichier XML) et les paramètres varient en fonction de l'index de la demande.

_L'UUID est nécessaire pour des raisons de sécurité, en effet, si n'importe quel logiciel admin pouvait demander des captures d'écran ou envoyer un message, cela poserait des problèmes de confidentialité !_

<u>Exemples de requêtes :</u>
* "**0 5f8c-eda7-4e16-b8fe-10045d0d82e2**" - Demande d'une miniature. L'UUID du client est ici "5f8c-eda7-4e16-b8fe-10045d0d82e2".
* "**1 5f8c-eda7-4e16-b8fe-10045d0d82e2**" - Demande d'une capture d'écran.
* "**2 5f8c-eda7-4e16-b8fe-10045d0d82e2 Bonjour !**" - Envoie du message "Bonjour !".

![Communication réseau dans ProjetBBQ (détaillé)](https://drive.google.com/uc?export=view&id=0B1tKTRt_lZ9GLWZkOUlXcUdhU00)

## La réponse
Une réponse est envoyée par le logiciel élève de la forme "(réponse) (message) (utilisateur) (date)". La réponse est soit **1** (il y a une erreur), soit **0** (il n'y a pas d'erreur). Le message est une chaîne de caractères variable. Il y a toujours le nom d'utilisateur (espaces éventuels remplacés par des tirets) et la date en millisecondes.

<u>Exemples de réponses :</u>
* "**0 User 1463236547849**" - Pas d'erreur. Pas de message. Si on a demandé une image (miniature ou capture d'écran), elle est envoyée à la suite de ce message. "User" est le nom d'utilisateur et "1463236547849" la date de réponse.
* "**1 Non autorisé User 1463236547849**" - L'UUID envoyé est peut-être non autorisé.

La réponse est ensuite traitée par le client qui gère l'affichage des différentes réponses.