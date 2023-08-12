The usage of `simpex` is divided into three main methods: **Custom Method**, **Built-in Method** and **API Method**. Each method offers a unique way to generate regex patterns based on your requirements.

<br><br>

Before that lets see two ways of importing and creating object `simpex` module:

### 1)  Large import > Little object 
> recommended

#### Importing
```python
from simpex.simpex import simpex
```

#### Creating Object
```python
# creating an object named `email`
email = simpex(['test@mail.com', 'admin@email.com', 'example@mail.co'])
```

<br>

### 2)  Little import < Large object

#### Importing
```python
import simpex
```

#### Creating Object
```python
# creating an object named `email`
email = simpex.simpex(['test@mail.com', 'admin@email.com', 'example@mail.co'])
```

<br><br><br>


Now let's explore these methods to find the approach that best suits your needs:

### Custom Method

Custom method is used to generate regex patterns tailored to your dataset. This method is ideal when you have specific data and want to create a regex pattern that perfectly matches your input.

- sample dataset size:
    - minimum: `3`
    - maximum: `100`
- required data type: `list`
- return type: `str`
- function: `<obj>.regex()`

```python
from simpex.simpex import simpex

email = simpex(['test@mail.com', 'admin@email.com', 'example@mail.co'])

pattern = email.regex()
```
> one liner: `pattern = simpex(['test@mail.com', 'admin@email.com', 'example@mail.co']).regex()`


<br>

### Built-in Method

Discover the collection of built-in methods that `simpex` provides. Choose a built-in pattern that aligns with your needs and generate regex patterns effortlessly.

- available_patterns:
    - `email`
    - `phone`
    - `url`
    - `ipv4`
    - `ipv6`
    - `mac`
    - `credit_card`
- required data type: `str`
- return type: `str`
- function: `<obj>.pattern('<any one of available_patterns>')`


```python
from simpex.simpex import simpex

email = simpex()

pattern = email.pattern('email')
```
> one liner: `pattern = simpex().pattern('email')`


<br>

### API Method

Discover how `simpex` seamlessly integrates with external APIs to enhance your regex pattern generation capabilities. Enhance your regex game by harnessing the power of AI-driven regex pattern generation through `simpex`'s API integration.





#### Custom Method



```python
import simpex

data_set = ['example@gmail.com',
            'test@yahoo.com',
            'admin@proton.me']

pattern = simpex.regex(data_set)
```

#### Built-in Method

- Use built-in methods to obtain regex patterns. Check all available built-in methods in the [wiki](wiki_link).
- Available Built-in Patterns: `email`, `phone`, `url`, `ipv4`, `ipv6`, `mac`, `credit_card`

```python
import simpex

pattern = simpex.patterns('email')
```



### API Integration

`simpex` integrates with external APIs to enhance regex pattern generation.

| API  | Endpoint                                  | Required Data Type | Outputs         |
| ---- | ----------------------------------------- | ------------------ | --------------- |
| 0    | information (this only)                   | none / null        | info - str      |
| 1    | [https://saasbase.dev/tools/regex-generator](https://saasbase.dev/tools/regex-generator) | english to regex (ai) - str | single - str   |
| 2    | [https://www.autoregex.xyz](https://www.autoregex.xyz) | english to regex (ai) - str | single - str   |
| 3    | [https://regex.murfasa.com](https://regex.murfasa.com) | english to regex (ai) - str | single - str   |
| 4    | [https://regex.ai](https://regex.ai)       | multiple data set | multiple - list |

### Example

For instance, using the `email` built-in method or the custom method will return the following regex pattern: `^[a-zA-Z0-9]+@[a-zA-Z0-9]+\.[a-zA-Z0-9]*`.


