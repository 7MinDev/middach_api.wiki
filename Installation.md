# Installation

## Lokale Testumgebung

(Ich empfehle mit Vagrant und der Homestead Box zu arbeiten. Da erspart man sich den kompletten LAMP-Stack zu installieren & konfigurieren und macht nichts an den plenty Sachen kaputt)

### VirtualBox
[VirtualBox](https://www.virtualbox.org/wiki/Downloads) installieren. 

### Vagrant
[Vagrant](http://www.vagrantup.com/downloads.html) installieren.

### Homestead

Die Homestead Box für Vagrant installieren

`vagrant box add laravel/homestead`

### Homestead Repository clonen

Laut Laravel Dokumentation soll man das Repository in ein Hauptverzeichnis legen, unter dem dann in Unterordnern die einzelnen Projekte liegen. Ist aber nicht unbedingt notwendig. Ich hab meine Projekte z.B. alle in `/htdocs` liegen und das Homestead Repository liegt in `/htdocs/Homestead`, funktioniert auch alles problemlos.

`git clone https://github.com/laravel/homestead.git Homestead`

### Homestead Konfiguration

Mit einem Editor die Datei `Homestead.yaml` in eurem Homestead-Ordner öffnen.

- **ggf. SSH-Key eintragen**  
```
authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa
```

- **Sync Ordner definieren**  
Vagrant synchronisiert die unter `folder` eingetragenen Ordner zwischen VM und eurer lokalen Maschine. d.h. Änderungen auf dem lokalen System sind auch in der VM aktiv und andersrum genauso.

```
folders:
    - map: /htdocs
      to: /home/vagrant/sites
```

- **nginx Sites definieren**  
Mit der Option `hhvm: true` kann man sogar die HipHop VM (statt PHP) für diese Seite aktivieren.

```
sites:
    - map: test.app
      to: /home/vagrant/sites/test/public
      hhvm: true
    - map: middach.dev
      to: /home/vagrant/sites/middach_api/public
```

_Als public root muss bei Laravel-Projekten immer das public Verzeichnis ausgewählt werden!_

- **ggf. /etc/hosts erweitern**  
Als letztes muss man evtl. noch die Host-Einträge um die neue Domain erweitern. Manchmal macht das vagrant automatisch bei mir, manchmal nicht.

`vi /etc/hosts`

und einen neuen Eintrag dazuschreiben:

`127.0.0.1 middach.dev`

- **Vagrant starten**  
Im Homestead-Verzeichnis

`vagrant up`

ausführen. Der erste Start dauert etwas, die nächsten Male sollte das ruck-zuck gehen.
Nun sollte man das Projekt unter der URL `http://middach.dev:8000` im Browser aufrufen können.

## 1. Composer

_(Falls noch nicht geschehen, [composer](https://getcomposer.org/download/) installieren)_

_Alles weitere passiert jetzt in dem Projekt-Verzeichnis, nicht mehr im Homestead-Verzechnis._

`composer install`  
`composer update`

Damit werden alle Packages, die benötigt werden, installieren.

_Fortsetzung folgt..._