To uninstall / remove getssl:

1. Back up any certificates, private keys, configuration, or other files you need.
2. Remove the getssl executable from wherever you installed it. The Makefile installs it as /usr/bin/getssl.
3. Remove the working directory containing the configuration and certificates. The default is ~/.getssl, but it can also be /etc/getssl, a directory relative to the getssl executable, or a custom directory selected with -w. If DOMAIN_STORAGE is different, remove that certificate storage directory as well.
4. If you installed with the Makefile, also remove the helper scripts from /usr/share/getssl.
