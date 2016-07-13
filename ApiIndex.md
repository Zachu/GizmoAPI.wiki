# GizmoAPI

## Table of Contents

* [Gizmo](#gizmo)
    * [__construct](#__construct)
    * [__get](#__get)
    * [getConfig](#getconfig)
    * [getRepository](#getrepository)
    * [hasRepository](#hasrepository)
    * [setConfig](#setconfig)
* [GuzzleClientAdapter](#guzzleclientadapter)
    * [__construct](#__construct-1)
    * [delete](#delete)
    * [get](#get)
    * [post](#post)
    * [put](#put)
    * [request](#request)
* [GuzzleResponseAdapter](#guzzleresponseadapter)
    * [__construct](#__construct-2)
    * [assertArray](#assertarray)
    * [assertBoolean](#assertboolean)
    * [assertEmpty](#assertempty)
    * [assertInteger](#assertinteger)
    * [assertStatusCodes](#assertstatuscodes)
    * [assertString](#assertstring)
    * [assertTime](#asserttime)
    * [getBody](#getbody)
    * [getHeader](#getheader)
    * [getHeaders](#getheaders)
    * [getJson](#getjson)
    * [getReasonPhrase](#getreasonphrase)
    * [getStatusCode](#getstatuscode)
    * [getString](#getstring)
    * [getType](#gettype)
* [Host](#host)
    * [__construct](#__construct-3)
    * [__toString](#__tostring)
    * [delete](#delete-1)
    * [exists](#exists)
    * [getInvalid](#getinvalid)
    * [getRules](#getrules)
    * [getValidator](#getvalidator)
    * [isSaved](#issaved)
    * [isValid](#isvalid)
    * [load](#load)
    * [mergeRules](#mergerules)
    * [save](#save)
    * [setRules](#setrules)
    * [validate](#validate)
    * [fill](#fill)
    * [getAttribute](#getattribute)
    * [getAttributes](#getattributes)
    * [setAttribute](#setattribute)
    * [toArray](#toarray)
    * [getPrimaryKey](#getprimarykey)
    * [getPrimaryKeyValue](#getprimarykeyvalue)
    * [createProcess](#createprocess)
    * [getLastUserLoginTime](#getlastuserlogintime)
    * [getLastUserLogoutTime](#getlastuserlogouttime)
    * [getProcess](#getprocess)
    * [getProcesses](#getprocesses)
    * [getProcessesByName](#getprocessesbyname)
    * [isFree](#isfree)
    * [isTurnedOn](#isturnedon)
    * [setLockState](#setlockstate)
    * [setOrderState](#setorderstate)
    * [setSecurityState](#setsecuritystate)
    * [terminateProcess](#terminateprocess)
    * [uiNotify](#uinotify)
    * [userLogout](#userlogout)
* [HostRepository](#hostrepository)
    * [__construct](#__construct-4)
    * [all](#all)
    * [criteriaToFilter](#criteriatofilter)
    * [findBy](#findby)
    * [findOneBy](#findoneby)
    * [get](#get-1)
    * [has](#has)
    * [make](#make)
    * [getByNumber](#getbynumber)
* [IlluminateContainerAdapter](#illuminatecontaineradapter)
    * [__construct](#__construct-5)
    * [bind](#bind)
    * [make](#make-1)
    * [singleton](#singleton)
* [InternalException](#internalexception)
* [InvalidArgumentException](#invalidargumentexception)
* [News](#news)
    * [__construct](#__construct-6)
    * [__toString](#__tostring-1)
    * [delete](#delete-2)
    * [exists](#exists-1)
    * [getInvalid](#getinvalid-1)
    * [getRules](#getrules-1)
    * [getValidator](#getvalidator-1)
    * [isSaved](#issaved-1)
    * [isValid](#isvalid-1)
    * [load](#load-1)
    * [mergeRules](#mergerules-1)
    * [save](#save-1)
    * [setRules](#setrules-1)
    * [validate](#validate-1)
    * [fill](#fill-1)
    * [getAttribute](#getattribute-1)
    * [getAttributes](#getattributes-1)
    * [setAttribute](#setattribute-1)
    * [toArray](#toarray-1)
    * [getPrimaryKey](#getprimarykey-1)
    * [getPrimaryKeyValue](#getprimarykeyvalue-1)
* [NewsRepository](#newsrepository)
    * [__construct](#__construct-7)
    * [all](#all-1)
    * [criteriaToFilter](#criteriatofilter-1)
    * [findBy](#findby-1)
    * [findOneBy](#findoneby-1)
    * [get](#get-2)
    * [has](#has-1)
    * [make](#make-2)
* [NotImplementedException](#notimplementedexception)
* [RequirementException](#requirementexception)
* [ServiceRepository](#servicerepository)
    * [__construct](#__construct-8)
    * [getHardwareId](#gethardwareid)
    * [getLicense](#getlicense)
    * [getModule](#getmodule)
    * [getSettings](#getsettings)
    * [getStatus](#getstatus)
    * [getTime](#gettime)
    * [getVersion](#getversion)
    * [restart](#restart)
    * [stop](#stop)
* [SessionRepository](#sessionrepository)
    * [__construct](#__construct-9)
    * [all](#all-2)
    * [criteriaToFilter](#criteriatofilter-2)
    * [findBy](#findby-2)
    * [findOneBy](#findoneby-2)
    * [get](#get-3)
    * [has](#has-2)
    * [make](#make-3)
    * [findActiveBy](#findactiveby)
    * [findActiveInfosBy](#findactiveinfosby)
    * [findOneActiveBy](#findoneactiveby)
    * [findOneActiveInfosBy](#findoneactiveinfosby)
    * [getActive](#getactive)
    * [getActiveInfos](#getactiveinfos)
* [UnexpectedResponseException](#unexpectedresponseexception)
* [User](#user)
    * [__construct](#__construct-10)
    * [__toString](#__tostring-2)
    * [delete](#delete-3)
    * [exists](#exists-2)
    * [getInvalid](#getinvalid-2)
    * [getRules](#getrules-2)
    * [getValidator](#getvalidator-2)
    * [isSaved](#issaved-2)
    * [isValid](#isvalid-2)
    * [load](#load-2)
    * [mergeRules](#mergerules-2)
    * [save](#save-2)
    * [setRules](#setrules-2)
    * [validate](#validate-2)
    * [fill](#fill-2)
    * [getAttribute](#getattribute-2)
    * [getAttributes](#getattributes-2)
    * [setAttribute](#setattribute-2)
    * [toArray](#toarray-2)
    * [getPrimaryKey](#getprimarykey-2)
    * [getPrimaryKeyValue](#getprimarykeyvalue-2)
    * [getLoggedInHostId](#getloggedinhostid)
    * [isLoggedIn](#isloggedin)
    * [lastLoginTime](#lastlogintime)
    * [lastLogoutTime](#lastlogouttime)
    * [login](#login)
    * [logout](#logout)
    * [rename](#rename)
    * [resetPassword](#resetpassword)
    * [setEmail](#setemail)
    * [setPassword](#setpassword)
    * [setUserGroup](#setusergroup)
* [UserRepository](#userrepository)
    * [__construct](#__construct-11)
    * [all](#all-3)
    * [criteriaToFilter](#criteriatofilter-3)
    * [findBy](#findby-3)
    * [findOneBy](#findoneby-3)
    * [get](#get-4)
    * [has](#has-3)
    * [make](#make-4)
    * [hasLoginName](#hasloginname)
    * [hasUserEmail](#hasuseremail)
    * [hasUserName](#hasusername)
* [ValidationException](#validationexception)

## Gizmo

Gizmo Application Management Platforms API wrapper for PHP



* Full name: \Pisa\GizmoAPI\Gizmo


### __construct

Construct a GizmoAPI object

```php
Gizmo::__construct( array $config = array(), \Pisa\GizmoAPI\Contracts\Container|null $ioc = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$config` | **array** |  |
| `$ioc` | **\Pisa\GizmoAPI\Contracts\Container&#124;null** | If no container is given, one is created automatically. |




---

### __get

Get a repository

```php
Gizmo::__get( string $name ): \Pisa\GizmoAPI\Repositories\BaseRepositoryInterface|\Pisa\GizmoAPI\Repositories\ServiceRepositoryInterface
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Name of the repository |




---

### getConfig

Gets a single config value

```php
Gizmo::getConfig( string $name = null ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getRepository

Gets a repository. Initializes one if it's not yet initialized

```php
Gizmo::getRepository( string $name ): \Pisa\GizmoAPI\Repositories\BaseRepositoryInterface|\Pisa\GizmoAPI\Repositories\ServiceRepositoryInterface
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Name of the repository |




---

### hasRepository

Checks if such repository should exist

```php
Gizmo::hasRepository( string $name ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Name of the repository |




---

### setConfig

Sets a config parameter

```php
Gizmo::setConfig( string $name, mixed $value = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |
| `$value` | **mixed** |  |




---

## GuzzleClientAdapter





* Full name: \Pisa\GizmoAPI\Adapters\GuzzleClientAdapter
* This class implements: \Pisa\GizmoAPI\Contracts\HttpClient


### __construct

Create a new response

```php
GuzzleClientAdapter::__construct( \GuzzleHttp\ClientInterface $client, \Pisa\GizmoAPI\Adapters\Loggerinterface $logger )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\GuzzleHttp\ClientInterface** | Guzzle HTTP client |
| `$logger` | **\Pisa\GizmoAPI\Adapters\Loggerinterface** | PSR-3 Logger Interface |




---

### delete

Perform a HTTP DELETE request

```php
GuzzleClientAdapter::delete( string $url, array $parameters = array(), array $options = array() ): \Pisa\GizmoAPI\Contracts\HttpResponse
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** | URL to send the request |
| `$parameters` | **array** | Key/Value pairs to form the query string |
| `$options` | **array** | Options for the underlying HTTP Client |


**Return Value:**

Http response



---

### get

Perform a HTTP GET request

```php
GuzzleClientAdapter::get( string $url, array $parameters = array(), array $options = array() ): \Pisa\GizmoAPI\Contracts\HttpResponse
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** | URL to send the request |
| `$parameters` | **array** | Key/Value pairs to form the query string |
| `$options` | **array** | Options for the underlying HTTP Client |


**Return Value:**

Http response



---

### post

Perform a HTTP POST request

```php
GuzzleClientAdapter::post( string $url, array $parameters = array(), array $options = array() ): \Pisa\GizmoAPI\Contracts\HttpResponse
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** | URL to send the request |
| `$parameters` | **array** | Key/Value pairs to form the query string |
| `$options` | **array** | Options for the underlying HTTP Client |


**Return Value:**

Http response



---

### put

Perform a HTTP PUT request

```php
GuzzleClientAdapter::put( string $url, array $parameters = array(), array $options = array() ): \Pisa\GizmoAPI\Contracts\HttpResponse
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** | URL to send the request |
| `$parameters` | **array** | Key/Value pairs to form the query string |
| `$options` | **array** | Options for the underlying HTTP Client |


**Return Value:**

Http response



---

### request

Perform the HTTP request

```php
GuzzleClientAdapter::request( string $method, string $url, array $parameters = array(), array $options = array() ): \Pisa\GizmoAPI\Adapters\GuzzleResponseAdapter
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **string** | HTTP method/verb |
| `$url` | **string** | URL to send the request |
| `$parameters` | **array** | Key/Value pairs to form the query string |
| `$options` | **array** | Options to pass straight to GuzzleClient |




---

## GuzzleResponseAdapter





* Full name: \Pisa\GizmoAPI\Adapters\GuzzleResponseAdapter
* This class implements: \Pisa\GizmoAPI\Contracts\HttpResponse


### __construct

Create a new Http Response

```php
GuzzleResponseAdapter::__construct( \GuzzleHttp\Psr7\Response $response )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$response` | **\GuzzleHttp\Psr7\Response** | The real underlying Guzzle Response |




---

### assertArray

Check that http response body was an array.

```php
GuzzleResponseAdapter::assertArray(  ): void
```







---

### assertBoolean

Check that http response body was a boolean.

```php
GuzzleResponseAdapter::assertBoolean(  ): void
```







---

### assertEmpty

Check that http response body was empty.

```php
GuzzleResponseAdapter::assertEmpty(  ): void
```







---

### assertInteger

Check that http response body was an integer.

```php
GuzzleResponseAdapter::assertInteger(  ): void
```







---

### assertStatusCodes

Check that http response status codes match the codes we are expecting for.

```php
GuzzleResponseAdapter::assertStatusCodes( integer|array $statusCodes = array() ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$statusCodes` | **integer&#124;array** | Array of status codes to be expected. Can be a single status code too. |




---

### assertString

Check that http response body was string.

```php
GuzzleResponseAdapter::assertString(  ): void
```







---

### assertTime

Check that http response body is a time

```php
GuzzleResponseAdapter::assertTime(  ): void
```







---

### getBody

Gets the response body

```php
GuzzleResponseAdapter::getBody( boolean $autodetect = true ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autodetect` | **boolean** | Autodetect the content type and give the response accordingly. Defaults to true |


**Return Value:**

Response body. If autodetect is false it returns the response string.



---

### getHeader

Get single response header

```php
GuzzleResponseAdapter::getHeader(  $header ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$header` | **** | Header key |




---

### getHeaders

Get the response headers

```php
GuzzleResponseAdapter::getHeaders(  ): array
```







---

### getJson

Get the body json and decode it

```php
GuzzleResponseAdapter::getJson(  ): mixed
```





**Return Value:**

Response



---

### getReasonPhrase

Get the reason phrase for the according status code

```php
GuzzleResponseAdapter::getReasonPhrase(  ): string
```







---

### getStatusCode

Get the http status code

```php
GuzzleResponseAdapter::getStatusCode(  ): integer
```







---

### getString

Get the body as a string

```php
GuzzleResponseAdapter::getString(  ): string
```







---

### getType

Get the content type

```php
GuzzleResponseAdapter::getType(  ): string
```







---

## Host





* Full name: \Pisa\GizmoAPI\Models\Host
* Parent class: \Pisa\GizmoAPI\Models\BaseModel
* This class implements: \Pisa\GizmoAPI\Models\HostInterface


### __construct

Make a new model instance

```php
Host::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, \Psr\Log\LoggerInterface $logger, array $attributes = array() )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| `$validatorFactory` | **\Illuminate\Contracts\Validation\Factory** |  |
| `$logger` | **\Psr\Log\LoggerInterface** |  |
| `$attributes` | **array** | Attributes to initialize |




---

### __toString

Cast the model to string

```php
Host::__toString(  ): string
```







---

### delete

This method cannot be used. Host is deleted via the server service

```php
Host::delete(  ): void
```







---

### exists

Check if model exists (has a primary key)

```php
Host::exists(  ): boolean
```







---

### getInvalid

Return attributes that doesn't pass the validator

```php
Host::getInvalid(  ): array
```







---

### getRules

Returns the current validation rules

```php
Host::getRules(  ): array
```





**Return Value:**

of \Illuminate\Validation\Factory rules



---

### getValidator

Return the validator instance

```php
Host::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```







---

### isSaved

Check if model has saved all the changes

```php
Host::isSaved(  ): boolean
```







---

### isValid

Check that the model passes validation rules

```php
Host::isValid(  ): boolean
```







---

### load

Load model attributes and mark them as saved.

```php
Host::load( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes to be loaded |




---

### mergeRules

Merge new rules to the current validation rules

```php
Host::mergeRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### save

Create or update the model

```php
Host::save(  ): \Pisa\GizmoAPI\Models\BaseModel
```





**Return Value:**

Return $this for chaining



---

### setRules

Set the validation rules

```php
Host::setRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### validate

Runs validations for the model

```php
Host::validate(  ): boolean
```





**Return Value:**

Return true if something fails, false otherwise



---

### fill

Set all attributes. Use AttributeMutators if presented.

```php
Host::fill( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** |  |




---

### getAttribute

Get a single attribute

```php
Host::getAttribute( string $key ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |


**Return Value:**

Attribute value



---

### getAttributes

Get all attributes

```php
Host::getAttributes(  ): array
```







---

### setAttribute

Set a single attribute. Use mutator if presented

```php
Host::setAttribute( string $key, mixed $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |
| `$value` | **mixed** |  |




---

### toArray

Alias for getAttributes

```php
Host::toArray(  )
```







---

### getPrimaryKey

Gets the primary key

```php
Host::getPrimaryKey(  ): string
```







---

### getPrimaryKeyValue

Gets the value of the primary key

```php
Host::getPrimaryKeyValue(  ): mixed
```







---

### createProcess

Create a new process

```php
Host::createProcess( array $startInfo ): integer
```

Example:
<code>
$this->createProcess(['FileName' => 'C:\Start.bat']);
f</code>


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$startInfo` | **array** | Information about starting the process |


**Return Value:**

Returns the process id.



---

### getLastUserLoginTime

Get the time of last user login

```php
Host::getLastUserLoginTime(  ): integer
```





**Return Value:**

Unix timestamp



---

### getLastUserLogoutTime

Get the time of last user logout

```php
Host::getLastUserLogoutTime(  ): integer
```





**Return Value:**

Unix timestamp



---

### getProcess

Get a single process by its id

```php
Host::getProcess( integer $processId ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$processId` | **integer** |  |


**Return Value:**

Array representation of the process



---

### getProcesses

Get all processes running on the host

```php
Host::getProcesses( array $criteria = array(), boolean $caseSensitive = false, integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to limit processes by. Defaults to array() |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false. |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

processess



---

### getProcessesByName

Get all processes running on the host filtered by process name

```php
Host::getProcessesByName( string $processName ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$processName` | **string** |  |


**Return Value:**

processes



---

### isFree

Checks if the host is free

```php
Host::isFree(  ): boolean
```







---

### isTurnedOn

Shorthand for HasValidDispatcher attribute

```php
Host::isTurnedOn(  ): boolean
```







---

### setLockState

Set the host to locked state

```php
Host::setLockState( boolean $isLocked ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isLocked` | **boolean** | true to lock, false to unlock |




---

### setOrderState

Set the host order state

```php
Host::setOrderState( boolean $isInOrder ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isInOrder` | **boolean** | true to set the host in order, false to set out of order |




---

### setSecurityState

Set the host security state

```php
Host::setSecurityState( boolean $isEnabled ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isEnabled` | **boolean** | true to enable security profiles, false to disable |




---

### terminateProcess

Terminate processes

```php
Host::terminateProcess( array $killInfo ): true
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$killInfo` | **array** | Information about killing the processes |


**Return Value:**

on success



---

### uiNotify

Send a message dialog to host

```php
Host::uiNotify( string $message, array $parameters = array() ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | Message to be sent |
| `$parameters` | **array** | Message parameters |


**Return Value:**

If ShowDialog is set to true, returns true if user clicks ok, false if user clicks cancel.


**See Also:**

* \Pisa\GizmoAPI\Models\$this-&gt;defaultParameters - for parameters to modify

---

### userLogout

Logs user out from the host

```php
Host::userLogout(  ): true
```





**Return Value:**

on success



---

## HostRepository





* Full name: \Pisa\GizmoAPI\Repositories\HostRepository
* Parent class: \Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: \Pisa\GizmoAPI\Repositories\HostRepositoryInterface


### __construct



```php
HostRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$ioc` | **\Pisa\GizmoAPI\Contracts\Container** | Implementation of the ioc container |
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | Implemention of http client |




---

### all

Get all model instances from repository

```php
HostRepository::all( integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---

### criteriaToFilter



```php
HostRepository::criteriaToFilter( array $criteria,  $caseSensitive = false )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** |  |
| `$caseSensitive` | **** |  |




---

### findBy

Finds model instances by parameters

```php
HostRepository::findBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for. |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false. |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---

### findOneBy

Find one model entry by parameters

```php
HostRepository::findOneBy( array $criteria, boolean $caseSensitive = false ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---

### get

Get model by id

```php
HostRepository::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---

### has

Check if model entry exists.

```php
HostRepository::has( integer $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |




---

### make

Make a new model

```php
HostRepository::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

### getByNumber

Gets hosts by number

```php
HostRepository::getByNumber( integer $hostNumber ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$hostNumber` | **integer** | Number of the hosts to be searched for |


**Return Value:**

Array of hosts that match the number



---

## IlluminateContainerAdapter

Illuminate Container Adapter



* Full name: \Pisa\GizmoAPI\Adapters\IlluminateContainerAdapter
* This class implements: \Pisa\GizmoAPI\Contracts\Container


### __construct

Create a container

```php
IlluminateContainerAdapter::__construct( \Illuminate\Contracts\Container\Container|null $container = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$container` | **\Illuminate\Contracts\Container\Container&#124;null** | If no container is given, one is created automatically |




---

### bind

Register a binding with the container

```php
IlluminateContainerAdapter::bind( string|array $abstract, callable|null $concrete = null, boolean $shared = false ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$abstract` | **string&#124;array** | If given an array, expect it to be an alias |
| `$concrete` | **callable&#124;null** | If given null, try to resolve $abstract |
| `$shared` | **boolean** | If the created instance should be shared |




---

### make

Resolve a binding.

```php
IlluminateContainerAdapter::make( string $abstract, array $parameters = array() ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$abstract` | **string** | String to resolve |
| `$parameters` | **array** | Parameters to create the new object with |




---

### singleton

Register a shared binding with the container

```php
IlluminateContainerAdapter::singleton( string|array $abstract, callable|null $concrete = null ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$abstract` | **string&#124;array** | If given an array, expect it to be an alias |
| `$concrete` | **callable&#124;null** | If given null, try to resolve $abstract |




---

## InternalException

Exception when there is something wrong with the library code



* Full name: \Pisa\GizmoAPI\Exceptions\InternalException
* Parent class: 
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException


## InvalidArgumentException

Exception when a function or a method is given invalid arguments



* Full name: \Pisa\GizmoAPI\Exceptions\InvalidArgumentException
* Parent class: 
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException


## News





* Full name: \Pisa\GizmoAPI\Models\News
* Parent class: \Pisa\GizmoAPI\Models\BaseModel
* This class implements: \Pisa\GizmoAPI\Models\NewsInterface


### __construct

Make a new model instance

```php
News::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, \Psr\Log\LoggerInterface $logger, array $attributes = array() )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| `$validatorFactory` | **\Illuminate\Contracts\Validation\Factory** |  |
| `$logger` | **\Psr\Log\LoggerInterface** |  |
| `$attributes` | **array** | Attributes to initialize |




---

### __toString

Cast the model to string

```php
News::__toString(  ): string
```







---

### delete

Delete the model

```php
News::delete(  ): \Pisa\GizmoAPI\Models\BaseModel
```





**Return Value:**

Return $this for chaining.



---

### exists

Check if model exists (has a primary key)

```php
News::exists(  ): boolean
```







---

### getInvalid

Return attributes that doesn't pass the validator

```php
News::getInvalid(  ): array
```







---

### getRules

Returns the current validation rules

```php
News::getRules(  ): array
```





**Return Value:**

of \Illuminate\Validation\Factory rules



---

### getValidator

Return the validator instance

```php
News::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```







---

### isSaved

Check if model has saved all the changes

```php
News::isSaved(  ): boolean
```







---

### isValid

Check that the model passes validation rules

```php
News::isValid(  ): boolean
```







---

### load

Load model attributes and mark them as saved.

```php
News::load( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes to be loaded |




---

### mergeRules

Merge new rules to the current validation rules

```php
News::mergeRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### save

Create or update the model

```php
News::save(  ): \Pisa\GizmoAPI\Models\BaseModel
```





**Return Value:**

Return $this for chaining



---

### setRules

Set the validation rules

```php
News::setRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### validate

Runs validations for the model

```php
News::validate(  ): boolean
```





**Return Value:**

Return true if something fails, false otherwise



---

### fill

Set all attributes. Use AttributeMutators if presented.

```php
News::fill( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** |  |




---

### getAttribute

Get a single attribute

```php
News::getAttribute( string $key ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |


**Return Value:**

Attribute value



---

### getAttributes

Get all attributes

```php
News::getAttributes(  ): array
```







---

### setAttribute

Set a single attribute. Use mutator if presented

```php
News::setAttribute( string $key, mixed $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |
| `$value` | **mixed** |  |




---

### toArray

Alias for getAttributes

```php
News::toArray(  )
```







---

### getPrimaryKey

Gets the primary key

```php
News::getPrimaryKey(  ): string
```







---

### getPrimaryKeyValue

Gets the value of the primary key

```php
News::getPrimaryKeyValue(  ): mixed
```







---

## NewsRepository





* Full name: \Pisa\GizmoAPI\Repositories\NewsRepository
* Parent class: \Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: \Pisa\GizmoAPI\Repositories\NewsRepositoryInterface


### __construct



```php
NewsRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$ioc` | **\Pisa\GizmoAPI\Contracts\Container** | Implementation of the ioc container |
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | Implemention of http client |




---

### all

Get all model instances from repository

```php
NewsRepository::all( integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---

### criteriaToFilter



```php
NewsRepository::criteriaToFilter( array $criteria,  $caseSensitive = false )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** |  |
| `$caseSensitive` | **** |  |




---

### findBy

Finds model instances by parameters

```php
NewsRepository::findBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for. |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false. |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---

### findOneBy

Find one model entry by parameters

```php
NewsRepository::findOneBy( array $criteria, boolean $caseSensitive = false ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---

### get

Get model by id

```php
NewsRepository::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---

### has

Check if model entry exists.

```php
NewsRepository::has( integer $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |




---

### make

Make a new model

```php
NewsRepository::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

## NotImplementedException

Exception when something isn't implemented



* Full name: \Pisa\GizmoAPI\Exceptions\NotImplementedException
* Parent class: 
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException


## RequirementException

Exception when a object state doesn't allow something



* Full name: \Pisa\GizmoAPI\Exceptions\RequirementException
* Parent class: 
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException


## ServiceRepository





* Full name: \Pisa\GizmoAPI\Repositories\ServiceRepository
* This class implements: \Pisa\GizmoAPI\Repositories\ServiceRepositoryInterface


### __construct



```php
ServiceRepository::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | Implemention of http client |




---

### getHardwareId

Returns hardware id

```php
ServiceRepository::getHardwareId(  ): string
```







---

### getLicense

Returns license information

```php
ServiceRepository::getLicense(  ): array
```







---

### getModule

Returns the service module information

```php
ServiceRepository::getModule(  ): array
```







---

### getSettings

Returns the service settings

```php
ServiceRepository::getSettings(  ): array
```







---

### getStatus

Returns status of the service

```php
ServiceRepository::getStatus(  ): array
```







---

### getTime

Returns current system time.

```php
ServiceRepository::getTime(  ): integer
```





**Return Value:**

Unix timestamp



---

### getVersion

Returns the service version

```php
ServiceRepository::getVersion(  ): string
```







---

### restart

Restarts the service

```php
ServiceRepository::restart(  ): void
```







---

### stop

Stops the service

```php
ServiceRepository::stop(  ): void
```







---

## SessionRepository





* Full name: \Pisa\GizmoAPI\Repositories\SessionRepository
* Parent class: \Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: \Pisa\GizmoAPI\Repositories\SessionRepositoryInterface


### __construct



```php
SessionRepository::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | Implemention of http client |




---

### all

Get all model instances from repository

```php
SessionRepository::all( integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---

### criteriaToFilter



```php
SessionRepository::criteriaToFilter( array $criteria,  $caseSensitive = false )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** |  |
| `$caseSensitive` | **** |  |




---

### findBy

Finds model instances by parameters

```php
SessionRepository::findBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for. |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false. |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---

### findOneBy

Find one model entry by parameters

```php
SessionRepository::findOneBy( array $criteria, boolean $caseSensitive = false ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---

### get

Get model by id

```php
SessionRepository::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---

### has

Check if model entry exists.

```php
SessionRepository::has( integer $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |




---

### make

Make a new model

```php
SessionRepository::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

### findActiveBy

Finds active sessions by criteria

```php
SessionRepository::findActiveBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip,  $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30 |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0 |
| `$orderBy` | **** |  |


**Return Value:**

List of active sessions filtered by criteria



---

### findActiveInfosBy

Find active sessions with additional information by criteria

```php
SessionRepository::findActiveInfosBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip,  $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30 |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0 |
| `$orderBy` | **** |  |


**Return Value:**

List of active sessions filtered by criteria



---

### findOneActiveBy

Finds one active session by criteria

```php
SessionRepository::findOneActiveBy( array $criteria, boolean $caseSensitive = false ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

One active session. Null if nothing found



---

### findOneActiveInfosBy

Find one active session with additional information by criteria

```php
SessionRepository::findOneActiveInfosBy( array $criteria, boolean $caseSensitive = false ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

One active session. Null if nothing found



---

### getActive

Get all active sessions

```php
SessionRepository::getActive( integer $limit = 30, integer $skip,  $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30 |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0 |
| `$orderBy` | **** |  |


**Return Value:**

List of active sessions



---

### getActiveInfos

Get all active sessions and additional information

```php
SessionRepository::getActiveInfos( integer $limit = 30, integer $skip,  $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30 |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0 |
| `$orderBy` | **** |  |


**Return Value:**

List of active sessions



---

## UnexpectedResponseException

Exception when a response or the type of the response isn't what was expected



* Full name: \Pisa\GizmoAPI\Exceptions\UnexpectedResponseException
* Parent class: 
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException


## User





* Full name: \Pisa\GizmoAPI\Models\User
* Parent class: \Pisa\GizmoAPI\Models\BaseModel
* This class implements: \Pisa\GizmoAPI\Models\UserInterface


### __construct

Make a new model instance

```php
User::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, \Psr\Log\LoggerInterface $logger, array $attributes = array() )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| `$validatorFactory` | **\Illuminate\Contracts\Validation\Factory** |  |
| `$logger` | **\Psr\Log\LoggerInterface** |  |
| `$attributes` | **array** | Attributes to initialize |




---

### __toString

Cast the model to string

```php
User::__toString(  ): string
```







---

### delete

Delete the model

```php
User::delete(  ): \Pisa\GizmoAPI\Models\BaseModel
```





**Return Value:**

Return $this for chaining.



---

### exists

Check if model exists (has a primary key)

```php
User::exists(  ): boolean
```







---

### getInvalid

Return attributes that doesn't pass the validator

```php
User::getInvalid(  ): array
```







---

### getRules

Returns the current validation rules

```php
User::getRules(  ): array
```





**Return Value:**

of \Illuminate\Validation\Factory rules



---

### getValidator

Return the validator instance

```php
User::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```







---

### isSaved

Check if model has saved all the changes

```php
User::isSaved(  ): boolean
```







---

### isValid

Check that the model passes validation rules

```php
User::isValid(  ): boolean
```







---

### load

Load model attributes and mark them as saved.

```php
User::load( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes to be loaded |




---

### mergeRules

Merge new rules to the current validation rules

```php
User::mergeRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### save

Create or update the model

```php
User::save( \Pisa\GizmoAPI\Repositories\UserRepositoryInterface $repository = null ): \Pisa\GizmoAPI\Models\BaseModel
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$repository` | **\Pisa\GizmoAPI\Repositories\UserRepositoryInterface** | UserRepository has to be provided when changing UserName or Email (for checking availability). Otherwise the parameter is not needed |


**Return Value:**

Return $this for chaining



---

### setRules

Set the validation rules

```php
User::setRules( array $rules ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array** | \Illuminate\Validation\Factory rules |




---

### validate

Runs validations for the model

```php
User::validate(  ): boolean
```





**Return Value:**

Return true if something fails, false otherwise



---

### fill

Set all attributes. Use AttributeMutators if presented.

```php
User::fill( array $attributes ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** |  |




---

### getAttribute

Get a single attribute

```php
User::getAttribute( string $key ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |


**Return Value:**

Attribute value



---

### getAttributes

Get all attributes

```php
User::getAttributes(  ): array
```







---

### setAttribute

Set a single attribute. Use mutator if presented

```php
User::setAttribute( string $key, mixed $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |
| `$value` | **mixed** |  |




---

### toArray

Alias for getAttributes

```php
User::toArray(  )
```







---

### getPrimaryKey

Gets the primary key

```php
User::getPrimaryKey(  ): string
```







---

### getPrimaryKeyValue

Gets the value of the primary key

```php
User::getPrimaryKeyValue(  ): mixed
```







---

### getLoggedInHostId

Get the Host id where the user is logged in

```php
User::getLoggedInHostId(  ): integer|false
```





**Return Value:**

Returns integer if user is logged on a host. Otherwise returns false



---

### isLoggedIn

Check if user is logged in

```php
User::isLoggedIn(  ): boolean
```







---

### lastLoginTime

Get the time of last login to a host

```php
User::lastLoginTime(  ): integer
```





**Return Value:**

Unix timestamp



---

### lastLogoutTime

Get the time of last logout from a host

```php
User::lastLogoutTime(  ): integer
```





**Return Value:**

Unix timestamp



---

### login

Log user in to a host

```php
User::login( \Pisa\GizmoAPI\Models\HostInterface $host ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$host` | **\Pisa\GizmoAPI\Models\HostInterface** | Host to log in |




---

### logout

Log user out from a host

```php
User::logout(  ): void
```







---

### rename

Renames a user

```php
User::rename( \Pisa\GizmoAPI\Repositories\UserRepositoryInterface $repository, string $newUserName ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$repository` | **\Pisa\GizmoAPI\Repositories\UserRepositoryInterface** | User repository to check whether the new username is available |
| `$newUserName` | **string** | New username |




---

### resetPassword

A shorthand for setPassword('')

```php
User::resetPassword(  ): void
```







---

### setEmail

Change the user email

```php
User::setEmail( \Pisa\GizmoAPI\Repositories\UserRepositoryInterface $repository, string $newEmail ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$repository` | **\Pisa\GizmoAPI\Repositories\UserRepositoryInterface** | User repository to check whether the new email is available |
| `$newEmail` | **string** | New email |




---

### setPassword

Set new password for the user

```php
User::setPassword( string $newPassword ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$newPassword` | **string** | New password |




---

### setUserGroup

Set user to a new user group

```php
User::setUserGroup( integer $groupId ): void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$groupId` | **integer** | New group id |




---

## UserRepository





* Full name: \Pisa\GizmoAPI\Repositories\UserRepository
* Parent class: \Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: \Pisa\GizmoAPI\Repositories\UserRepositoryInterface


### __construct



```php
UserRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$ioc` | **\Pisa\GizmoAPI\Contracts\Container** | Implementation of the ioc container |
| `$client` | **\Pisa\GizmoAPI\Contracts\HttpClient** | Implemention of http client |




---

### all

Get all model instances from repository

```php
UserRepository::all( integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---

### criteriaToFilter



```php
UserRepository::criteriaToFilter( array $criteria,  $caseSensitive = false )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** |  |
| `$caseSensitive` | **** |  |




---

### findBy

Finds model instances by parameters

```php
UserRepository::findBy( array $criteria, boolean $caseSensitive = false, integer $limit = 30, integer $skip, string $orderBy = null ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for. |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false. |
| `$limit` | **integer** | Limit the number of fetched instances. Defaults to 30. |
| `$skip` | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| `$orderBy` | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---

### findOneBy

Find one model entry by parameters

```php
UserRepository::findOneBy( array $criteria, boolean $caseSensitive = false ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$criteria` | **array** | Array of criteria to search for |
| `$caseSensitive` | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---

### get

Get model by id

```php
UserRepository::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---

### has

Check if model entry exists.

```php
UserRepository::has( integer $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** | Id of the model entry. |




---

### make

Make a new model

```php
UserRepository::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

### hasLoginName

Check if user LoginName exists.

```php
UserRepository::hasLoginName( string $loginName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$loginName` | **string** | LoginName of the user |




---

### hasUserEmail

Check if user email exists.

```php
UserRepository::hasUserEmail( string $userEmail ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$userEmail` | **string** | Email of the user |




---

### hasUserName

Check if user username exists.

```php
UserRepository::hasUserName( string $userName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$userName` | **string** | UserName of the user |




---

## ValidationException

Exception when an object validation fails



* Full name: \Pisa\GizmoAPI\Exceptions\ValidationException
* Parent class: \Pisa\GizmoAPI\Exceptions\RequirementException
* This class implements: \Pisa\GizmoAPI\Exceptions\GizmoAPIException




--------
> This document was automatically generated from source code comments on 2016-07-13 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)

> `vendor\bin\phpdoc.bat -d src\ -t docs\ --template="vendor/cvuorinen/phpdoc-markdown-public/data/templates/markdown-public" --title="GizmoAPI"`