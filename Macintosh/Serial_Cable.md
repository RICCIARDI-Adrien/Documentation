# Câble série vers USB

Les ports modem et imprimante peuvent être utilisés comme des ports série classiques, moyennant un câble d'adaptation et un logiciel approprié sur le Macintosh.

## Fabrication du câble

### Nomenclature

* 1 convertisseur USB/série TTL avec des niveaux de tensions de +3.3V ou +5V : FTDI `TTL-232R-5V-WE`.
* 1 connecteur mini DIN 8 broches : Adam Tech `MDP-008`.

### Brochage du connecteur mini DIN

Connecteur femelle vu de devant (tel que sur le Macintosh), ou connecteur **mâle vu de derrière** (du côté des soudures).

```
       /------###------\         1 HSKo          Output Handshake
     /        ###        \                        (Zilog 8530 DTR pin)
   /                       \     2 HSKi / Clock  Input Handshake or extern clk
  /     [|]   [|]   [|]     \                     (Depending on 8530 mode)
 /       8     7     6       \   3 TxD-          Transmit data (minus)
|                             |
|                             |  4 Ground        Signal ground
|     ===       ===    ===    |
|      5         4      3     |  5 RxD-          Receive data (minus)
|                             |
|                             |  6 TxD+          Transmit data (plus)
 \----+    ===   ===    +----/
  \###|     2     1     |###/    7 GPIn          General purpose input
   \##|                 |##/
     \|                 |/       8 RxD+          Receive data (plus)
       \------###------/
              ###
```

### Connexions

| Broche mini DIN | Broche câble FTDI |
| --------------- | ----------------- |
| 4 - GND         | 1 - GND (noir)    |
| 6 - TxD+        | 5 - RXD (jaune)   |
| 8 - RxD+        | 4 - TXD (orange)  |

Note : relier `HSKo` à `RTS#` ainsi que `HSKi` à `CTS#` ne semble pas permettre de faire fonctionner le contrôle de flux matériel, mais seul un test succinct a été réalisé.

## Logiciels

* Utiliser `ZTerm` sur le Macintosh, en mode local, pour envoyer ou recevoir des fichiers avec le protocole ZMODEM (voir https://github.com/RICCIARDI-Adrien/Classic_Macintosh_Archives pour obtenir le logiciel).
* Utiliser `picocom` sur le PC Linux, avec les commandes d'envoi (`Ctrl+A` puis `Ctrl+S`) ou de réception (`Ctrl+A` puis `Ctrl+R`, laisser vide l'invite de fichier affichée juste après) de fichiers.

## Source

* http://www.applefool.com/se30/sites/MacSerHard.html