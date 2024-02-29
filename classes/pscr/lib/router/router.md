***

# router

Class router



* Full name: `\pscr\lib\router\router`
* This class implements:
[`\pscr\lib\model\i_router`](../model/i_router.md)



## Properties


### instance



```php
private static $instance
```



* This property is **static**.


***

### settings



```php
private \pscr\lib\configuration\router_settings $settings
```






***

### renderer



```php
private $renderer
```






***

### parent



```php
private $parent
```






***

### selected_route



```php
private $selected_route
```






***

### request



```php
private $request
```






***

## Methods


### _



```php
public static _(): \pscr\lib\router\router
```



* This method is **static**.








***

### __construct

router constructor.

```php
private __construct(string $routes_file = PSCR_PROJECT_ROOT . &#039;./settings/routes.ini&#039;): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$routes_file` | **string** |  |





***

### set_parent



```php
private set_parent( $router): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$router` | **** |  |





***

### set_selected



```php
private set_selected( $route): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$route` | **** |  |





***

### get_selected_route_entry_file_name



```php
public get_selected_route_entry_file_name(): string
```












***

### get_selected_route_entry_class_name



```php
public get_selected_route_entry_class_name(): mixed
```












***

### get_selected_route_entry_path_name



```php
public get_selected_route_entry_path_name(): string
```












***

### get_selected_route_match



```php
public get_selected_route_match(): mixed
```












***

### get_selected_route



```php
public get_selected_route(): mixed
```












***

### get_selected_route_content_type



```php
public get_selected_route_content_type(): mixed
```












***

### create_renderer



```php
private create_renderer( $renderer): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$renderer` | **** |  |





***

### get_renderer



```php
public get_renderer(): mixed
```












***

### get_route



```php
public get_route( $uri): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$uri` | **** |  |




**Throws:**

- [`invalid_argument_exception`](../exceptions/invalid_argument_exception.md)

- [`route_not_found_exception`](../exceptions/route_not_found_exception.md)



***


***
> Automatically generated on 2024-02-29
