## Naming

The common syntax of python is used to name variables, functions and methods.

```python
variable = 1 # a parameter
my_method() # a method
instance = ClassConstructor() # a class

```


QT uses *camel case* for the name of the methods

```python
myQtMethod() # a QT method

```

## Formatter

For python files, the **Black** is used with default configuration.
See: [https://black.readthedocs.io/en/stable/](https://black.readthedocs.io/en/stable/)

## Doc String

A grammar is necessary to use comments as documentation in the python code

A good candidate would be the [Google Style](https://google.github.io/styleguide/pyguide.html) that looks like this :

```python
def my_function(arg1, arg2) -> Object:
    """A small description of the function.

    More lines to describe in details its purpose 
    and any relevant informations.

    Args:
        arg1: the first argument of the function
        arg2: the second argument
        
    Returns:
        An Object with some properties do define here
    Raises:
        AnError: An error type explicited or not
    """
```
A VSCode extension can help to generate this kind of docs : [autoDocstring](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring)
