**namespace Famework\Db**

This class gives access to simple database functions.

## Contents
* [loadInstance()](#loadinstance)
* [getAsObject()](#getasobject)

## Relevant public methods

### loadInstance

Get a new database instance: [\PDO](https://secure.php.net/manual/de/book.pdo.php) obejct.  
This method gets automatically called by [Famework\Famework::_construct()](Famework).  
You can then get the \PDO obejct via [Famework\Registry\Famework_Registry::getDb()](Famework_Registry)

```php
static \PDO loadInstance(Famework\Config\Famework_Config $config)
```

|Parameter|Purpose|
|---|---|
|**config**|The [config.ini](config.ini) file|
|_**RETURN**_|a [\PDO](https://secure.php.net/manual/de/book.pdo.php) obejct|

### getAsObject

Converts a SQL result into an object.

```php
static mixed getAsObject(array $fetchAll [, string $class = "\stdClass"])
```

|Parameter|Purpose|
|---|---|
|**fetchAll**|The result of \PDOStatement::fetchAll()|
|**class**|The class type of the created object(s)|
|_**RETURN**_|Array of Objects or object if single result|