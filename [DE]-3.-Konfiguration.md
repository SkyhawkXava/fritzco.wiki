##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-0.-Inhaltsverzeichnis) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-2.-Installation) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-4.-Unterst%C3%BCtzung) |

3. [Konfiguration](#3-konfiguration)
3.1 [`general.config.inc.php`](#31-generalconfigincphp)  
3.2 [`authenticate.config.inc.php`](#32-authenticateconfigincphp)  
3.2.1 [`$authdata`](#321-authdata)  
3.3 [`directory.config.inc.php`](#33-directoryconfigincphp)  
3.4 [`services.config.inc.php`](#34-servicesconfigincphp)  
3.5 [`weather.config.inc.php`](#35-weatherconfigincphp)


# 3. Konfiguration
Die Konfiguration erfolgt über Dateien. Diese liegen im Unterordner `./config/`. Dabei gibt es eine generelle, modulübergreifende Konfigurationsdatei sowie für jedes Modul eine seperate mit den modulspezifischen Einstellungen.
## 3.1 `general.config.inc.php`
In dieser Datei werden die modulübergreifenden Einstellungen festgelegt.

Der Inhalt der Konfigurationsdateien wird in PHP notiert. Die Optionen werden per Variablen uns Konstanten definiert.

## 3.2 `authenticate.config.inc.php`
In dieser Datei werden die Einstellungen für das Authentifikationsmodul festgelegt. Es enthält die Zugangsdaten der einzelnen Telefone.
### 3.2.1 `$authdata`
Zugangsdaten für die einzelnen Telefone. Sie werden über Arrays definiert. Der Variablen $`authdata` wird ein zugewiesen, welches wiederum ein oder mehrere Unterarrays enthält; eins pro Telefonzugangsdaten. In den Unterarrays werden jeweils die drei Schlüssel
* `devicename`, welcher den Gerätenamen beginnend mit 'SEP' enthält,
* `UserID`, welcher die Benutzer-ID (bzw. Benutzernamen) enthält, und
* `Password`, welches das Password enthält,
zugewiesen.

**Beispiel:**

    $authdata = array( array( 'devicename' => 'SEPXXXXXXXXXXXX',
                                  'UserID" => "cisco1', 
                                'Password' => 'phone1',
                       ),
                       array( 'devicename' => 'SEPYYYYYYYYYYY',
                                  'UserID' => 'cisco2', 
                                'Password' => 'phone2',
                       )
                );

## 3.3 `directory.config.inc.php`
In dieser Datei werden die Einstellungen für das Telefonbuchmodul festgelegt.

## 3.4 `services.config.inc.php`
In dieser Datei werden die Einstellungen für das Servicemodul festgelegt.

## 4.5 `weather.config.inc.php`
In dieser Datei werden die Einstellungen für das Wetter-Modul festgelegt.
