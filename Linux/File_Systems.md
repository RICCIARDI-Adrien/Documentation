## Impossible de monter une partition NTFS car Windows est en hibernation

Windows 8 et ultérieurs utilisent l'hibernation pour accélérer le démarrage (Fast Startup). Ceci empêche néanmoins Linux de monter les partitions en hibernation par crainte d'altérer des données non sauvegardées.

Il suffit de désactiver l'hibernation pour désactiver le Fast Startup et permettre à Linux de monter les partitions en toute sérénité.

Pour cela, ouvrir sous Windows un invite de commande en mode administrateur et taper : `powercfg /h off`.
Le fichier `hiberfil.sys` situé à la racine de `C:` doit disparaître.

## Monter une partition FreeBSD

```
sudo mount -t ufs -o ufstype=ufs2,ro /dev/sda3 /mnt
```

Contenu de `fstab` :

```
/dev/sda3       /media/freebsd  ufs                     ro,user,noauto,ufstype=ufs2     0       0
```

Le support de l'écriture des systèmes de fichiers UFS2 est encore expérimental sous Linux 4.5.1, il ainsi fortement déconseillé de l'activer.
