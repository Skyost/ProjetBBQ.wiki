# Foire aux questions
Voici une liste des questions récemment posées. Vous pouvez en ajouter avec leur méthode de résolution [ici](https://github.com/Skyost/ProjetBBQ/wiki/FAQ/_edit).

**J'ai une erreur au lancement de ProjetBBQ Professeur ("Pas de salle valide ajoutée. Veuillez consulter l'aide en ligne.") ! Que dois-je faire ?**    
Le message parle de lui-même : vous devez ajouter une salle qui soit valide. Si vous le souhaitez, vous pouvez passer [l'option "**add-sample**"](https://github.com/Skyost/ProjetBBQ/wiki/Configuration#partie-professeur) sur _true_ pour avoir un exemple.

**ProjetBBQ Élève se ferme au lancement en indiquant qu'il faut configurer les paramètres XML. Que dois-je faire ?**   
Il faut configurer votre XML avec une IP valide et un port valide. Si ceux-ci ne sont pas valides une erreur s'affichera. Pour plus d'informations sur le fichier de configuration, cliquez [ici](https://github.com/Skyost/ProjetBBQ/wiki/Configuration#partie-%C3%A9l%C3%A8ve).

**L'édition de la configuration de ProjetBBQ Élève n'est pas prise en compte. Que dois-je faire ?**     
ProjetBBQ Élève est peut-être démarré. Dans ce cas, exécutez le fichier "KillProjetBBQEleve.exe" (contenu dans le dossier du programme téléchargé) pour tuer la tâche et recommencez à éditer la configuration.

**Aucun fichier de configuration n'est créé et le logiciel affiche une erreur. Que dois-je faire ?**
Veuillez vérifier que le logiciel a bien les droits d'écriture dans le répertoire où il est placé. Sinon : clic doit → exécuter en tant qu'administrateur.

**L'ordinateur distant reste non joignable ([cette image](https://raw.githubusercontent.com/Skyost/ProjetBBQ/prof/src/fr/isn/bbq/prof/res/thumbnails/thumbnail_error.png) est affichée en miniature). Que dois-je faire ?**     
Assurez vous que l'UUID de votre logiciel professeur est bien autorisé par le logiciel élève. Si vous avez déjà effectué cette vérification, assurez vous que l'IP est le port de connexion sont bien valides.

**Je suis développeur, comment puis-je importer le code source d'un des logiciels (professeur, élève ou l'utilitaire KillEleve) dans eclipse ?**
_On considérera ici qu'eclipse est en anglais._

1. Ouvrez eclipse, puis barre de menu _File_ et item _Import..._.
2. Ensuite, liste déroulante _Git_ puis cliquez sur l'item _Projects from Git.
3. Sélectionnez _Clone URI_.
4. Rentrez l'URI (_https://github.com/Skyost/ProjetBBQ.git_).
5. Dans _Branches_, sélectionnez le logiciel de votre choix (_eleve_ → logiciel élève, _prof_ → logiciel professeur, _killeleve_ → utilitaire KillEleve). **Attention à n'en sélectionner qu'un !**
6. Dans _Directory_, créez de préférence un dossier dans votre workspace.
7. Cochez _Import using the New Projet wizard_.
8. Après, liste déroulante _Java_ puis cliquez sur l'item _Java Project_.
9. Donnez un nom au projet, décochez _Use default location_ et sélectionnez le répertoire donné à l'étape 6.
10. Fini !