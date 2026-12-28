## Sudo sans mot de passe

Ajouter un fichier au dossier `/etc/sudoers.d`, nommé par exemple avec le nom de l'utilisateur (sans extension), avec le contenu suivant :

```
Nom_Utilisateur ALL=(ALL) NOPASSWD: ALL
```
