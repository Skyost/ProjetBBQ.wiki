# Description des différentes classes

**Voici la liste des classes du logiciel professeur et leur description :**     
_Des répertoires "libs" peuvent être présents et contiennent des librairies nécessaires au fonctionnement des logiciels respectifs !_

| Package         | Classe        | Description                                                                         |
|-----------------|---------------|-------------------------------------------------------------------------------------|
| fr.isn.bbq.prof | AppSettings   | Contient les paramètres "settings.xml" de l'application.                            |
| fr.isn.bbq.prof | Computer      | Contient les paramètres d'un ordinateur en XML.                                     |
| fr.isn.bbq.prof | ProjetBBQProf | Classe principale de ProjetBBQ Professeur.                                          |
| fr.isn.bbq.prof | Room          | Contient les paramètres d'une salle en XML.                                         |
| fr.isn.bbq.prof.dialogs | MessageDialog | Dialogue permettant d'afficher un message spécifique.                       |
| fr.isn.bbq.prof.frames | AboutFrame | Fenêtre affichant des crédits sur l'application.                                |
| fr.isn.bbq.prof.frames | ComputerFrame | Fenêtre permettant d'afficher la capture d'écran d'un ordinateur et d'y effectuer des actions.                                                                                                  |
| fr.isn.bbq.prof.frames | MainFrame | Fenêtre principale du programme.                                                 |
| fr.isn.bqq.prof.tabs | RoomPane | Panels spécifiques à chaque salle de classe ajoutés dans la fenêtre principale du programme.                                                                                                              |
| fr.isn.bbq.prof.res | | Les fichiers de ressources (icônes, images, langues, ...) nécessaires au fonctionnement du programme.            |
| fr.isn.bbq.prof.res.lang | | Dossier contenant les fichiers de langue (_xx_.lang) ou _xx_ est le "code" de la langue (_fr_, _en_, ...). Il est possible d'ajouter des langues à l'application en créant un fichier dont le nom respecte le format _code.lang_ et dont le contenu respecte le format d'un [fichier de propriétés](https://www.mkyong.com/java/java-properties-file-examples/) (exemple [ici](https://github.com/Skyost/ProjetBBQ/blob/prof/src/fr/isn/bbq/prof/res/lang/fr.lang)).                                  |
| fr.isn.bbq.prof.tasks | Client | Classe permettant d'envoyer des requêtes au différents logiciels élèves.             |
| fr.isn.bbq.prof.utils | GithubUpdater | Classe permettant de vérifier si des mises à jour sont disponibles.           |
| fr.isn.bbq.prof.utils | Request | Classe permettant de créer des requêtes qui seront envoyées vers les logiciels élèves.
| fr.isn.bbq.prof.utils | StatusBar | Classe permettant de créer une barre de statuts.                                  |
| fr.isn.bbq.prof.utils | Utils | Contient les codes utilisés (uniquement des méthodes) pour divers actions.            |
| fr.isn.bbq.prof.utils | WrapLayout | Layout spécifique à RoomPane.                                                    |
| fr.isn.bbq.prof.utils | XMLSettings | Interface contenant des méthodes liées aux fichiers XML.                        |

**Et voici la liste des classes du logiciel élève et leur description :**

| Package                 | Classe         | Description                                                                |
|-------------------------|----------------|----------------------------------------------------------------------------|
| fr.isn.bbq.eleve        | AppSettings    | Contient les paramètres "settings.xml" de l'application.                   |
| fr.isn.bbq.eleve        | ProjetBBQEleve | Classe principale de ProjetBBQ Élève.                                      |
| fr.isn.bbq.eleve.frames | LockFrame      | Fenêtre de verrouillage de l'écran.                                        |
| fr.isn.bbq.eleve.frames | MessageFrame   | Fenêtre de message.                                                        |
| fr.isn.bbq.eleve.res    |                | Les fichiers de ressources (icônes, images, ...) nécessaires au fonctionnement du programme.                                                                                            |
| fr.isn.bbq.eleve.res.lang | | Dossier contenant les fichiers de langue (_xx_.lang) ou _xx_ est le "code" de la langue (_fr_, _en_, ...). Il est possible d'ajouter des langues à l'application en créant un fichier dont le nom respecte le format _code.lang_ et dont le contenu respecte le format d'un [fichier de propriétés](https://www.mkyong.com/java/java-properties-file-examples/) (exemple [ici](https://github.com/Skyost/ProjetBBQ/blob/eleve/src/fr/isn/bbq/eleve/res/lang/fr.lang)).                                 |
| fr.isn.bbq.eleve.tasks  | HandleClient   | Thread séparé permettant de gérer un logiciel professeur (traiter sa requête, lui envoyer une réponse, ...)                                                                                           |
| fr.isn.bbq.eleve.utils  | OS             | Classe permettant d'effectuer des actions indépendemment du système.       |
| fr.isn.bbq.eleve.utils  | ServerUtils    | Classe permettant d'effectuer divers actions pour le serveur et le client. |
| fr.isn.bbq.eleve.utils  | Utils          | Contient les codes utilisés (uniquement des méthodes) pour divers actions. |
| fr.isn.bbq.eleve.utils  | XMLSettings    | Interface contenant des méthodes liées aux fichiers XML.                   |

**Autres classes :**

| Package              | Classe         | Description                                                                |
|----------------------|----------------|----------------------------------------------------------------------------|
| fr.isn.bqq.killeleve | KillEleve      | Classe permettant de tuer le processus du logiciel élève afin d'en éditer la configuration.                          |