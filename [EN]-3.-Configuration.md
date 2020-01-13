##
| [⌂](https://github.com/SkyhawkXava/fritzco/wiki)
| [☰](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-0.-Table-Of-Contents) 
| [◁](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-2.-Installation) 
| [▷](https://github.com/SkyhawkXava/fritzco/wiki/%5BEN%5D-4.-Support) |

3. [Configuration](#3-configuration)
3.1 [`general.config.inc.php`](#31-generalconfigincphp)  
3.2 [`authenticate.config.inc.php`](#32-authenticateconfigincphp)  
3.2.1 [`$authdata`](#321-authdata)  
3.3 [`directory.config.inc.php`](#33-directoryconfigincphp)  
3.4 [`services.config.inc.php`](#34-servicesconfigincphp)  
3.5 [`weather.config.inc.php`](#35-weatherconfigincphp)


# 3. Configuration
The configuration is done via files. These are in the subfolder `./config/`. There is a general, cross-module configuration file and a separate for each module with the module-specific settings.

## 3.1 `general.config.inc.php`
The cross-module settings are defined in this file.

The content of the configuration files is noted in "PHP". The options are defined by variables and constants.

## 3.2 `authenticate.config.inc.php`
The settings for the authentication module are defined in this file. It contains the access data for each phone.

### 3.2.1 `$authdata`
Access data for each telephone. They are defined using arrays. The variable `$authdata` is assigned an array, which in turn contains one or more subarrays; one per telephone access data. The subarrays contains the following keys:
* `devicename`: device name beginning with 'SEP'
* `UserID`: user id (respectively username)
* `Password`= password

**Example:**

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
The settings for the phone book module are defined in this file.

## 3.4 `services.config.inc.php`
The settings for the service module are defined in this file.

## 4.5 `weather.config.inc.php`
The settings for the weather module are defined in this file.
