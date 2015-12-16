**namespace Famework\Config**

This class offers a full configuration file handler.

## Contents

* [__construct()](#__construct)
* [loadConfig()](#loadconfig)
* [getGroup()](#getgroup)
* [getByKey()](#getbykey)
* [getValue()](#getvalue)

## Relevant public methods

### __construct

This is the constructor of Famework_Config.  
**Throws** Famework_Exception_Config_Invalidconfig

```php
$config = new Famework\Config\Famework_Config(string $config);
```

|Parameter|Purpose|
|---|---|
|**config**|The path to a config (.ini) file or the configuration as a string|

### loadConfig

Loads a new config file or config string.  
**Throws** Famework_Exception_Config_Invalidconfig

```php
void loadConfig(string $config)
```

|Parameter|Purpose|
|---|---|
|**config**|The path to a config (.ini) file or the configuration as a string|

### getGroup

Returns a config group as an array.

```php
array getGroup(string $name [, $strict = FALSE])
```

|Parameter|Purpose|
|---|---|
|**name**|The name of the config section|
|**strict**|If this is set to true, a Famework_Exception_Config_Nosuchgroup will get thrown if no such section exists|
|**_RETURN_**|key => value pairs of the config section|

### getByKey

Returns all values with a certain key, no matter in which section they are.

```php
array getByKey(string $searchkey)
```

|Parameter|Purpose|
|---|---|
|**searchkey**|The name to search for|
|**_RETURN_**|array(array('value' => x, 'group' => y))|

### getValue

Returns the value of a certain key in a certain section.

```php
string getValue(string $group, string $key)
```

|Parameter|Purpose|
|---|---|
|**group**|The name of the config section|
|**key**|The name of the config entry within the given section|
|**_RETURN_**|The actual value from the config as string|