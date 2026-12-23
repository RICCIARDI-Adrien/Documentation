# Gestion et tests du son

## Modifier le volume d'un fichier audio

```
sox -v <volume> <fichier entrée> <fichier sortie>
```

Le volume doit être un nombre réel, par exemple `3.0`.

## Test spatialisation hauts-parleurs

Utiliser la commande `speaker-test`. Exemple pour 2 hauts-parleurs :

```
speaker-test -t sine -c 2
```
