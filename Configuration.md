# Configuration
Veuillez ne pas modifier les fichiers de configuration pendant que les logiciels correspondants sont démarrés ou en cours d'utilisation.     
Ainsi, pour quitter le logiciel élève afin de le configurer, il peut être nécessaire de faire appel à l'utilitaire "**KillEleve.exe**" (car il ne possède pas d'interface graphique à l'inverse du logiciel professeur).

## Partie professeur
Le fichier de configuration s'appelle "settings.xml" et se situe dans le même répertoire que l’exécutable. Il respecte la norme XML (http://www.commentcamarche.net/contents/1334-structure-d-un-document-xml). Plusieurs options sont disponibles :
* "**room-directory**" : Le dossier où seront stockées les différentes salles (voir documentation sur les XML des salles ci-dessous).
* "**uuid**" : L'identifiant unique de ce logiciel professeur. À rentrer dans la balise "**uuids**" du logiciel élève auquel vous souhaitez vous connecter.
* "**add-sample**" : Si passée à true, le logiciel va créer automatiquement une salle d'exemple dans le dossier défini par "room-directory".
* "**refresh-interval**" : Intervalle de rafraîchissement des miniatures. Plus il est petit, plus les miniatures se rafraîchiront vite, mais plus de requêtes seront envoyées.
* "**time-out**" : La limite de temps à partir de laquelle on abandonne la requête si aucune réponse n'est renvoyée.
* "**thumbnail**" : Configuration des miniatures envoyées ("**height**" : hauteur de la miniature en pixels et "**width**" : largeur de la miniature en pixels; plus ces valeurs sont grandes plus l'envoi prendra du temps).
* "**default-messages**" : La liste des messages pré-définis à envoyer au logiciel élève (on rappelle que les messages supportent les [tags HTML 3](https://www.w3.org/TR/REC-html32.html)).
* "**custom-language**" : La langue du logiciel. Pour l'instant, seul "fr" est disponible.

[Exemple de fichier de configuration](https://gist.github.com/Skyost/05f07f8c455a38318580077d552c0b2f#file-settings-prof-xml).

## Configuration d'une salle
Les fichiers de salle sont à ajouter dans le dossier "**room-directory**" et doivent eux aussi respecter la norme XML. Ils doivent avoir l'extension _.xml_. Plusieurs options sont là aussi disponibles :
* "**name**" : Le nom de la salle.
* "**computers**" : Les ordinateurs ("**name**" correspond au nom de l'ordinateur, "**ip**" à son IP et "**port**" au port de connexion).

Pour avoir un exemple, passez la valeur de "**add-sample**" dans le fichier de configuration de la partie admin sur _true_.

[Exemple de fichier de salle](https://gist.github.com/Skyost/05f07f8c455a38318580077d552c0b2f#file-room-xml).

## Partie élève
Le fichier de configuration s'appelle "settings.xml" et se situe dans le même répertoire que l’exécutable.
* "**ip**" : L'IP auquel le logiciel prof pourra se connecter.
* "**backlog**" : Le nombre de clients pouvant se connecter en simultané (documentation sur [backlog](http://www.coderanch.com/t/206601/sockets/java/serversocket-backlog) en java).
* "**port**" : Le port de connexion écouté par le logiciel élève.
* "**time-out**" : Voir la description de la partie élève.
* "**show-tray-icon**" : Si vous souhaitez qu'une icône soit affichée dans la barre d'outils.
* "**uuids**" : Mettez ici tous les UUIDs des logiciels professeurs dont vous souhaitez autoriser la connexion.
* "**image-type**" : Le type de l'image qui sera renvoyé au logiciel professeur et qui sera affiché (à adapter en fonction qualité/taille que vous souhaitez) à choisir à partir de cette liste : JPG, BMP, WBMP et PNG.
* "**thumbnail**" : Permet de configurer les miniatures affichées (voir paramètres dans la partie élève).
* "**custom-language**" : La langue du logiciel. Pour l'instant, seul "fr" est disponible.

[Exemple de fichier de configuration](https://gist.github.com/Skyost/05f07f8c455a38318580077d552c0b2f#file-settings-eleve-xml).