## Désactiver `tracker-miner-fs`

Pour désactiver `tracker-miner-fs` sur Ubuntu 22.04 (avec Gnome), taper les commandes suivantes (en tant qu'utilisateur) :

```
systemctl --user mask tracker-miner-fs-3.service
systemctl --user mask tracker-miner-fs-control-3.service
tracker3 reset -s -r
```

Source : https://askubuntu.com/questions/1344050/how-to-disable-tracker-on-ubuntu-20-04
