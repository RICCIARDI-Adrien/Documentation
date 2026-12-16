## Sniffer les interfaces USB sous Wireshark

* Insérer le module "usbmon" : `sudo modprobe usbmon`.
* Monter le système de fichiers debugfs : `sudo mount -t debugfs / /sys/kernel/debug`
* Lancer Wireshark avec les droits root.
