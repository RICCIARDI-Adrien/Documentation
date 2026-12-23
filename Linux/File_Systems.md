## Impossible de monter une partition NTFS car Windows est en hibernation

Windows 8 et ultérieurs utilisent l'hibernation pour accélérer le démarrage (Fast Startup). Ceci empêche néanmoins Linux de monter les partitions en hibernation par crainte d'altérer des données non sauvegardées.

Il suffit de désactiver l'hibernation pour désactiver le Fast Startup et permettre à Linux de monter les partitions en toute sérénité.

Pour cela, ouvrir sous Windows un invite de commande en mode administrateur et taper : `powercfg /h off`.
Le fichier `hiberfil.sys` situé à la racine de `C:` doit disparaître.
