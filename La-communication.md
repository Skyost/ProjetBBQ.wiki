# La communication

## Communication entre les parties professeur et élève de ProjetBBQ
Le logiciel prof envoie une requête aux différents posts élèves indexés dans le fichier XML (voir article sur le fichier XML). Cette requête est alors traitée et une réponse est renvoyée.

![Communication réseau dans ProjetBBQ](https://drive.google.com/uc?export=view&id=0B1tKTRt_lZ9GU3Rma2hjWXluek0)

## Plus en détail
La requête envoyée est une chaîne de caractères de syntaxe suivante "(index de la demande) (UUID du client) (version du protocol) (paramètres optionnels)". L'index de la demande peut être : 
* **0** : une miniature est demandée. 
* **1** : une capture d'écran taille réelle est demandée.
* **2** : envoi d'un message.
* **3** : verrouillage de l'écran.
* **4** : déverrouillage de l'écran.
* **5** : extinction de l'ordinateur.
* **6** : redémarrage de l'ordinateur.
* **7** : déconnexion de l'ordinateur.

L'UUID du client est l'identifiant unique du client généré ou défini dans le fichier de configuration XML (voir [ici](https://github.com/Skyost/ProjetBBQ/wiki/Configuration#partie-professeur)) et les paramètres varient en fonction de l'index de la demande. La version du protocole est un chiffre correspondant à la version du protocole utilisée pour communiquer entre l'élève et le professeur (il faut que celles-ci soient identiques).

_L'UUID est nécessaire pour des raisons de sécurité, en effet, si n'importe quel logiciel admin pouvait demander des captures d'écran ou envoyer un message, cela poserait des problèmes de confidentialité !_

<u>Exemples de requêtes :</u>
* "**0 5f8c-eda7-4e16-b8fe-10045d0d82e2**" - Demande d'une miniature. L'UUID du client est ici "5f8c-eda7-4e16-b8fe-10045d0d82e2".
* "**1 5f8c-eda7-4e16-b8fe-10045d0d82e2**" - Demande d'une capture d'écran.
* "**2 5f8c-eda7-4e16-b8fe-10045d0d82e2 Bonjour ! 5**" - Envoie du message "Bonjour !", affiché pour 5 secondes.

![Communication réseau dans ProjetBBQ (détaillé)](https://drive.google.com/uc?export=view&id=0B1tKTRt_lZ9GLWZkOUlXcUdhU00)

## La réponse
Une réponse est envoyée par le logiciel élève de la forme "(réponse) (utilisateur) (version du protocol) (date) (message)". La réponse est soit **1** (il y a une erreur), soit **0** (il n'y a pas d'erreur). Le message est une chaîne de caractères variable. Il y a toujours le nom d'utilisateur (espaces éventuels remplacés par des tirets), la date en millisecondes et la version du protocole.

<u>Exemples de réponses :</u>
* "**0 User 1 1463236547849**" - Pas d'erreur. Pas de message. Si on a demandé une image (miniature ou capture d'écran), elle est envoyée à la suite de ce message. "User" est le nom d'utilisateur, "1" la version du protocole et "1463236547849" la date de réponse.
* "**1 User 1 1463236547849 Non autorisé**" - L'UUID envoyé est peut-être non autorisé.

La réponse est ensuite traitée par le client qui gère son affichage.