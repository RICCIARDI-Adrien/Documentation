# Routage d'un circuit imprimé

Astuces diverses pour le routage et la conception.

## Détermination de paires différentielles avec KiCad

Utiliser des lignes microstrip couplées : deux lignes sur la couche top ou la couche bottom, pas en interne car il y aurait un couplage avec une couche supérieure, le couplage se faisant ici avec un plan de masse dans la couche interne la plus proche.

Il vaut mieux utiliser un empilement de 4 couches car la distance entre une couche externe et une couche interne est beaucoup plus faible que la distance entre la face top et la face bottom sur un circuit double faces, ce qui permet d’utiliser des pistes beaucoup plus petites.

L’impédance considérée dans les paires différentielles est l’impédance impaire (Zodd). L’impédance différentielle Zdiff est simple à calculer : Zdiff = Zodd * 2. Cela signifie que chacune des deux lignes à router doit faire la moitié de l’impédance différentielle souhaitée, par exemple Zodd = 45ohms pour une paire différentielle USB de 90ohms.

Les fabricants de PCB sérieux donnent des détails sur l’empilement qu’ils utilisent (appelé stackup en anglais). Voici par exemple l’empilement 4 couches de Aisler au 02/04/2022 :

![Empilement 4 couches Aisler](Aisler_4_Layers_Stackup.jpg)

On peut voir ici que la largeur de l’isolation entre une couche de cuivre externe et une couche de cuivre interne est de 68,13 * 2 = 136,26µm (arrondie à 140µm) lorsque le circuit est terminé. Le `Epsilon R` de cette isolation vaut 4,30 jusqu’à 1GHz, valeur qui est dans la plage de l’USB High Speed à 480Mbit/s.

On remarque aussi que la largeur de la couche de cuivre qui accueillera la paire différentielle est de 40µm une fois le circuit terminé. Nous avons maintenant toutes les données nécessaires pour déterminer les dimensions de la paire différentielle, ici avec l'outil *PCB Calculator* de KiCad 6.0.4.

![PCB calculator](KiCad_PCB_Calculator.png)

Une impédance de 91,19ohm est obtenue avec les paramètres suivants :

* Largeur des pistes : 0,26mm
* Distance entre les pistes : 0,2mm
* On utilise une distance entre les vias de 0,2mm, de même que pour les pistes, mais l’outil ne permet pas de les calculer.

Attention : ne pas mettre de plan de masse proche à côté des paires différentielles sur les couches externes car cela entraînerait un couplage et fausserait complètement l’impédance des paires différentielles. Une observation de circuit existant (Raspberry Pi 3B) montre qu’il y a une isolation d’environ 2mm entre chaque bord de la paire différentielle et un éventuel plan de masse.

Informations supplémentaires :

* https://resources.altium.com/p/routing-requirements-usb-20-2-layer-pcb
* https://www.digikey.fr/en/maker/projects/how-to-route-differential-pairs-in-kicad-for-usb/45b99011f5d34879ae1831dce1f13e93
* Voir https://www.proto-electronics.com/fr/blog/bien-choisir-le-mat%C3%A9riau-di%C3%A9lectrique-de-votre-circuit-imprim%C3%A9 pour des explications sur Dk, Tg etc.

## Règles génériques de routage des paires différentielles

Règle des 3W : Use the 3W rule (3 times the width of trace for separation) where applicable on all signals, but absolutely use on clock signals.

![3W rule](3W_Rule.jpg)

Source : https://www.ti.com/lit/ug/sllu149e/sllu149e.pdf?ts=1681656553396

## Routage USB 2.0 et USB 3.0

Voir le document https://www.ti.com/lit/ug/sllu149e/sllu149e.pdf?ts=1681656553396.
