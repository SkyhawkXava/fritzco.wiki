##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-0.-Inhaltsverzeichnis) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-2.-Installation) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BDE%5D-4.-Unterst%C3%BCtzung) |


# Konfiguration
Die Konfiguration erfolgt über Dateien. Diese liegen im Unterordner `./config/`. Dabei gibt es eine generelle, modulübergreifende Konfigurationsdatei sowie für jedes Modul eine seperate mit den modulspezifischen Einstellungen.
## `general.config.inc.php`
In dieser Datei werden die modulübergreifenden Einstellungen festgelegt.

Der Inhalt der Konfigurationsdateien wird in PHP notiert. Die Optionen werden per Variablen uns Konstanten definiert.

## `authenticate.config.inc.php`
In dieser Datei werden die Einstellungen für das Authentifikationsmodul festgelegt. Es enthält die Zugangsdaten der einzelnen Telefone.
### `$authdata`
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

## `directory.config.inc.php`
In dieser Datei werden die Einstellungen für das Telefonbuchmodul festgelegt.

## `services.config.inc.php`
In dieser Datei werden die Einstellungen für das Servicemodul festgelegt.

## `weather.config.inc.php`
In dieser Datei werden die Einstellungen für das Wetter-Modul festgelegt.
