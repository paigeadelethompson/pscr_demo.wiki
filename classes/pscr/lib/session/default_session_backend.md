***

# default_session_backend





* Full name: `\pscr\lib\session\default_session_backend`
* This class implements:
[`\pscr\lib\model\i_session_backend`](../model/i_session_backend.md)




## Methods


### __construct



```php
public __construct(): mixed
```












***

### delete



```php
public delete(mixed $session_id): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$session_id` | **mixed** |  |





***

### store



```php
public store(mixed $session_id, mixed $key, mixed $data): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$session_id` | **mixed** |  |
| `$key` | **mixed** |  |
| `$data` | **mixed** |  |





***

### retrieve



```php
public retrieve(mixed $session_id, mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$session_id` | **mixed** |  |
| `$key` | **mixed** |  |





***

### close



```php
public close(): mixed
```












***


***
> Automatically generated on 2024-02-29
