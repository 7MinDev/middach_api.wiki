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

## 1. Datenbank

### Verbindung

Mit Sequel (o.ä. Tools) und folgenden Verbindungsdaten kann man sich mit der Datenbank verbinden:

![](http://new.tinygrab.com/3f6ff94c6d7b165373151b858f4d8a246ad77527b0.png)

*Host:* 127.0.0.1  
*Benutzer:* Homestead _oder_ root  
*Passwort:* secret  
*Port:* 33060  

### Datenbank anlegen

Datenbank anlegen mit beliebigen Namen (Namen merken!) und evtl. einem neuem Benutzer wenn ihr das wollt.

### Datenbank-Konfiguration

Eine Datei mit dem Namen `.env.local.php` im *Root-Verzeichnis* (wichtig, _nicht_ /app!) des middach-Projektes anlegen mit folgendem Inhalt:

```php
<?php
return [
    'DB_HOST' => 'localhost',
    'DB_USER' => '<Hier euer DB-User oder root/Homestead>',
    'DB_PASS' => '<Hier das Passwort oder secret>',
    'DB_NAME' => '<Euer Datenbankname>',
];
```

(Man kann z.B. für alles einfach 'middach' nehmen)

## 2. Composer

Falls noch nicht geschehen, in die VM einloggen.  
 
Das geht mit  
`ssh vagrant@127.0.0.1 -p 2222`  

oder man legt sich ein alias in sein `.bash_profile` an:  

`alias vm=ssh vagrant@127.0.0.1 -p 2222`  

und dann per `vm` mit der VM verbinden.

### Composer Packages installieren

_Vor dem ersten Install bitte mich anschreiben, damit ich euch meinen Github-OAuth-Token gebe. Das Package "Sentinel" befindet sich in einem private Repository und kann sonst nicht gecloned werden._

`cd /pfad/zu/dem/projekt/middach_api`  
`composer install`  
`composer update`

Damit werden alle Packages, die benötigt werden, installiert.

## 3. Migrationen und Seeds

Datenbank-Migrationen ausführen

`php artisan migrate --package=cartalyst/sentinel`  
`php artisan migrate`  
`php artisan db:seed`