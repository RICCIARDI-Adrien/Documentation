# Désinstaller des applications via ADB

Testé sur Android 5 Lollipop.

* Se connecter en SSH sur le périphérique Android : `adb shell`.
* Lister tous les packages installés : `pm list packages -f`.
  * Rajouter l'option `-i` permet d'afficher le programme responsable de l'installation du paquet : `null` indique une installation en usine, `com.android.vending` indique une installation depuis le Google Play Store.
* Supprimer le package souhaité via ADB (donc pas sur le shell du périphérique) : `adb uninstall --user 0 <nom du package situé après '='>`.
  Par exemple, le nom du package listé dans la ligne `package:/data/app/com.google.android.apps.books-1/base.apk=com.google.android.apps.books` est `com.google.android.apps.books`.
  Les packages situés dans `/data` peuvent être désinstallés sans être `root`. Il risque de ne pas en être de même pour les packages situés dans `/system`. Il semble que rajouter l'option `--user 0` permette de supprimer tous les packages souhaités.
