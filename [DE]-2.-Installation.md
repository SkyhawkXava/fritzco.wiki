##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-0.-Inhaltsverzeichnis) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-1.-Was-ist-%22fritzco%22%3F) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-3.-Konfiguration) |

| [⌂](https://github.com/SkyhawkXava/fritzco/wiki) | [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-0.-Inhaltsverzeichnis)  | [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-1.-Was-ist-%22fritzco%22%3F)  | [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-3.-Konfiguration) |

[2.1 Vorbemerkung/Voraussetzungen](#21-vorbemerkungvoraussetzungen)  
[2.2 Systemvoraussetzungen](#22-systemvoraussetzungen)  
[2.2.1 Webserver](#221-webserver)  
[2.2.2 PHP](#222-php)  
[2.3 Installation](#23-installation)  
[2.3.1 Erfoderliche optionale PHP-Erweiterungen nachinstallieren](#231-erfoderliche-optionale-php-erweiterungen-nachinstallieren)  
[2.3.1.1 Linux & Co.](#2311-linux--co)  
[2.3.1.2 Microsoft Windows und IIS](#2312-microsoft-windows-und-iis)  
[2.4 Anpassung der Konfigurationsdatei `SEPXXXXXXXXXXX.cnf`](#24-anpassung-der-konfigurationsdatei-sepxxxxxxxxxxxcnf)


# 2.1 Vorbemerkung/Voraussetzungen
Als Basis dient ein Webserver. Dieser kann entwieder auf einem separaten Server laufen oder mittels freetz auf der FRITZ!Box selber.
Es wird somit vorausgesetzt, dass bereits ein Webserver mit PHP zur Verfügung steht.

## 2.2 Systemvoraussetzungen:
* Standalone Webserver ("Apache 2", "Microsoft IIS") oder "freetz" auf der FRITZ!Box.
* PHP Version 5.3 oder höher mit den Erweiterungen/Modulen `libcurl` und `mbstring`.

## 2.2.1 Webserver
Die Praxis hat gezeigt, dass sowohl der "Apache 2" als auch der "Microsoft IIS" geeignet sind.

## 2.2.2 PHP
**fritzco** wird in der Skriptsprache PHP entwickelt. Daher muss PHP über den Webserver zur Verfügung stehen.
### Benötigte Erweiterungen/Module:
**fritzco** benötigt folgende Erweiterungen/Module:
* [`php-curl/libcurl`](https://www.php.net/manual/de/book.curl.php) (cURL, URL Request Library/URL transfer library/Client for URLs)
* [`mbstring`](https://www.php.net/manual/de/book.mbstring.php) (Multibyte String)

# 2.3 Installation
1. Download aus dem Repositority.
1. Im der Konfigurationsdateien vom "Apache 2" prüfen, wo sich der Dokumenten-Root des Webservers befinden.
1. Im Dokuemten-Root des Webservers einen Unterordner erstellen.
**fritzco** kopieren.
1. Prüfen, welcher Benutzer den Webserver-Prozess (Daemon/Dienst) ausführt.
1. Diesem Benutzer auf alle Unterordner und Dateien Leserechte und für die Unterordner `./books/` und `./log/` Schreibrechte zuweisen.
1. Die Konfigurationen in den Konfigurationsdateien im Unterordner `./config/` vornehmen.
1. Die Konfiguratonsdatei `SEPXXXXXXXXXXX.cnf` des Telefons auf dem TFTP-Server wie weiter unten beschrieben anpassen.
1. Prüfen ob die PHP-Erweiterungen/-Module `libcurl` und `mbstring` bereits installiert sind und diese ggf. nachinstallieren und ggf. aktivieren.

## 2.3.1 Erfoderliche optionale PHP-Erweiterungen nachinstallieren

### 2.3.1.1 Linux & Co.
Bei vielen Distributionen wie "Debian" (oder darauf aufbauend) genügen folgende Kommandos auf einer Konsole (shell):
    sudo apt-get update
    sudo apt-get -y install php-curl php-mbstring

### 2.3.1.2 Microsoft Windows und IIS
[...]

## 2.4 Anpassung der Konfigurationsdatei `SEPXXXXXXXXXXX.cnf`
Folgendes in die Konfigurationsdatei `SEPXXXXXXXXXXX.cnf` des Telefons auf dem TFTP-Server hinzufügen:

    <phoneServices>
        <provisioning>2</provisioning>
        <phoneService  type="1" category="0">
            <name>Telefonbuch</name>
            <url>http://yourServer.abc/directory.php</url>
            <vendor></vendor>
            <version></version>
        </phoneService>
    </phoneServices>


# Vorbemerkung/Voraussetzungen
Als Basis dient ein Webserver. Dieser kann entweder auf einem separaten Server laufen oder mittels freetz auf der FRITZ!Box selbst.
Es wird somit vorausgesetzt, dass bereits ein Webserver mit PHP zur Verfügung steht.

## Systemvoraussetzungen:
* Standalone Webserver ("Apache 2", "Microsoft IIS") oder "freetz" auf der FRITZ!Box.
* PHP Version 5.3 oder höher mit den Erweiterungen/Modulen `libcurl` und `mbstring`.

## Webserver
Die Praxis hat gezeigt, dass sowohl der "Apache 2" als auch der "Microsoft IIS" geeignet sind.

## PHP
**fritzco** wird in der Skriptsprache PHP entwickelt. Daher muss PHP über den Webserver zur Verfügung stehen.

### Benötigte Erweiterungen/Module:
**fritzco** benötigt folgende Erweiterungen/Module:
* [`php-curl/libcurl`](https://www.php.net/manual/de/book.curl.php) (cURL, URL Request Library/URL transfer library/Client for URLs)
* [`mbstring`](https://www.php.net/manual/de/book.mbstring.php) (Multibyte String)

# Installation
1. Download aus dem Repositority.
1. Im der Konfigurationsdateien vom "Apache 2" prüfen, wo sich der Dokumenten-Root des Webservers befinden.
1. Im Dokuemten-Root des Webservers einen Unterordner erstellen.
**fritzco** kopieren.
1. Prüfen, welcher Benutzer den Webserver-Prozess (Daemon/Dienst) ausführt.
1. Diesem Benutzer auf alle Unterordner und Dateien Leserechte und für die Unterordner `./books/` und `./log/` Schreibrechte zuweisen.
1. Die Konfigurationen in den Konfigurationsdateien im Unterordner `./config/` vornehmen.
1. Die Konfiguratonsdatei `SEPXXXXXXXXXXX.cnf` des Telefons auf dem TFTP-Server wie weiter unten beschrieben anpassen.
1. Prüfen ob die PHP-Erweiterungen/-Module `libcurl` und `mbstring` bereits installiert sind und diese ggf. nachinstallieren und ggf. aktivieren.

## Erfoderliche optionale PHP-Erweiterungen nachinstallieren

### Linux & Co.
Bei vielen Distributionen wie "Debian" (oder darauf aufbauend) genügen folgende Kommandos auf einer Konsole (shell):

`sudo apt-get update`

`sudo apt-get -y install php-curl php-mbstring`

### Microsoft Windows und IIS
Zur Verwendung auf einem Windows Server mit IIS (Internetinformationsdienste) muss PHP als Handler hinzugefügt und die nötigen Module aktiviert werden.
1. Download der aktuellen PHP Dateien als NonThreadSafe: [Download php.net](https://windows.php.net/download/)
1. Erstellen eines neuen Ordners unter `C:\Program Files\PHP`
1. Entpacken der zuvor heruntergeladenen PHP Dateien in den neuen Ordner `C:\Program Files\PHP`
1. Öffnen des Internetinformationsdienste (IIS)-Managers und Aufrufen des lokalen Servers
1. Öffnen der "Handlerzuordnungen" und Auswahl "Modulzuordnung hinzufügen..."
1. Konfiguration für PHP:
- Anforderungspfad: `*.php`
- Modul: `FastCgiModule`
- Ausführbare Datei: `C:\Program Files\PHP\php-cgi.exe`
- Name: `PHPFastCGI`
7. Öffnen des Ordners `C:\Program Files\PHP` und Bearbeiten der Datei `php.ini-production` in einem Editor (z.B: Notepad++)
7. Hinzufügen der folgenden Parameter und speichern als `php.ini` unter `C:\Program Files\PHP`
- Zeile 589: `error_log = syslog` - Kann im Betrieb wieder entfernt werden
- Zeile 915: `extension="C:\Program Files\PHP\ext\php_curl.dll"`
- Zeile 924: `extension="C:\Program Files\PHP\ext\php_mbstring.dll"`
9. Erstellen einer Testdatei im Webserver Root Verzeichnis unter `C:\inetpub\wwwroot` als `test.php` mit dem Inhalt:
```
<?php
phpinfo();
?>
```
10. Aufrufen der zuvor erstellen `test.php` Datei in einem beliebigen Webbrowser mittels `http://localhost/test.php` und prüfen ob die nötigen Module `libcurl` und `mbstring` aktiv sind
10. Kopieren der **fritzco** Dateien in das Webserver Root Verzeichnis unter `C:\inetpub\wwwroot`
10. Setzen der Berechtigung "Schreiben" für die Unterordner `\books` und `\log` für den Benutzer `IIS_IUSRS`

## Anpassung der Konfigurationsdatei `SEPXXXXXXXXXXX.cnf`
Folgendes in die Konfigurationsdatei `SEPXXXXXXXXXXX.cnf` des Telefons auf dem TFTP-Server hinzufügen:

    <phoneServices>
        <provisioning>2</provisioning>
        <phoneService  type="1" category="0">
            <name>Telefonbuch</name>
            <url>http://yourServer.abc/directory.php</url>
            <vendor></vendor>
            <version></version>
        </phoneService>
    </phoneServices>
