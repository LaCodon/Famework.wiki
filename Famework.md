**namespace Famework**

This class represents the Famework Framework.

## Contents
* [registerDefaultHandler()](#registerdefaulthandler)
* [__construct()](#__construct)
* [handleRequest()](#handlerequest)
* [truncateRequest()](#truncaterequest)
* [loadController()](#loadcontroller)
* [getRequestParam()](#getrequestparam)
* [getController()](#getcontroller)
* [getAction()](#getaction)

## Relevant public methods

### registerDefaultHandler

Registers the default error- and exceptionhandler for developers.  
Alias for [Famework_Handler::registerDefaultHandler()](Famework_Handler#registerdefaulthandler)

```php
static void registerDefaultHandler()
```

### __construct

Constructor

```php
void __construct(Famework\Config\Famework_Config $config, Famework\Config\Famework_Config $routes)
```

|Parameter|Purpose|
|---|---|
|**config**|Your [config.ini](config.ini)|
|**routes**|Your [routes.ini](routes.ini)|

### handleRequest

Call this to handle a request.  
Then call [Famework::loadController()](#loadcontroller).

```php
void handleRequest([string $path = NULL [, bool $allowSlashInParam = FALSE]])
```

|Parameter|Purpose|
|---|---|
|**path**|The called path, if _NULL_, ```filter_input(INPUT_SERVER, 'REQUEST_URI', FILTER_SANITIZE_URL)``` will be used|
|**allowSlashInParam**|Allow parameter to contain forward slashes. Only activate if really required! **new in v1.1.0**|

### truncateRequest

Call this after [handleRequest()](#handlerequest) to reset controller and action. This results in an HTTP 404 error

```php
void truncateRequest()
```

### loadController

Call this to load the controller, action and view.  
Call [Famework::handleRequest()](#handlerequest) **before**!

```php
void loadController([bool $nooutput = FALSE])
```

|Paramter|Purpose|
|---|---|
|**nooutput**|Required for Unit Testing|

### getRequestParam

Get the value of an URI path param. See [routes.ini](routes.ini) on how to define params in your URIs.

```php
string getRequestParam(string $name)
```

|Parameter|Purpose|
|---|---|
|**name**|The key which was set in the [routes.ini](routes.ini)|
|_**RETURN**_|The value or _NULL_|

### getController

Get the controller class as string.

```php
string getController()
```

### getAction

Get the action method as string.

```php
string getAction()
```