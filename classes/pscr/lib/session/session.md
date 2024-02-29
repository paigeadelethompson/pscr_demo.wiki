***

# session





* Full name: `\pscr\lib\session\session`



## Properties


### cookies



```php
private $cookies
```






***

### backend



```php
private $backend
```






***

### settings



```php
private $settings
```






***

### instance



```php
private static $instance
```



* This property is **static**.


***

## Methods


### _



```php
public static _(): mixed
```



* This method is **static**.








***

### __get



```php
public __get(mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |





***

### __set



```php
public __set(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### __construct



```php
private __construct(): mixed
```












***

### send_cookies_to_client



```php
public send_cookies_to_client(): mixed
```












***

### authenticated



```php
public authenticated(): mixed
```












***

### set_authenticated



```php
public set_authenticated(): mixed
```












***

### unauthenticated_one_way_encrypt



```php
public unauthenticated_one_way_encrypt(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### unauthenticated_two_way_encrypt



```php
public unauthenticated_two_way_encrypt(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### one_way_encrypt



```php
public one_way_encrypt(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### verify_one_way_hash



```php
public verify_one_way_hash(mixed $value, mixed $hash): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |
| `$hash` | **mixed** |  |





***

### two_way_encrypt



```php
public two_way_encrypt(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### set_private_key



```php
public set_private_key(mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |





***

### set_public_key



```php
public set_public_key(mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |





***

### generate_two_way_key_pair



```php
public generate_two_way_key_pair(): mixed
```












***

### unauthenticated_decrypt



```php
public unauthenticated_decrypt(mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |





***

### decrypt



```php
public decrypt(mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |





***

### _decrypt



```php
private _decrypt(mixed $encrpytion_key, mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$encrpytion_key` | **mixed** |  |
| `$key` | **mixed** |  |





***

### _one_way_encrypt



```php
private _one_way_encrypt(mixed $key, mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |





***

### close



```php
public close(): mixed
```












***


***
> Automatically generated on 2024-02-29
