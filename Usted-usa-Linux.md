# Instalación en Linux

## Ejecutar los siguientes comandos

    sudo wget -O /etc/udev/rules.d/80-l10n-ar-fiscalprinters.rules https://gist.githubusercontent.com/csrocha/01432654cb52a6313c00/raw/80-l10n-ar-fiscalprinters.rules

Asignarle al usuario que va a usar la impresora el grupo 'lp'

## Si sigue sin funcionar.

### Remover el 'usblp'.

#### En Ubuntu

* Apague la impresora.

* Agregar la siguiente linea al archivo /etc/modprobe.d/blacklist.conf

"""
      blacklist usblp
"""

* Y descargar el usblp del kernel.

"""
      $ sudo rmmod usblp
"""

* Vuelva a prender la impresora.

* Fijesé en a aplicación Chrome si puede observar la impresora.
