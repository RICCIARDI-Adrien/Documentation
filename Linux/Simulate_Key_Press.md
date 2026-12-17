## Simuler l'appui de touches en ligne de commande

L'outil `xdotool` permet de simuler l'appui de touches du clavier.

* Rendre le serveur X accessible (si par exemple `xdotool` est lancé depuis une console virtuelle). Le serveur X est le plus souvent lancé sur le display 0, taper `export DISPLAY=":0.0"`.
* Lister les identifiants de toutes les fenêtres : `xwininfo -tree -root`.
* Envoyer les touches souhaitées : `xdotool key --window 0x..... "alt+F4"`.

Voici quelques codes de touches :

* Flèches : `Up`, `Down`, `Left`, `Right`.
* Entrée : `Return`.
* Touches fonction : `F1` à `F12`.

### Souris

* Envoyer un clic gauche de souris (mouse down puis mouse up) : `xdotool click 1`.
