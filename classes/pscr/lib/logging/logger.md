***

# logger

Class logger



* Full name: `\pscr\lib\logging\logger`



## Properties


### instance



```php
private static $instance
```



* This property is **static**.


***

### settings



```php
private \pscr\lib\configuration\logger_settings $settings
```






***

### data



```php
private array $data
```






***

## Methods


### __set



```php
public __set( $name,  $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$value` | **** |  |





***

### __get



```php
public __get( $name): mixed|null
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |





***

### _



```php
public static _(): \pscr\lib\logging\logger
```



* This method is **static**.








***

### __construct

logger constructor.

```php
private __construct(): mixed
```












***

### get_log_string



```php
public get_log_string( $array): string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$array` | **** |  |





***

### info



```php
public info( $sender, mixed $params): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sender` | **** |  |
| `$params` | **mixed** |  |





***

### warn



```php
public warn( $sender, mixed $params): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sender` | **** |  |
| `$params` | **mixed** |  |





***

### error



```php
public error( $sender, mixed $params): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sender` | **** |  |
| `$params` | **mixed** |  |





***


***
> Automatically generated on 2024-02-29
