##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-0.-Table-Of-Contents) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-1.-What-is-%22fritzco%22%3F) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-3.-Configuration) |


[2.1 Preliminary remarks / Requirements](#21-preliminary-remarks--requirements)  
[2.2 System Requirements](#22-system-requirements)  
[2.2.1 Webserver](#221-webserver)  
[2.2.2 PHP](#222-php)  
[2.3 Installation](#23-installation)  
[2.3.1 Linux & Co.](#231-linux--co)  
[2.3.2 Microsoft Windows und IIS](#232-microsoft-windows-und-iis)  
[2.4 Adjustment of the configuration file `SEPXXXXXXXXXXX.cnf.xml`](#24-adjustment-of-the-configuration-file-sepxxxxxxxxxxxcnfxml)

# 2.1 Preliminary remarks / Requirements
A web server serves as the basis. This can either run on a separate server or using freetz on the FRITZ!Box itself.
It is therefore assumed that a web server with PHP is already available.

## 2.2 System Requirements
*   Standalone web server ("Apache 2", "Microsoft IIS") or "freetz" on the FRITZ!Box.
*   PHP version 5.3 or higher with the extensions / modules `libcurl` and` mbstring`.

## 2.2.1 Webserver
Practice has shown that both "Apache 2" and "Microsoft IIS" are suitable.

## 2.2.2 PHP
**fritzco** is developed in the PHP scripting language. Therefore PHP must be available via the web server.

### Requiered Extensions / Modules:
**fritzco** requires the following extensions / modules:
* [`php-curl/libcurl`](https://www.php.net/manual/de/book.curl.php) (cURL, URL Request Library/URL transfer library/Client for URLs)
* [`mbstring`](https://www.php.net/manual/de/book.mbstring.php) (Multibyte String)

# 2.3 Installation

## 2.3.1 Linux & Co.
*Note:* The following procedure or the following console commands assume that a "Debian" distribution or a distribution based on it is installed. User names and groups as well as paths and possibly the package names have to be adapted to your own "Linux" installation or the respectively installed distribution.

1.  Check that the "Apache 2" web server is installed. For example with the following console commands:  
    `dpkg --get-selections | grep apache`  
    or  
    `dpkg -l apache2`  
    or  
    `aptitude show apache2`

1.  If the "Apache 2" web server is not installed, run the following command on the console:    
    `sudo apt-get -y install apache2` 

1.  Check that "PHP" is installed. For example with the following console commands:  
    `dpkg --get-selections | grep php`    
    or  
    `dpkg -l php-common`  
    or  
    `aptitude show php-common`

1.  If "PHP" is not yet installed, then install "PHP" on the console using the following commands:

        sudo apt-get update
        sudo apt-get -Y install php-common php-curl php-mbstring php-xml

1.  Check whether the "PHP" extensions / modules `mbstring` and` libcurl` are already installed. For example with the following console commands:  
    `dpkg --get-selections | egrep '(mbstring|libcurl)'`  
    of  
    `dpkg -l php-mbstring` und `dpkg -l php-libcurl`  
    or  
    `aptitude show php-mbstring` und `aptitude show php-common`aptitude show php-libcurl`

1.  If the "PHP" extensions / modules `libcurl` and/or `mbstring` are not yet installed, install and if necessary activate them.

    First run `sudo apt-get update` on the console.



    If the `php-php-curl` package is not installed, then run `sudo apt-get -y install php-curl` on the console.

    If the `php-mbstring` package is not installed, then run `sudo apt-get -y install php-mbstring` on the console.

1.  Download the current release of **fritzco** from
    [https://github.com/SkyhawkXava/fritzco/releases/](https://github.com/SkyhawkXava/fritzco/releases/)
    and save (e.g. in your home directory `~`).

1.  Check in the configuration file of "Apache 2" where the document root of the web server is located. Usually the corresponding configuration file can be found under `/etc/apache2/sites-available/000-default.conf`. Or run the following command on the console:
    `cat /etc/apache2/sites-available/000-default.conf | grep DocumentRoot`

1.  Unzip the contents of the downloaded zip archive in the document root of the web server—either in the root directory or in a subfolder. To do this, change with the console command `cd /[directory path]` and execute the console command `unzip ./fritzco[x]-[y].zip -d /[path to the Apache 2 document root]`.

1.  Check which user runs the web server process (daemon / service). With "Debian" the user and the group of the "Apache 2" process (daemon process) should be `www-data`. This can be checked in the configuration file of "Apache 2" (`/etc/apache2/apache2.conf`) with the following console command: `cat /etc/apache2/envvars | egrep '(APACHE_RUN_USER|APACHE_RUN_GROUP)''

1.  Assign this user read access to all subfolders and files and additional write access for the subfolders `./books/` and `./Log/` with subsequent console commands:

        sudo chown -R www-data:wwwdata /var/www/html/fritzco
        sudo chmod -R 544 /var/www/html/fritzco
        sudo chmod -R 744 /var/www/html/fritzco/books
        sudo chmod -R 744 /var/www/html/fritzco/log

1.  Carry out configuration in the configuration files in the subfolder `./config/`

1.  Adjust the configuration file `SEPXXXXXXXXXXX.cnf.xml` of the phone on the TFTP server as described below.

### 2.3.2 Microsoft Windows und IIS
**Note:** For use on a "Windows" server with "IIS" ("Internet Information Services") "PHP" must be added as a "handler" and the necessary modules activated.

1.  Download the current "PHP" files as "NonThreadSafe":  
    *   Download: [https://windows.php.net/download/](https://windows.php.net/download/)

1.  Create a new folder under `%programfiles%\PHP`.

1.  Extract the previously downloaded "PHP" files into the newly created folder `%programfiles%\PHP`.

1.  Open the "Internet Information Services (IIS)" manager and go to the local server.

1.  Open the "Handler Assignments" and select "Add module assignment ...".

1.  Configuration for "PHP":
    *    request path: `*.php`
    *    modul: `FastCgiModule`
    *    executable file: `%programfiles%\PHP\php-cgi.exe`
    *    name: `PHPFastCGI`

1.  Open the folder `%programfiles%\PHP` and edit the file `php.ini-production` in a editor (i.e.: with "Notepad++").

1.  Add or uncomment the following parameters and save as `php.ini` under `%programfiles%\PHP`:
    *   line 589: `error_log = syslog` (Can be removed in productive operation.)
    *   line 915: `extension = "%programfiles%\PHP\ext\php_curl.dll"`
    *   line 924: `extension = "%programfiles%\PHP\ext\php_mbstring.dll"`

1.  Create a test file in the web server root directory under `C:\inetpub\wwwroot` as `test.php` with the following content:

        <?php
            phpinfo();
        ?>

1.  Call the previously created file `test.php` with any web browser via the URL`http://localhost/test.php` and check whether the required modules `libcurl` and` mbstring` are activated.

1.  Download current release of **fritzco** from
    [https://github.com/SkyhawkXava/fritzco/releases/](https://github.com/SkyhawkXava/fritzco/releases/)
    dand save file (i.e. in your home directory).

1.  Unzip the **fritzco** zip file into the web servers root directory under `C:\inetpub\wwwroot`.

1.  Set the "Write" permission for the subfolders `\books` and `\log` for the user `IIS_IUSRS`.

1.  Carry out configuration in the configuration files in the subfolder `./config/`

1.  Adjust the configuration file `SEPXXXXXXXXXXX.cnf.xml` of the phone on the TFTP server as described below.

## 2.4 Adjustment of the configuration file `SEPXXXXXXXXXXX.cnf.xml`
Please enter in the configuration file `SEPXXXXXXXXXXX.cnf.xml` of the phone on the TFTP server:

    <phoneServices>
        <provisioning>2</provisioning>
        <phoneService  type="1" category="0">
            <name>Telefonbuch</name>
            <url>http://yourServer.abc/directory.php</url>
            <vendor></vendor>
            <version></version>
        </phoneService>
    </phoneServices>
