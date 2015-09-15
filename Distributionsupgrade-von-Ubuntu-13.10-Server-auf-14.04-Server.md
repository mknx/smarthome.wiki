Im Allgemeinen wird der nicht ganz so versierte Linux-Nutzer lieber eine Neuinstallation nach Anleitung vornehmen und dann entsprechend die Verzeichnis Inhalte von Smarthome.py und smartVISU migrieren.

Sollte das nicht möglich ein, so sind beim Upgrade einige Kleinigkeiten zu berücksichtigen:

Das übliche Vorgehen beim Upgrade findet sich z.B. [hier](http://www.cyberciti.biz/faq/howto-upgrade-to-ubuntu-14-04-from-ubuntu-13-10-or-12-04/)

    $ sudo apt-get update
    $ sudo apt-get install update-manager-core
    $ sudo do-release-upgrade

Es dauert ein wenig bis das Upgrade durchgelaufen ist.

Danach muß nachinstalliert werden, sonst gibt es Probleme mit den Astro-Funktionen (z.B. _orb_ etc. nicht gefunden)

    $ sudo -i
    $ apt-get install libawl-php php5-curl
    $ easy_install3 pip
    $ pip install ephem

Dann im Apache noch den Document Root anpassen. Wie in der Installationsanleitung bereits angegeben, benutzt Ubuntu 14.x den Pfad /var/www/html für die Webseiten. Insofern sollte man alles von /var/www/smartVISU nach /var/www/html/smartVISU verschieben.
Sollten die Zugriffsrechte nicht mehr stimmen, so kann man sich die wieder anpassen. (Siehe [Installationsanleitung](https://github.com/mknx/smarthome/wiki/Komplettanleitung-Installation-sh.py-,-smartVISU,-eibd-und-1-Wire))

Dann den Apache2 neu starten und es sollte wieder laufen.