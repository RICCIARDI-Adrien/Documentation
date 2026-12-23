## Faire fonctionner le scanner UMAX AstraSlim SE

The scanner is supported in sane by the `artec_eplus48u` backend. The following is tested in Debian GNU/Linux 5.0 (fonctionne aussi sous Debian 6 et ultérieurs).

1. Find the `Artec48.usb` firmware file from your CD or from the internet (sur le CD, prendre la  version du dossier Windows XP). Size 8192 bytes, md5sum 55113258bc41f30ef5f5be748e1b01ee. Put it in the location referred to by the backend configuration file, `/etc/sane.d/artec_eplus48u.conf` (most likely, `/usr/share/sane/artec_eplus48u`). Set `Artec48.usb`’s permissions to `644`.
2. In the backend configuration file, append the line option `ePlusPro 0` in the UMAX AstraSlim SE section (ce n'est plus nécessaire depuis que j'ai [upstreamé le correctif](https://gitlab.com/sane-project/backends/-/merge_requests/545).
3. Add normal user(s) to the scanner group : `adduser <username> scanner`.
4. Reboot. This step is essential for step 3 to work.
