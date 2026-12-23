## Lister les paquets installés automatiquement

```
apt-mark showauto
```

Utiliser `apt-mark showmanual` pour visualiser les paquets installés manuellement.

## Supprimer une architecture `dpkg`

L'architecture `i386` est prise pour exemple dans les commandes suivantes.

* Supprimer tous les paquets de cette architecture : `sudo apt-get autoremove --purge ".*:i386"`.
* Supprimer l'architecture : `sudo dpkg --remove-architecture i386`.
