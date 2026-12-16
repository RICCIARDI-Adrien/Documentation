## Activer les logs au lancement d'un jeu

Dans les options de lancement, rajouter la ligne suivante : ` PROTON_LOG=1 PROTON_DUMP_DEBUG_COMMANDS=1 %command%`.

Lancer le jeu, le fichier de logs apparaîtra dans le dossier _home_ de l'utilisateur courant, avec le nom `steam-XXXXXX.log`.
