***

# response

Class response



* Full name: `\pscr\lib\http\response`



## Properties


### headers



```php
private array $headers
```






***

### request



```php
private $request
```






***

### response_body



```php
private $response_body
```






***

## Methods


### __construct

response constructor.

```php
public __construct( $request): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **** |  |





***

### set_header



```php
public set_header( $key,  $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |
| `$value` | **** |  |





***

### send_to_client



```php
public send_to_client(): mixed
```












***

### send_headers_to_client



```php
public send_headers_to_client(): mixed
```












***

### set_response_body



```php
public set_response_body( $content): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **** |  |





***

### get_headers



```php
public get_headers(): array
```












***

### get_body



```php
public get_body(): mixed
```












***

### add_redirect



```php
public add_redirect(mixed $location, mixed $permanent = false): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$location` | **mixed** |  |
| `$permanent` | **mixed** |  |





***

### get_header



```php
public get_header(mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |





***

### enable_error_response



```php
public enable_error_response(): mixed
```












***

### enable_not_found_response



```php
public enable_not_found_response(): mixed
```












***


***
> Automatically generated on 2024-02-29
