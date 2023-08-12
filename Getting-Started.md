# Getting Started w/ `simpex`

Welcome to the `simpex` Wiki's **Getting Started** guide. This section is designed to help you quickly set up and start using the `simpex` library to simplify your regex experience in Python.

## Index

1. [Installation](#installation): Learn how to install `simpex` using the `pip` package manager.
2. [Usage](#usage): Discover how to utilize the custom, built-in and api methods provided by `simpex` to generate regex patterns.

<br>

Let's dive into each subcategory:

<br>

# Installation

In this section, you will find step-by-step instructions to install the `simpex` library on your system. This process is straightforward and ensures that you have everything you need to get started with effortless regex pattern generation.

Firstly, you need python3 installed. You can get the python3 installation instructions and files [here](https://www.python.org/downloads/).  
Secondly, read pip installation instructions (if not already installed with python3) from [here](https://pip.pypa.io/en/stable/installation/).

Now in command line (windows) or terminal (linux/unix/mac), type the following command:
```
pip install simpex
```
OR
```
pip3 install simpex
``` 

<br><br>

# Usage

The usage of `simpex` is divided into three main methods: **Custom Method**, **Built-in Method** and **API Method**. Each method offers a unique way to generate regex patterns based on your requirements.

<br>

Before that lets see two ways of importing and creating object `simpex` module:

### Large import - Little object 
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

### Little import - Large object

#### Importing
```python
import simpex
```

#### Creating Object
```python
# creating an object named `email`
email = simpex.simpex(['test@mail.com', 'admin@email.com', 'example@mail.co'])
```

<br><br>

Now let's explore these methods to find the approach that best suits your needs:


### Custom Method

Custom method is used to generate regex patterns tailored to your dataset. This method is ideal when you have specific data and want to create a regex pattern that perfectly matches your input.

- Sample dataset size:
    - minimum: `3`
    - maximum: `100`
- return type: `str`

```python
from simpex.simpex import simpex

email = simpex(['test@mail.com', 'admin@email.com', 'example@mail.co'])

pattern = email.regex()
```


### Built-in Method

Discover the collection of built-in methods that `simpex` provides. These methods cover common regex patterns like emails, phone numbers, URLs, and more. Choose a built-in method that aligns with your needs and generate regex patterns effortlessly.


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





<br>

Happy regexing with `simpex`!