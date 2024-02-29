***

# form

Class html_tag



* Full name: `\pscr\extensions\pscr_content\html\form`
* Parent class: [`\pscr\extensions\pscr_content\model\html_tag`](../model/html_tag.md)




## Methods


### action



```php
public action(mixed $action): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$action` | **mixed** |  |





***

### method



```php
public method(mixed $method): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **mixed** |  |





***

### target



```php
public target(mixed $target): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$target` | **mixed** |  |





***

### accept_charset



```php
public accept_charset(mixed $charset): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$charset` | **mixed** |  |





***

### autocomplete_on



```php
public autocomplete_on(): mixed
```












***

### autocomplete_off



```php
public autocomplete_off(): mixed
```












***

### enctype



```php
public enctype(mixed $enc): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$enc` | **mixed** |  |





***

### novalidate



```php
public novalidate(): mixed
```












***


## Inherited methods


### get_close_tag_type



```php
public get_close_tag_type(): mixed
```












***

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
public __get( $name): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |





***

### __call



```php
public __call( $name,  $arguments): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$arguments` | **** |  |




**Throws:**

- [`pscr_content_renderer_exception`](../pscr_content_renderer_exception.md)



***

### __construct

html_tag constructor.

```php
public __construct(null $arguments = null): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arguments` | **null** |  |




**Throws:**
<p>The default is to assume that if arguments is not null, when calling the constructor
that it will be an array, and the first element is intended to be the id attribute of the html element.
Otherwise, the constructor should be overidden in a subclass and will need to handle the same initialization
as in this one. Look at the stylesheet class or the a class for an example. There's literally no reason
an exception should ever get thrown from this class, but just in case.</p>

- [`invalid_argument_exception`](../../../lib/exceptions/invalid_argument_exception.md)



***

### class



```php
public class(mixed $class): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$class` | **mixed** |  |





***

### name



```php
public name(mixed $name): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **mixed** |  |





***

### id



```php
public id(mixed $id): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **mixed** |  |





***

### inner_text



```php
public inner_text(mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |





***

### value



```php
public value(mixed $value): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |





***

### __toString



```php
public __toString(): string
```











**Throws:**

- [`ReflectionException`](../../../../ReflectionException.md)



***


***
> Automatically generated on 2024-02-29
