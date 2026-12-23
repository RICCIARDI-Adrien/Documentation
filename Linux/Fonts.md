## Afficher les caractères inconnus dans Word Online sous Firefox

### Version Debian 13

Installer le paquet `ttf-mscorefonts-installer`.

### Version 2019

1. Télécharger les fontes manquantes aux adresses suivantes :
  * https://source.winehq.org/git/wine.git/blob/HEAD:/fonts/symbol.ttf
  * https://source.winehq.org/git/wine.git/blob/HEAD:/fonts/wingding.ttf (adresse alternative : github.com/IamDH4/ttf-wps-fonts/blob/master/wingding.ttf)
  * https://bmaupin.github.io/askubuntu-983191-research/symbol_msfontservice.ttf
  * https://bmaupin.github.io/askubuntu-983191-research/wingdings_msfontservice.ttf
2. Mettre tous ces fichiers dans le dossier `~/.local/share/fonts`.
3. Mettre à jour le cache de fontes avec la commande `sudo fc-cache -rv`.

Il faut peut-être redémarrer Firefox.

Source : https://askubuntu.com/questions/983191/how-can-i-fix-missing-bullet-point-characters-in-word-online.
