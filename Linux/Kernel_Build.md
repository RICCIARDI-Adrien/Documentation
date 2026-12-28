# Noyaux 5.x, 6.x

* Récupérer la configuration du noyau dans `/boot`.
* Utiliser `make oldconfig` pour porter cette configuration vers le noyau à compiler.
* Sur un système à base de BIOS, éditer la configuration avec `make menuconfig` pour désactiver la signature du noyau :
  * Effacer le contenu de la variable `CONFIG_SYSTEM_TRUSTED_KEYS`,
  * Effacer le contenu de la variable `CONFIG_SYSTEM_REVOCATION_KEYS`.
* Utiliser `make bindeb-pkg` pour compiler des paquets Debian.

Informations sur autosignature du noyau : https://www.malekal.com/erreur-debian-canonical-certs-pem-compilation-noyau/
