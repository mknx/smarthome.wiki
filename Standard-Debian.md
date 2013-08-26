# Installation auf einem Standard Debian
## Vorbereitung/Download

Folgende Schritte werden im nachfolgenden Code getan,für copy und paste bleibt der Codeblock zusammen und die Erläuterung erfolgt Zeile für Zeile:
### Code (stabile Version)
<pre>
apt-get install openntpd python-configobj python-dateutil python-pip python-dev git rrdtool  
adduser smarthome  
mkdir -p /usr/local/smarthome/  
chown smarthome /usr/local/smarthome/  
cd /usr/local  
git clone git://github.com/mknx/smarthome.git  
cd /usr/local/smarthome  
git pull 
</pre>
  
### Code (Entwicklerversion)
<pre>
git clone -b develop git://github.com/mknx/smarthome.git
</pre>

###Erklärung
- zuerst besorgen wir uns die notwendigen Pakete von denen smarthome.py und desse Funktionen abhängen
- Benutzer "smarthome" hinzufügen
- Benutzerverzeichnis erstellen
- Rechte des Verzeichnisses anpassen
- Navigation nach /usr/local
- Jetzt wird dem Verzeichnis mitgeteilt dass wir uns smarthome.py aus dem git laden wollen
- Navigation ins smarthome-Verzeichnis
- "git pull" zieht die aktuelle Version aus dem git auf die lokale Festplatte

Damit ist der erste Schritt getan. smarthome.py lässt sich theoretisch schon starten und befindet sich auf unserer Festplatte.

###Autostart
<pre>
sudo -i
cd /etc/init.d
wget https://github.com/mknx/smarthome/blob/master/examples/etc/smarthome.py
chmod +x smarthome.py
update-rc.d smarthome.py
</pre>

###Erklärung
- Rootrechte
- Navigation nach /etc/init.d
- Autostartscript herunterladen
- Ausführungsrechte setzen
- Script als Dienst dem System bekannt machen

Smarthome.py kann jetzt mit den Befehlen
<pre>
service smarthome.py start/stop/restart
</pre>
kontrolliert werden, ausserdem wird es beim Systemstart automatisch gestartet.