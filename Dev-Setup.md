Hier ist eine kurze Anleitung wie man ein MATE Development Environment aufsetzt
 
### Git-Repo
```
# Clone Repo
# Entweder mit Nutzer + PW
git clone https://github.com/progagtudo/mate.git
# ODER
# mit SSH-Key
git clone git@github.com:progagtudo/mate.git
# dann:
git checkout develop
```
### Virtualenv
**Ab hier wird ein installiertes Python 3.5 vorausgesetzt, Befehle mit `pip` müssen ggf. durch `pip3` ersetzt werden.**
``` 
# Virtualenv installieren und erzeugen
sudo pip install --upgrade wheel virtualenv
virtualenv ~/mateenv
# virtualenv aktivieren (dies muss bei jeden Neustart der Shell/des Terminals wiederholt werden)
source ~/mateenv/bin/activate
# Abhängigkeiten installieren
pip install -r requirements.txt
pip install -r requirements_dev.txt
# sachen einstellen
 ./setup.py develop
```
