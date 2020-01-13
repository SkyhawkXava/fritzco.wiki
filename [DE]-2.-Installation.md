##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-0.-Inhaltsverzeichnis) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-1.-Was-ist-%22fritzco%22%3F) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-3.-Konfiguration) |

# Vorbemerkung/Voraussetzungen
Als Basis dient ein Webserver. Dieser kann entwieder auf einem separaten Server laufen oder mittels freetz auf der FRITZ!Box selber.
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
    sudo apt-get update
    sudo apt-get -y install php-curl php-mbstring

### Microsoft Windows und IIS
[...]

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
