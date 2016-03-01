**namespace Famework\Registry**

This class offers an application wide registry (global variables). The registry is **not** available across requests.

## Contents
* [set()](#set)
* [get()](#get)
* [getDb()](#getdb)
* [setEnv()](#setenv)
* [getEnv()](#getenv)
* [getView()](#getview)

## Relevant public methods

### set

Set a registry entry.  
**Throws** Famework_Exception_Registry_Error if ```$name``` is already used

```php
static void set(string $name, mixed $value)
```

|Parameter|Purpose|
|---|---|
|**name**|The identifier|
|**value**|The value to store|

### get

Get a registry entry.  
**Throws** Famework_Exception_Registry_Error

```php
static mixed get(string $name [, $strict = TRUE])
```

|Parameter|Purpose|
|---|---|
|**name**|The identifier|
|**strict**|If ```$strict``` is TRUE, an exception will be thrown if ```$name``` is not set.|
|**_RETURN_**|The value or NULL|

### getDb

Get database instance, set by [Famework::_construct](Famework#__construct) if your [config.ini](config.ini) provides DB credentials, else:  
**Throws** Famework_Exception_Database_Fail

```php
static \PDO getDb()
```

### setEnv

Set the application environment.

```php
static void setEnv(int $env)
```

|Parameter|Purpose|
|---|---|
|**env**|1: DEVELOPMENT; 2: PRODUCTION|

### getEnv

Get the application environment.

```php
static int getEnv()
```

|Parameter|Purpose|
|---|---|
|_**RETURN**_|1: DEVELOPMENT; 2: PRODUCTION|

### getView

Get the current [Famework_View](Famework_View).

```php
static \Famework\View\Famework_View getView()
```