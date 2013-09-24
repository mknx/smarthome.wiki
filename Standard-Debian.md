# Installation auf einem Standard Debian
## Vorbereitung/Download
Zum Betrieb von SmartHome.py werden je nach Anwendung zusätzliche Komponenten benötigt:
* eibd
* owfs
* ...
* ...
(Beschreibung verlinken? Gibt es schon sinnvolle Beschreibungen für Debian dafür)?

### Code (stabile Version)
SmartHome.py benötigt einige zusätzliche Debian Pakete, welche ggf. noch installiert werden müssen. Dazu sollte als root auf dem System folgender Befehl ausgeführt werden.
<pre>
apt-get install openntpd python-configobj python-dateutil python-pip python-dev git rrdtool  
</pre>
Nun wird ein neuer User auf dem System hinzugefügt.
<pre>
adduser smarthome  
</pre>
Anschliessend wird ein Verzeichnis erstellt, in dem SmartHome.py installiert wird. Diese Verzeichnis kann individuell gewählt werden. Beispiel:
<pre>
mkdir -p /usr/local/smarthome/  
</pre>
Nun bekommt der oben angelegte User "smarthome" die Rechte an dem soeben erstellten Verzeichnis.
<pre>
chown smarthome /usr/local/smarthome/  
</pre>
Nun wird die eigentliche Software installiert. Dazu in das übergeordnete Verzeichnis wechseln.
<pre>
cd /usr/local
</pre>
Im git Repository stehen mehrere Versionen zur Verfügung. Die aktuelle, stabile Version wird wie folgt festgelegt.
<pre>
git clone git://github.com/mknx/smarthome.git  
</pre>
Alternativ kann die Entwicklungsversion ausgewählt werden.
<pre>
git clone -b develop git://github.com/mknx/smarthome.git
</pre>
Anschliessend wird der Code er festgelegten Version in das lokale Verzeichnis kopiert.
<pre>
cd /usr/local/smarthome  
git pull 
</pre>

Damit ist der erste Schritt getan. SmartHome.py kann nun gestartet werden. Um nach jedem Systemstart automatisch SmartHome.py zu starten, wird ein s.g. init-Script benötigt. Dieses wird wie folgt installiert.

###Autostart
<pre>
sudo -i
cd /etc/init.d
wget https://github.com/mknx/smarthome/raw/master/examples/etc/smarthome.py
chmod +x smarthome.py
update-rc.d smarthome.py defaults
</pre>

Auch manuell kann SmartHome.py gestartet werden.
<pre>
service smarthome.py start/stop/restart
</pre>
