## Capturer les paquets Ethernet erronés

Utiliser les commandes suivantes pour désactiver la vérification du FCS des trames Ethernet par la carte réseau, puis pour remonter tous les paquets réseaux reçus (même ceux qui sont faux) à l'user space :
```
sudo ethtool -K eth0 rx off
sudo ethtool -K eth0 rx-all on
```

Utiliser la commande `sudo ethtool -k eth0` pour lister toutes les fonctionnalités offertes par la carte réseau.

Sous Xubuntu 16.10, la fonctionnalité "rx-checksumming" se nomme "rx" (voir le man).
