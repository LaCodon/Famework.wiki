**namespace Famework\Session**

This class offers a very simple session handler.

## Contents

* [start()](#start)
* [setNamespace()](#setnamespace)
* [getNamespace()](#getnamespace)
* [set()](#set)
* [get()](#get)
* [getAll()](#getall)
* [regenerateId()](#regenerateid)
* [destroySession()](#destroysession)

## Relevant public methods

### start

Starts the session (session_start()).  
**Throws** Exception_Session_Start on Error

```php
static void start([bool $secure = FALSE])
```

|Parameter|Purpose|
|---|---|
|**secure**|Whether cookie should only be sent over secure connections (HTTPS)|

### setNamespace

Sets the current session namespace.

```php
void setNamespace(string $namespace)
```

|Parameter|Purpose|
|---|---|
|**namespace**|The Namespace identifier|

### getNamespace

Gets the current getNamespace.

```php
string getNamespace()
```

|Parameter|Purpose|
|---|---|
|_**RETURN**_|The current namespace|

### set

Sets a session parameter within the current namespace. If ```$name``` is already set, it will be overridden.

```php
void set(string $name, mixed $value)
```

|Parameter|Purpose|
|---|---|
|**name**|The parameter's identifier|
|**value**|The value to store|

### get

Gets a previously stored session parameter from the current namespace.

```php
mixed get(string $name)
```

|Parameter|Purpose|
|---|---|
|**name**|The parameter's identifier|

### getAll

Gets all session parameters of current namespace as array.

```php
array getAll()
```

### regenerateId

Regenerates the session's id.

```php
void regenerateId([bool $delete_old_session = FALSE])
```

|Parameter|Purpose|
|---|---|
|**delete_old_session**|TRUE if the session with the old id should get deleted.|

### destroySession

Calls ```session_destroy()```.

```php
static void destroySession()
```