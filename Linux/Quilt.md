## Créer un nouveau fichier

* Créer le nouveau patch si ce n'est pas déjà fait avec la commande `quilt new <nom du patch>`.
* Ajouter le fichier avant de le créer avec `quild add <nom du fichier>`.
* Créer le fichier et terminer par `quilt refresh`.

Note : si le fichier à créer se trouve dans des dossiers qui n'existent pas, le programme `patch` ne va pas arriver à créer le fichier et va écrire `patching file dev/null`. Il faut dans ce cas éditer le patch à la main et remplacer la ligne `--- a/dev/null` par le même contenu que la ligne `+++ b/<fichier à créer>`.

## Générer un patch dont les noms de fichiers commencent par a/ et b/

* Rafraîchir le patch avec la commande `quilt refresh -p ab`

## Utiliser une série de patches existante

* Utiliser la commande `quilt import <nom du patch 1> <nom du patch 2>...` pour importer les patches existants avant de modifier quoi que ce soit.
