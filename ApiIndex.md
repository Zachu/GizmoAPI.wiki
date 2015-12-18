# API Index

## Table of Contents

* [GuzzleClientAdapter](#guzzleclientadapter)
    * [__construct](#__construct)
    * [delete](#delete)
    * [get](#get)
    * [post](#post)
    * [put](#put)
    * [request](#request)
* [GuzzleResponseAdapter](#guzzleresponseadapter)
    * [__construct](#__construct-1)
    * [getHeaders](#getheaders)
    * [getBody](#getbody)
    * [getString](#getstring)
    * [getJson](#getjson)
    * [getStatusCode](#getstatuscode)
    * [getReasonPhrase](#getreasonphrase)
    * [getType](#gettype)
    * [__toString](#__tostring)
    * [assertArray](#assertarray)
    * [assertBoolean](#assertboolean)
    * [assertEmpty](#assertempty)
    * [assertInteger](#assertinteger)
    * [assertTime](#asserttime)
    * [assertString](#assertstring)
    * [assertStatusCodes](#assertstatuscodes)
* [IlluminateContainerAdapter](#illuminatecontaineradapter)
    * [__construct](#__construct-2)
    * [bind](#bind)
    * [make](#make)
    * [singleton](#singleton)
* [Gizmo](#gizmo)
    * [__construct](#__construct-3)
    * [getConfig](#getconfig)
    * [setConfig](#setconfig)
    * [__get](#__get)
    * [hasRepository](#hasrepository)
    * [getRepository](#getrepository)
* [Host](#host)
    * [UINotify](#uinotify)
    * [createProcess](#createprocess)
    * [delete](#delete-1)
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
    * [userLogout](#userlogout)
    * [__construct](#__construct-4)
    * [exists](#exists)
    * [getInvalid](#getinvalid)
    * [getValidator](#getvalidator)
    * [getRules](#getrules)
    * [setRules](#setrules)
    * [mergeRules](#mergerules)
    * [isSaved](#issaved)
    * [validate](#validate)
    * [isValid](#isvalid)
    * [load](#load)
    * [save](#save)
    * [fill](#fill)
    * [getAttributes](#getattributes)
    * [getAttribute](#getattribute)
    * [setAttribute](#setattribute)
    * [toArray](#toarray)
    * [getPrimaryKeyValue](#getprimarykeyvalue)
    * [getPrimaryKey](#getprimarykey)
* [News](#news)
    * [delete](#delete-2)
    * [__construct](#__construct-5)
    * [exists](#exists-1)
    * [getInvalid](#getinvalid-1)
    * [getValidator](#getvalidator-1)
    * [getRules](#getrules-1)
    * [setRules](#setrules-1)
    * [mergeRules](#mergerules-1)
    * [isSaved](#issaved-1)
    * [validate](#validate-1)
    * [isValid](#isvalid-1)
    * [load](#load-1)
    * [save](#save-1)
    * [fill](#fill-1)
    * [getAttributes](#getattributes-1)
    * [getAttribute](#getattribute-1)
    * [setAttribute](#setattribute-1)
    * [toArray](#toarray-1)
    * [getPrimaryKeyValue](#getprimarykeyvalue-1)
    * [getPrimaryKey](#getprimarykey-1)
* [User](#user)
    * [delete](#delete-3)
    * [getLoggedInHostId](#getloggedinhostid)
    * [isLoggedIn](#isloggedin)
    * [lastLoginTime](#lastlogintime)
    * [lastLogoutTime](#lastlogouttime)
    * [login](#login)
    * [logout](#logout)
    * [rename](#rename)
    * [save](#save-2)
    * [setEmail](#setemail)
    * [setPassword](#setpassword)
    * [setUserGroup](#setusergroup)
    * [__construct](#__construct-6)
    * [exists](#exists-2)
    * [getInvalid](#getinvalid-2)
    * [getValidator](#getvalidator-2)
    * [getRules](#getrules-2)
    * [setRules](#setrules-2)
    * [mergeRules](#mergerules-2)
    * [isSaved](#issaved-2)
    * [validate](#validate-2)
    * [isValid](#isvalid-2)
    * [load](#load-2)
    * [fill](#fill-2)
    * [getAttributes](#getattributes-2)
    * [getAttribute](#getattribute-2)
    * [setAttribute](#setattribute-2)
    * [toArray](#toarray-2)
    * [getPrimaryKeyValue](#getprimarykeyvalue-2)
    * [getPrimaryKey](#getprimarykey-2)
* [HostRepository](#hostrepository)
    * [all](#all)
    * [findBy](#findby)
    * [findOneBy](#findoneby)
    * [get](#get-1)
    * [getByNumber](#getbynumber)
    * [has](#has)
    * [__construct](#__construct-7)
    * [criteriaToFilter](#criteriatofilter)
    * [fqnModel](#fqnmodel)
    * [make](#make-1)
* [NewsRepository](#newsrepository)
    * [all](#all-1)
    * [findBy](#findby-1)
    * [findOneBy](#findoneby-1)
    * [get](#get-2)
    * [has](#has-1)
    * [__construct](#__construct-8)
    * [criteriaToFilter](#criteriatofilter-1)
    * [fqnModel](#fqnmodel-1)
    * [make](#make-2)
* [ServiceRepository](#servicerepository)
    * [__construct](#__construct-9)
    * [getTime](#gettime)
    * [stop](#stop)
    * [restart](#restart)
    * [getStatus](#getstatus)
    * [getVersion](#getversion)
    * [getModule](#getmodule)
    * [getLicense](#getlicense)
    * [getHardwareId](#gethardwareid)
    * [getSettings](#getsettings)
* [SessionRepository](#sessionrepository)
    * [__construct](#__construct-10)
    * [all](#all-2)
    * [findActiveBy](#findactiveby)
    * [findActiveInfosBy](#findactiveinfosby)
    * [findBy](#findby-2)
    * [findOneActiveBy](#findoneactiveby)
    * [findOneActiveInfosBy](#findoneactiveinfosby)
    * [findOneBy](#findoneby-2)
    * [get](#get-3)
    * [getActive](#getactive)
    * [getActiveInfos](#getactiveinfos)
    * [has](#has-2)
    * [make](#make-3)
    * [criteriaToFilter](#criteriatofilter-2)
    * [fqnModel](#fqnmodel-2)
* [UserRepository](#userrepository)
    * [all](#all-3)
    * [findBy](#findby-3)
    * [findOneBy](#findoneby-3)
    * [get](#get-4)
    * [has](#has-3)
    * [hasLoginName](#hasloginname)
    * [hasUserEmail](#hasuseremail)
    * [hasUserName](#hasusername)
    * [__construct](#__construct-11)
    * [criteriaToFilter](#criteriatofilter-3)
    * [fqnModel](#fqnmodel-3)
    * [make](#make-4)

## GuzzleClientAdapter





* Full name: Pisa\GizmoAPI\Adapters\GuzzleClientAdapter
* This class implements: Pisa\GizmoAPI\Contracts\HttpClient





### __construct

Create a new response

```php
GuzzleClientAdapter::__construct( \GuzzleHttp\ClientInterface|null $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $client | **\GuzzleHttp\ClientInterface&#124;null** | If no client is given, one is created automatically |




---


### delete

Perform a HTTP DELETE request

```php
GuzzleClientAdapter::delete( string $url, array $parameters, array $options )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $url | **string** |  |
| $parameters | **array** |  |
| $options | **array** |  |




---


### get

Perform a HTTP GET request

```php
GuzzleClientAdapter::get( string $url, array $parameters, array $options )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $url | **string** |  |
| $parameters | **array** |  |
| $options | **array** |  |




---


### post

Perform a HTTP POST request

```php
GuzzleClientAdapter::post( string $url, array $parameters, array $options )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $url | **string** |  |
| $parameters | **array** |  |
| $options | **array** |  |




---


### put

Perform a HTTP PUT request

```php
GuzzleClientAdapter::put( string $url, array $parameters, array $options )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $url | **string** |  |
| $parameters | **array** |  |
| $options | **array** |  |




---


### request

Perform a custom HTTP request

```php
GuzzleClientAdapter::request( string $method, string $url, array $parameters, array $options ): \Pisa\GizmoAPI\Adapters\GuzzleResponseAdapter
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $method | **string** |  |
| $url | **string** |  |
| $parameters | **array** |  |
| $options | **array** |  |




---

## GuzzleResponseAdapter





* Full name: Pisa\GizmoAPI\Adapters\GuzzleResponseAdapter
* This class implements: Pisa\GizmoAPI\Contracts\HttpResponse





### __construct



```php
GuzzleResponseAdapter::__construct( \GuzzleHttp\Psr7\Response $response )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $response | **\GuzzleHttp\Psr7\Response** |  |




---


### getHeaders

Get the response headers

```php
GuzzleResponseAdapter::getHeaders(  )
```








---


### getBody

Gets the response body

```php
GuzzleResponseAdapter::getBody( boolean $autodetect )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $autodetect | **boolean** |  |




---


### getString

Get the body as a string

```php
GuzzleResponseAdapter::getString(  )
```








---


### getJson

Get JSON body

```php
GuzzleResponseAdapter::getJson(  )
```








---


### getStatusCode

Get the http status code

```php
GuzzleResponseAdapter::getStatusCode(  )
```








---


### getReasonPhrase

Get the reason phrase for the according status code

```php
GuzzleResponseAdapter::getReasonPhrase(  )
```








---


### getType

Get the content type

```php
GuzzleResponseAdapter::getType(  )
```








---


### __toString



```php
GuzzleResponseAdapter::__toString(  )
```








---


### assertArray

Check that http response body was an array.

```php
GuzzleResponseAdapter::assertArray(  )
```








---


### assertBoolean

Check that http response body was a boolean.

```php
GuzzleResponseAdapter::assertBoolean(  )
```








---


### assertEmpty

Check that http response body was empty.

```php
GuzzleResponseAdapter::assertEmpty(  )
```








---


### assertInteger

Check that http response body was an integer.

```php
GuzzleResponseAdapter::assertInteger(  )
```








---


### assertTime

Check that http response body is a time

```php
GuzzleResponseAdapter::assertTime(  )
```








---


### assertString

Check that http response body was string.

```php
GuzzleResponseAdapter::assertString(  )
```








---


### assertStatusCodes

Check that http response status codes match the codes we are expecting for.

```php
GuzzleResponseAdapter::assertStatusCodes( integer|array $statusCodes )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $statusCodes | **integer&#124;array** |  |




---

## IlluminateContainerAdapter

Illuminate Container Adapter



* Full name: Pisa\GizmoAPI\Adapters\IlluminateContainerAdapter
* This class implements: Pisa\GizmoAPI\Contracts\Container





### __construct

Create a container

```php
IlluminateContainerAdapter::__construct( \Illuminate\Contracts\Container\Container|null $container )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $container | **\Illuminate\Contracts\Container\Container&#124;null** | If no container is given, one is created automatically |




---


### bind

Register a binding with the container

```php
IlluminateContainerAdapter::bind( string|array $abstract, \Closure|string|null $concrete, boolean $shared )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $abstract | **string&#124;array** |  |
| $concrete | **\Closure&#124;string&#124;null** |  |
| $shared | **boolean** |  |




---


### make

Resolve a binding.

```php
IlluminateContainerAdapter::make( string $abstract, array $parameters )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $abstract | **string** |  |
| $parameters | **array** |  |




---


### singleton

Register a shared binding with the container

```php
IlluminateContainerAdapter::singleton( string|array $abstract, \Closure|string|null $concrete )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $abstract | **string&#124;array** |  |
| $concrete | **\Closure&#124;string&#124;null** |  |




---

## Gizmo





* Full name: Pisa\GizmoAPI\Gizmo






### __construct



```php
Gizmo::__construct( array $config, \Pisa\GizmoAPI\Contracts\Container $ioc )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $config | **array** |  |
| $ioc | **\Pisa\GizmoAPI\Contracts\Container** |  |




---


### getConfig



```php
Gizmo::getConfig( $name )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $name | **** |  |




---


### setConfig



```php
Gizmo::setConfig( $name, $value )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $name | **** |  |
| $value | **** |  |




---


### __get



```php
Gizmo::__get( $name )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $name | **** |  |




---


### hasRepository



```php
Gizmo::hasRepository( $name )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $name | **** |  |




---


### getRepository



```php
Gizmo::getRepository( $name )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $name | **** |  |




---

## Host





* Full name: Pisa\GizmoAPI\Models\Host
* Parent class: Pisa\GizmoAPI\Models\BaseModel
* This class implements: Pisa\GizmoAPI\Models\HostInterface





### UINotify

Send a message dialog to host

```php
Host::UINotify( string $message, array $parameters ): boolean
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $message | **string** |  |
| $parameters | **array** |  |


**Return Value:**

If ShowDialog is set to true, returns true if user clicks ok, false if user clicks cancel.


**See Also:**

* \Pisa\GizmoAPI\Models\$this-&gt;defaultParameters - for parameters to modify

---


### createProcess

Example:
<code>
$this->createProcess(['FileName' => 'C:\Start.bat']);
</code>

```php
Host::createProcess( array $startInfo ): integer
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $startInfo | **array** |  |


**Return Value:**

Returns the process id.



---


### delete

Delete the model

```php
HostInterface::delete(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining.



---


### getLastUserLoginTime

Get the time of last user login

```php
Host::getLastUserLoginTime(  )
```








---


### getLastUserLogoutTime

Get the time of last user logout

```php
Host::getLastUserLogoutTime(  )
```








---


### getProcess

Get a single process by its id

```php
Host::getProcess( integer $processId )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $processId | **integer** |  |




---


### getProcesses

Get all processes running on the host

```php
Host::getProcesses( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, string $orderBy )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** |  |
| $caseSensitive | **boolean** |  |
| $limit | **integer** |  |
| $skip | **integer** |  |
| $orderBy | **string** |  |




---


### getProcessesByName

Get all processes running on the host filtered by process name

```php
Host::getProcessesByName( string $processName )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $processName | **string** |  |




---


### isFree

Checks if the host is free

```php
Host::isFree(  )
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
| $isLocked | **boolean** |  |




---


### setOrderState

Set the host order state

```php
Host::setOrderState( $isOutOfOrder ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $isOutOfOrder | **** |  |




---


### setSecurityState

Set the host security state

```php
Host::setSecurityState( boolean $isEnabled ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $isEnabled | **boolean** |  |




---


### terminateProcess

Terminate processes

```php
Host::terminateProcess( array $killInfo )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $killInfo | **array** |  |




---


### userLogout

Logs user out from the host

```php
Host::userLogout(  )
```








---


### __construct

Make a new model instance

```php
Host::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, array $attributes )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| $validatorFactory | **\Illuminate\Contracts\Validation\Factory** |  |
| $attributes | **array** | Attributes to initialize |




---


### exists

Check if model exists (has a primary key)

```php
HostInterface::exists(  ): boolean
```








---


### getInvalid

Return attributes that doesn't pass the validator

```php
HostInterface::getInvalid(  ): array
```








---


### getValidator

Return the validator instance

```php
HostInterface::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```








---


### getRules

Returns the current validation rules

```php
HostInterface::getRules(  ): array
```






**Return Value:**

of \Illuminate\Validation\Factory rules



---


### setRules

Set the validation rules

```php
HostInterface::setRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### mergeRules

Merge new rules to the current validation rules

```php
HostInterface::mergeRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### isSaved

Check if model has saved all the changes

```php
HostInterface::isSaved(  ): boolean
```








---


### validate



```php
Host::validate(  )
```








---


### isValid

Check that the model passes validation rules

```php
HostInterface::isValid(  ): boolean
```








---


### load

Load model attributes and mark them as saved.

```php
HostInterface::load( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes to be loaded |




---


### save

Create or update the model

```php
HostInterface::save(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining



---


### fill

Set all attributes. Use AttributeMutators if presented.

```php
HostInterface::fill( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** |  |




---


### getAttributes

Get all attributes

```php
HostInterface::getAttributes(  ): array
```








---


### getAttribute

Get a single attribute

```php
HostInterface::getAttribute( string $key ): mixed
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |


**Return Value:**

Attribute value



---


### setAttribute

Set a single attribute. Use mutator if presented

```php
HostInterface::setAttribute( string $key, mixed $value )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |
| $value | **mixed** |  |




---


### toArray

Alias for getAttributes

```php
HostInterface::toArray(  )
```








---


### getPrimaryKeyValue

Gets the value of the primary key

```php
HostInterface::getPrimaryKeyValue(  ): mixed
```








---


### getPrimaryKey

Gets the primary key

```php
HostInterface::getPrimaryKey(  ): string
```








---

## News





* Full name: Pisa\GizmoAPI\Models\News
* Parent class: Pisa\GizmoAPI\Models\BaseModel
* This class implements: Pisa\GizmoAPI\Models\NewsInterface





### delete

Delete the model

```php
NewsInterface::delete(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining.



---


### __construct

Make a new model instance

```php
News::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, array $attributes )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| $validatorFactory | **\Illuminate\Contracts\Validation\Factory** |  |
| $attributes | **array** | Attributes to initialize |




---


### exists

Check if model exists (has a primary key)

```php
NewsInterface::exists(  ): boolean
```








---


### getInvalid

Return attributes that doesn't pass the validator

```php
NewsInterface::getInvalid(  ): array
```








---


### getValidator

Return the validator instance

```php
NewsInterface::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```








---


### getRules

Returns the current validation rules

```php
NewsInterface::getRules(  ): array
```






**Return Value:**

of \Illuminate\Validation\Factory rules



---


### setRules

Set the validation rules

```php
NewsInterface::setRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### mergeRules

Merge new rules to the current validation rules

```php
NewsInterface::mergeRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### isSaved

Check if model has saved all the changes

```php
NewsInterface::isSaved(  ): boolean
```








---


### validate



```php
News::validate(  )
```








---


### isValid

Check that the model passes validation rules

```php
NewsInterface::isValid(  ): boolean
```








---


### load

Load model attributes and mark them as saved.

```php
NewsInterface::load( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes to be loaded |




---


### save

Create or update the model

```php
NewsInterface::save(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining



---


### fill

Set all attributes. Use AttributeMutators if presented.

```php
NewsInterface::fill( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** |  |




---


### getAttributes

Get all attributes

```php
NewsInterface::getAttributes(  ): array
```








---


### getAttribute

Get a single attribute

```php
NewsInterface::getAttribute( string $key ): mixed
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |


**Return Value:**

Attribute value



---


### setAttribute

Set a single attribute. Use mutator if presented

```php
NewsInterface::setAttribute( string $key, mixed $value )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |
| $value | **mixed** |  |




---


### toArray

Alias for getAttributes

```php
NewsInterface::toArray(  )
```








---


### getPrimaryKeyValue

Gets the value of the primary key

```php
NewsInterface::getPrimaryKeyValue(  ): mixed
```








---


### getPrimaryKey

Gets the primary key

```php
NewsInterface::getPrimaryKey(  ): string
```








---

## User





* Full name: Pisa\GizmoAPI\Models\User
* Parent class: Pisa\GizmoAPI\Models\BaseModel
* This class implements: Pisa\GizmoAPI\Models\UserInterface





### delete

Delete the model

```php
UserInterface::delete(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining.



---


### getLoggedInHostId

Get the Host id where the user is logged in

```php
User::getLoggedInHostId(  )
```








---


### isLoggedIn

Check if user is logged in

```php
User::isLoggedIn(  )
```








---


### lastLoginTime

Get the time of last login to a host

```php
User::lastLoginTime(  )
```








---


### lastLogoutTime

Get the time of last logout from a host

```php
User::lastLogoutTime(  )
```








---


### login

Log user in to a host

```php
User::login( \Pisa\GizmoAPI\Models\HostInterface $host ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $host | **\Pisa\GizmoAPI\Models\HostInterface** |  |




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
| $repository | **\Pisa\GizmoAPI\Repositories\UserRepositoryInterface** |  |
| $newUserName | **string** |  |




---


### save

Create or update the model

```php
UserInterface::save(  ): \Pisa\GizmoAPI\Models\BaseModel
```






**Return Value:**

Return $this for chaining



---


### setEmail

Change the user email

```php
User::setEmail( \Pisa\GizmoAPI\Repositories\UserRepositoryInterface $repository, string $newEmail ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $repository | **\Pisa\GizmoAPI\Repositories\UserRepositoryInterface** |  |
| $newEmail | **string** |  |




---


### setPassword

Set new password for the user

```php
User::setPassword( string $newPassword ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $newPassword | **string** |  |




---


### setUserGroup

Set user to a new user group

```php
User::setUserGroup( integer $groupId ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $groupId | **integer** |  |




---


### __construct

Make a new model instance

```php
User::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client, \Illuminate\Contracts\Validation\Factory $validatorFactory, array $attributes )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** | HTTP client |
| $validatorFactory | **\Illuminate\Contracts\Validation\Factory** |  |
| $attributes | **array** | Attributes to initialize |




---


### exists

Check if model exists (has a primary key)

```php
UserInterface::exists(  ): boolean
```








---


### getInvalid

Return attributes that doesn't pass the validator

```php
UserInterface::getInvalid(  ): array
```








---


### getValidator

Return the validator instance

```php
UserInterface::getValidator(  ): \Illuminate\Contracts\Validation\Validator
```








---


### getRules

Returns the current validation rules

```php
UserInterface::getRules(  ): array
```






**Return Value:**

of \Illuminate\Validation\Factory rules



---


### setRules

Set the validation rules

```php
UserInterface::setRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### mergeRules

Merge new rules to the current validation rules

```php
UserInterface::mergeRules( array $rules ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $rules | **array** | \Illuminate\Validation\Factory rules |




---


### isSaved

Check if model has saved all the changes

```php
UserInterface::isSaved(  ): boolean
```








---


### validate



```php
User::validate(  )
```








---


### isValid

Check that the model passes validation rules

```php
UserInterface::isValid(  ): boolean
```








---


### load

Load model attributes and mark them as saved.

```php
UserInterface::load( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes to be loaded |




---


### fill

Set all attributes. Use AttributeMutators if presented.

```php
UserInterface::fill( array $attributes ): void
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** |  |




---


### getAttributes

Get all attributes

```php
UserInterface::getAttributes(  ): array
```








---


### getAttribute

Get a single attribute

```php
UserInterface::getAttribute( string $key ): mixed
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |


**Return Value:**

Attribute value



---


### setAttribute

Set a single attribute. Use mutator if presented

```php
UserInterface::setAttribute( string $key, mixed $value )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $key | **string** |  |
| $value | **mixed** |  |




---


### toArray

Alias for getAttributes

```php
UserInterface::toArray(  )
```








---


### getPrimaryKeyValue

Gets the value of the primary key

```php
UserInterface::getPrimaryKeyValue(  ): mixed
```








---


### getPrimaryKey

Gets the primary key

```php
UserInterface::getPrimaryKey(  ): string
```








---

## HostRepository





* Full name: Pisa\GizmoAPI\Repositories\HostRepository
* Parent class: Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: Pisa\GizmoAPI\Repositories\HostRepositoryInterface





### all

Get all model instances from repository

```php
HostRepositoryInterface::all( integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---


### findBy

Finds model instances by parameters

```php
HostRepositoryInterface::findBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for. |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false. |
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---


### findOneBy

Find one model entry by parameters

```php
HostRepositoryInterface::findOneBy( array $criteria, boolean $caseSensitive ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---


### get

Get model by id

```php
HostRepositoryInterface::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---


### getByNumber

Gets hosts by number

```php
HostRepository::getByNumber( integer $hostNumber )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $hostNumber | **integer** |  |




---


### has

Check if model entry exists.

```php
HostRepositoryInterface::has( integer $id ): boolean
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |




---


### __construct



```php
HostRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $ioc | **\Pisa\GizmoAPI\Contracts\Container** |  |
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** |  |




---


### criteriaToFilter

Turn array of criteria into an OData filter

```php
HostRepository::criteriaToFilter( array $criteria, boolean $caseSensitive ): string
```



* This method is **static**.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria |
| $caseSensitive | **boolean** | Is the search supposed to be case sensitive. Defaults to false. |


**Return Value:**

Returns string to be put on the OData $filter



---


### fqnModel

Return the fully qualified model name.

```php
HostRepository::fqnModel(  ): string
```






**Return Value:**

Fully qualified name



---


### make

Make a new model

```php
HostRepositoryInterface::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

## NewsRepository





* Full name: Pisa\GizmoAPI\Repositories\NewsRepository
* Parent class: Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: Pisa\GizmoAPI\Repositories\NewsRepositoryInterface





### all

Get all model instances from repository

```php
NewsRepositoryInterface::all( integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---


### findBy

Finds model instances by parameters

```php
NewsRepositoryInterface::findBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for. |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false. |
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---


### findOneBy

Find one model entry by parameters

```php
NewsRepositoryInterface::findOneBy( array $criteria, boolean $caseSensitive ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---


### get

Get model by id

```php
NewsRepositoryInterface::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---


### has

Check if model entry exists.

```php
NewsRepositoryInterface::has( integer $id ): boolean
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |




---


### __construct



```php
NewsRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $ioc | **\Pisa\GizmoAPI\Contracts\Container** |  |
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** |  |




---


### criteriaToFilter

Turn array of criteria into an OData filter

```php
NewsRepository::criteriaToFilter( array $criteria, boolean $caseSensitive ): string
```



* This method is **static**.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria |
| $caseSensitive | **boolean** | Is the search supposed to be case sensitive. Defaults to false. |


**Return Value:**

Returns string to be put on the OData $filter



---


### fqnModel

Return the fully qualified model name.

```php
NewsRepository::fqnModel(  ): string
```






**Return Value:**

Fully qualified name



---


### make

Make a new model

```php
NewsRepositoryInterface::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---

## ServiceRepository





* Full name: Pisa\GizmoAPI\Repositories\ServiceRepository
* This class implements: Pisa\GizmoAPI\Repositories\ServiceRepositoryInterface





### __construct



```php
ServiceRepository::__construct( \Pisa\GizmoAPI\Contracts\HttpClient $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** |  |




---


### getTime

Returns current system time.

```php
ServiceRepository::getTime(  )
```








---


### stop

Stops the service

```php
ServiceRepository::stop(  )
```








---


### restart

Restarts the service

```php
ServiceRepository::restart(  )
```








---


### getStatus

Returns status of the service

```php
ServiceRepository::getStatus(  )
```








---


### getVersion

Returns the service version

```php
ServiceRepository::getVersion(  )
```








---


### getModule

Returns the service module information

```php
ServiceRepository::getModule(  )
```








---


### getLicense

Returns license information

```php
ServiceRepository::getLicense(  )
```








---


### getHardwareId

Returns hardware id

```php
ServiceRepository::getHardwareId(  )
```








---


### getSettings

Returns the service settings

```php
ServiceRepository::getSettings(  )
```








---

## SessionRepository





* Full name: Pisa\GizmoAPI\Repositories\SessionRepository
* Parent class: Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: Pisa\GizmoAPI\Repositories\SessionRepositoryInterface





### __construct



```php
SessionRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $ioc | **\Pisa\GizmoAPI\Contracts\Container** |  |
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** |  |




---


### all

Get all model instances from repository

```php
SessionRepositoryInterface::all( integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---


### findActiveBy

Finds active sessions by criteria

```php
SessionRepository::findActiveBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, $orderBy )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** |  |
| $caseSensitive | **boolean** |  |
| $limit | **integer** |  |
| $skip | **integer** |  |
| $orderBy | **** |  |




---


### findActiveInfosBy

Find active sessions with additional information by criteria

```php
SessionRepository::findActiveInfosBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, $orderBy )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** |  |
| $caseSensitive | **boolean** |  |
| $limit | **integer** |  |
| $skip | **integer** |  |
| $orderBy | **** |  |




---


### findBy

Finds model instances by parameters

```php
SessionRepositoryInterface::findBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for. |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false. |
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---


### findOneActiveBy

Finds one active session by criteria

```php
SessionRepository::findOneActiveBy( array $criteria, boolean $caseSensitive )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** |  |
| $caseSensitive | **boolean** |  |




---


### findOneActiveInfosBy

Find one active session with additional information by criteria

```php
SessionRepository::findOneActiveInfosBy( array $criteria, boolean $caseSensitive )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** |  |
| $caseSensitive | **boolean** |  |




---


### findOneBy

Find one model entry by parameters

```php
SessionRepositoryInterface::findOneBy( array $criteria, boolean $caseSensitive ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---


### get

Get model by id

```php
SessionRepositoryInterface::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---


### getActive

Get all active sessions

```php
SessionRepository::getActive( $limit, $skip, $orderBy )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **** |  |
| $skip | **** |  |
| $orderBy | **** |  |




---


### getActiveInfos

Get all active sessions and additional information

```php
SessionRepository::getActiveInfos( $limit, $skip, $orderBy )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **** |  |
| $skip | **** |  |
| $orderBy | **** |  |




---


### has

Check if model entry exists.

```php
SessionRepositoryInterface::has( integer $id ): boolean
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |




---


### make

Make a new model

```php
SessionRepositoryInterface::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---


### criteriaToFilter

Turn array of criteria into an OData filter

```php
SessionRepository::criteriaToFilter( array $criteria, boolean $caseSensitive ): string
```



* This method is **static**.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria |
| $caseSensitive | **boolean** | Is the search supposed to be case sensitive. Defaults to false. |


**Return Value:**

Returns string to be put on the OData $filter



---


### fqnModel

Return the fully qualified model name.

```php
SessionRepository::fqnModel(  ): string
```






**Return Value:**

Fully qualified name



---

## UserRepository





* Full name: Pisa\GizmoAPI\Repositories\UserRepository
* Parent class: Pisa\GizmoAPI\Repositories\BaseRepository
* This class implements: Pisa\GizmoAPI\Repositories\UserRepositoryInterface





### all

Get all model instances from repository

```php
UserRepositoryInterface::all( integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances.



---


### findBy

Finds model instances by parameters

```php
UserRepositoryInterface::findBy( array $criteria, boolean $caseSensitive, integer $limit, integer $skip, string $orderBy ): array
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for. |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false. |
| $limit | **integer** | Limit the number of fetched instances. Defaults to 30. |
| $skip | **integer** | Skip number of instances (i.e. fetch the next page). Defaults to 0. |
| $orderBy | **string** | Column to order the results with. |


**Return Value:**

Returns array of model instances. Throws Exception on error.



---


### findOneBy

Find one model entry by parameters

```php
UserRepositoryInterface::findOneBy( array $criteria, boolean $caseSensitive ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria to search for |
| $caseSensitive | **boolean** | Search for case sensitive parameters. Defaults to false |


**Return Value:**

Returns the first model entry found on current criteria. Returns null if none is found. Throws Exception on error.



---


### get

Get model by id

```php
UserRepositoryInterface::get( integer $id ): \Pisa\GizmoAPI\Repositories\Model|null
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |


**Return Value:**

Returns model. If no model is found, returns null. Throws Exception on error.



---


### has

Check if model entry exists.

```php
UserRepositoryInterface::has( integer $id ): boolean
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $id | **integer** | Id of the model entry. |




---


### hasLoginName

Check if user LoginName exists.

```php
UserRepository::hasLoginName( string $loginName )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $loginName | **string** |  |




---


### hasUserEmail

Check if user email exists.

```php
UserRepository::hasUserEmail( string $userEmail )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $userEmail | **string** |  |




---


### hasUserName

Check if user username exists.

```php
UserRepository::hasUserName( string $userName )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $userName | **string** |  |




---


### __construct



```php
UserRepository::__construct( \Pisa\GizmoAPI\Contracts\Container $ioc, \Pisa\GizmoAPI\Contracts\HttpClient $client )
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $ioc | **\Pisa\GizmoAPI\Contracts\Container** |  |
| $client | **\Pisa\GizmoAPI\Contracts\HttpClient** |  |




---


### criteriaToFilter

Turn array of criteria into an OData filter

```php
UserRepository::criteriaToFilter( array $criteria, boolean $caseSensitive ): string
```



* This method is **static**.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $criteria | **array** | Array of criteria |
| $caseSensitive | **boolean** | Is the search supposed to be case sensitive. Defaults to false. |


**Return Value:**

Returns string to be put on the OData $filter



---


### fqnModel

Return the fully qualified model name.

```php
UserRepository::fqnModel(  ): string
```






**Return Value:**

Fully qualified name



---


### make

Make a new model

```php
UserRepositoryInterface::make( array $attributes ): \Pisa\GizmoAPI\Repositories\Model
```





**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| $attributes | **array** | Attributes for the model to be made |


**Return Value:**

Returns model.



---


--------
> This document was automatically generated from source code comments on 2015-12-18 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-md](https://github.com/cvuorinen/phpdoc-md)
