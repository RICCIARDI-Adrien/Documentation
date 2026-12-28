# Forcer l'éjection d'un périphérique bloc

En étant `root` (car seul `root` a le droit d'écriture sur le fichier), taper `echo 1 > /sys/block/<nom périphérique>/device/delete`.

Source : https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/online_storage_reconfiguration_guide/removing_devices
