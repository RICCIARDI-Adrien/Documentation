## Commandes texte

### Lister les imprimantes reconnues

```
lpstat -p -d
```

### Afficher la configuration d'une imprimante

```
lpoptions -p DYMO_LabelWriter_450 -l
```

`-p` : nom de l'imprimante

Exemple :

```
$ lpoptions -p DYMO_LabelWriter_450 -l
PageSize/Media Size: w154h64 w72h154 w72h72 *w162h90 w54h144 w118h252 w167h188 w79h252 w167h252 w167h288 w154h198 w82h248 w154h64.1 w79h252.1 w102h252 w154h286 w154h198.1 w54h424 w131h221 w57h248 w54h144.1 w72h72.1 w72h72.2 w162h90.1 30334_2-1_4_in_x_1-1_4_in w73h86 w72h154.1 w118h252.1 w54h203 w54h180 w36h136 w72h108 w65h90 w167h288.1 w168h252 w144h169 w71h144 w144h252 w80h144 w162h504 30383_PC_Postage_3-Part w167h540 30384_PC_Postage_2-Part w167h756 30387_PC_Postage_EPS w167h188.1 w176h292 w167h288.2 w112h126 w79h252.2 w102h252.1 w154h286.1 w154h286.2 w154h198.2 w63h419 w139h221 w36h144 w108h539 w167h539 w154h7680 w154h792 Custom.WIDTHxHEIGHT
Resolution/Output Resolution: 300dpi *300x600dpi
DymoHalftoning/Halftoning: Default *ErrorDiffusion NLL
DymoPrintDensity/Print Density: Light Medium *Normal Dark
DymoPrintQuality/Print Quality: Text *Graphics
```

### Modifier la configuration d'une imprimante

```
lpoptions -d DYMO_LabelWriter_450 -o Resolution=300x600dpi -o DymoPrintQuality=Graphics -o DymoPrintDensity=Normal -o PageSize=w162h90
```

### Imprimer un document

```
lp -d DYMO_LabelWriter_450 <nom fichier>
```
