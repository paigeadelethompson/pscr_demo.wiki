***

# input

Class html_tag



* Full name: `\pscr\extensions\pscr_content\html\input`
* Parent class: [`\pscr\extensions\pscr_content\model\html_tag`](../model/html_tag.md)




## Methods


### __construct

html_tag constructor.

```php
public __construct(mixed $arguments = null): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arguments` | **mixed** |  |





***

### text



```php
public text(): mixed
```












***

### color



```php
public color(): mixed
```












***

### date



```php
public date(): mixed
```












***

### datetime_local



```php
public datetime_local(): mixed
```












***

### month



```php
public month(): mixed
```












***

### range



```php
public range(): mixed
```












***

### search



```php
public search(): mixed
```












***

### tel



```php
public tel(): mixed
```












***

### time



```php
public time(): mixed
```












***

### url



```php
public url(): mixed
```












***

### week



```php
public week(): mixed
```












***

### email



```php
public email(): mixed
```












***

### radio



```php
public radio(): mixed
```












***

### checkbox



```php
public checkbox(): mixed
```












***

### submit



```php
public submit(): mixed
```












***

### password



```php
public password(): mixed
```












***

### type



```php
public type(mixed $type): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **mixed** |  |





***

### placeholder



```php
public placeholder(mixed $name): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **mixed** |  |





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

### numeric



```php
public numeric(mixed $len): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$len` | **mixed** |  |





***

### disabled



```php
public disabled(): mixed
```












***

### hidden



```php
public hidden(): mixed
```












***

### readonly



```php
public readonly(): mixed
```












***

### size



```php
public size(mixed $size): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **mixed** |  |





***

### max_length



```php
public max_length(mixed $len): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$len` | **mixed** |  |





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

### no_validate



```php
public no_validate(): mixed
```












***

### auto_focus



```php
public auto_focus(): mixed
```












***

### checked



```php
public checked(): mixed
```












***

### form



```php
public form(): mixed
```












***

### formaction



```php
public formaction(mixed $action): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$action` | **mixed** |  |





***

### formenctype



```php
public formenctype(mixed $enc): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$enc` | **mixed** |  |





***

### form_method



```php
public form_method(mixed $method): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **mixed** |  |





***

### form_no_validate



```php
public form_no_validate(): mixed
```












***

### form_target



```php
public form_target(mixed $target): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$target` | **mixed** |  |





***

### height



```php
public height(mixed $height): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** |  |





***

### width



```php
public width(mixed $width): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** |  |





***

### list



```php
public list(mixed $datalist): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$datalist` | **mixed** |  |





***

### min



```php
public min(mixed $min): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **mixed** |  |





***

### max



```php
public max(mixed $max): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **mixed** |  |





***

### multiple



```php
public multiple(): mixed
```












***

### required



```php
public required(): mixed
```












***

### step



```php
public step(mixed $step): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |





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
