# Astuces de dépannage Qt

## Linux

### Les dialogues sont extrêmement lents

Les dialogues standards de Qt (et KDE) mettent plusieurs secondes à s'ouvrir et à se fermer.

Solution trouvée sous Debian 13 : le fichier `~/.config/QtProject.conf` pèse 512Mo car un des chemins dans la propriété `shortcuts` est beaucoup trop long (c'était un chemin contenant des caractères accentués, lesquels étaient répétés des millions de fois).  
Supprimer le fichier a résolu le problème.

## Windows

### Debug dans Qt Creator avec les sources de Qt

Testé avec Qt 6.2.0 et MinGW 8.4 sous Windows 10 21H1.

* Depuis l'installateur Qt, installer les sources de Qt ainsi que les symboles de debug.
* Créer le dossier `C:\Users\qt\work`.
* Lancer `CMD.exe` en mode administrateur, se rendre dans `C:\Users\qt\work` et taper la commande `mklink /D qt C:\qt\6.2.0\Src\` pour créer un lien symbolique vers les sources de Qt.

Source : https://www.youtube.com/watch?v=lFxpsdgpAyg
