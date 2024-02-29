***

# pscr_content

Class pscr_content



* Full name: `\pscr\extensions\pscr_content\pscr_content`
* This class is marked as **final** and can't be subclassed
* This class implements:
[`\pscr\lib\model\i_content_renderer`](../../lib/model/i_content_renderer.md)
* This class is a **Final class**



## Properties


### request



```php
private $request
```






***

### response



```php
private $response
```






***

## Methods


### render



```php
public render(): mixed
```











**Throws:**

- [`invalid_argument_exception`](../../lib/exceptions/invalid_argument_exception.md)



***

### render_to_response



```php
public render_to_response(): \pscr\lib\http\response
```











**Throws:**

- [`invalid_argument_exception`](../../lib/exceptions/invalid_argument_exception.md)



***

### generate_document



```php
private generate_document( $html_obj, int $indent): string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$html_obj` | **** |  |
| `$indent` | **int** |  |





***

### set_request



```php
public set_request( $request): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **** |  |





***


***
> Automatically generated on 2024-02-29
